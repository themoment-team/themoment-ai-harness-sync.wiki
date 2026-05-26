# Codex Conventions

`.codex/` 및 `.agents/` 디렉토리 하위 파일 작성 규칙입니다.

## 디렉토리 구조

```
.codex/
├── config.toml     # Codex 전역 설정
├── hooks.json      # 훅 이벤트 매핑
└── hooks/
    ├── pre-tool-use.sh
    └── post-tool-use.sh

.agents/
└── skills/         # .claude/skills/와 동일한 스킬 (Codex 호환 포맷)
    └── skill-name/
        └── SKILL.md
```

## config.toml

```toml
# 모델, 응답 언어 등 Codex 전역 동작 설정
```

- 프로젝트 공통 설정만 포함
- API 키, 시크릿 절대 포함 금지

## hooks.json

```json
{
  "preToolUse": ["hooks/pre-tool-use.sh"],
  "postToolUse": ["hooks/post-tool-use.sh"]
}
```

## 훅 스크립트 (`hooks/`)

| 파일 | 실행 시점 |
|------|----------|
| `pre-tool-use.sh` | 도구 실행 전 |
| `post-tool-use.sh` | 도구 실행 후 |

작성 규칙은 [Claude Conventions — 훅](Claude-Conventions#훅-hooks)과 동일합니다.

## `.agents/skills/` 스킬

`.claude/skills/`와 동일한 스킬을 Codex 호환 포맷으로 제공합니다.  
새 스킬 추가 시 두 디렉토리 모두 업데이트해야 합니다.

SKILL.md 작성 규칙은 [Claude Conventions — 스킬](Claude-Conventions#스킬-skills)을 따릅니다.