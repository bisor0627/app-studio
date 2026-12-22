---
name: design-spec
description: PRD를 화면 플로우·상태·카피·비주얼 스펙으로 만들고 G2 Spec 게이트로 넘겨요.
argument-hint: "[기능 이름]"
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, Agent
---
1. PRD를 읽어요. UI가 없는 기능이면 "디자인 불필요"를 기록하고 G2는 product-director만 판정해요.
2. `ux-designer` → 플로우, 화면별 상태 표(기본/로딩/빈/에러/오프라인/권한), 한국어 카피 초안.
3. 위가 승인되면 `ui-designer` → 토큰·컴포넌트·다크모드·접근성 스펙(Figma 링크 있으면 반영).
4. `design-director`와 `product-director`에게 **G2** 판정을 병렬로 요청해요. REJECT면 해당 단계로 되돌려요.
5. 저장 경로(승인 후): `docs/design/<기능>-ux.md`, `docs/design/<기능>-ui.md`, 게이트 기록. 다음: `/tech-plan <기능>`.

> 사용자 승인을 요청하기 전에 `/html-brief`로 읽을 페이지를 만들어 열어요 (CLAUDE.md '사용자가 읽는 문서').
