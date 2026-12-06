# Design

## Sheet (Training Records)

- **Endurance tab** gains col L `Auto-Z5 (min)` (mirrors col K `Auto-Z2`). `ingest_workout.py` writes `round(zones_sec.zone5 / 60, 1)` (empty when no zone-5 seconds). Backfill existing auto-logged rows from their stored payloads where available; manual rows stay empty (→ 0).
- **Zone 2 Volume tab** gains (cols H/I — F/G are already the Volume-goal/Short-of-goal columns):
  - col H `Zone 5 (min)` — live formula, same pattern as col C: `SUMPRODUCT((Endurance!$A$2:$A$500=$A{r})*(Endurance!$L$2:$L$500<>"")*(Endurance!$L$2:$L$500+0))`
  - col I `7-day Zone 5 (min)` — `=SUM(H{r}:H{end})` (same window as col E)
  - `reconcile_daily.py` writes these in the deterministic rebuild (header row + formulas per absolute row).

## Publish pipeline

- `publish_report.py` `read_weekly_series()` extended to also read cols F/G → emits `z5daily` (col H) and `z5rolling` (col I), newest-first, last 14 — same mechanics as `z2daily`/`z2rolling`. State-file sig dedup covers the new arrays automatically.

## Report template (UI — exactly the approved mockup B)

- Pill: rename `Strict Z2` → `Zone 2`; add `<button id="bZ5" onclick="setFilter('z5')">Zone 5 intervals</button>`.
- Data: `const z5daily` / `const z5rolling` (populated at publish).
- JS:
  - `setFilter(f)` handles `'z5'` (three-way) and toggles `#bZ5`.
  - `renderAll()` picks `z5rolling`/`z5daily` in z5 mode; rolling threshold = 24 (goal line), daily threshold 0.
  - `setHeadline(shown, peak)` — in peak mode goal text `min / 24 goal`, green when `shown >= 24`.
- Everything else byte-identical to production (template-copy rule; continuity audit before presenting).

## DESIGN_GUIDE.md

- Record the peak goal: **24 min hard intervals/week** (Attia reconciliation: 4×4 = 16, 4×6 ≈ 24 hard minutes; "30–60" = session time incl. warm-up).

## Test approach

Fixture-test `ingest_workout` (col L write), `reconcile_daily` formulas, and `publish_report` arrays in scratch scripts; then live: log a synthetic payload with zone-5 seconds, verify sheet + served arrays, run the continuity audit (live vs mockup header geometry + white text), and exercise the UI via a browser (segment switch, headline, goal line).
