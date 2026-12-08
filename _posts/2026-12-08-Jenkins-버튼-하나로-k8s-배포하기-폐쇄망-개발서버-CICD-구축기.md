---
title: "Jenkins 버튼 하나로 k8s 배포하기 - 폐쇄망 개발서버 CI/CD 구축기 (레지스트리, 매개변수 빌드, dry-run, 트러블슈팅)"
date: 2026-12-08 10:00:00 +0900
categories: ["Solution & Tools", "Cloud & Container"]
tags: ["jenkins", "ci-cd", "kubernetes", "kubectl", "gitlab", "container-registry", "gradle", "netty", "air-gapped", "rbac"]
---
### 들어가며

회사 프로젝트에서 개발서버에 CI/CD를 붙이는 일을 맡았다. 조건이 조금 특이했다.

- 개발서버는 **다음 날부터 인터넷이 끊기는 폐쇄망**이 된다. 필요한 이미지·플러그인·라이브러리는 그 전에 다 받아 둬야 한다.
- 배포는 **웹훅 자동 배포가 아니라, 사람이 Jenkins에서 버튼을 눌러** 실행한다.
- 배포 대상은 개발서버의 **쿠버네티스(단일 노드)** 이고, 소스는 사내 GitLab에서 개발서버 GitLab으로 옮겨 온다.

하루 동안 설치부터 첫 실배포까지 진행했고, 빌드를 7번 돌린 끝에 서비스 7개가 모두 Ready가 됐다. 이 글은 그 과정에서 정리한 구조와, 막혔던 지점 두 군데를 기록한 것이다.

### 1. 먼저 결론

- 파이프라인은 **Checkout → 빌드·시험 → 이미지 push → 매니페스트 치환 → kubectl apply → rollout 확인** 6단계로 단순하게 잡았다.
- 배포 옵션은 **Jenkins 매개변수(Build with Parameters)** 로 노출하고, 기본값은 전부 **안전한 쪽**(배포 안 함, dry-run 켬, DB 반영 안 함)으로 뒀다.
- 이미지는 **태그 + 다이제스트로 고정**하고 `latest`는 금지했다.
- 막혔던 두 곳은 모두 **"내 PC에서는 안 보이던 문제"** 였다. 하나는 Gradle 스레드 스택 크기, 다른 하나는 리눅스 전용 네트워크 전송(epoll)에서만 나는 예외였다.

### 2. 전체 구조

```
개발자 → 사내 GitLab
           │ (git bundle로 반입 — 폐쇄망이라 직접 연결 없음)
           ▼
       개발서버 GitLab ──── 컨테이너 레지스트리(GitLab 내장)
           │                         ▲
           ▼                         │ ③ 이미지 push
       Jenkins「Build with Parameters」(사람이 누름)
        ① Checkout  ② 빌드·시험  ③ Image  ④ Deploy
                                              │ kubectl apply
                                              ▼
                                     쿠버네티스 네임스페이스(dev)
```

몇 가지 선택의 이유는 이렇다.

| 선택 | 이유 |
|---|---|
| 이미지 저장소 = GitLab 내장 컨테이너 레지스트리 | 별도 저장소(Nexus 등)를 또 세우지 않고, GitLab 계정·권한을 그대로 쓴다 |
| 소스 반입 = `git bundle` | 폐쇄망이라 원격 push/pull이 안 된다. 번들 파일 하나로 커밋 이력째 옮길 수 있다 |
| 자동 빌드 없음(버튼) | 개발서버라도 배포 시점을 사람이 정한다. 웹훅은 나중에 붙여도 된다 |
| Helm 대신 평문 매니페스트 | 서비스 수가 적고, 매니페스트를 생성 스크립트로 미리 만들어 저장소에 커밋해 두는 방식이 이미 있었다 |

### 3. 매개변수 설계 — 기본값은 "아무 일도 안 일어나게"

Jenkinsfile의 `parameters` 블록이 곧 배포 버튼의 화면이 된다.

```groovy
parameters {
  string(name: 'BRANCH', defaultValue: 'main', description: '빌드할 브랜치')
  string(name: 'AREAS',  defaultValue: 'all',  description: 'all / auto(바뀐 영역) / 쉼표 목록')
  string(name: 'BASE_REF', defaultValue: '', description: 'AREAS=auto 의 기준 커밋')
  booleanParam(name: 'IMAGE',          defaultValue: true,  description: '이미지 빌드·push')
  booleanParam(name: 'DEPLOY',         defaultValue: false, description: 'k8s 적용 (IMAGE 필요)')
  booleanParam(name: 'SERVER_DRY_RUN', defaultValue: true,  description: 'kubectl --dry-run=server')
  booleanParam(name: 'DB_MIGRATE',     defaultValue: false, description: 'DB 마이그레이션 Job')
}
```

- **`DEPLOY=false`, `SERVER_DRY_RUN=true`, `DB_MIGRATE=false`가 기본값**이다. 버튼을 그냥 누르면 빌드·시험·이미지까지만 하고 클러스터는 건드리지 않는다.
- 실배포는 `DEPLOY=true` + `SERVER_DRY_RUN=false`를 **사람이 직접 바꿔야** 일어난다.
- `DEPLOY`는 `IMAGE` 없이 켜면 Checkout 단계에서 바로 실패시킨다. 이번 빌드에서 만든 이미지의 다이제스트로 배포해야 하기 때문이다.
- `options { disableConcurrentBuilds() }`로 동시 실행을 막았다.

### 4. `kubectl --dry-run=server`를 꼭 한 번 거친다

`--dry-run`에는 두 종류가 있다.

| 옵션 | 확인 범위 |
|---|---|
| `--dry-run=client` | YAML 문법·형식만 로컬에서 확인 |
| `--dry-run=server` | **API 서버까지 보내서** 검증(스키마, 어드미션, 권한)하되 저장은 안 함 |

실배포 전에 `server` 모드로 한 번 돌리면, **권한이 모자라거나 필드가 잘못된 것을 실제 변경 없이** 잡을 수 있다. 실제로 이번에 배포 계정의 RBAC 권한 부족을 이 단계에서 발견했다(아래 6절).

배포 단계 안에서는 이런 순서로 돈다.

```bash
kubectl apply -f out/infra.yaml  [--dry-run=server]   # 설정 서버, 디스커버리
kubectl apply -f out/data.yaml   [--dry-run=server]   # 게이트웨이, 업무 서비스
kubectl apply -f out/ai.yaml     [--dry-run=server]   # AI 연동 서비스
kubectl rollout status deployment/<서비스> --timeout=600s   # 서비스마다
```

되돌릴 때는 서비스 단위로 `kubectl rollout undo deployment/<서비스>`를 쓴다.

### 5. 이미지 태그 규칙과 다이제스트 고정

- 태그 = **`dev-<커밋 앞 7자>-b<빌드 번호>`** (예: `dev-a1b2c3d-b7`)
- 같은 커밋을 다시 빌드해도 빌드 번호가 달라서 **기존 태그를 덮어쓰지 않는다.**
- 매니페스트에는 `이미지:태그@sha256:다이제스트` 형태로 적는다. 태그는 사람이 읽기 위한 것이고, **실제로 어떤 이미지가 뜰지는 다이제스트가 정한다.**
- 매니페스트의 자리표시(레지스트리 주소, 태그, 다이제스트)는 배포 단계에서 `sed`로 치환한다. 치환 안 된 자리표시나 `latest`가 남아 있으면 실패하게 했다.

### 6. 첫 실배포까지 빌드 7번

| # | 결과 | 원인 / 조치 |
|---|---|---|
| 1 | 실패 | 빌드 중 `StackOverflowError` (아래 7.1) |
| 2 | 실패 | 배포 계정이 `serviceaccounts get` 권한 없음 → Role에 규칙 1줄 추가 |
| 3 | 성공 | 일부 영역만 dry-run 통과 |
| 4·5 | 실패 | 게이트웨이 시험 1건 실패, 2회 연속 재현 (아래 7.2) |
| 6 | 성공 | 전체 영역 dry-run 통과 |
| 7 | **성공** | 실적용, rollout 7/7, 헬스체크 7/7 UP |

RBAC은 **필요한 것만** 더했다. 예를 들어 Secret 조회 권한은 네임스페이스 전체가 아니라 `resourceNames`로 이름을 지정한 5개만 허용했다. 확인은 `kubectl auth can-i`로 했다.

```bash
kubectl auth can-i get secret/app-secrets -n dev --as=system:serviceaccount:dev:deployer   # yes
kubectl auth can-i list secrets -n dev --as=system:serviceaccount:dev:deployer             # no
```

### 7. 트러블슈팅 두 가지

#### 7.1 Gradle 빌드 중 StackOverflowError — `GRADLE_OPTS`로는 안 된다

빌드 스크립트의 커스텀 검사 작업 안에, 문자열을 글자 단위로 재귀하며 매칭하는 정규식이 있었다. 소스 파일이 길면 스레드 스택이 넘친다.

임시로 스레드 스택을 키우려고 했는데, 어디에 옵션을 넣을지가 문제였다.

| 옵션 위치 | 적용 대상 | 결과 |
|---|---|---|
| `GRADLE_OPTS` | Gradle **클라이언트** JVM | 실제 작업은 데몬에서 돌아서 효과 없음 |
| `org.gradle.jvmargs` | Gradle **데몬** JVM | 리포의 `gradle.properties`를 고쳐야 함 |
| **`JAVA_TOOL_OPTIONS`** | **모든** JVM이 시작할 때 읽음 | 리포 수정 없이 적용됨 ✅ |

그래서 Jenkins 전역 환경 변수에 `JAVA_TOOL_OPTIONS=-Xss16m`을 넣어 우회했다. 빌드 환경에만 걸리고 배포되는 Pod에는 닿지 않는다. 물론 이건 **임시**이고, 정규식을 고친 커밋이 들어오면 지운다.

#### 7.2 내 PC에서는 통과하는 시험이 리눅스 CI에서만 실패 — Netty epoll

게이트웨이에 "백엔드가 연결 직후 끊으면(RST) 503을 돌려준다"는 시험이 있었다. 개발 PC에서는 통과하는데, CI에서는 503 대신 500이 나왔다.

원인은 **Netty의 전송 방식**이었다.

| 환경 | Netty 전송 | 연결 리셋 시 예외 |
|---|---|---|
| macOS / 일반 | NIO | `SocketException` 계열 |
| **리눅스** | **epoll(네이티브)** | `NativeIoException` (`IOException`이지만 `SocketException`은 아님) |

게이트웨이의 오류 변환 코드는 `SocketException`만 503으로 바꾸고 있어서, 리눅스에서는 이 예외가 빠져나가 500이 됐다. **실제 운영 서버도 리눅스이므로 이건 시험 문제가 아니라 제품 결함**이다.

CI는 일단 `-Dio.netty.transport.noNative=true`로 NIO를 강제해 통과시켰다. 하지만 이건 **결함을 가린 것**이라서, 오류 변환 코드에서 연결 리셋 예외를 처리하도록 고친 뒤 옵션을 지워야 한다. 그래서 문서에 "임시 우회 목록"과 "제거 조건"을 따로 표로 남겼다.

### 8. 폐쇄망 대비로 미리 챙긴 것

인터넷이 끊기기 전에 받아 둬야 할 것들을 목록으로 만들고 하나씩 지웠다.

- CI 잡용 이미지, 서비스 기반 이미지(JRE, Python, DB, 프록시) — 모두 **다이제스트 고정**해서 내부 레지스트리에 적재
- Jenkins 플러그인
- Gradle 의존성 묶음 → 빌드는 `--offline`으로, 묶음 폴더는 읽기 전용으로 마운트
- Ingress Controller 설치 매니페스트, 클러스터 관리 화면(읽기 전용)

### 9. 정리

1. 배포 버튼의 **기본값은 안전한 쪽으로**. 실배포는 사람이 명시적으로 켠다.
2. 실배포 전에 **`--dry-run=server`** 로 권한·스키마 문제를 먼저 잡는다.
3. 이미지는 **태그 + 다이제스트**로 고정한다. 태그는 겹치지 않게 빌드 번호를 붙인다.
4. RBAC은 **필요한 이름만** 허용하고 `kubectl auth can-i`로 확인한다.
5. JVM 옵션은 **어느 JVM에 걸리는지**(클라이언트/데몬/전부)를 먼저 본다.
6. "내 PC에서는 된다"는 **OS별 네이티브 구현 차이**일 수 있다. CI가 운영과 같은 OS여야 하는 이유다.
7. 임시 우회는 **목록과 제거 조건**을 같이 적는다. 안 그러면 영구 설정이 된다.

### 마치며

하루 만에 설치부터 실배포까지 가느라 빌드를 여러 번 깨뜨렸지만, 깨질 때마다 원인이 분명하게 남았다. 특히 epoll 건은 CI가 없었다면 운영에서 처음 만났을 결함이라, "CI는 배포 도구이기 전에 운영 환경을 미리 겪어 보는 장치"라는 걸 체감했다. 다음에는 웹훅 자동 빌드와, `AREAS=auto`(바뀐 영역만 빌드)를 실제로 써 본 결과를 정리할 생각이다.

### 참고

- Jenkins 공식 문서 (Pipeline Syntax — parameters, options)
- Kubernetes 공식 문서 (kubectl apply --dry-run, RBAC, kubectl auth can-i)
- Gradle 문서 (Build Environment — JVM 옵션)
- Netty 문서 (Native transports)
