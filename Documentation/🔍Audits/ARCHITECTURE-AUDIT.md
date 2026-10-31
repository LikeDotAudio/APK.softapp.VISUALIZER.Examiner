# 🔍 Architecture audit — VISUALIZER.Examiner (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A Launch Pad *place*, not an app: this repo holds only a README and its wiki. The tile is generated from the OS display `PODS/POD.THIN/OS/Scanalyzer Examiner/display.json` (`launcher` field), and opens Scanalyzer's Examiner page. All files read.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS display `Scanalyzer Examiner` | its `launcher: APK:Softapps/VISUALIZER/VISUALIZER.Examiner` names this folder | Downstream of the OS (Conformist) |
| WEB.OsApi walker | `launcher_mirrors()` / `walk_project()` synthesise this folder's manifest | Customer–Supplier |
| SCANALYZER.Like.audio | the framed page `…/Web_Front/dist/index.html?solo=1#/examiner` | Customer–Supplier |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code to couple; the folder's path is the contract the OS display names — the house launcher convention, written down as kept by design in PRINCIPLES. |
| Boundary Integrity | 3 | Nothing to wrap. |
| Duplication Control | 3 | The duplicated `display.json` copy that drifted was removed on 2026-10-30; one source remains in the OS. |
| Testing & Contracts | 3 | Nothing executable; smoke checks the repo is pushed, and the generated tile is covered where it is generated (`build_os_manifests.py --check` in WEB.Frontend-Assets). |
| Change management | 3 | The change is recorded (commit `b14551c` holds the old copy); no tags, which is fine for a docs-only repo. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. GOOD — one source of truth: the README explains the tile is derived from the OS display and the copy was deleted because it drifted ([README.md](../../README.md)).
2. The only coupling is reverse: the OS display's `launcher` string points at this folder's path. That is acceptable, but it means this repo carries no artefact of its own — its existence is a folder for a tile.
3. No code, no tests needed. Smoke: [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).
4. Meets the standard. Whether a launcher place needs its own repository is settled by the house rule that nested repos stay submodules — recorded as kept by design in PRINCIPLES and [DELIVERY](../%F0%9F%8C%8DPublishing/DELIVERY.md).
