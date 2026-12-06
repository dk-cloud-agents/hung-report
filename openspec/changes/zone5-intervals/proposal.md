# Proposal

## Why

D K started **Zone 5 intervals** (VO₂max work, the peak of the Attia triangle) and wants the report to track them. Mockup **B** was designed, refined, and **approved (05.12.26)**: the existing filter pill gains a third segment, and selecting it switches the whole report to the peak's own view.

The weekly goal is **24 min of hard interval minutes** — the reconciled Attia dose: a 4×4 = 16 min of actual hard work (4×4 → 24 for a strong 4×6); the often-quoted "30–60 min/week" is total *session* time including warm-up/recovery, not hard minutes (reconciliation recorded in the Attia reference).

## What Changes

- **UI (as approved in mockup B):** the filter pill becomes **Total / Zone 2 / Zone 5 intervals** ("Strict Z2" renamed "Zone 2" — plain-language rule). Selecting **Zone 5 intervals** swaps the headline to `N min / 24 goal`, the status color (green when shown ≥ 24), both charts to the zone-5 series, and the rolling chart's dashed goal line to 24. Default remains Total on every load.
- **Data pipeline:** auto-logged workouts already carry the watch's per-zone seconds; the write-path stores **zone-5 minutes** (payload `zones.zone5.time` ÷ 60) in the Endurance row (new col L), the Zone 2 Volume tab gains per-day + 7-day zone-5 columns (live formulas), and the publish script emits `z5daily` / `z5rolling` arrays for the report. Manual/historical rows without watch zone-5 data contribute 0 (same documented limitation as strict-Z2).

## Capabilities

### New Capabilities
- `zone5-intervals`: the Zone 5 intervals filter segment, its mode-switch behavior (headline/goal/status/goal-line), and the zone-5 data pipeline (Endurance col L, Zone 2 Volume columns, published arrays).

## Impact

- `/opt/data/hung_endurance_report.html` — third pill segment + z5 mode logic (exactly as mockup B).
- `/opt/data/scripts/ingest_workout.py` — write `zones.zone5.time` minutes to Endurance col L.
- `/opt/data/scripts/reconcile_daily.py` — Zone 2 Volume gains per-day + 7-day zone-5 formula columns.
- `/opt/data/scripts/publish_report.py` — emit `z5daily`/`z5rolling`.
- Google Sheet "Training Records" — Endurance col L (Auto-Z5), Zone 2 Volume cols F/G.
- `/opt/data/web/docs/DESIGN_GUIDE.md` — record the 24-min peak goal.
