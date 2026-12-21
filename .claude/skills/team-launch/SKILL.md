---
name: team-launch
description: 출시 준비 전체(ASO·론칭 플랜·릴리즈 체크리스트)를 마케팅·출시 팀이 병렬로 굴려요 (오케스트레이터).
argument-hint: "[버전]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, WebSearch, Agent
---
1. G4 기록을 확인해요 (없으면 `/qa-plan` 안내 후 중단).
2. **병렬**: `/aso` 절차 + `/launch-plan` 절차 + `release-manager`의 빌드/심사 점검.
3. 결과를 합쳐 약속-기능 불일치, 스토어 정책 위험, 일정 충돌을 표로 보여줘요.
4. 사용자 승인 후 `/release-checklist`로 **G5**를 진행해요.
5. 제출·게시·발송은 하지 않아요. 사용자가 할 일 목록(순서, 위치)으로 마무리해요.
