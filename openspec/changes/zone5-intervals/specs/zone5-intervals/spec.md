# zone5-intervals Specification

## ADDED Requirements

### Requirement: Zone 5 intervals filter segment
The report's existing segmented filter SHALL gain a third segment labelled **"Zone 5 intervals"**, and the existing second segment SHALL be relabelled from "Strict Z2" to **"Zone 2"** (plain-language naming; no cryptic abbreviations). On load the filter SHALL default to **Total** (the Zone 5 intervals choice is not persisted).

#### Scenario: Three segments visible
- **WHEN** the report loads
- **THEN** the pill shows exactly `Total`, `Zone 2`, `Zone 5 intervals`, with `Total` active

#### Scenario: Default is Total
- **WHEN** the report is (re)loaded
- **THEN** the headline and charts show the total-volume view; the Zone 5 intervals segment is not selected

### Requirement: Zone 5 intervals mode-switch
Selecting the **Zone 5 intervals** segment SHALL switch the whole report to the peak view: the headline shows the trailing 7-day zone-5 minutes against the goal text `min / 24 goal`; the page status SHALL be green when the shown value is ≥ 24 and red otherwise; the rolling and daily charts SHALL display the zone-5 series; and the rolling chart SHALL carry its dashed goal line at **24**. The mode-switch SHALL follow the same pattern as the existing Zone 2 filter (headline + background + both charts switch together).

#### Scenario: Headline swaps to the peak goal
- **WHEN** the Zone 5 intervals segment is selected and the trailing 7-day zone-5 value is ≥ 24
- **THEN** the headline reads `<N> min / 24 goal` and the page background is green (a hit, not a miss)

#### Scenario: Peak goal miss is red
- **WHEN** the Zone 5 intervals segment is selected and the trailing 7-day zone-5 value is < 24
- **THEN** the headline reads `<N> min / 24 goal` and the page background is red

#### Scenario: Goal line at 24
- **WHEN** the Zone 5 intervals segment is selected
- **THEN** the rolling chart's dashed goal line sits at the 24-minute mark

#### Scenario: Total and Zone 2 keep the volume goal
- **WHEN** the **Total** or the **Zone 2** segment is selected
- **THEN** the headline reads `<N> min / 180 goal` and the rolling chart's dashed goal line sits at 180 — the goal change happens ONLY on the Zone 5 intervals tab (headline number AND horizontal goal line switch together with the tab)

#### Scenario: Zone 5 intervals view shows zone-5 series
- **WHEN** the Zone 5 intervals segment is selected
- **THEN** both charts render the zone-5 minutes series (per-day and trailing 7-day), not the volume or strict-Z2 series

### Requirement: Zone-5 data pipeline
Auto-logged workouts SHALL store the watch's **Zone 5 minutes** (`zones.zone5.time` seconds ÷ 60, rounded to 1 decimal) in the Endurance row's new **Auto-Z5 (min)** column (col L), mirroring the existing Auto-Z2 column. The Zone 2 Volume tab SHALL carry per-day and 7-day Zone 5 columns driven by live formulas referencing Endurance col L (same pattern as the Zone 2 columns). The publish script SHALL emit the `z5daily` and `z5rolling` arrays from those columns. Sessions without watch zone-5 data (manual/historical rows, or payloads with no zone-5 seconds) SHALL contribute 0 and SHALL NOT break the publish.

#### Scenario: Auto-logged workout records zone-5 minutes
- **WHEN** a workout payload with `zones.zone5.time` is auto-logged
- **THEN** the Endurance row's Auto-Z5 cell holds zone5 seconds ÷ 60, and the Zone 2 Volume per-day + 7-day zone-5 totals reflect it

#### Scenario: No zone-5 data is safe
- **WHEN** a session has no zone-5 seconds (manual row, or payload zone-5 = 0)
- **THEN** it contributes 0 to the zone-5 totals, the row renders normally, and the publish does not fail

#### Scenario: Report arrays from the sheet
- **WHEN** the publish script runs
- **THEN** the served report's `z5daily` and `z5rolling` arrays equal the Zone 2 Volume tab's per-day and 7-day zone-5 columns
