---
title: API 명세서
author: 🧑🏻‍💻 정지혁
version: 🔖 v1.0
project_status: 📄 초안
created: 2026-04-30
updated: 2026-04-30
related:
  - "[[프로젝트 정의서 v1.0-template-web]]"
  - "[[요구사항 명세서 v1.0-template-web]]"
  - "[[시스템 설계서 v1.0-template-web]]"
tags:
  - API명세서
---

# 🔌 API 명세서

*웹 서비스의 자체 API · 외부 SaaS 연동 · Webhook 의 단일 출처를 정의하는 문서*

> [!info] 이 문서의 목적
> 1. **인터페이스 카탈로그** — 자체 API · 외부 SaaS · Webhook (수신·발신) 등 모든 외부 인터페이스
> 2. **API 계약** — 엔드포인트·요청·응답 스키마, 에러 코드, 인증의 단일 출처. OpenAPI 와 1:1 정렬
> 3. **인증·인가** — JWT · OAuth · Session · API Key 정책
> 4. **운영 정책** — 버전 관리, Rate Limit, 호환성, Webhook 재전송

> [!tip] 작성 가이드
> - 각 섹션의 `(placeholder)` 를 실제 내용으로 교체하세요
> - 본 문서는 **API 계약의 단일 출처**입니다. OpenAPI 또는 GraphQL 스키마 파일과 1:1 정렬 — 자동 생성 도구 사용 권장
> - DB 스키마는 별도 명세에 위임: `[[DB 스키마 명세서]]`
> - 보안(CSP · CORS · 비밀키 관리 등)은 `[[보안 명세서]]` 와 cross-reference
> - `project_status` 값: `📄 초안` → `🧐 검토중` → `✅ 확정`

---

## 📐 [1] 인터페이스 카탈로그

| 인터페이스 | 종류 | 단일 출처 | 활성 |
| --- | --- | --- | --- |
| 자체 API (공개) | REST · GraphQL · tRPC · gRPC | (OpenAPI · 스키마 파일 위치) | ✅ / ❌ |
| 자체 API (내부) | 서비스 간 호출 | (스키마) | ✅ / ❌ |
| 외부 SaaS API | (Stripe · SendGrid · Twilio 등) | (사용 SDK · 문서 링크) | ✅ / ❌ |
| Webhook (수신) | 외부 → 우리 | (엔드포인트 + 검증 로직) | ✅ / ❌ |
| Webhook (발신) | 우리 → 외부 | (이벤트 카탈로그 + 재시도 정책) | ✅ / ❌ |
| WebSocket · SSE | 실시간 | (프로토콜) | ✅ / ❌ |

---

## 🌐 [2] 자체 API 엔드포인트

### 2.1 호출 흐름

```
Frontend · 외부 클라이언트
 → CDN · WAF
 → API Gateway · 라우터
 → 컨트롤러 · 서비스 계층
 → DB · 캐시 · 외부 SaaS
 → 응답 (JSON · GraphQL · binary)
```

### 2.2 엔드포인트 카탈로그

| 엔드포인트 | 메서드 | 용도 | 인증 | Rate Limit |
| --- | --- | --- | --- | --- |
| `(URL)` | GET / POST / PUT / PATCH / DELETE | (용도) | (Public · JWT · API Key) | (req/sec · req/min) |

### 2.3 요청 · 응답 envelope

**요청**

```json
{
  "data": { /* payload */ },
  "metadata": { /* trace id 등 */ }
}
```

**응답 (성공)**

```json
{
  "data": { /* result */ },
  "meta": { "page": 1, "total": 100 }
}
```

**응답 (실패)**

```json
{
  "error": {
    "code": "E_VALIDATION",
    "message": "사용자에게 보일 메시지",
    "details": { /* 필드별 검증 에러 */ }
  }
}
```

### 2.4 에러 코드 카탈로그

| code | HTTP | 의미 | 사용자 노출 |
| --- | --- | --- | --- |
| `E_VALIDATION` | 400 | 검증 실패 | 필드별 에러 표시 |
| `E_AUTH_REQUIRED` | 401 | 인증 필요 | 로그인 유도 |
| `E_FORBIDDEN` | 403 | 권한 없음 | 안내 |
| `E_NOT_FOUND` | 404 | 리소스 없음 | 404 페이지 |
| `E_RATE_LIMIT` | 429 | 호출 한도 | "잠시 후 다시" |
| `E_INTERNAL` | 500 | 서버 오류 | 에러 페이지 + 재시도 |
| `(코드)` | (HTTP) | (의미) | (UX) |

### 2.5 페이지네이션 · 정렬 · 필터

| 패턴 | 쿼리 |
| --- | --- |
| 페이지 기반 | `?page=1&pageSize=20` |
| 커서 기반 | `?cursor={token}&limit=20` |
| 정렬 | `?sort=-createdAt` (`-` 는 desc) |
| 필터 | `?filter[status]=active` |

---

## 🔐 [3] 인증 · 인가

### 3.1 인증 방식

| 방식 | 사용처 |
| --- | --- |
| 세션 쿠키 (httpOnly · Secure · SameSite) | 웹 브라우저 클라이언트 |
| JWT Bearer | API 클라이언트 · 모바일 앱 |
| OAuth 2.0 / OIDC | 외부 클라이언트 · SSO |
| API Key | 서버 간 · 외부 통합 |

### 3.2 토큰 정책

| 항목 | 정책 |
| --- | --- |
| Access Token 만료 | (15분 · 1시간) |
| Refresh Token 만료 | (7일 · 30일 · 영구) |
| Refresh 회전 (rotation) | (Yes / No) — 보안 강화 |
| 로그아웃 | 토큰 invalidate (DB · 캐시) |

### 3.3 인가 (Authorization)

| 모델 | 정책 |
| --- | --- |
| 역할 기반 (RBAC) | `admin` · `user` · `guest` |
| 속성 기반 (ABAC) | (소유자 · 팀 멤버 등 정책) |
| 정책 위치 | (미들웨어 · 데코레이터 · Policy 클래스) |

---

## 🌍 [4] 외부 SaaS 연동

| SaaS | 용도 | SDK | 인증 | Sandbox |
| --- | --- | --- | --- | --- |
| (예: Stripe) | 결제 | Node SDK | API Key | Test mode |
| (예: SendGrid) | 메일 | Node SDK | API Key | Sandbox key |
| (SaaS 명) | (용도) | (SDK) | (인증) | (Sandbox) |

### 4.1 시크릿 관리

| 항목 | 정책 |
| --- | --- |
| API Key 보관 | Secrets Manager · `.env` (서버) — Git 미커밋 |
| 환경 분리 | dev · staging · prod 별 다른 키 |
| 갱신 정책 | (만료 · 누출 시 즉시 회전) |

---

## 🪝 [5] Webhook (수신 · 발신)

### 5.1 수신 (외부 → 우리)

| Provider | 엔드포인트 | 검증 방법 | 처리 정책 |
| --- | --- | --- | --- |
| (예: Stripe) | `POST /webhooks/stripe` | 서명 헤더(`Stripe-Signature`) 검증 | Idempotent — 중복 수신 시 이벤트 ID 로 dedupe |
| (Provider) | (엔드포인트) | (검증) | (정책) |

### 5.2 발신 (우리 → 외부)

| 이벤트 | 페이로드 | 재시도 정책 |
| --- | --- | --- |
| (예: `user.created`) | `{ id, email, ... }` | 지수 백오프 N회 후 dead letter |
| (이벤트) | (페이로드) | (재시도) |

| 항목 | 정책 |
| --- | --- |
| 서명 | HMAC-SHA256 with shared secret |
| 재시도 큐 | (Redis · SQS · BullMQ) |
| Dead Letter | (저장 위치 · 알림) |
| 사용자 재전송 UI | (제공 · 미제공) |

---

## 🔄 [6] 호환성 · 버전 관리

| 항목 | 정책 |
| --- | --- |
| 버전 표기 | URL 경로 (`/v1/`, `/v2/`) · 헤더 (`Accept-Version`) |
| 호환 기간 | 신버전 출시 후 N개월 구버전 유지 |
| Deprecation 알림 | 응답 헤더 (`Deprecation: true`, `Sunset: 2026-12-31`) |
| Breaking change | 메이저 버전 증가 — 자동 마이그레이션 불가 |
| Non-breaking | 추가 필드 (Optional) — 클라이언트는 무시 |

---

## 📎 [부록] 도구 · 검증 · TODO

### 검증 도구

- OpenAPI 스펙 검증: Spectral · Stoplight
- 자동 클라이언트 생성: openapi-typescript · openapi-codegen · GraphQL Codegen
- 트래픽 검증: Postman · Bruno · ThunderClient
- 부하 테스트: k6 · Artillery

### 후속 검증 / TODO

- [ ] (예: OpenAPI 스펙 자동 생성 도구 결정)
- [ ] (예: Webhook 재시도 큐 도구 선택)
- [ ] (예: GraphQL ↔ REST 통합 전략)

---

## [7] 속성 정의

| 속성 | 설명 | 값 예시 |
| --- | --- | --- |
| `title` | API 명세서 제목 | API 명세서 |
| `version` | 문서 버전 | `🔖 v1.0` |
| `project_status` | 문서 상태 | `📄 초안`, `🧐 검토중`, `✅ 확정`, `🗑️ 폐기` |
| `related` | 관련 문서 링크 | `[[프로젝트 정의서 v1.0-template-web]]`, `[[요구사항 명세서 v1.0-template-web]]`, `[[시스템 설계서 v1.0-template-web]]` |
