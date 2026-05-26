# GitHub App Setup

동기화 자동화에 사용할 GitHub App 생성 및 설치 절차입니다.

## 1단계 — App 생성

조직: `github.com/organizations/<your-org>/settings/apps`  
개인: `github.com/settings/apps`  
→ **New GitHub App**

| 항목 | 값 |
|------|-----|
| GitHub App name | 원하는 이름 (예: `my-ai-harness-sync`) |
| Homepage URL | 이 레포 URL |
| Webhook | **Active 체크 해제** |

## 2단계 — 권한 설정

**Repository permissions:**

| 권한 | 값 |
|------|-----|
| Contents | **Read & write** |
| Pull requests | **Read & write** |
| Metadata | Read-only (자동) |

**Where can this GitHub App be installed?** → **Any account**  
(외부 조직이나 개인 계정 레포에도 배포하려면 반드시 선택)

→ **Create GitHub App** 클릭

## 3단계 — Private Key 발급

앱 설정 페이지에서:

1. **App ID** 숫자 기록
2. 하단 **Generate a private key** → `.pem` 파일 저장

## 4단계 — App 설치

### 소스 레포(harness repo) 포함 조직

App 설정 → **Install App** → 조직 선택 → **Only select repositories:**
- 이 harness 레포 (소스, 반드시 포함)
- 동기화를 받을 레포들

### 외부 조직 / 개인 계정

동일한 절차로 해당 조직 또는 개인 계정에 설치 후 대상 레포를 선택합니다.

> 새 레포 추가 시: App Installation에서 레포만 추가하면 다음 sync에 자동 포함됩니다.

## 5단계 — 시크릿 등록

이 레포 → Settings → Secrets and variables → Actions:

| 시크릿 이름 | 값 |
|------------|-----|
| `APP_ID` | 3단계의 숫자 |
| `APP_PRIVATE_KEY` | `.pem` 파일 전체 내용 (`-----BEGIN RSA PRIVATE KEY-----` 포함) |

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `Could not retrieve installation` | App이 소스 레포에 미설치 | 소스 레포에 App Install |
| `Resource not accessible by integration` | 해당 installation의 권한 부족 | App 권한 설정 확인 |
| `No target repos found` | 설치된 레포 없음 | 타깃 레포에 App Install |
| PyJWT 오류 | 의존성 문제 | 워크플로우의 pip install 단계 확인 |