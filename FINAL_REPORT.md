# Final Report

The latest generated report for this repository is here:

- [outputs/reports/final_report.md](outputs/reports/final_report.md)

Supporting execution metadata:

- [outputs/reports/pipeline_execution_report.json](outputs/reports/pipeline_execution_report.json)
- [outputs/reports/prediction_scenarios.json](outputs/reports/prediction_scenarios.json)

Latest verified artifact summary after report sync on March 18, 2026:

- best supervised model: `LightGBM`
- supervised scenario: `booking_time`
- best supervised metrics: `F1 = 0.7710`, `PR-AUC = 0.8809`
- feature engineering includes grouped `lead_time`, `country`, and `distribution_channel`
- automated imbalance handling in the main modeling flow uses `class_weight='balanced'`
- semi-supervised outputs include baseline, self-training, label spreading, and pseudo-label error analysis
- mining outputs include cancellation rules by season and country group
- time-series best baseline: `MA(6)` with `MAPE = 10.39%`
