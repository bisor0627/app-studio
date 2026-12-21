# 위임·조율 규칙

## 티어
| 티어 | 모델 | 역할 | 에이전트 |
|---|---|---|---|
| 1 디렉터 | opus | 방향·품질 기준·게이트 판정 | product-director, design-director, tech-director, growth-director |
| 2 리드 | sonnet | 자기 영역 계획·검수·하위 지시 | product-manager, lead-engineer, ux-designer, qa-lead, release-manager |
| 3 전문가 | sonnet | 실제 산출물 작성 | ui-designer, mobile-engineer, backend-engineer, aso-specialist, content-marketer, analytics-lead |

## 위임 규칙
1. **수직 위임**: 디렉터 → 리드 → 전문가. 아래로 지시하고 위로 보고해요.
2. **수평 상담 OK, 수평 결정 금지**: 다른 영역에 영향을 주는 결정은 상대 에이전트에게 *묻기만* 하고, 결정은 공통 상위(디렉터)나 사용자에게 올려요.
3. **영역 침범 금지**: 개발자가 카피를 바꾸거나 마케터가 API를 바꾸지 않아요. 필요하면 해당 에이전트에 요청해요.
4. **충돌 에스컬레이션**: 
   - 기능 범위 vs 일정 → product-director
   - 디자인 vs 구현 난이도 → design-director + tech-director
   - 마케팅 약속 vs 실제 기능 → growth-director + product-director
   - 해결 안 되면 → 사용자 (선택지 2~3개 + 추천안)
5. **산출물 소유권**: 각 문서엔 소유 에이전트가 있고, 소유자만 수정해요 (docs/ 하위 폴더 = 영역).
6. **거짓 약속 금지**: 마케터는 `docs/product/`에서 승인된 기능만 홍보해요.

## 서브에이전트 호출 원칙
- 병렬 가능한 독립 작업(예: 디자인 스펙 + ASO 조사)은 동시에 호출해요.
- 순서 의존(PRD → 디자인 → 기술 계획 → 구현)은 순차로, 각 단계 끝에 사용자 승인을 받아요.
- 서브에이전트에게는 *목표, 이미 결정된 것, 참고 파일 경로, 산출물 경로*를 명시해서 넘겨요.
