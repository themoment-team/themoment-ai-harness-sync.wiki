# 대시보드 사용법

[AI Harness 대시보드](https://themoment-ai-harness-sync.vercel.app)에 로그인하면 GitHub App이 설치되어 있고 본인에게 `write`, `maintain`, `admin` 권한이 있는 레포만 표시됩니다. GitHub App 설치 범위 밖의 레포와 읽기 전용 권한만 있는 레포는 표시되지 않습니다.

## 동기화 설정 변경

레포를 선택한 뒤 동기화 활성 상태와 배포 항목을 변경하면 대시보드가 실제 `.harness/sync.yml`과 변경 예정 설정의 diff를 보여 줍니다.

**설정 PR 만들기**를 누르면 `harness-config/<timestamp>` 브랜치에 설정 파일을 작성하고 대상 레포에 PR을 생성합니다. 설정은 해당 PR을 병합한 뒤 적용됩니다.

## 지금 동기화

설정 PR을 병합한 뒤 **지금 동기화**를 누르면 선택한 레포 하나만 동기화하도록 GitHub Actions를 실행합니다.

- 동기화가 비활성화된 레포는 요청할 수 없습니다.
- 열린 sync PR이나 최근 동기화 요청이 있으면 기존 작업 화면으로 이동합니다.
- 같은 레포의 실행 요청은 순서대로 처리됩니다.

동기화 결과는 대상 레포의 sync PR과 GitHub Actions 실행 화면에서 확인할 수 있습니다.

로그인이나 레포 접근에 문제가 있다면 [[GitHub-App-Setup]]을 확인하세요.
