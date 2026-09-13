# AI Harness Wiki

레포에 `.harness/sync.yml` 파일 하나를 추가하면 Claude, Codex, Gemini 설정이 자동으로 동기화됩니다.

## 웹 대시보드

[AI Harness 대시보드](https://themoment-ai-harness-sync.vercel.app)에서 GitHub App이 설치된 레포의 동기화 항목을 선택하고 설정 PR을 만들 수 있습니다. 사용 방법은 [[Dashboard-Guide]], 로그인과 권한 설정은 [[GitHub-App-Setup]]을 참고하세요.

## 빠른 시작

```yaml
# .harness/sync.yml
groups:
  - claude
  - codex
```

이것만으로 Claude Code 스킬·에이전트와 Codex 스킬이 자동 배포됩니다.  
세부 제어가 필요하다면 [[Per-Repo-Config]]를 참고하세요.

## 문서

### 설정
- [[GitHub-App-Setup]] — GitHub App 설치, 대시보드 로그인, 레포 접근 권한 설정
- [[Dashboard-Guide]] — 동기화 항목 선택, 설정 PR 생성, 즉시 동기화 요청
- [[Per-Repo-Config]] — 그룹 선택, 훅 활성화, 버전 고정 등 동기화 항목 제어

### 레퍼런스
- [[Skills-Reference]] — 스킬 목록과 각 스킬의 역할
- [[Agents-Reference]] — 서브에이전트 목록과 트리거 문구
- [[Hooks-Reference]] — 훅 모듈 목록과 프로젝트 유형별 추천 조합
- [[Frontend-Architecture]] — Next.js App Router, FSD, Turborepo 프론트엔드 규칙

### 컨벤션
- [[Claude-Conventions]] — 스킬·에이전트·훅 작성 규칙
- [[Codex-Conventions]] — Codex 설정·훅 작성 규칙
- [[Gemini-Conventions]] — Gemini 설정·스타일가이드 작성 규칙
- [[Copilot-Conventions]] — copilot-instructions.md 작성 규칙
- [[Global-Conventions]] — 커밋·PR·브랜치 공통 규칙
