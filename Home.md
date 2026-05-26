# AI Harness Wiki

Claude, Codex, Gemini, Copilot 설정 파일을 여러 레포에 자동 배포하는 하네스의 사용법과 컨벤션을 정리합니다.

## 사용 가이드

| 문서 | 설명 |
|------|------|
| [[Getting-Started]] | 처음 셋업하는 오퍼레이터를 위한 전체 설정 절차 |
| [[GitHub-App-Setup]] | GitHub App 생성·권한·설치·시크릿 등록 상세 절차 |
| [[Per-Repo-Config]] | 타깃 레포에서 `.harness/sync.yml`로 동기화 항목 제어 |

## 컨벤션

| 스코프 | 문서 | 설명 |
|--------|------|------|
| global | [[Global-Conventions]] | 커밋·PR·브랜치 등 전체 공통 규칙 |
| claude | [[Claude-Conventions]] | 스킬·에이전트·훅 작성 규칙 |
| codex | [[Codex-Conventions]] | Codex 설정·훅 작성 규칙 |
| gemini | [[Gemini-Conventions]] | Gemini 설정·스타일가이드 작성 규칙 |
| copilot | [[Copilot-Conventions]] | copilot-instructions.md 작성 규칙 |