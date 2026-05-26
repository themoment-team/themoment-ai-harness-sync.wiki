# Getting Started

이 페이지는 AI Harness를 처음 셋업하는 오퍼레이터를 위한 가이드입니다.
타깃 레포에서 동기화를 받는 쪽은 [[Per-Repo-Config]]를 참고하세요.

## 사전 조건

- GitHub 조직(Organization) 또는 개인 계정의 관리자 권한
- `themoment-ai-harness-sync` 레포에 대한 쓰기 권한

## 1단계 — GitHub App 생성

자세한 절차는 [[GitHub-App-Setup]]을 참고하세요.

필요한 권한 요약:

| 권한 | 수준 |
|------|------|
| Contents | Read & Write |
| Pull requests | Read & Write |
| Metadata | Read-only |

**Where can this GitHub App be installed?** → **Any account** (외부 org에도 배포하려면 반드시 선택)

## 2단계 — 시크릿 등록

이 레포 → Settings → Secrets and variables → Actions:

| 시크릿 | 값 |
|--------|-----|
| `APP_ID` | GitHub App ID (숫자) |
| `APP_PRIVATE_KEY` | 발급한 `.pem` 파일 전체 내용 |

## 3단계 — App을 소스 레포에 설치

App이 소스 레포(`themoment-ai-harness-sync`) 자체에도 설치되어 있어야 워크플로우가 토큰을 발급받을 수 있습니다.

App 설정 → **Install App** → 소스 레포가 속한 org 선택 → 소스 레포 포함

## 4단계 — 타깃 레포 연결

동기화를 받을 레포에 App을 설치하기만 하면 됩니다.

- 같은 org: App Installation → 레포 추가
- 외부 org: 해당 org에서 App을 Install
- 개인 계정: 개인 계정에서 App을 Install

다음 `main` 브랜치 push 시 자동으로 감지되어 PR이 생성됩니다.

## 5단계 — 동작 확인

Actions 탭 → `Sync AI Harness files` → 각 installation별 sync job 확인

정상 동작 시 타깃 레포에 `harness-sync` 라벨의 PR이 자동 생성됩니다.

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `Could not retrieve installation` | App이 소스 레포에 미설치 | 소스 레포에 App Install |
| `Resource not accessible by integration` | 해당 installation 토큰 권한 부족 | App의 Contents·PR 권한 확인 |
| `No target repos found` | 설치된 레포 없음 | 타깃 레포에 App Install |
| sync job이 생성되지 않음 | APP_ID / APP_PRIVATE_KEY 시크릿 누락 | 시크릿 등록 확인 |