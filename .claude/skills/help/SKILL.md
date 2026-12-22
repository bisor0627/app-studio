---
name: help
description: 이 스튜디오의 명령·에이전트·게이트 요약을 보여줘요.
allowed-tools: Read, Glob
---
`.claude/skills/*/SKILL.md`의 name/description과 `.claude/agents/*.md`를 읽어 표로 정리해요.
- 명령: 기획(/brainstorm /prd) · 디자인(/design-spec) · 개발(/tech-plan /dev-story /code-review) · QA(/qa-plan) · 마케팅(/aso /launch-plan) · 출시(/release-checklist) · 오케스트레이션(/team-feature /team-launch) · 게이트(/gate-check) · 회고(/retro) · 읽을 문서 시각화(/html-brief)
- 게이트 G1~G5는 `.claude/docs/gates.md` 참고.
- 지금 어디쯤인지 `production/gates/`와 `production/session-state/active.md`로 알려주고, 다음에 할 일 1개를 추천해요.
