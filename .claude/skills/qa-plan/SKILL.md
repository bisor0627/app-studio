---
name: qa-plan
description: 수락 기준에서 테스트 케이스를 만들고 결과를 기록해 G4 QA 게이트로 넘겨요.
argument-hint: "[기능 이름]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Agent
---
1. `qa-lead`가 PRD 수락 기준에서 테스트 케이스 표를 만들어요 (정상/엣지/오프라인/권한/다크모드/큰 글자).
2. 자동 테스트와 실기·시뮬레이터 확인을 실제로 실행하거나, 사용자가 확인할 항목을 분리해서 안내해요. 안 한 건 "미확인".
3. 결과를 `docs/tech/<기능>-qa.md`에 정리(승인 후)하고 `tech-director`에 **G4** 판정을 요청해요.

> 사용자 승인을 요청하기 전에 `/html-brief`로 읽을 페이지를 만들어 열어요 (CLAUDE.md '사용자가 읽는 문서').
