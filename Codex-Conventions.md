# Codex Conventions

`.codex/` 및 `.agents/` 디렉토리 하위 파일 작성 규칙입니다.

## 디렉토리 구조

```
.codex/
├── config.toml     # Codex 전역 설정
├── hooks.json      # 훅 이벤트 매핑 (dispatcher 등록)
└── hooks/
    ├── dispatcher/
    │   ├── pre-tool-use.sh   ← modules/*/pre-tool-use.sh 자동 스캔·실행
    │   └── post-tool-use.sh
    └── modules/
        ├── logging/          ← pre-tool-use.sh
        ├── command-guard/    ← pre-tool-use.sh
        ├── ktlint/           ← post-tool-use.sh
        └── kotest/           ← post-tool-use.sh

.agents/
└── skills/         # .claude/skills/와 동일한 스킬 (Codex 호환 포맷)
    └── skill-name/
        └── SKILL.md
```

## config.toml

모델, 승인 정책, 훅 활성화 등 Codex 전역 동작을 설정합니다.

```toml
model = "..."
model_reasoning_effort = "high"
web_search = "live"

[approval]
policy = "on-request"

[shell]
login_shell_allowed = true

[features]
hooks = true   # 훅 모듈 사용 시 반드시 true
```

- 프로젝트 공통 설정만 포함
- API 키·시크릿 절대 포함 금지

## hooks.json

dispatcher를 Codex 훅으로 등록하는 파일입니다. `codex/hooks-json` 항목으로 opt-in 배포됩니다.  
`codex/hooks/dispatcher`를 함께 include하면, dispatcher 파일이 타깃 레포의 `.codex/hooks/` 바로 아래에 배포됩니다.

```json
{
  "hooks": {
    "PreToolUse": [{ "command": ".codex/hooks/pre-tool-use.sh" }],
    "PostToolUse": [{ "command": ".codex/hooks/post-tool-use.sh" }]
  }
}
```

## 훅 모듈 (`hooks/modules/`)

dispatcher가 런타임에 `modules/` 디렉토리를 스캔하여 모듈을 자동 실행합니다.

| 모듈 | 진입 파일 | 실행 시점 |
|------|----------|----------|
| `logging` | `pre-tool-use.sh` | 도구 실행 전 |
| `command-guard` | `pre-tool-use.sh` | 도구 실행 전 |
| `ktlint` | `post-tool-use.sh` | 도구 실행 후 |
| `kotest` | `post-tool-use.sh` | 도구 실행 후 |

모듈 작성 규칙 (`exit 0` / `exit 2` 등)은 [Claude Conventions — 훅](Claude-Conventions#훅-hooks)과 동일합니다.  
모든 훅 항목은 어느 그룹에도 기본 포함되지 않으며 반드시 `include`에 명시해야 합니다.

## `.agents/skills/` 스킬

`.claude/skills/`와 동일한 스킬을 Codex 호환 포맷으로 제공합니다.  
새 스킬 추가 시 두 디렉토리 모두 업데이트해야 합니다.

SKILL.md 작성 규칙은 [Claude Conventions — 스킬](Claude-Conventions#스킬-skills)을 따릅니다.