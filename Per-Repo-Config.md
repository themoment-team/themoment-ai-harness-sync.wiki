# Per-Repo Config

타깃 레포에서 어떤 파일을 받을지 직접 제어하는 방법입니다.

## 기본 동작

`.harness/sync.yml`이 없으면 기본 그룹(`claude`, `codex`, `gemini`)이 모두 동기화됩니다.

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
  - claude    # Claude Code 스킬·에이전트·훅
  - codex     # Codex/Agents CLI 스킬·설정
  - gemini    # Gemini CLI 설정
  # - copilot # Copilot instructions

# 그룹에서 제외할 개별 항목 (sync-manifest.yml의 id 기준)
exclude:
  - claude/skills/kotest-guide
  - claude/skills/kotlin-spring-arch
  - codex/skills/kotest-guide
  - codex/skills/kotlin-spring-arch

# 선택한 그룹에 없어도 강제 포함할 항목
include:
  - copilot/instructions
```

## 사용 가능한 그룹

| 그룹 | 동기화되는 경로 |
|------|---------------|
| `claude` | `.claude/skills/`, `.claude/agents/`, `.claude/hooks/` |
| `codex` | `.agents/skills/`, `.codex/` |
| `gemini` | `.gemini/` |
| `copilot` | `.github/copilot-instructions.md` |

## 사용 가능한 항목 ID

### claude 그룹

| ID | 경로 |
|----|------|
| `claude/skills/api-design` | `.claude/skills/api-design/` |
| `claude/skills/code-review` | `.claude/skills/code-review/` |
| `claude/skills/git-commit` | `.claude/skills/git-commit/` |
| `claude/skills/kotest-guide` | `.claude/skills/kotest-guide/` |
| `claude/skills/kotlin-spring-arch` | `.claude/skills/kotlin-spring-arch/` |
| `claude/skills/migration-guide` | `.claude/skills/migration-guide/` |
| `claude/skills/plan-deep-dive` | `.claude/skills/plan-deep-dive/` |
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
| `claude/hooks` | `.claude/hooks/` |

### codex 그룹

| ID | 경로 |
|----|------|
| `codex/skills/api-design` | `.agents/skills/api-design/` |
| `codex/skills/code-review` | `.agents/skills/code-review/` |
| `codex/skills/git-commit` | `.agents/skills/git-commit/` |
| `codex/skills/kotest-guide` | `.agents/skills/kotest-guide/` |
| `codex/skills/kotlin-spring-arch` | `.agents/skills/kotlin-spring-arch/` |
| `codex/skills/migration-guide` | `.agents/skills/migration-guide/` |
| `codex/skills/plan-deep-dive` | `.agents/skills/plan-deep-dive/` |
| `codex/skills/resolve-reviews` | `.agents/skills/resolve-reviews/` |
| `codex/skills/security-checklist` | `.agents/skills/security-checklist/` |
| `codex/skills/systematic-debugging` | `.agents/skills/systematic-debugging/` |
| `codex/skills/test` | `.agents/skills/test/` |
| `codex/skills/write-pr` | `.agents/skills/write-pr/` |
| `codex/config` | `.codex/config.toml` |
| `codex/hooks` | `.codex/hooks/` |
| `codex/hooks-json` | `.codex/hooks.json` |

### gemini 그룹

| ID | 경로 |
|----|------|
| `gemini/settings` | `.gemini/settings.json` |
| `gemini/styleguide` | `.gemini/styleguide.md` |

### copilot 그룹

| ID | 경로 |
|----|------|
| `copilot/instructions` | `.github/copilot-instructions.md` |

## 예시 — 프론트엔드 프로젝트

```yaml
# .harness/sync.yml
groups:
  - claude
  - codex
exclude:
  - claude/skills/kotest-guide
  - claude/skills/kotlin-spring-arch
  - claude/skills/migration-guide
  - codex/skills/kotest-guide
  - codex/skills/kotlin-spring-arch
  - codex/skills/migration-guide
include:
  - copilot/instructions
```

## 예시 — Kotlin/Spring 백엔드 프로젝트

```yaml
# .harness/sync.yml — 기본값과 동일하므로 파일 자체를 생략해도 됩니다
groups:
  - claude
  - codex
  - gemini
```