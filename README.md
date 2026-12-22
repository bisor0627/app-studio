# App Studio

> **English summary** — A Claude Code project template that runs a solo app project like a small company: 15 subagents (4 directors, 5 leads, 6 specialists incl. **marketing**: growth-director, aso-specialist, content-marketer) and 16 slash-command skills. Work flows through five **approval gates** (G1 Concept → G2 Spec → G3 Build-ready → G4 QA → G5 Launch): a director gives APPROVE / CONCERNS / REJECT, then *you* approve, and the result is logged in `production/gates/`. Agents never commit, push, or submit to stores on their own. Default stack assumption is Flutter; edit `CLAUDE.md` to change it. Agent prompts and replies are written in Korean. Status: early, being refined by real use. Structure adapted from [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) (MIT). Quick start: copy `.claude/`, `production/`, `docs/` into your app repo (merge `CLAUDE.md` by hand), run `claude`, then `/start`.

---

1인 앱 개발용 Claude Code 팀 템플릿. 기획·디자인·개발·QA·**마케팅**·출시를 15명의 서브에이전트가 나눠 맡고, **게이트(G1~G5)마다 디렉터 판정 → 사용자 승인**을 거쳐요.
구조는 [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)(MIT)에서 가져와 앱 팀용으로 새로 썼어요.

## 쓰는 법
```bash
# 새 앱 프로젝트에 복사
cp -R .claude CLAUDE.md production docs <앱-프로젝트>/   # 또는 이 레포를 템플릿으로 사용
cd <앱-프로젝트> && claude
> /start
```

## 팀
| 티어 | 에이전트 |
|---|---|
| 1 디렉터(opus) | product-director · design-director · tech-director · **growth-director(마케팅)** |
| 2 리드 | product-manager · lead-engineer · ux-designer · qa-lead · release-manager |
| 3 전문가 | ui-designer · mobile-engineer · backend-engineer · **aso-specialist · content-marketer** · analytics-lead |

## 흐름
```
/brainstorm ─G1→ /prd → /design-spec ─G2→ /tech-plan ─G3→ /dev-story → /code-review → /qa-plan ─G4→ /team-launch ─G5→ (사용자가 제출)
```
- `/team-feature`: 위 개발 흐름을 단계마다 승인받으며 자동 진행
- `/team-launch`: ASO + 론칭 플랜 + 릴리즈 체크를 병렬 진행
- `/gate-check`: 어느 게이트인지, 기록이 빠진 곳은 어딘지
- `/html-brief`: 사용자가 읽고 승인할 문서를 한 페이지 HTML로 시각화해서 열어줘요 (승인 요청 전에 자동으로 써요)
- 게이트 기록은 `production/gates/`에 남아요. 기록이 없으면 통과가 아니에요.

## 안전장치
- 에이전트는 파일 쓰기 전 확인, 커밋/푸시/머지는 `ask`, `rm -rf`·force push·`fastlane deliver`·`adb uninstall`은 `deny` (`.claude/settings.json`)
- 마케터는 PRD에서 승인된 기능만 홍보 · 스토어 제출/게시/발송은 항상 사람이 해요

## 커스터마이즈
스택은 `CLAUDE.md`의 설정 블록, 역할은 `.claude/agents/*.md`, 흐름은 `.claude/skills/*/SKILL.md`를 고치세요.
