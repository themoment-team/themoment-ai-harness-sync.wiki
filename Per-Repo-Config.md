# Per-Repo Config

타깃 레포에서 어떤 파일을 받을지 직접 제어하는 방법입니다.

## 기본 동작

`.harness/sync.yml`이 없으면 기본 그룹(`claude`, `codex`, `gemini`)이 모두 동기화됩니다.  
훅 관련 항목은 기본 그룹에 포함되지 않으며 **`overrides`에 `true`로 명시**해야 합니다.

## 설정 파일 위치

```
your-repo/
└── .harness/
    └── sync.yml   ← 이 파일을 만들어 제어
```

## 설정 형식

```yaml
# 포함할 그룹 (생략하면 기본값 적용)
groups:
  - claude    # Claude Code 스킬·에이전트
  - codex     # Codex/Agents CLI 스킬·설정
  - gemini    # Gemini CLI 설정
  # - copilot # Copilot instructions

# 개별 항목 활성화/비활성화 (sync-manifest.yml의 id 기준)
# false: 그룹에 포함된 항목을 제외
# true:  그룹에 없는 opt-in 항목을 추가
overrides:
  claude/skills/kotest-guide: false    # 이 스킬은 받지 않음
  claude/hooks/dispatcher: true        # opt-in 훅 활성화
  claude/settings: true
  claude/hooks/ktlint: true

# 동기화 PR 설정 (생략하면 기본값 적용)
branch_prefix: harness-sync/   # PR 브랜치 프리픽스 (슬래시 포함하여 명시)
base_branch: main              # PR이 향할 기본 브랜치
```

## 사용 가능한 그룹

| 그룹 | 동기화되는 경로 |
|------|---------------|
| `claude` | `.claude/skills/`, `.claude/agents/` |
| `codex` | `.agents/skills/`, `.codex/config.toml` |
| `gemini` | `.gemini/` |
| `copilot` | `.github/copilot-instructions.md` |

> **참고**: 훅(hooks) 관련 항목은 어느 그룹에도 기본 포함되지 않습니다. `overrides`에 `true`로 명시해야 합니다.

## 사용 가능한 항목 ID

### claude 그룹 (스킬 · 에이전트)

| ID | 경로 |
|----|------|
| `claude/skills/api-design` | `.claude/skills/api-design/` |
| `claude/skills/database-schema` | `.claude/skills/database-schema/` |
| `claude/skills/docker` | `.claude/skills/docker/` |
| `claude/skills/git-commit` | `.claude/skills/git-commit/` |
| `claude/skills/kotest-guide` | `.claude/skills/kotest-guide/` |
| `claude/skills/kotlin-spring-arch` | `.claude/skills/kotlin-spring-arch/` |
| `claude/skills/migration-guide` | `.claude/skills/migration-guide/` |
| `claude/skills/planning` | `.claude/skills/planning/` |
| `claude/skills/resolve-reviews` | `.claude/skills/resolve-reviews/` |
| `claude/skills/security-checklist` | `.claude/skills/security-checklist/` |
| `claude/skills/systematic-debugging` | `.claude/skills/systematic-debugging/` |
| `claude/skills/test` | `.claude/skills/test/` |
| `claude/skills/write-pr` | `.claude/skills/write-pr/` |
| `claude/agents/contradiction-finder` | `.claude/agents/contradiction-finder.md` |
| `claude/agents/convention-validator` | `.claude/agents/convention-validator.md` |
| `claude/agents/doc-polisher` | `.claude/agents/doc-polisher.md` |
| `claude/agents/prompt-polisher` | `.claude/agents/prompt-polisher.md` |
| `claude/agents/test-fixer` | `.claude/agents/test-fixer.md` |
| `claude/agents/web-researcher` | `.claude/agents/web-researcher.md` |

### claude 훅 모듈 (opt-in 전용)

훅은 **디스패처 + 원하는 모듈** 조합으로 구성합니다.  
`claude/settings`는 훅 모듈이 하나라도 포함되면 자동으로 훅이 등록된 `settings.json`을 배포합니다.

| ID | 경로 | 설명 |
|----|------|------|
| `claude/hooks/dispatcher` | `.claude/hooks/` | 훅 진입점 (모듈 사용 시 필수) |
| `claude/settings` | `.claude/settings.json` | Claude 전역 설정 (훅 등록 포함) |
| `claude/hooks/logging` | `.claude/hooks/modules/logging/` | 모든 도구 호출을 파일로 기록 |
| `claude/hooks/command-guard` | `.claude/hooks/modules/command-guard/` | 위험한 명령어 실행 차단 |
| `claude/hooks/secret-guard` | `.claude/hooks/modules/secret-guard/` | 파일 저장 전 API 키·시크릿 패턴 감지 시 차단 |
| `claude/hooks/ktlint` | `.claude/hooks/modules/ktlint/` | `.kt` 저장 시 `ktlintFormat` 자동 실행 |
| `claude/hooks/kotest` | `.claude/hooks/modules/kotest/` | `*ServiceImpl.kt` 저장 시 관련 테스트 자동 실행 |
| `claude/hooks/spotless` | `.claude/hooks/modules/spotless/` | `.java/.kt/.groovy` 저장 시 `./gradlew spotlessApply` 실행 |
| `claude/hooks/biome` | `.claude/hooks/modules/biome/` | JS/TS 파일 저장 시 `biome check --write` 실행 (`biome.json` 감지) |
| `claude/hooks/eslint` | `.claude/hooks/modules/eslint/` | JS/TS 파일 저장 시 `eslint --fix` 실행 (eslint 설정 감지) |
| `claude/hooks/prettier` | `.claude/hooks/modules/prettier/` | JS/TS/CSS/HTML 등 저장 시 `prettier --write` 실행 (prettier 설정 감지) |
| `claude/hooks/ts-check` | `.claude/hooks/modules/ts-check/` | `.ts/.tsx` 저장 시 `tsc --noEmit` 실행 (`tsconfig.json` 감지) |
| `claude/hooks/jest` | `.claude/hooks/modules/jest/` | JS/TS 파일 저장 시 `jest --findRelatedTests` 실행 (jest 설정 감지) |
| `claude/hooks/vitest` | `.claude/hooks/modules/vitest/` | JS/TS 파일 저장 시 `vitest run` 실행 (vitest 설정 감지) |
| `claude/hooks/ruff` | `.claude/hooks/modules/ruff/` | `.py` 저장 시 `ruff format` + `ruff check --fix` 실행 |

### codex 그룹 (스킬 · 설정)

| ID | 경로 |
|----|------|
| `codex/skills/api-design` | `.agents/skills/api-design/` |
| `codex/skills/database-schema` | `.agents/skills/database-schema/` |
| `codex/skills/docker` | `.agents/skills/docker/` |
| `codex/skills/git-commit` | `.agents/skills/git-commit/` |
| `codex/skills/kotest-guide` | `.agents/skills/kotest-guide/` |
| `codex/skills/kotlin-spring-arch` | `.agents/skills/kotlin-spring-arch/` |
| `codex/skills/migration-guide` | `.agents/skills/migration-guide/` |
| `codex/skills/planning` | `.agents/skills/planning/` |
| `codex/skills/resolve-reviews` | `.agents/skills/resolve-reviews/` |
| `codex/skills/security-checklist` | `.agents/skills/security-checklist/` |
| `codex/skills/systematic-debugging` | `.agents/skills/systematic-debugging/` |
| `codex/skills/test` | `.agents/skills/test/` |
| `codex/skills/write-pr` | `.agents/skills/write-pr/` |
| `codex/config` | `.codex/config.toml` |

### codex 훅 모듈 (opt-in 전용)

| ID | 경로 | 설명 |
|----|------|------|
| `codex/hooks/dispatcher` | `.codex/hooks/` | 훅 진입점 (모듈 사용 시 필수) |
| `codex/hooks-json` | `.codex/hooks.json` | Codex 훅 등록 설정 |
| `codex/hooks/logging` | `.codex/hooks/modules/logging/` | 모든 도구 호출을 파일로 기록 |
| `codex/hooks/command-guard` | `.codex/hooks/modules/command-guard/` | 위험한 명령어 실행 차단 |
| `codex/hooks/secret-guard` | `.codex/hooks/modules/secret-guard/` | 파일 저장 전 API 키·시크릿 패턴 감지 시 차단 |
| `codex/hooks/ktlint` | `.codex/hooks/modules/ktlint/` | `.kt` 저장 시 `ktlintFormat` 자동 실행 |
| `codex/hooks/kotest` | `.codex/hooks/modules/kotest/` | `*ServiceImpl.kt` 저장 시 관련 테스트 자동 실행 |
| `codex/hooks/spotless` | `.codex/hooks/modules/spotless/` | `.java/.kt/.groovy` 저장 시 `./gradlew spotlessApply` 실행 |
| `codex/hooks/biome` | `.codex/hooks/modules/biome/` | JS/TS 파일 저장 시 `biome check --write` 실행 (`biome.json` 감지) |
| `codex/hooks/eslint` | `.codex/hooks/modules/eslint/` | JS/TS 파일 저장 시 `eslint --fix` 실행 (eslint 설정 감지) |
| `codex/hooks/prettier` | `.codex/hooks/modules/prettier/` | JS/TS/CSS/HTML 등 저장 시 `prettier --write` 실행 (prettier 설정 감지) |
| `codex/hooks/ts-check` | `.codex/hooks/modules/ts-check/` | `.ts/.tsx` 저장 시 `tsc --noEmit` 실행 (`tsconfig.json` 감지) |
| `codex/hooks/jest` | `.codex/hooks/modules/jest/` | JS/TS 파일 저장 시 `jest --findRelatedTests` 실행 (jest 설정 감지) |
| `codex/hooks/vitest` | `.codex/hooks/modules/vitest/` | JS/TS 파일 저장 시 `vitest run` 실행 (vitest 설정 감지) |
| `codex/hooks/ruff` | `.codex/hooks/modules/ruff/` | `.py` 저장 시 `ruff format` + `ruff check --fix` 실행 |

### gemini 그룹

| ID | 경로 |
|----|------|
| `gemini/settings` | `.gemini/settings.json` |
| `gemini/styleguide` | `.gemini/styleguide.md` |

### copilot 그룹

| ID | 경로 |
|----|------|
| `copilot/instructions` | `.github/copilot-instructions.md` |

## 버전 고정 (Version Pinning)

`overrides` 값에 `true`/`false` 대신 버전 문자열을 지정하면 해당 항목이 아카이브된 버전으로 배포됩니다.

```yaml
overrides:
  claude/skills/git-commit: "v1"    # v1 아카이브 고정
  claude/skills/kotest-guide: true  # 최신 유지
```

- 아카이브가 없는 항목에 문자열을 지정하면 sync 시 경고 후 해당 항목을 건너뜁니다.
- 사용 가능한 버전은 `sync-manifest.yml`의 `@version` ID 목록을 참고하세요.
- `true` / `false` 동작은 기존과 동일합니다.

### 현재 아카이브 항목

아직 아카이브된 버전이 없습니다. 첫 breaking change 발생 시 추가됩니다.

## 훅 모듈 조합 방법

훅은 디스패처가 `modules/` 디렉터리를 런타임에 스캔하는 방식으로 동작합니다.  
모듈을 추가하면 디스패처가 자동으로 감지하므로 `settings.json`을 수정할 필요가 없습니다.

```yaml
overrides:
  # Claude 훅
  claude/hooks/dispatcher: true   # 필수 — 없으면 모듈이 실행되지 않음
  claude/settings: true           # 필수 — settings.json에 dispatcher 등록
  claude/hooks/logging: true      # 선택
  claude/hooks/command-guard: true  # 선택
  claude/hooks/secret-guard: true   # 선택
  claude/hooks/ktlint: true       # Kotlin 프로젝트 전용
  claude/hooks/kotest: true       # Kotlin 프로젝트 전용

  # Codex 훅
  codex/hooks/dispatcher: true    # 필수
  codex/hooks-json: true          # 필수 — hooks.json에 dispatcher 등록
  codex/hooks/logging: true       # 선택
  codex/hooks/command-guard: true   # 선택
  codex/hooks/secret-guard: true    # 선택
  codex/hooks/ktlint: true        # Kotlin 프로젝트 전용
  codex/hooks/kotest: true        # Kotlin 프로젝트 전용
```

## 예시 — 프론트엔드 프로젝트

```yaml
# .harness/sync.yml
groups:
  - claude
  - codex

overrides:
  claude/skills/kotest-guide: false
  claude/skills/kotlin-spring-arch: false
  claude/skills/migration-guide: false
  codex/skills/kotest-guide: false
  codex/skills/kotlin-spring-arch: false
  codex/skills/migration-guide: false
  copilot/instructions: true
  claude/hooks/dispatcher: true
  claude/settings: true
  claude/hooks/logging: true
  claude/hooks/command-guard: true
  claude/hooks/secret-guard: true
  claude/hooks/eslint: true
  claude/hooks/prettier: true
  claude/hooks/ts-check: true
  codex/hooks/dispatcher: true
  codex/hooks-json: true
  codex/hooks/logging: true
  codex/hooks/command-guard: true
  codex/hooks/secret-guard: true
```

## 예시 — Kotlin/Spring 백엔드 프로젝트

```yaml
# .harness/sync.yml
groups:
  - claude
  - codex
  - gemini

overrides:
  claude/skills/git-commit: false
  claude/skills/write-pr: false
  claude/skills/test: false
  codex/skills/git-commit: false
  codex/skills/write-pr: false
  codex/skills/test: false
  claude/hooks/dispatcher: true
  claude/settings: true
  claude/hooks/logging: true
  claude/hooks/command-guard: true
  claude/hooks/secret-guard: true
  claude/hooks/ktlint: true
  claude/hooks/kotest: true
  codex/hooks/dispatcher: true
  codex/hooks-json: true
  codex/hooks/logging: true
  codex/hooks/command-guard: true
  codex/hooks/secret-guard: true
  codex/hooks/ktlint: true
  codex/hooks/kotest: true

branch_prefix: update/
base_branch: develop
```
