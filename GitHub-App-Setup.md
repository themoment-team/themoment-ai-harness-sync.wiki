# GitHub App Setup

동기화 자동화에 사용하는 GitHub App 생성 및 설치 절차입니다.

## 1단계 — App 생성

`github.com/organizations/themoment-team/settings/apps` 접속 → **New GitHub App**

| 항목 | 값 |
|------|-----|
| GitHub App name | `themoment-ai-harness-sync` |
| Homepage URL | `https://github.com/themoment-team/themoment-ai-harness-sync` |
| Webhook | **Active 체크 해제** |

## 2단계 — 권한 설정

**Repository permissions:**

| 권한 | 값 |
|------|-----|
| Contents | **Read & write** |
| Pull requests | **Read & write** |
| Metadata | Read-only (자동) |

**Where can this GitHub App be installed?** → **Any account**

→ **Create GitHub App** 클릭

## 3단계 — Private Key 발급

앱 설정 페이지에서:

1. **App ID** 숫자 기록
2. 하단 **Generate a private key** → `.pem` 파일 저장

## 4단계 — 앱 설치

### themoment-team (소스 레포 포함)

앱 설정 → **Install App** → `themoment-team` → **Only select repositories:**

- `themoment-ai-harness-sync` (소스)
- `datagsm-server`
- `everygsm-v2`
- `readygsm`
- `hello-gsm-26`

### 외부 조직

동일한 절차로 해당 조직에 설치 후 대상 레포만 선택합니다.

> 새 레포 추가 시: App Installation에서 레포만 추가하면 다음 sync에 자동 포함됩니다.

## 5단계 — 시크릿 등록

`github.com/themoment-team/themoment-ai-harness-sync` → Settings → Secrets and variables → Actions

| 시크릿 이름 | 값 |
|------------|-----|
| `APP_ID` | 3단계의 숫자 |
| `APP_PRIVATE_KEY` | `.pem` 파일 전체 내용 (`-----BEGIN RSA PRIVATE KEY-----` 포함) |

## 6단계 — 테스트

`master` 브랜치에 push → Actions 탭 → `Sync AI Harness files` 워크플로우 확인

정상 동작 시: 각 프로젝트에 `harness-sync` 라벨의 PR이 자동 생성됩니다.

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `Repository not found` | App이 해당 레포에 미설치 | App Installation에서 레포 추가 |
| `Resource not accessible` | Contents 또는 PR 권한 부족 | App 권한 설정 확인 |
| `No target repos found` | 설치된 레포 없음 | 4단계 재확인 |
| PyJWT 오류 | 워크플로우 의존성 문제 | `pip install PyJWT cryptography` 확인 |