# Claude Conventions

`.claude/` 디렉토리 하위 파일 작성 규칙입니다.

## 디렉토리 구조

```
.claude/
├── agents/       # 서브에이전트 정의
├── hooks/        # pre/post 훅
├── rules/        # 각 프로젝트가 직접 관리 (동기화 제외)
├── settings.json # 각 프로젝트가 직접 관리 (동기화 제외)
└── skills/       # 스킬
```

---

## 스킬 (`skills/`)

### 디렉토리 구조

```
skills/
└── skill-name/
    ├── SKILL.md          # 필수 — 스킬 진입점
    ├── references/       # 선택 — 참조 문서
    └── scripts/          # 선택 — 실행 스크립트
```

### SKILL.md 프런트매터

```yaml
---
name: skill-name                          # 필수 — 호출 이름 (/skill-name)
description: "한 줄 설명 (영어)"           # 필수
argument-hint: "[argument description]"   # 선택 — 인자가 있을 때
allowed-tools: Bash, Edit, Read, ...      # 선택 — 허용 도구 명시
disable-model-invocation: true            # 선택 — 서브모델 호출 비활성화
---
```

### description 작성 규칙

- **영어**로 작성
- 무엇을 하는지(What) + 어떻게(How) + 언제 쓰는지(When) 포함
- 트리거 조건, 제외 조건 명시

**좋은 예**
```
description: "Run structured security checklist over changed files — hardcoded secrets,
SQL injection, JWT validation, API key masking. Run before merging auth or API-related changes."
```

**나쁜 예**
```
description: "Security check"   # 너무 짧음
description: "보안 검사합니다"   # 한국어 금지
```

### allowed-tools 지침

- 명시하지 않으면 모든 도구 허용 → 위험할 수 있음
- Bash를 허용할 때는 가능한 좁게: `Bash(git *:*)`, `Bash(./gradlew *:*)`
- Read-only 스킬은 `Bash, Glob, Grep, Read`만 허용

---

## 에이전트 (`agents/`)

### 파일 구조

```yaml
---
name: agent-name
description: "..."
tools: Bash, Glob, Grep, Read, Edit, ...
model: sonnet | haiku | opus
---

[에이전트 본문 — 선택]
```

### description 작성 규칙

description이 에이전트의 핵심 — Claude가 이걸 보고 자동 위임 여부를 결정합니다.

필수 포함 항목:

1. **무엇을 하는지** — 동작 설명
2. **트리거 문구** — 한국어 예시 포함 (`Trigger phrases: '...'`)
3. **DO NOT trigger** — 혼동될 수 있는 케이스 명시

**구조 예시**
```
"동작 설명. 트리거 문구 예시: '...',  '...'. DO NOT trigger when ..."
```

### model 선택 기준

| model | 사용 시점 |
|-------|----------|
| `haiku` | 단순 정보 수집, 웹 검색, 빠른 검사 |
| `sonnet` | 코드 분석·수정, 문서 작성 (기본값) |
| `opus` | 복잡한 추론, 아키텍처 설계 |

---

## 훅 (`hooks/`)

### 파일

| 파일 | 실행 시점 |
|------|----------|
| `preToolUse.sh` | 모든 도구 실행 전 |
| `postToolUse.sh` | Edit·Write 실행 후 |

### 작성 규칙

- `#!/bin/bash` 또는 `#!/bin/sh` 헤더 필수
- exit code 0 = 정상, 비정상 종료 시 도구 실행 차단됨 (preToolUse)
- 무거운 작업 금지 — 훅은 빠르게 끝나야 함

---

## 규칙 (`rules/`) — 각 프로젝트 직접 관리

동기화 대상이 아닙니다. 각 프로젝트 저장소에서 직접 관리하세요.

파일당 하나의 주제만 다룹니다:

```
rules/
├── kotlin-style.md      # Kotlin 코딩 스타일
├── dto-annotations.md   # DTO 어노테이션 규칙
├── logging.md           # 로깅 규칙
├── exception.md         # 예외 처리 규칙
└── api-conventions.md   # API 설계 규칙
```