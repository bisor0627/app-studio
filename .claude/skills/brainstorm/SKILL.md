---
name: brainstorm
description: 아이디어를 1페이지 브리프로 정리하고 G1 Concept 게이트까지 진행해요.
argument-hint: "[아이디어 한 줄]"
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, Agent
---
1. 아이디어를 받아 한 번에 하나씩 질문해요: 누구의 어떤 문제? 지금은 어떻게 해결하나? 왜 우리가? 성공을 뭘로 재나?
2. `growth-director`와 `product-manager`를 **병렬**로 호출해요: 경쟁앱·시장 조사 / 범위 초안. (조사 결과에 출처를 붙이고 모르면 "미확인")
3. 브리프 초안(문제·타깃·차별점·MVP 범위·제외 범위·성공지표)을 보여주고 선택지 2~3안 + 추천을 줘요.
4. 승인 후 `docs/product/<이름>-brief.md` 저장 → `product-director`에게 **G1** 판정 요청 → `production/gates/G1-<날짜>-<이름>.md` 기록 → 사용자 최종 승인.
5. 다음: `/prd <이름>`.

> 사용자 승인을 요청하기 전에 `/html-brief`로 읽을 페이지를 만들어 열어요 (CLAUDE.md '사용자가 읽는 문서').
