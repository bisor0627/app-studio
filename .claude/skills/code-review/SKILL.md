---
name: code-review
description: 현재 변경분을 lead-engineer가 리뷰해요 (정확성·상태 누락·보안·컨벤션).
allowed-tools: Read, Glob, Grep, Bash, Agent
---
`git diff`(또는 지정 PR)를 `lead-engineer`에게 넘겨 리뷰해요. 항목: 수락 기준 충족, 에러/빈/로딩 상태, 하드코딩, 보안(키·개인정보), 성능, 테스트 유무.
결과는 심각도(P0/P1/P2) + `파일:라인` 목록으로 보여줘요. 파일은 수정하지 않아요.
