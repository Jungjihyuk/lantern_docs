---
title: OS 통합 명세서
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
  - OS통합명세서
---

# 📱 OS 통합 명세서

*모바일 앱(iOS · Android)이 OS 와 만나는 모든 접점(푸시·딥링크·생체인증·위젯·백그라운드 작업 등)의 단일 출처를 정의하는 문서*

> [!info] 이 문서의 목적
> 1. **OS 접점 카탈로그** — 푸시 · 딥링크 · 위젯 · 생체인증 · 공유 시트 · 백그라운드 등 모든 OS 표면을 한 자리에 모음
> 2. **트리거·동작 명세** — 각 표면이 어떤 사용자 액션·OS 이벤트에서 어떻게 반응하는지 정의
> 3. **권한 의존성** — 알림 · 위치 · 생체인증 등 권한이 필요한 표면을 명시 (`[[권한 명세서]]` 와 cross-reference)
> 4. **체크리스트** — OS 통합 표면 누락 없이 모두 검토했는지 확인하는 체크리스트

> [!tip] 작성 가이드
> - 각 섹션의 `(placeholder)` 를 실제 내용으로 교체하세요
> - 사용하지 않는 표면("위젯 미사용" 등)도 명시적으로 표에 적어 검토 누락을 방지
> - 듀얼 네이티브와 크로스플랫폼은 같은 표에서 iOS · Android 컬럼으로 구분
> - `project_status` 값: `📄 초안` → `🧐 검토중` → `✅ 확정`

---

## 🔔 [1] 푸시 알림

### 1.1 푸시 등록 흐름

| 항목 | iOS | Android |
| --- | --- | --- |
| 권한 요청 | `UNUserNotificationCenter.requestAuthorization` | Android 13+ `POST_NOTIFICATIONS` runtime |
| 토큰 발급 | APNs 토큰 (`registerForRemoteNotifications`) | FCM 토큰 (`getToken`) |
| 토큰 갱신 | `didRegisterForRemoteNotifications` | `onTokenRefresh` |
| 백엔드 등록 | `POST /api/push/register` | 동일 |

### 1.2 알림 카테고리 · 액션

| 카테고리 | iOS Identifier | Android Channel | 액션 버튼 |
| --- | --- | --- | --- |
| `(카테고리)` | `(id)` | `(channel id)` | (탭 시 동작) |

### 1.3 Foreground · Background 동작

| 상태 | iOS 동작 | Android 동작 |
| --- | --- | --- |
| Foreground | `userNotificationCenter(_:willPresent:)` | `onMessageReceived` |
| Background | OS 가 표시 | OS 가 표시 |
| Killed | OS 가 표시 | OS 가 표시 (data-only 는 미수신) |

> 권한 거부 시 폴백은 `[[권한 명세서]]` 참조.

---

## 🔗 [2] 딥링크 · 앱 링크

### 2.1 딥링크 종류

| 종류 | 패턴 | 설정 위치 | 검증 |
| --- | --- | --- | --- |
| URL Scheme | `myapp://path?id=...` | iOS `Info.plist` `CFBundleURLTypes` · Android `<intent-filter scheme>` | 앱 설치 필수 |
| Universal Links (iOS) | `https://example.com/app/*` | `apple-app-site-association` 파일 (apex 도메인의 `.well-known/`) | 도메인 소유 |
| App Links (Android) | `https://example.com/app/*` | `assetlinks.json` + `android:autoVerify="true"` | 도메인 소유 |

### 2.2 라우팅 정책

| 진입 경로 | 처리 화면 | 미인증 시 | 미설치 시 |
| --- | --- | --- | --- |
| `/app/post/{id}` | 게시글 상세 | 로그인 후 redirect | 스토어로 이동 + Deferred Link |
| `(경로)` | (화면) | (정책) | (정책) |

- **핸들링 코드 위치**: iOS `App.onOpenURL` · `scene(_:continue:)` (Universal Link) · Android `Activity.onNewIntent`
- **보안 정책**: 외부에서 임의 호출 가능 → 파라미터 검증 필수

---

## 🔐 [3] 생체인증 · 인증

| 항목 | iOS | Android |
| --- | --- | --- |
| API | `LocalAuthentication` (`LAContext`) | `BiometricPrompt` |
| 종류 | Face ID · Touch ID · Optic ID | Fingerprint · Face Unlock · Iris |
| 키 보관 | Keychain (생체인증 ACL) | Keystore (`setUserAuthenticationRequired`) |
| 거부 시 폴백 | 비밀번호 입력 또는 OS 비밀번호 | 비밀번호 입력 또는 PIN |

권한 키 / 사용 메시지는 `[[권한 명세서]]` 참조.

---

## ⏰ [4] 백그라운드 · 라이프사이클

### 4.1 백그라운드 작업

| 종류 | iOS | Android |
| --- | --- | --- |
| 짧은 백그라운드 (몇 초) | `UIApplication.beginBackgroundTask` | (앱 종료 직전 잠시) |
| 백그라운드 페치 | `BGAppRefreshTask` (몇 분 단위) | `WorkManager` (15분 이상 간격) |
| 긴 작업 | `BGProcessingTask` (충전 · WiFi 조건) | `WorkManager` (제약 조건 지정) |
| Silent Push 트리거 | `content-available: 1` | `priority: high` data |

### 4.2 라이프사이클 이벤트

| 이벤트 | iOS | Android |
| --- | --- | --- |
| 앱 시작 | `App.init` · `application(_:didFinishLaunching)` | `Application.onCreate` |
| Foreground 진입 | `scenePhase = .active` | `onResume` |
| Background 진입 | `scenePhase = .background` | `onPause` · `onStop` |
| 종료 | `applicationWillTerminate` (호출 보장 X) | `onDestroy` (호출 보장 X) |

---

## 🪟 [5] 위젯 · 확장 · 공유

### 5.1 위젯

| 항목 | iOS | Android |
| --- | --- | --- |
| 종류 | Home Screen · Lock Screen · StandBy | Home Screen App Widget · Glance |
| 갱신 정책 | TimelineProvider (15분 이상 간격) | `WorkManager` 또는 Glance 갱신 |
| 데이터 공유 | App Group `UserDefaults` · 공유 컨테이너 | ContentProvider · DataStore |

### 5.2 앱 확장 (선택)

| 확장 | iOS | Android |
| --- | --- | --- |
| Share Extension | iOS Share Sheet 항목 | Share intent 수신 |
| Action Extension | (사용 / 미사용) | — |
| Notification Service | 푸시 페이로드 가공 | (FCM 직접 가공) |
| App Clips · Instant Apps | 가벼운 진입 | Instant App |

### 5.3 공유 시트

| 콘텐츠 종류 | iOS | Android |
| --- | --- | --- |
| 텍스트 | `UIActivityViewController` | `Intent.ACTION_SEND` (text/plain) |
| 이미지 · 파일 | 동일 | 동일 (mime 별) |

---

## 🚗 [6] 시스템 통합 · 음성 (선택)

| 표면 | iOS | Android |
| --- | --- | --- |
| Siri Shortcuts · App Intents | `AppIntent` · `INIntent` | Google Assistant App Actions |
| CarPlay · Android Auto | `CarPlay` 프레임워크 | Android Auto · Automotive |
| Watch · Wear | watchOS app | Wear OS app |
| Spotlight · Search | `CSSearchableItem` | Slice · App Search |
| 음성 비서 통합 | (정책) | (정책) |

---

## 📎 [부록] OS 접점 종합 체크리스트

> 검토 시 빠진 표면 없이 모두 점검했는지 확인하는 단일 표.

| 표면 | iOS | Android | 상세 섹션 |
| --- | --- | --- | --- |
| 푸시 알림 | (Y/N) | (Y/N) | §1 |
| 딥링크 · 앱 링크 | (Y/N) | (Y/N) | §2 |
| 생체인증 | (Y/N) | (Y/N) | §3 |
| 백그라운드 작업 | (Y/N) | (Y/N) | §4.1 |
| 라이프사이클 | (Y/N) | (Y/N) | §4.2 |
| 위젯 | (Y/N) | (Y/N) | §5.1 |
| 앱 확장 | (Y/N) | (Y/N) | §5.2 |
| 공유 시트 | (Y/N) | (Y/N) | §5.3 |
| Siri · Assistant | (Y/N) | (Y/N) | §6 |
| CarPlay · Auto | (Y/N) | (Y/N) | §6 |
| Watch · Wear | (Y/N) | (Y/N) | §6 |

---

## [7] 속성 정의

| 속성 | 설명 | 값 예시 |
| --- | --- | --- |
| `title` | OS 통합 명세서 제목 | OS 통합 명세서 |
| `version` | 문서 버전 | `🔖 v1.0` |
| `project_status` | 문서 상태 | `📄 초안`, `🧐 검토중`, `✅ 확정`, `🗑️ 폐기` |
| `related` | 관련 문서 링크 | `[[프로젝트 정의서 v1.0-template-mobile]]`, `[[요구사항 명세서 v1.0-template-mobile]]`, `[[시스템 설계서 v1.0-template-mobile]]` |
