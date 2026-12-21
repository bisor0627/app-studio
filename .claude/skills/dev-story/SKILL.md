---
name: dev-story
description: G3를 통과한 기술 계획의 작업 하나를 구현하고 테스트까지 돌려요.
argument-hint: "[기능 이름] [작업 번호]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Agent
---
1. G3 기록과 기술 계획을 읽어요. 없으면 중단해요.
2. 작업을 mobile-engineer/backend-engineer에게 배정하고 변경할 파일 목록을 먼저 보여준 뒤 승인받아요.
3. 구현 → 린트·테스트를 **실제로 실행**해 결과를 그대로 보고해요 (실패하면 실패라고).
4. 계획을 벗어난 변경이 필요하면 멈추고 `lead-engineer`에게 올려요.
5. 커밋은 하지 않아요. 다음: `/code-review`.
