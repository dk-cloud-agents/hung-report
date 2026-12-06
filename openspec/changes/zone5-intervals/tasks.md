# Tasks

## 1. Data pipeline

- [x] 1.1 `ingest_workout.py`: write `round(zones_sec.zone5 / 60, 1)` to Endurance col L (`Auto-Z5`), mirroring col K; empty when no zone-5 seconds. Fixture-test the write.
- [x] 1.2 Backfill existing auto-logged Endurance rows' col L from their stored payloads (received/ dir) where zone-5 seconds exist; verify.

## 2. Sheet + reconcile

- [x] 2.1 `reconcile_daily.py`: add Zone 2 Volume cols F (per-day zone-5, live SUMPRODUCT over Endurance L) + G (7-day =SUM window); add headers; deterministic rebuild keeps all formulas aligned.
- [x] 2.2 Fixture-test the rebuilt formulas against known rows; verify no `#VALUE!` and correct totals.

## 3. Publish pipeline

- [x] 3.1 `publish_report.py`: read cols F/G → emit `z5daily`/`z5rolling`; keep sig-dedup working.
- [x] 3.2 Fixture-test array emission + sig change on new data.

## 4. Report UI (approved mockup B)

- [x] 4.1 Template: rename pill segment to `Zone 2`, add `Zone 5 intervals` segment; add `z5daily`/`z5rolling` consts.
- [x] 4.2 JS: three-way `setFilter`, z5 mode in `renderAll` (threshold 24), `setHeadline` peak branch (`min / 24 goal`, green ≥ 24). Default Total on load.
- [x] 4.3 Browser test: segment switch, headline swap, green/red, goal line at 24, default Total — capture evidence.

## 5. Tests + validate

- [x] 5.1 `tests/test-plan.md` approved before implementation (gate). After implementation fill `tests/results.md` with real outcomes/evidence; run `openspec validate --changes zone5-intervals` until clean.

## 6. Ship

- [x] 6.1 Publish; continuity audit (live vs mockup header 340px + white text); verify served arrays; present live result + test report to D K; on acceptance archive + JIRA Done.
