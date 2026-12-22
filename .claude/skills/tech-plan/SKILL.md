---
name: tech-plan
description: PRD+디자인 스펙으로 기술 계획을 만들고 G3 Build-ready 게이트를 진행해요.
argument-hint: "[기능 이름]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Agent
---
1. G2 기록이 없으면 중단하고 `/design-spec`을 안내해요 (사용자가 명시적으로 건너뛰면 SKIPPED 기록).
2. `lead-engineer`가 코드베이스를 실제로 읽고 계획을 써요: 영향 파일(경로:라인), 상태관리, API/DB 변경, 마이그레이션·롤백, 테스트 전략, 작업 분해(mobile/backend 단위), 리스크.
3. `tech-director`에게 **G3** 판정을 요청해요.
4. 승인 후 `docs/tech/<기능>-plan.md`와 게이트 기록 저장. 다음: `/dev-story <기능>`.

> 사용자 승인을 요청하기 전에 `/html-brief`로 읽을 페이지를 만들어 열어요 (CLAUDE.md '사용자가 읽는 문서').
