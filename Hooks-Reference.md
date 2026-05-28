# Hooks Reference

파일 저장·명령어 실행 등 도구 호출 시점에 자동으로 동작하는 훅 모듈 목록입니다.

> 훅은 **opt-in** 방식입니다. `.harness/sync.yml`의 `overrides`에 명시해야 활성화됩니다.  
> 사용하려면 반드시 `dispatcher`와 `settings`를 함께 활성화해야 합니다.

```yaml
overrides:
  claude/hooks/dispatcher: true  # 필수
  claude/settings: true          # 필수
  claude/hooks/<module>: true    # 원하는 모듈 추가
```

---

## 보안 · 안전

### secret-guard `preToolUse`
파일 저장(`Write`, `Edit`) 전에 **API 키·시크릿 패턴을 감지하면 실행을 차단**합니다.  
`.env` 파일은 검사 대상에서 제외됩니다.

**적용 대상**: 모든 프로젝트

---

### command-guard `preToolUse`
`Bash` 명령어 실행 전에 **위험한 명령 패턴을 차단**합니다.

차단 패턴 예시: `rm -rf /`, `sudo rm`, `> /dev/`, `dd if=`

**적용 대상**: 모든 프로젝트

---

## 로깅

### logging `preToolUse`
모든 `Bash` 명령어를 **`.claude/command.log`에 타임스탬프와 함께 기록**합니다.  
감사 추적이나 디버깅 시 유용합니다.

**적용 대상**: 모든 프로젝트

---

## Kotlin / Java

### ktlint `postToolUse`
`.kt` 파일 저장 시 **`ktlintFormat`을 자동 실행**합니다.

**적용 대상**: Kotlin 프로젝트

---

### kotest `postToolUse`
`*ServiceImpl.kt` 저장 시 **관련 Kotest 테스트를 자동 실행**합니다.

**적용 대상**: Kotlin/Spring Boot 프로젝트

---

### spotless `postToolUse`
`.java` / `.kt` / `.groovy` 파일 저장 시 **`./gradlew spotlessApply`를 실행**합니다.

**적용 대상**: Gradle 기반 Java·Kotlin 프로젝트

---

## JavaScript / TypeScript

### biome `postToolUse`
JS/TS 파일 저장 시 **`biome check --write`를 실행**합니다.  
`biome.json`이 없으면 동작하지 않습니다.

**적용 대상**: Biome를 사용하는 JS/TS 프로젝트

---

### eslint `postToolUse`
JS/TS 파일 저장 시 **`eslint --fix`를 실행**합니다.  
ESLint 설정 파일이 없으면 동작하지 않습니다.

**적용 대상**: ESLint를 사용하는 JS/TS 프로젝트

---

### prettier `postToolUse`
JS/TS/CSS/HTML 등 저장 시 **`prettier --write`를 실행**합니다.  
Prettier 설정 파일이 없으면 동작하지 않습니다.

**적용 대상**: Prettier를 사용하는 프로젝트

---

### ts-check `postToolUse`
`.ts` / `.tsx` 파일 저장 시 **`tsc --noEmit`을 실행**해 타입 오류를 즉시 표시합니다.  
`tsconfig.json`이 없으면 동작하지 않습니다.

**적용 대상**: TypeScript 프로젝트

---

### jest `postToolUse`
JS/TS 파일 저장 시 **`jest --findRelatedTests`를 실행**합니다.  
Jest 설정 파일이 없으면 동작하지 않습니다.

**적용 대상**: Jest를 사용하는 JS/TS 프로젝트

---

### vitest `postToolUse`
JS/TS 파일 저장 시 **`vitest run`을 실행**합니다.  
Vitest 설정이 없으면 동작하지 않습니다.

**적용 대상**: Vitest를 사용하는 JS/TS 프로젝트

---

## Python

### ruff `postToolUse`
`.py` 파일 저장 시 **`ruff format` + `ruff check --fix`를 순서대로 실행**합니다.

**적용 대상**: Python 프로젝트

---

## 프로젝트 유형별 추천 조합

**Kotlin / Spring Boot**
```yaml
claude/hooks/dispatcher: true
claude/settings: true
claude/hooks/secret-guard: true
claude/hooks/command-guard: true
claude/hooks/ktlint: true
claude/hooks/kotest: true
```

**TypeScript (Biome)**
```yaml
claude/hooks/dispatcher: true
claude/settings: true
claude/hooks/secret-guard: true
claude/hooks/command-guard: true
claude/hooks/biome: true
claude/hooks/ts-check: true
```

**Python**
```yaml
claude/hooks/dispatcher: true
claude/settings: true
claude/hooks/secret-guard: true
claude/hooks/command-guard: true
claude/hooks/ruff: true
```