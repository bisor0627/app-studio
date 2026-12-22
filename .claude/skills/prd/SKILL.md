---
name: prd
description: 승인된 브리프로 PRD(수락 기준·엣지 케이스·제외 범위)를 작성해요.
argument-hint: "[기능 이름]"
allowed-tools: Read, Glob, Grep, Write, Edit, Agent
---
1. 브리프와 G1 기록을 읽어요. 없으면 `/brainstorm`을 먼저 하라고 안내해요.
2. `product-manager`에게 PRD 초안을 시켜요: 문제, 사용자 스토리, **수락 기준(테스트 가능한 문장)**, 엣지 케이스, 제외 범위, 성공지표, 의존성.
3. `analytics-lead`에게 성공지표→이벤트 초안을 병렬로 시켜요.
4. 초안 요약을 보여주고 열린 질문을 사용자에게 물어요. 승인 후 `docs/product/<기능>-prd.md`, `...-events.md` 저장.
5. 다음: `/design-spec <기능>`.

> 사용자 승인을 요청하기 전에 `/html-brief`로 읽을 페이지를 만들어 열어요 (CLAUDE.md '사용자가 읽는 문서').
