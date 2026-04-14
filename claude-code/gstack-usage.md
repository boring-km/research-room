# gstack 추천 사용법

> 출처: https://github.com/garrytan/gstack
> Y Combinator 대표 Garry Tan이 만든 Claude Code 스킬 팩 (23개 도구)

## 설치

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

요구사항: Claude Code, Git, Bun v1.0+

## 핵심 워크플로우: Think → Plan → Build → Review → Test → Ship

| 단계 | 주요 스킬 | 하는 일 |
|------|----------|--------|
| **기획** | `/office-hours` | 아이디어를 6가지 핵심 질문으로 검증 |
| **계획** | `/plan-ceo-review` | 전략적 스코프 리뷰 (10점 만점 평가) |
| **설계** | `/plan-eng-review` | 아키텍처, 데이터 흐름, 테스트 커버리지 리뷰 |
| **디자인** | `/design-shotgun` | 4~6개 디자인 변형을 생성해서 비교 |
| **빌드** | `/design-html` | 프로덕션급 HTML/CSS 생성 |
| **리뷰** | `/review` | 시니어 엔지니어 수준의 코드 리뷰 |
| **보안** | `/cso` | OWASP + STRIDE 보안 감사 |
| **QA** | `/qa` | 실제 Chromium 브라우저로 QA 테스트 + 자동 수정 |
| **배포** | `/ship` → `/land-and-deploy` | PR 생성 → 머지 → 프로덕션 검증 |
| **모니터링** | `/canary` | 배포 후 카나리 모니터링 |

## 시나리오별 추천 사용법

### 1. 새 프로젝트 시작

```
/office-hours → 아이디어 검증
/plan-ceo-review → 전략 수립
/plan-eng-review → 아키텍처 확정
```

### 2. 기능 구현

```
/plan-eng-review → 아키텍처 확정
/design-shotgun → 디자인 변형 생성 및 선택
/design-html → 프로덕션급 HTML/CSS 생성
```

### 3. 코드 완성 후

```
/review → 코드 리뷰
/qa → QA 테스트 (실제 브라우저)
/ship → PR 생성 및 배포
```

### 4. 디버깅

```
/investigate → 근본 원인 분석 (수정 전 반드시 원인 파악)
```

### 5. 주간 회고

```
/retro → 커밋 히스토리 기반 회고 및 트렌드 추적
```

### 6. 한 번에 전체 리뷰

```
/autoplan → CEO, 디자인, 엔지니어링, DX 리뷰를 순차적으로 자동 실행
```

## 핵심 포인트

- 각 단계의 결과물이 다음 단계의 입력이 되는 **파이프라인 구조**
- `/qa`는 단순 assertion이 아닌 **실제 Chromium 브라우저**를 사용
- `/freeze`, `/careful`, `/guard`로 **파괴적 명령어 안전장치** 제공
- `/codex`로 OpenAI Codex의 **독립적인 세컨드 오피니언** 획득 가능
