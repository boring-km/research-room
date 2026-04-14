# Claude Code 스킬 작성 가이드

> 공식 문서: https://code.claude.com/docs/en/skills

## 파일 위치

| 범위 | 경로 |
|------|------|
| 개인 (모든 프로젝트) | `~/.claude/skills/<스킬명>/SKILL.md` |
| 프로젝트 전용 | `.claude/skills/<스킬명>/SKILL.md` |

디렉토리명이 곧 `/slash-command` 이름이 된다.

## 파일 구조

```yaml
---
name: my-skill
description: 스킬 설명 (Claude가 자동 호출 판단에 사용)
---

스킬 내용 (마크다운)...
```

## 주요 frontmatter 옵션

| 옵션 | 설명 |
|------|------|
| `name` | 슬래시 커맨드명 (소문자, 하이픈만, 최대 64자) |
| `description` | 언제 사용할지 설명 (자동 호출 트리거) |
| `disable-model-invocation: true` | 사용자만 호출 가능 |
| `user-invocable: false` | Claude만 호출 가능 (메뉴에 숨김) |
| `allowed-tools` | 미리 승인할 도구 목록 |
| `context: fork` | 격리된 서브에이전트에서 실행 |
| `argument-hint` | 자동완성 힌트 |

## 동적 기능

### 인자 치환

`$ARGUMENTS`, `$0`, `$1` 등을 사용하여 호출 시 전달된 인자를 스킬 내에서 활용할 수 있다.

### 쉘 출력 주입

`` !`command` `` 문법으로 쉘 명령어 결과를 스킬 내용에 동적으로 삽입할 수 있다.

## 예시

### 간단한 레퍼런스 스킬

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

### 작업 기반 스킬

```yaml
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---

Deploy $ARGUMENTS to production:

1. Run the test suite
2. Build the application
3. Push to the deployment target
4. Verify deployment succeeded
```

## 권장 사항

- SKILL.md는 **500줄 이하**, **2,000 토큰 이하**가 성능 최적
- description에 트리거 문구를 앞쪽에 배치
- 상세 참조 자료는 같은 디렉토리에 별도 파일로 분리
- 기존 `.claude/commands/*.md`도 동작하지만 **deprecated** — skills 사용 권장
- 세션 중 스킬 파일 변경 시 자동 감지되어 재시작 불필요
