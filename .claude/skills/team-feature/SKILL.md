---
name: team-feature
description: 기능 하나를 기획→디자인→기술계획→구현→리뷰→QA까지 게이트마다 사용자 승인을 받으며 팀이 굴려요 (오케스트레이터).
argument-hint: "[기능 설명]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, WebSearch, Agent
---
**규칙: 단계마다 멈추고 사용자 승인을 받아요. 승인 없이 다음 단계로 가지 않아요.**

| 단계 | 담당 | 게이트 |
|---|---|---|
| 0 컨텍스트 | product-manager가 `active.md`·기존 문서 읽고 기능 정의 확인 | — |
| 1 PRD | `/prd` 절차 (product-manager, analytics-lead 병렬) | G1(필요 시) |
| 2 디자인 | `/design-spec` 절차 (ux → ui) | **G2** |
| 3 기술 계획 | `/tech-plan` 절차 (lead-engineer) | **G3** |
| 4 구현 | `/dev-story` 절차 (mobile/backend, 독립이면 병렬) | — |
| 5 리뷰·QA | `/code-review` → `/qa-plan` | **G4** |
| 6 마케팅 연결 | content-marketer가 릴리즈 소개 초안, growth-director가 약속-기능 일치 확인 | — |

- 각 단계 시작에 "다음은 X 단계예요, 진행할까요?"를 묻고, 끝에 산출물 요약+게이트 판정을 보여줘요.
- REJECT/CONCERNS가 나오면 이유와 선택지(고치기 / 범위 줄이기 / 그래도 진행)를 줘요.
- 매 단계 후 `production/session-state/active.md`에 한 줄 append해요.
- 커밋·PR·배포는 마지막에 사용자에게 제안만 하고 직접 하지 않아요.
