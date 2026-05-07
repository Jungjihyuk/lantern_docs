---
title: API 명세서
author: 🧑🏻‍💻 정지혁
version: 🔖 v1.0
project_status: 📄 초안
created: 2026-04-30
updated: 2026-04-30
related:
  - "[[프로젝트 정의서 v1.0-template-mobile]]"
  - "[[요구사항 명세서 v1.0-template-mobile]]"
  - "[[시스템 설계서 v1.0-template-mobile]]"
tags:
  - API명세서
---

# 🔌 API 명세서

*모바일 앱이 외부와 주고받는 모든 인터페이스(백엔드 API · 푸시 알림 · 딥링크 · 외부 SDK)의 단일 출처를 정의하는 문서*

> [!info] 이 문서의 목적
> 1. **인터페이스 카탈로그** — 백엔드 API · 푸시 · 딥링크 · 외부 SDK 등 모든 외부 인터페이스를 한 자리에 모음
> 2. **API 계약** — 엔드포인트·요청·응답 스키마, 에러 코드, 인증의 단일 출처. 코드와 1:1 정렬
> 3. **모바일 특화 통신** — 푸시(APNs · FCM)·딥링크(Universal Links · App Links)·OTA 명세
> 4. **운영 정책** — 토큰 갱신, 재시도, 오프라인 큐잉, 호환성

> [!tip] 작성 가이드
> - 각 섹션의 `(placeholder)` 를 실제 내용으로 교체하세요
> - 본 문서는 **외부 인터페이스의 단일 출처**입니다. 새 엔드포인트·푸시 카테고리 추가 시 본 문서와 코드(API 클라이언트·핸들러)를 동시에 갱신
> - 로컬 데이터(스키마 · 캐시)는 별도 명세에 위임: `[[로컬 데이터 명세서]]`
> - 권한 · ATT · 데이터 안전 라벨은 `[[권한 명세서]]` 와 cross-reference
> - `project_status` 값: `📄 초안` → `🧐 검토중` → `✅ 확정`

---

## 📐 [1] 인터페이스 카탈로그

| 인터페이스 | 종류 | 단일 출처 | 활성 |
| --- | --- | --- | --- |
| 자체 백엔드 API | REST · GraphQL · gRPC | (OpenAPI · 스키마 파일) | ✅ / ❌ |
| 외부 SaaS API | REST | (사용 SDK · 문서 링크) | ✅ / ❌ |
| 푸시 알림 | APNs · FCM | (토큰 등록 코드 · 페이로드 스키마) | ✅ / ❌ |
| 딥링크 | Universal Links · App Links · URL Scheme | (Associated Domains · intent-filter) | ✅ / ❌ |
| 인앱 결제 | StoreKit · Play Billing | — | ✅ / ❌ |
| 소셜 로그인 | OAuth (Apple · Google · 카카오 등) | (각 SDK) | ✅ / ❌ |

---

## 🌐 [2] 백엔드 API

### 2.1 호출 흐름

```
View · ViewModel
 → API Client (URLSession · Retrofit · Ktor · fetch · Dio)
 → Backend API
 → 응답 디코딩 (Codable · Moshi · Serialization)
 → ViewModel 상태 갱신 · Local DB 캐시 갱신
```

### 2.2 엔드포인트 카탈로그

| 엔드포인트 | 메서드 | 용도 | 인증 | 호출 위치 |
| --- | --- | --- | --- | --- |
| `(URL)` | GET / POST / PUT / DELETE | (용도) | (없음 · JWT · OAuth) | (ViewModel · Repository) |

### 2.3 공통 헤더 · 응답 포맷

| 헤더 | 값 | 비고 |
| --- | --- | --- |
| `Authorization` | `Bearer {token}` | 인증 필요 엔드포인트 |
| `X-Client-Version` | (앱 버전) | 강제 업데이트 게이트 |
| `X-Platform` | `ios` · `android` | 플랫폼 분기 |
| `Accept-Language` | (locale) | 다국어 응답 |

**공통 응답 envelope (선택)**: `{ data, error: { code, message }, meta }` 같은 패턴 사용 시 정의.

### 2.4 에러 코드 카탈로그

| code | HTTP | 의미 | 사용자 노출 |
| --- | --- | --- | --- |
| `E_AUTH_EXPIRED` | 401 | 토큰 만료 | 자동 갱신 후 재시도 |
| `E_RATE_LIMIT` | 429 | 호출 한도 초과 | "잠시 후 다시" |
| `(코드)` | (HTTP) | (의미) | (UX) |

---

## 🔐 [3] 인증 · 토큰 관리

| 항목 | 정책 |
| --- | --- |
| 인증 방식 | (JWT · OAuth · 자체 세션) |
| Access Token 보관 | Keychain (iOS) · Keystore · EncryptedSharedPreferences (Android) |
| Refresh Token 보관 | (Keychain · 미사용) |
| 토큰 갱신 | Refresh Token 자동 갱신 → 1회 재시도 (401 시) |
| 만료 시 동작 | 갱신 실패 → 로그인 화면 |
| 동시 갱신 충돌 | 단일 갱신 큐 (Mutex · Semaphore) |
| 로그아웃 | 토큰 삭제 + 서버 invalidate 호출 |

---

## 🔔 [4] 푸시 알림

### 4.1 토큰 등록 흐름

```
앱 시작
 → 권한 요청 (UNUserNotificationCenter · NotificationManager)
 → 권한 승인 시 토큰 발급 (APNs · FCM)
 → 백엔드에 토큰 등록 (POST /api/push/register)
 → 토큰 갱신 시 (FCM onTokenRefresh) → 재등록
```

### 4.2 페이로드 스키마

| 필드 | 타입 | 필수 | 비고 |
| --- | --- | --- | --- |
| `aps.alert.title` (iOS) · `notification.title` (FCM) | string | ✓ | 알림 제목 |
| `aps.alert.body` · `notification.body` | string | ✓ | 본문 |
| `data.type` | string enum | ✓ | (커스텀 분류) |
| `data.targetId` | string | — | 딥링크 대상 |

### 4.3 알림 카테고리 · 액션

| 카테고리 | 액션 버튼 | 동작 |
| --- | --- | --- |
| `(카테고리)` | (버튼 명) | (탭 시 이동 화면) |

### 4.4 Silent Push (선택)

| 항목 | 정책 |
| --- | --- |
| 사용 시나리오 | (백그라운드 데이터 갱신 · 토큰 만료 알림) |
| iOS `content-available: 1` · Android `priority: high` | (사용 / 미사용) |

---

## 🔗 [5] 딥링크 · 앱 링크

### 5.1 URL Scheme · Universal Links · App Links

| 종류 | 패턴 | 설정 위치 | 검증 |
| --- | --- | --- | --- |
| URL Scheme | `myapp://path?id=...` | iOS `Info.plist` `CFBundleURLTypes` · Android `<intent-filter>` | 앱 설치 필수 |
| Universal Links (iOS) | `https://example.com/app/*` | `apple-app-site-association` 파일 | 도메인 소유 검증 |
| App Links (Android) | `https://example.com/app/*` | `assetlinks.json` + `android:autoVerify` | 도메인 소유 검증 |

### 5.2 라우팅 정책

| 진입 경로 | 처리 화면 | 미인증 시 |
| --- | --- | --- |
| `/app/post/{id}` | 게시글 상세 | 로그인 후 redirect |
| `(경로)` | (화면) | (정책) |

- **핸들링 코드 위치**: iOS `App.onOpenURL` · Android `Activity.onNewIntent`
- **보안 정책**: 외부에서 임의 호출 → 파라미터 검증 필수

---

## 🔄 [6] 호환성 · 재시도 정책

### 6.1 API 버전 전략

| 항목 | 정책 |
| --- | --- |
| 버전 표기 | URL 경로 (`/v1/`, `/v2/`) · 헤더 (`X-API-Version`) |
| 호환 기간 | 신버전 출시 후 N개월 구버전 유지 |
| 강제 업데이트 게이트 | `min_supported_version` 응답 → 업데이트 화면 |

### 6.2 재시도 · 오프라인 정책

| 상황 | 정책 |
| --- | --- |
| 네트워크 단절 | 재시도 N회 (지수 백오프) → 오프라인 큐잉 |
| 4xx (클라이언트) | 재시도 X · 사용자 안내 |
| 5xx (서버) | 지수 백오프 재시도 |
| 인증 만료 (401) | Refresh 후 1회 재시도 |
| 오프라인 큐잉 | 로컬 DB 에 작업 저장 → 복귀 시 자동 동기화 |

---

## 📎 [부록] 도구 · 검증 · TODO

### 검증 도구

- OpenAPI · GraphQL Codegen 으로 클라이언트 코드 자동 생성 (스키마-코드 일치 보장)
- Charles · Proxyman 으로 실제 트래픽 확인
- Postman · Bruno 으로 엔드포인트 단위 테스트

### 후속 검증 / TODO

- [ ] (예: API 버전 전략 결정)
- [ ] (예: 푸시 알림 silent push 도입 여부)
- [ ] (예: 오프라인 큐잉 충돌 해결 정책)

---

## [7] 속성 정의

| 속성 | 설명 | 값 예시 |
| --- | --- | --- |
| `title` | API 명세서 제목 | API 명세서 |
| `version` | 문서 버전 | `🔖 v1.0` |
| `project_status` | 문서 상태 | `📄 초안`, `🧐 검토중`, `✅ 확정`, `🗑️ 폐기` |
| `related` | 관련 문서 링크 | `[[프로젝트 정의서 v1.0-template-mobile]]`, `[[요구사항 명세서 v1.0-template-mobile]]`, `[[시스템 설계서 v1.0-template-mobile]]` |
