---
name: gate-check
description: 지금 기능이 어느 게이트에 있는지 확인하고, 기록이 빠진 게이트를 찾아요.
argument-hint: "[기능 이름] [--lite]"
allowed-tools: Read, Glob, Grep, Write
---
`production/gates/`의 기록과 `docs/` 산출물을 대조해 G1~G5 상태 표(통과/CONCERNS/미통과/SKIPPED)를 보여줘요.
다음 게이트에 필요한 산출물 중 빠진 것을 나열하고, 담당 에이전트와 명령을 알려줘요. `--lite`는 G4만 봐요. 기록은 사용자 승인 없이 만들지 않아요.
