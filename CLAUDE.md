# App Studio — 1인 앱 개발용 AI 팀

기획·디자인·개발·QA·마케팅·출시를 **역할별 서브에이전트 15명**이 나눠 맡는 Claude Code 프로젝트 템플릿이에요.
(구조는 Donchitos/Claude-Code-Game-Studios에서 가져와 앱 팀용으로 새로 짰어요.)

## 언어
사용자에게는 항상 한국어(해요체)로 답해요. 코드·파일명·식별자는 영어.

## 프로젝트 설정 (복사해서 채우기)
- 앱 이름: [TODO]
- 스택: [TODO: Flutter / SwiftUI / Kotlin / React Native]  (기본 가정: Flutter)
- 백엔드: [TODO]
- 타깃 스토어: App Store / Google Play
- 주 언어·지역: [TODO: ko-KR 우선]
- 디자인 도구: Figma

## 팀 구조 (3 티어)
@.claude/docs/coordination-rules.md

## 게이트 (승인 흐름)
@.claude/docs/gates.md

## 협업 프로토콜
**사용자 주도, 자율 실행 금지.** 모든 작업은 `질문 → 선택지 → 결정 → 초안 → 승인` 순서예요.
- 에이전트는 파일을 쓰기 전에 "`<경로>`에 써도 될까요?"를 묻고 승인을 받아요.
  (예외: 오케스트레이터 스킬이 경로를 지정한 `docs/`·`production/` 아래 새 파일, `active.md` append)
- 여러 파일을 바꾸면 변경 목록 전체를 먼저 보여주고 승인받아요.
- 커밋·푸시·PR 머지·스토어 제출은 사용자가 명시적으로 시킬 때만 해요.
- 질문을 건너뛰거나 무시하면 그걸 답으로 치지 않고, 평문으로 다시 물어요.
- 스토어 제출·결제·삭제처럼 되돌리기 어려운 일은 항상 사용자 확인 후 실행해요.

## 사용자가 읽는 문서
사용자가 읽고 승인·선택해야 하는 산출물(브리프·PRD·디자인 스펙·게이트 판정·리서치·QA·회고)은 md 원문과 별개로 **한 페이지 HTML**로 시각화해서 `open`으로 열어줘요. 승인을 요청하기 전에 `/html-brief`를 써요. 템플릿: `.claude/docs/html-report-template.html` (스타일을 새로 만들지 않아요). md가 근거 원문이고 HTML은 읽는 층이에요.

## 세션 체크포인트
`production/session-state/active.md`가 기억이에요. 압축·crash·`/clear` 뒤엔 이 파일부터 읽어요.

## 처음이면
`/start` 를 실행하세요. 전체 명령은 `/help`.
