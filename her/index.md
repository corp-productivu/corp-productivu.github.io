# Her

> 창을 옮기지 않고 부르는 맥용 에이전트 작업창 / Desktop agent window built for macOS workflows

productivu · https://corp-productivu.github.io/her/ · productivu@gmail.com

## 한국어

**Her** · 헐

창을 옮기지 않고 에이전트를 부르는 맥용 작업창입니다.

- 단계: 즉시 다운로드 (`live`)
- 지원 플랫폼: macOS (지원), Windows (예정)

### 요약

- ⌘⌥Z를 누르면 화면 위에 입력창이 바로 열립니다.
- 열려 있던 작업 창들은 입력창 아래로 가지런히 모입니다.
- Esc를 누르면 모든 창이 원래 자리로 정확히 돌아갑니다.

### 달라지는 점

1. ⌘⌥Z 한 번이면 열려 있던 앱 창들이 한눈에 모입니다
2. 쓰던 Claude·Codex·Gemini 설정이 그대로 연결됩니다
3. 로컬 Ollama 모델을 고르면 대화가 내 맥 밖으로 나가지 않습니다
4. 타이핑이 귀찮을 때는 마이크를 눌러 말로 시킵니다

### 사양

- 실행 환경: macOS 13+ (Apple Silicon · Intel 공증 앱)
- 연결 모델: Claude · Codex · Gemini · 로컬 Ollama
- 단축키: ⌘⌥Z 부르기 · Esc 원래 자리로 닫기

### 기능

#### 작업창

- 에이전트와 일하는 화면을 처음부터 다시 만들었습니다.
- ⌘⌥Z를 누르면 보던 앱들이 입력창 아래로 나란히 모입니다.
- 일을 마치고 Esc를 누르면 원래 위치로 그대로 돌아갑니다.

#### 호환

- 새 계정을 만들거나 API 키를 다시 넣을 필요가 없습니다.
- 내 맥에 깔린 Claude·Codex·Gemini를 바로 불러옵니다.
- 하던 작업 흐름을 끊지 않고 모델만 골라 이어서 일합니다.

#### 속도 · 음성

- 무거운 웹 프레임워크를 빼고 맥 전용 코드로 짰습니다.
- 항상 켜 두어도 메모리를 거의 쓰지 않고 즉시 뜹니다.
- 길게 치기 귀찮을 때는 마이크를 눌러 말로 시킵니다.

#### 보안

- 우리는 대화를 중간에서 받아 적는 서버를 두지 않습니다.
- 창 정리 권한은 오직 창 테두리 위치를 옮길 때만 씁니다.
- 로컬 Ollama를 고르면 비행기 모드에서도 안전하게 돕니다.

### 쓰는 순서

1. 설치하고 모델 고르기: 앱을 폴더에 넣고 쓰던 CLI나 로컬 Ollama를 고릅니다.
2. ⌘⌥Z 눌러 일 시키기: 모인 작업 창을 보며 글이나 목소리로 할 일을 시킵니다.
3. Esc 눌러 원래대로 닫기: 입력창이 닫히고 모든 창이 아까 있던 자리로 돌아갑니다.

### 플랜

#### Her for macOS · 무료 / v0.1.0 공증 빌드

내 CLI 계정이나 로컬 Ollama를 연결해 모든 기능을 무료로 씁니다.

- ⌘⌥Z 작업 창 모으기 및 원래 위치 복원
- Claude · Codex · Gemini · Ollama 연결
- 맥 내장 음성 받아쓰기
- 회원가입 없음 · 로그 수집 없음

#### Windows 버전 & 창 프리셋 · 사전 신청 / 다음 업데이트

Windows 지원 소식과 모니터별 창 배치 저장 기능을 먼저 받아봅니다.

- Windows 11 전용 작업창 자동 정돈
- 듀얼 모니터별 창 위치 저장
- 자주 쓰는 프로젝트별 빠른 호출

신청·문의는 제품 페이지의 양식이나 이메일로 받습니다.

### 만든 이유

브라우저 탭과 터미널 창을 수십 번 오가던 시간을 없애려고 직접 만들었습니다.

### 링크

- [Her](https://corp-productivu.github.io/her/)
- [macOS용 다운로드](https://corp-productivu.github.io/her-releases/#download)
- [전용 배포 페이지](https://corp-productivu.github.io/her-releases/)
- [개인정보 처리방침](https://corp-productivu.github.io/her-releases/PRIVACY.html)

## English

**Her** · macOS Agent Window

Call your local agents without leaving the windows on your screen.

- Stage: Download (`live`)
- Platforms: macOS (available), Windows (soon)

### Summary

- Press ⌘⌥Z and the prompt bar opens right on top.
- Your open app windows line up neatly underneath.
- Press Esc and every window snaps back into place.

### What changes

1. ⌘⌥Z gathers your open windows beneath the prompt in one stroke
2. Connects straight to your existing Claude, Codex, or Gemini CLI
3. Pick local Ollama and nothing ever leaves your Mac
4. Hold the mic button to talk instead of typing

### Specs

- System: macOS 13+ Universal · Apple Notarized
- Models: Claude · Codex · Gemini · Local Ollama
- Keys: ⌘⌥Z summon · Esc restore windows

### Features

#### Workspace

- We rebuilt the desktop prompt around your open windows.
- Hit ⌘⌥Z and active apps center right below the input bar.
- Hit Esc when done and every window returns to its spot.

#### Compatibility

- No new account to create and no extra keys to paste.
- Uses the Claude, Codex, and Gemini CLIs already on your Mac.
- Switch engines in one click without losing your session.

#### Speed & Voice

- Written in pure native Swift with a tiny 2 MB footprint.
- Stays light in memory and opens the instant you press ⌘⌥Z.
- Tap the mic button to speak long instructions out loud.

#### Privacy

- We run zero middleman servers and collect zero logs.
- Window permissions move window frames and never read text.
- Select Ollama to work completely offline on sensitive files.

### How it works

1. Install and pick a model: Drop Her into Applications and pick your CLI or Ollama.
2. Press ⌘⌥Z and ask: Type or speak while your work windows stay in view.
3. Press Esc to restore: Every window returns to the exact spot it started from.

### Plans

#### Her for macOS · Free / v0.1.0 Notarized DMG

Free native macOS app using your own CLI logins or local Ollama.

- ⌘⌥Z window focus zone & exact restore
- Claude, Codex, Gemini & local Ollama
- Built-in voice dictation
- No account, zero analytics

#### Windows & Layout Presets · Waitlist / Upcoming

Get notified first when Windows support and display presets launch.

- Native Windows 11 window snapping
- Saved layouts per monitor setup
- Quick workspace presets per project

Sign-ups and inquiries go through the form on the product page or by email.

### Why we built it

Built so we could stop hunting for buried terminal and browser tabs.

### Links

- [Her](https://corp-productivu.github.io/her/)
- [Download for macOS](https://corp-productivu.github.io/her-releases/#download)
- [Release Page](https://corp-productivu.github.io/her-releases/)
- [Privacy Policy](https://corp-productivu.github.io/her-releases/PRIVACY.html)
