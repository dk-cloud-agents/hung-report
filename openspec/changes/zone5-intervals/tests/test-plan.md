# Test Plan — zone5-intervals (approval-gated)

| # | Test case | Input | Expected outcome | Status |
|---|-----------|-------|------------------|--------|
| T1 | Zone-5 minutes written on auto-log | Synthetic payload with `zones.zone5.time` (e.g. 1244s) via webhook | Endurance row col L = 20.7 (1244÷60); Zone 2 Volume col F reflects it | pending |
| T2 | No zone-5 data is safe | Payload with zone-5 = 0 / manual row | col L empty → contributes 0; publish exits 0, no `#VALUE!` | pending |
| T3 | Report arrays from the sheet | Publish after data write | Served `z5daily`/`z5rolling` equal Zone 2 Volume cols F/G (last 14) | pending |
| T4 | Pill shows three plain-language segments | Load report | `Total` / `Zone 2` / `Zone 5 intervals`; no "Strict Z2" or "VO₂max" anywhere | pending |
| T5 | Default Total on load | Fresh load | Headline shows volume vs 180; Zone 5 intervals segment not active | pending |
| T6 | Zone 5 intervals mode-switch | Tap the segment | Headline `N min / 24 goal`; both charts show z5 series; dashed goal line at 24 | pending |
| T7 | Peak hit green / miss red | Shown 24+ vs < 24 | ≥24 → green background; <24 → red | pending |
| T8 | Regression: Total & Zone 2 modes | Switch through all three | Total and Zone 2 views unchanged: BOTH show `min / 180 goal` + goal line at 180; only Zone 5 intervals switches to `min / 24 goal` + line at 24 | pending |
| T9 | Continuity + publish hygiene | Live publish + audit | Header geometry identical to live (340px), white text; other sections unchanged; validate clean | pending |

Notes: real evidence (browser screenshots, served-array greps, sheet reads) recorded in `results.md` after implementation.
