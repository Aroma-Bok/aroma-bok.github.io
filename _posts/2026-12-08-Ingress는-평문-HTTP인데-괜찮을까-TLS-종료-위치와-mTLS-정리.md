---
title: "Ingress는 평문 HTTP인데 괜찮을까 - TLS 종료 위치, 리버스 프록시, mTLS 정리"
date: 2026-12-08 09:00:00 +0900
categories: ["Solution & Tools", "Cloud & Container"]
tags: ["kubernetes", "ingress", "ingress-nginx", "tls", "https", "mtls", "reverse-proxy", "docker-compose", "api-gateway", "msa"]
---
### 들어가며

회사 프로젝트에서 MSA 서비스들을 개발서버의 쿠버네티스에 처음 올렸다. 그동안은 같은 서비스를 docker compose로 띄우고 있었는데, 두 환경을 비교하다 보니 눈에 띄는 차이가 하나 있었다.

- compose 환경: 맨 앞의 리버스 프록시(nginx)가 **HTTPS(TLS)** 로 요청을 받는다.
- k8s 개발 환경: 맨 앞의 **Ingress가 평문 HTTP** 로 요청을 받는다.

같은 게이트웨이인데 입구의 암호화 방식이 다르다. **"개발서버니까 그냥 둬도 되나, 아니면 맞춰야 하나?"** 이 글은 그 질문을 풀면서 정리한 내용이다.

### 1. 먼저 결론

- TLS는 **어디서 풀리느냐(종료 지점)** 가 핵심이다. "HTTPS를 쓴다"는 말만으로는 어디까지 암호화되는지 알 수 없다.
- Ingress가 평문 HTTP라는 것은 **바깥 → 클러스터 입구 구간이 암호화되지 않는다**는 뜻이다. 클러스터 안쪽은 원래 별도 이야기다.
- 개발서버에서는 당장 문제가 아닐 수 있다. 하지만 **환경마다 입구 방식이 다르다는 사실은 기록해 둬야 한다.** 운영에서 서비스 간 **mTLS** 로 갈 때 이 차이가 그대로 드러나기 때문이다.

### 2. TLS 종료(Termination)란

HTTPS 요청은 어딘가에서 복호화되어야 애플리케이션이 내용을 읽을 수 있다. **암호화가 풀리는 그 지점**을 TLS 종료 지점이라고 부른다.

```
브라우저 ──HTTPS──▶ [TLS 종료 지점] ──?──▶ 게이트웨이 ──?──▶ 백엔드 서비스
```

종료 지점 뒤의 `?` 구간이 평문인지 다시 암호화되는지에 따라 방식이 나뉜다.

| 방식 | 설명 | 뒤쪽 구간 |
|---|---|---|
| Edge 종료 | 입구(프록시·Ingress)에서 TLS를 풀고 뒤로는 평문 전달 | 평문 HTTP |
| Re-encrypt | 입구에서 풀었다가 뒤로 보낼 때 다시 TLS | HTTPS |
| Passthrough | 입구는 TLS를 풀지 않고 그대로 넘김. 서비스가 직접 종료 | 서비스까지 HTTPS |

가장 흔한 것은 **Edge 종료**다. 인증서를 입구 한 곳에서만 관리하면 되기 때문이다.

### 3. compose의 리버스 프록시 vs k8s Ingress

둘은 역할이 같다. **바깥 요청을 받아 안쪽 서비스로 나눠 주는 입구**다.

| | compose 리버스 프록시 | k8s Ingress |
|---|---|---|
| 정체 | nginx 컨테이너 + 설정 파일 | Ingress 리소스(규칙) + Ingress Controller(실제 프록시, 예: ingress-nginx) |
| TLS 설정 | `nginx.conf`에 `listen 443 ssl` + 인증서 경로 | Ingress의 `spec.tls`에 호스트와 **TLS Secret** 이름 |
| 인증서 보관 | 서버 파일 | k8s Secret(`kubernetes.io/tls`) |

Ingress에 TLS를 켜는 최소 예시는 이렇다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["api.example.internal"]
      secretName: api-tls          # tls.crt / tls.key 를 담은 Secret
  rules:
    - host: api.example.internal
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gateway
                port:
                  number: 8080
```

**`spec.tls`가 없으면 Ingress는 HTTP로만 받는다.** 내가 본 개발 환경이 바로 이 상태였다. 규칙(`rules`)만 있고 `tls`가 없었다.

### 4. 그럼 클러스터 안쪽은?

Ingress에서 TLS를 켜도, 보통은 **Ingress Controller → Service → Pod** 구간은 평문이다(Edge 종료). 클러스터 내부 네트워크를 신뢰한다는 전제다.

```
바깥 ──(Ingress TLS 여부)──▶ Ingress Controller ──평문──▶ gateway Pod ──평문──▶ 다른 서비스 Pod
```

이 "내부는 믿는다" 전제를 깨는 것이 **mTLS** 다.

### 5. mTLS(상호 TLS)

일반 TLS는 **클라이언트가 서버를 확인**한다. 브라우저가 "이 사이트 인증서가 진짜인가"를 보는 것이다. mTLS는 여기에 더해 **서버도 클라이언트의 인증서를 확인**한다.

| | TLS | mTLS |
|---|---|---|
| 서버 인증서 | 필요 | 필요 |
| 클라이언트 인증서 | 없음 | **필요** |
| 확인 방향 | 클라이언트 → 서버 | 양쪽 모두 |
| 주 용도 | 브라우저 ↔ 웹사이트 | **서비스 ↔ 서비스**(내부 호출 인증) |

MSA에서 mTLS를 쓰면 "이 요청이 정말 gateway에서 온 것인가"를 **네트워크 위치가 아니라 인증서로** 판단한다. 개발 단계에서는 서비스 키(공유 비밀값) 헤더로 내부 호출을 확인하고, 운영에서 mTLS로 바꾸는 식의 단계적 접근도 흔하다.

mTLS를 넣는 방법은 크게 두 가지다.

- **애플리케이션이 직접**: 각 서비스가 키스토어·트러스트스토어를 들고 TLS 연결을 맺는다.
- **서비스 메시(Istio, Linkerd 등)**: Pod 옆의 사이드카 프록시가 대신 mTLS를 맺는다. 코드는 평문 HTTP 그대로다.

### 6. 왜 "차이를 기록"하는 게 중요한가

개발서버의 Ingress가 HTTP인 것 자체는 큰 문제가 아닐 수 있다. 사내망 안이고, 실제 개인정보가 오가지 않는다면 더 그렇다. 문제는 **환경마다 입구가 다르면 생기는 일들**이다.

- **"개발에서는 됐는데 운영에서 안 된다"**: 리다이렉트 URL이 `http://`로 박혀 있거나, 쿠키의 `Secure` 속성 때문에 로그인이 깨지는 일이 생긴다.
- **원래 프로토콜 정보**: 게이트웨이 뒤에서 `X-Forwarded-Proto` 헤더를 보고 동작하는 코드가 있다면, 환경마다 값이 달라진다.
- **mTLS 전환 시점**: 운영에서 서비스 간 mTLS를 켜면, 평문을 전제로 짠 설정(헬스체크, 포트, 프로브)이 한꺼번에 드러난다.

그래서 나는 이 차이를 할 일 목록에 **"당장 고칠 것"이 아니라 "운영 전에 맞출 것(우선순위 중)"** 으로 남겨 두었다. 개발 환경과 운영 환경을 최대한 비슷하게 유지하라는 원칙(dev/prod parity)을 지키되, 지금 비용을 들일지는 따로 판단하는 것이다.

### 7. 정리

1. TLS는 **종료 지점**으로 이해한다. Edge 종료 / Re-encrypt / Passthrough.
2. compose의 nginx와 k8s Ingress는 같은 "입구" 역할이고, Ingress는 **`spec.tls` + TLS Secret** 이 있어야 HTTPS로 받는다.
3. Ingress TLS를 켜도 클러스터 안쪽은 보통 평문이다. 내부까지 상호 인증하려면 **mTLS**(직접 구현 또는 서비스 메시)가 필요하다.
4. 개발과 운영의 입구 방식이 다르면, 고치지 않더라도 **차이를 기록**해 둔다. 운영 전환 때 같은 원인으로 여러 문제가 한꺼번에 터지는 것을 막을 수 있다.

### 마치며

처음에는 "개발서버인데 HTTP면 어때" 정도로 생각했다. 그런데 정리해 보니 질문은 HTTP냐 HTTPS냐가 아니라 **"어디까지 암호화되고, 누가 누구를 확인하는가"** 였다. 다음에는 Ingress에 실제로 자체 서명 인증서를 붙여 보고, cert-manager로 인증서를 자동 갱신하는 흐름도 정리해 볼 생각이다.

### 참고

- Kubernetes 공식 문서 (Ingress, TLS Secret)
- ingress-nginx 문서 (TLS/HTTPS)
- The Twelve-Factor App — Dev/prod parity
