---
name: start
description: 새 앱 프로젝트 온보딩. 앱 이름·스택·타깃을 묻고 CLAUDE.md 설정을 채운 뒤 다음 단계(/brainstorm)를 안내해요.
allowed-tools: Read, Glob, Grep, Write, Edit
---
1. `production/session-state/active.md`가 비어있지 않으면 먼저 읽고 이어서 할지 물어요.
2. 한 번에 하나씩 질문해요: 앱이 하는 일 한 줄 / 스택(Flutter 기본) / 백엔드 / 타깃 스토어 / 주 언어·지역 / 디자인 도구(Figma?) / 현재 단계(아이디어·개발중·출시됨).
3. 답을 요약해 보여주고 "`CLAUDE.md`의 프로젝트 설정을 이렇게 채워도 될까요?"를 물어요. 승인 후 반영해요.
4. 단계별 다음 명령을 안내해요: 아이디어 → `/brainstorm`, 기능 추가 → `/team-feature`, 출시 준비 → `/team-launch`.
