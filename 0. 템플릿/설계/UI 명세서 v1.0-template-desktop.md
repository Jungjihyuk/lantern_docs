---
title: UI 명세서
author: 🧑🏻‍💻 정지혁
version: 🔖 v1.0
project_status: 📄 초안
created: 2026-04-14
updated: 2026-04-14
related:
  - "[[요구사항 명세서 v1.0-template]]"
  - "[[UX 인사이트]]"
tags:
  - UI명세서
---

# 🖥️ UI 명세서

*요구사항 명세서의 사용자 시나리오를 화면 단위로 설계하는 문서 (macOS 데스크톱 앱)*

> [!info] 이 문서의 목적
> 1. **디자인 시스템** — 공유 컴포넌트, 디자인 토큰, 스타일링 규칙 정의
> 2. **화면별 UI 명세** — 와이어프레임 + 컴포넌트/동작 테이블로 화면 설계
> 3. **macOS OS 통합** — 메뉴바·Dock·전역 핫키·IME 등 OS 접점 정의
> 4. **윈도우 사이즈/해상도 정책** — 윈도우 종류별 크기와 멀티 디스플레이 규칙

> [!tip] 작성 가이드
> - 각 화면은 **와이어프레임(ASCII)** + **컴포넌트/동작 테이블** + **상태 관리** 3요소로 구성
> - 와이어프레임은 ASCII 아트로 빠르게 스케치하고, 상세 디자인은 Figma/Sketch 등으로 별도 관리
> - 컴포넌트 테이블의 `동작` 열에 호출하는 매니저 메서드/연동 지점을 명시하여 시스템 설계서·연동 계약과 연결
> - `project_status` 값: `📄 초안` → `🧐 검토중` → `✅ 확정`

---

## 🎨 [1] 디자인 시스템
> 프로젝트 전체에서 공유하는 UI 컴포넌트와 스타일 규칙을 정의합니다.

### 1.1 디자인 스택

| 항목 | 선택 기술 | 비고 |
| --- | --- | --- |
| UI 프레임워크 | (SwiftUI / AppKit / Catalyst 중 선택) | (선택 이유, 최소 macOS 버전) |
| 디자인 가이드 | (Apple HIG 준수 범위) | (커스텀 영역 / 일탈 규칙) |
| 아이콘 | (SF Symbols / 커스텀 SVG) | (라이선스, 멀티 웨이트 정책) |

### 1.2 공유 컴포넌트
> 앱 전반에서 재사용하는 네이티브/커스텀 컴포넌트를 정의합니다.

| 컴포넌트 | 설명 | Variants | 기반 |
| --- | --- | --- | --- |
| `Button` | 기본 / 강조 / 파괴 액션 버튼 | `primary`, `secondary`, `destructive` | SwiftUI `Button` + `ButtonStyle` |
| `TextField` | 텍스트 입력 필드 | `plain`, `roundedBorder` | SwiftUI `TextField` |
| `Toggle` | On/Off 스위치 | — | SwiftUI `Toggle` |
| `Picker` | 드롭다운/세그먼트 선택 | `menu`, `segmented` | SwiftUI `Picker` |
| `Sheet` | 모달 오버레이 | `form`, `confirmation` | SwiftUI `.sheet` |
| `Popover` | 메뉴바/앵커 부착 패널 | — | `NSPopover` 또는 SwiftUI `.popover` |
| (컴포넌트명) | (설명) | (variants) | (기반) |

### 1.3 디자인 토큰
> 색상, 간격, 타이포그래피 등 디자인 변수를 정의합니다.

| 토큰 | 설명 | 값/파일 |
| --- | --- | --- |
| Colors | 시맨틱 컬러(Primary / Background / Label / Separator), 다크·라이트 자동 변형 | Asset Catalog `Colors.xcassets` |
| Spacing | 8pt grid (4 / 8 / 12 / 16 / 24 / 32) | `Constants.swift` 의 `Spacing` enum |
| Typography | SF Pro Display·Text, Title/Body/Caption 스케일, Dynamic Type 지원 여부 | `Constants.swift` 의 `Typography` enum |

---

## 📱 [2] 화면별 UI 명세
> 각 화면을 **와이어프레임 → 컴포넌트/동작 테이블 → 상태 관리** 순서로 정의합니다.
> 아래 메뉴바 팝오버를 참고하여 프로젝트의 화면을 추가하세요.

### 2.1 메뉴바 팝오버 (`MenuBarExtra` / `NSStatusItem`)
> 관련 시나리오: US-N | 관련 요구사항: [[FR-Template]]

**와이어프레임**
```
┌──────────────────────────┐
│  🦊 앱 이름        ⚙ ✕  │
├──────────────────────────┤
│  현재 상태               │
│  ──────────────────────  │
│  ● 동기화됨 · 방금 전    │
│                          │
│  최근 항목               │
│  ─ 항목 1                │
│  ─ 항목 2                │
│  ─ 항목 3                │
│                          │
│  ┌────────────────────┐  │
│  │   [ 새로고침 ]     │  │
│  └────────────────────┘  │
└──────────────────────────┘
   고정 폭 360pt · 가변 높이
```

**컴포넌트/동작 테이블**

| 요소 | 컴포넌트 | 동작 | 관련 매니저/연동 |
| --- | --- | --- | --- |
| 메뉴바 아이콘 | `NSStatusItem` | 좌클릭 → 팝오버 토글 / 우클릭 → 컨텍스트 메뉴 | `MenuBarManager.toggle()` |
| 설정 버튼 | `Button` (SF Symbol `gear`) | ⌘, / 클릭 → 설정 창 표시 | `WindowManager.openSettings()` |
| 닫기 버튼 | `Button` | 클릭 / Esc → 팝오버 닫기 | `MenuBarManager.dismiss()` |
| 상태 표시 | 인라인 텍스트 + 인디케이터 | 동기화 상태 실시간 반영 | `SyncManager.statePublisher` |
| 최근 항목 리스트 | `List` | 클릭 → 상세 보기 / VoiceOver 라벨 제공 | `[[연동 계약]]` |
| 새로고침 버튼 | `Button` (`primary`) | ⌘R / 클릭 → 데이터 재조회 | `SyncManager.refresh()` |

**상태 관리**: `@StateObject MenuBarViewModel` + `SyncManager` (`@MainActor` 싱글톤) 구독

---

### 2.2 설정 창 (`Settings { ... }` Scene)
> 관련 시나리오: US-N | 관련 요구사항: [[FR-Template]]
> 진입: 앱 메뉴 → 설정 (⌘,) / 메뉴바 팝오버의 설정 버튼

**와이어프레임**

```
┌──────────────────────────────────────────────────┐
│  ●  ●  ●               설정                      │
├──────────────────────────────────────────────────┤
│  [ 일반 ] [ 단축키 ] [ 계정 ]                    │
├──────────────────────────────────────────────────┤
│                                                  │
│   시작 시 자동 실행            [ ON  ]           │
│   메뉴바 아이콘 표시           [ ON  ]           │
│   동기화 주기                  [ 5분  ▾ ]        │
│                                                  │
│   테마                         ( ) 라이트        │
│                                ( ) 다크          │
│                                (•) 시스템        │
│                                                  │
└──────────────────────────────────────────────────┘
   최소 640×480 · 기본 720×540
```

**컴포넌트/동작 테이블**

| 요소 | 컴포넌트 | 동작 | 관련 매니저/연동 |
| --- | --- | --- | --- |
| 탭 전환 | `TabView` | 클릭 → 카테고리 전환 / ⌘1·⌘2·⌘3 단축키 | — |
| 자동 실행 토글 | `Toggle` | ON ↔ OFF → Login Item 등록·해제 | `LoginItemManager.setEnabled(_:)` (SMAppService) |
| 메뉴바 아이콘 토글 | `Toggle` | ON ↔ OFF → `NSStatusItem` 표시·숨김 | `MenuBarManager.setVisible(_:)` |
| 동기화 주기 선택 | `Picker` (`menu`) | 선택 → 타이머 갱신 | `@AppStorage("syncInterval")` |
| 테마 선택 | `Picker` (`segmented`) | 선택 → 앱 컬러스킴 변경 | `@AppStorage("appearance")` |
| 닫기 | 윈도우 빨간 버튼 / ⌘W | 창 닫기 (앱 종료 X) | — |

**상태 관리**: `@AppStorage` 키 (`autoLaunch`, `showMenuBarIcon`, `syncInterval`, `appearance`) + `SettingsViewModel`

> [!tip] 화면 추가
> 위 패턴을 복사하여 `### 2.3`, `### 2.4`, … 로 화면을 추가하세요.
> 각 화면에 **관련 시나리오(US-N)**와 **관련 요구사항(FR-NNN)**을 명시하면
> 요구사항 명세서·시스템 설계서와의 추적성이 유지됩니다.

---

## 🖥️ [3] 플랫폼별 고려사항
> macOS 데스크톱 앱의 OS 접점과 한국어 IME 호환을 정의합니다.

### 3.1 macOS OS 통합

| 항목 | 설명 | 구현 방법 |
| --- | --- | --- |
| 메뉴바 아이콘 | 상태 표시 + 빠른 접근 | `MenuBarExtra` (SwiftUI) 또는 `NSStatusItem` |
| Dock 아이콘 | 표시 / 숨김 (메뉴바 전용 앱은 숨김) | `Info.plist` 의 `LSUIElement = YES` |
| 앱 메뉴 | About / Settings / Quit 등 표준 메뉴 | SwiftUI `CommandGroup` |
| 전역 핫키 | 시스템 어디서나 동작하는 단축키 | `KeyboardShortcuts` 라이브러리 또는 `RegisterEventHotKey` |
| Login Item | 로그인 시 자동 실행 | `SMAppService.mainApp.register()` |
| 알림센터 | 사용자 알림 | `UNUserNotificationCenter` |
| URL Scheme | 외부에서 앱 호출 (`yourapp://`) | `Info.plist` `CFBundleURLTypes` + `onOpenURL` |
| 드래그앤드롭 | 파일·텍스트 수신 | `.onDrop(of:isTargeted:perform:)` |
| 다크모드·액센트 | 시스템 외관 추종 | Asset Catalog Color Set + `@Environment(\.colorScheme)` |

### 3.2 한국어 IME 호환

| 항목 | 정책 |
| --- | --- |
| IME 조합 중 Enter | 1회: 조합 확정 / 2회: 액션 트리거 (이중 Enter 패턴) |
| IME 조합 중 Esc | 조합 취소 후 화면 유지 → 한 번 더 Esc → 화면 닫기 |
| 단축키 충돌 | IME 선점 단축키(⌘Space 등) 회피, 전역 핫키는 ⌃⌥⌘ 조합 권장 |
| VoiceOver 라벨 | 모든 인터랙티브 컨트롤에 한국어 라벨·힌트 제공 |

---

## 📐 [4] 반응형 디자인
> 윈도우 종류별 크기 정책과 멀티 디스플레이 규칙을 정의합니다.

| 윈도우 종류 | 최소 / 기본 / 최대 |
| --- | --- |
| 메뉴바 팝오버 | 360pt 고정 폭 / 가변 높이 (최대 600pt 이내) |
| 설정 창 | 최소 640×480 / 기본 720×540 / 최대 자유 |
| 메인 윈도우 | 최소 800×600 / 기본 1024×720 / 풀스크린 허용 |

- **멀티 디스플레이**: 마지막 위치 기억 (`NSWindow.setFrameAutosaveName`). 디스플레이 제거 시 주 화면 중앙으로 폴백.
- **Retina 자산**: SF Symbols·PDF 자산 우선. 비트맵은 1x / 2x / 3x 동시 제공.
- **Reduce Motion**: `@Environment(\.accessibilityReduceMotion)` 감지 시 페이드·이동 애니메이션 단순화.

---

## 🔗 [5] 추적성 매핑
> 사용자 시나리오 → 화면 → 매니저/연동의 흐름을 추적합니다.

| 사용자 시나리오       | 관련 화면       | 주요 매니저/연동                          | 관련 요구사항         |
| -------------- | ----------- | ----------------------------------- | --------------- |
| US-N (시나리오 설명) | (화면명, 진입점)  | `MenuBarManager.toggle()` / [[연동 계약]] | [[FR-Template]] |

---

## [6] 속성 정의

| 속성 | 설명 | 값 예시 |
| --- | --- | --- |
| `title` | UI 명세서 제목 | UI 명세서 |
| `version` | 문서 버전 | `🔖 v1.0` |
| `project_status` | 문서 상태 | `📄 초안`, `🧐 검토중`, `✅ 확정`, `🗑️ 폐기` |
| `related` | 관련 문서 링크 | `[[요구사항 명세서]]`, `[[시스템 설계서]]`, `[[연동 계약]]`, `[[로컬 데이터 명세서]]` |
