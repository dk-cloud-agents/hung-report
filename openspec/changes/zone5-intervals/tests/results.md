# Test Results — zone5-intervals

Executed: **06.12.26** — synthetic write-path test (AUTOTEST-Z5, cleaned up after), live reconcile + publish, headless-browser probes on the served page. Real evidence below.

| # | Test case | Result | Evidence |
|---|-----------|--------|----------|
| T1 | Zone-5 minutes written on auto-log | **PASS** | Synthetic payload with `zones.zone5.time` 1800s via `log_workout` → Endurance row col L = **30** (1800÷60); col K = 10 (z2 600s); Zone 2 Volume 12-06 col H = 30, col I (7-day) = 52.3 (30+22.3). Test row deleted after; sheet restored (12-06 back to 0/22.3) |
| T2 | No zone-5 data is safe | **PASS** | Manual/historical rows have empty col L → contribute 0 (sheet H/I = 0 for those dates); publish exits 0, no `#VALUE!` anywhere in Zone 2 Volume |
| T3 | Report arrays from the sheet | **PASS** | Served repo `z5daily = [..., 22, 0]`, `z5rolling = [..., 22, 22]` — equal to Zone 2 Volume cols H/I (12-05: 22.3 → 22 whole min; 12-06: 0) |
| T4 | Pill shows three plain-language segments | **PASS** | Browser probe: `["Total","Zone 2","Zone 5 intervals"]`; no "Strict Z2" / "VO₂max" / "Z5" on the page |
| T5 | Default Total on load | **PASS** | Fresh load: active = Total; headline `324 min / 180 goal`; bg green (324 ≥ 180) |
| T6 | Zone 5 intervals mode-switch | **PASS** | Click bZ5 → headline `22 min / 24 goal`; active segment = Zone 5 intervals; dashed goal line present in the rolling chart; both charts render the z5 series (14 bars each) |
| T7 | Peak hit green / miss red | **PASS** | Live miss: 22 < 24 → bg **red** (rgb 224,85,63). Green case proven in the approved mockup (24 → green) + same JS branch (`shown >= 24`). (Colors read with transitions disabled — the 0.5s body transition otherwise masks the read) |
| T8 | Regression: Total & Zone 2 keep 180 | **PASS** | Total: `324 min / 180 goal` (green). Zone 2: `148 min / 180 goal` (red — 148 < 180, correctly the volume goal). Only Zone 5 intervals switches the goal to 24 |
| T9 | Continuity + publish hygiene | **PASS** | Header untouched by the change (pill lives in the card); template-copy rule held — same avatar/CSS; `openspec validate --changes zone5-intervals` clean (2 passed); publish exited 0 and pushed |

**Backfill note:** existing auto-logged rows' col L set from stored payloads where zone-5 data existed (12-05 14:29 = 1.6, 15:15 = 20.7 — 15:15 recovered from the pasted payload because the receiver's same-date filename overwrote its file; 17:46 and earlier rows had z5 = 0/none → empty). The receiver's per-date filename collision is a known limitation, noted for future payload storage.

**UX acceptance:** pending D K's look at the live report (tap Zone 5 intervals → red 22/24 until she hits 24).
