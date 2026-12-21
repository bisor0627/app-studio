# 게이트 (승인 흐름)

각 게이트는 **디렉터 판정(APPROVE / CONCERNS / REJECT) → 사용자 최종 승인** 두 단계예요.
통과 기록은 `production/gates/<gate>-<날짜>-<기능>.md`에 남겨요. 기록 없으면 통과가 아니에요.

| 게이트 | 시점 | 필요한 산출물 | 판정자 |
|---|---|---|---|
| G1 Concept | 아이디어 → 기획 착수 | 1페이지 브리프(문제·타깃·차별점·성공지표) | product-director |
| G2 Spec | 개발 착수 전 | PRD + 디자인 스펙(화면·상태·카피) | product-director + design-director |
| G3 Build-ready | 구현 시작 전 | 기술 계획(영향 범위·작업 분해·리스크) | tech-director |
| G4 QA | 머지/베타 배포 전 | 코드 리뷰 + QA 결과(테스트 케이스·실기 확인) | qa-lead → tech-director |
| G5 Launch | 스토어 제출 전 | 스토어 리스팅·ASO·론칭 플랜·체크리스트 | growth-director + release-manager (+product-director) |

## 판정 규칙
- REJECT: 사유와 고칠 점을 적고 해당 단계로 되돌려요.
- CONCERNS: 사용자가 "그래도 진행"을 명시해야 통과해요. 사유는 기록에 남아요.
- 게이트를 건너뛰는 건 사용자가 명시적으로 말할 때만이고, 기록에 `SKIPPED by user`로 남겨요.
- 작은 수정(오타·핫픽스)은 `/gate-check --lite`로 G4만 보면 돼요.

## 게이트 기록 형식
```
# <Gate> — <기능> — <날짜>
판정: APPROVE | CONCERNS | REJECT   (판정자: ...)
근거: ...
남은 우려: ...
사용자 승인: yes/no (날짜)
```
