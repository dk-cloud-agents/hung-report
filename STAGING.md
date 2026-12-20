# Staging convention (autonomous mode, 20.12.26)

Autonomous CODE/DESIGN changes to this app go on a FEATURE BRANCH + preview Pages build; `main` receives only approved merges. The routine DATA auto-publish (publish_report.py / reconcile_daily.py) keeps writing to main — that is the live data refresh, not an approval-gated change; never branch it.

Build-to-STAGING, promote-on-approval. Rejected change = discard branch; main never rolls back because it never changed.
