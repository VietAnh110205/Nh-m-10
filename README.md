# Hotel Booking Cancellation Prediction

Data Mining project for Topic 12: predict hotel booking cancellation on the Kaggle `Hotel Booking Demand` dataset.

This repository now focuses on being honest about what the automated pipeline really runs, what is leakage-safe, and which outputs are actually generated inside the repo.

## Scope

The repo covers the main requirements of Topic 12:

- discretize `lead_time`, `distribution_channel`, and `country`
- mine association rules related to cancellation
- compare rules by season and country group
- cluster bookings by behavior and profile high-risk clusters
- build supervised cancellation classifiers with imbalance-aware metrics
- simulate low-label settings with semi-supervised learning
- forecast monthly cancellation rate with time-series baselines
- provide a Streamlit demo that uses the saved model artifact

## What The Automated Pipeline Actually Does

The main script is [scripts/run_pipeline.py](scripts/run_pipeline.py).

Verified phases:

- preprocessing for two prediction scenarios:
  - `near_arrival`
  - `booking_time`
- feature engineering now creates grouped versions of:
  - `lead_time`
  - `distribution_channel`
  - `country`
- classification with `Logistic Regression`, `Decision Tree`, `Random Forest`, `XGBoost`, and `LightGBM`
- automated imbalance handling via model `class_weight='balanced'`
- holdout `train/validation/test` flow with validation-based threshold selection
- threshold selection from the validation precision-recall curve
- model ranking with `F1`, then `PR-AUC`, then `ROC-AUC`
- semi-supervised experiments at `5%`, `10%`, and `20%` labeled data
- cancellation-focused association rules and group comparison outputs
- clustering with `K` chosen from elbow + silhouette
- monthly time-series forecasting and report generation

Utility note:

- `src/models/supervised.py` still contains cross-validation and tuning helpers
- the main automated pipeline currently does **not** use CV as the primary model-selection loop
- `configs/params.yaml` now reflects the actual automated imbalance strategy (`class_weight`)

## Leakage Handling

The repo now separates two prediction scenarios instead of mixing them.

| Scenario | Intended use | Leakage profile |
| --- | --- | --- |
| `near_arrival` | prediction closer to arrival date | drops `reservation_status`, `reservation_status_date` |
| `booking_time` | prediction right when booking is created | drops the two columns above plus `assigned_room_type`, `booking_changes`, `days_in_waiting_list`, `total_of_special_requests` |

Generated datasets:

- `data/processed/hotel_bookings_processed.csv`
- `data/processed/hotel_bookings_processed_booking_time.csv`
- `outputs/reports/prediction_scenarios.json`

The default classification scenario is now `booking_time`, configured in [configs/params.yaml](configs/params.yaml).

## Current Verified Results

The numbers below come from the latest verified modeling artifacts generated on **March 17, 2026** and the latest synchronized report regeneration on **March 18, 2026**.

### Supervised classification

Automated run:

- scenario: `booking_time`
- threshold: selected from the validation PR curve for each model
- best saved artifact: `outputs/models/best_model.pkl`
- actual best model: `LightGBM`

| Model | F1 | PR-AUC | ROC-AUC | Accuracy |
| --- | ---: | ---: | ---: | ---: |
| LightGBM | 0.7713 | 0.8814 | 0.9172 | 0.8122 |
| Random Forest | 0.7693 | 0.8804 | 0.9160 | 0.8053 |
| XGBoost | 0.7660 | 0.8753 | 0.9128 | 0.8140 |
| Decision Tree | 0.7411 | 0.8348 | 0.8929 | 0.7709 |
| Logistic Regression | 0.7238 | 0.8337 | 0.8789 | 0.7543 |

Files:

- `outputs/tables/model_comparison.csv`
- `outputs/models/best_model.pkl`
- `outputs/models/lightgbm.joblib`
- `outputs/models/random_forest.joblib`
- `outputs/models/xgboost.joblib`
- `outputs/models/decision_tree.joblib`
- `outputs/models/logistic_regression.joblib`

### Semi-supervised learning

The pipeline now saves:

- supervised baseline for each label fraction
- `Self-Training`
- `Label Spreading`
- learning curve table and figure
- pseudo-label error analysis by `lead_time` band

Observed pattern in the current run:

- at `5%` labels, `Self-Training` slightly beats the supervised baseline on `F1`
- at `10%` and `20%`, `Self-Training` is close to the baseline but not clearly better on `PR-AUC`
- `Label Spreading` runs, but underperforms strongly on this dataset/configuration

Files:

- `outputs/tables/semi_supervised_results.csv`
- `outputs/tables/semi_supervised_learning_curve.csv`
- `outputs/tables/semi_supervised_pseudo_label_errors.csv`
- `outputs/figures/semi_supervised_learning_curve.png`

### Association rules and clustering

The automated pipeline now uses a faster, cancellation-focused mining flow:

- sample size for automated association mining: `5000`
- antecedent size in automated pipeline: up to `2`
- selected columns are focused on Topic 12 fields such as `lead_time_category`, `distribution_channel_grouped`, `country_grouped`, `arrival_season`, `market_segment`, `deposit_type`, and `customer_type`
- rules are scored with `support`, `confidence`, and `lift`

This is a deliberate tradeoff so the pipeline finishes reliably on limited-memory environments. The deeper exploratory module is still available in [src/mining/association.py](src/mining/association.py) and the notebooks.

Current mining highlights:

- 59 cancellation-focused rules were generated in the latest automated run
- the strongest patterns are dominated by `deposit_type=Non Refund`
- rule comparison outputs are saved by season and by top country groups
- clustering selected `K = 2`
- cluster `0` has cancellation rate about `37.7%`
- cluster `1` has cancellation rate about `17.4%`

Files:

- `outputs/tables/association_rules_all.csv`
- `outputs/tables/association_rules_cancellation.csv`
- `outputs/tables/association_rules_by_season.csv`
- `outputs/tables/association_rules_by_country_group.csv`
- `outputs/tables/clustering_k_search.csv`
- `outputs/tables/cluster_profiles_kmeans.csv`
- `outputs/figures/clustering_optimal_k.png`

### Time series

The time-series pipeline forecasts monthly cancellation rate.

Current best baseline from the saved results:

- best model: `MA(6)`
- `MAE = 0.0434`
- `RMSE = 0.0526`
- `MAPE = 10.39%`

Files:

- `outputs/tables/time_series_results.csv`
- `outputs/figures/ts_decomposition.png`
- `outputs/figures/ts_acf_pacf.png`
- `outputs/figures/ts_best_forecast.png`

## Project Structure

```text
app/                    Streamlit demo
configs/                YAML configuration
data/
  raw/                  Kaggle CSV goes here
  processed/            Leakage-aware processed datasets
notebooks/              Exploration notebooks
scripts/                End-to-end pipeline scripts
src/                    Data, features, models, mining, evaluation
outputs/
  figures/              Generated plots
  tables/               Generated CSV tables
  models/               Saved model artifacts
  reports/              Generated markdown/json/csv reports
FINAL_REPORT.md         Root entry point to the latest generated report
README.md
```

Notebook hygiene:

- notebooks are now stripped of cell outputs and execution counts before submission
- each notebook starts with a short note that logic should stay in `src/` where possible
- use `python scripts/run_papermill.py --all` to re-execute notebooks reproducibly
- use `python scripts/clean_notebooks.py` to clean notebook outputs again before hand-in

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Place the Kaggle dataset

Put `hotel_bookings.csv` in:

```text
data/raw/hotel_bookings.csv
```

### 3. Run the pipeline

Run everything:

```bash
python scripts/run_pipeline.py --all
```

Run phases separately:

```bash
python scripts/run_pipeline.py --preprocess
python scripts/run_pipeline.py --modeling
python scripts/run_pipeline.py --semi
python scripts/run_pipeline.py --mining
python scripts/run_pipeline.py --timeseries
python scripts/run_pipeline.py --report
```

## Streamlit Demo

Launch the app with:

```bash
streamlit run app/streamlit_app.py
```

The demo now:

- loads the saved artifact metadata from `best_model.pkl`
- uses the correct feature column list from the artifact
- uses the saved prediction threshold
- respects the model prediction scenario
- hides post-booking inputs when the artifact is a `booking_time` model

## Report For Submission

The latest generated report is available at:

- [FINAL_REPORT.md](FINAL_REPORT.md)
- [outputs/reports/final_report.md](outputs/reports/final_report.md)
- [outputs/reports/final_report.html](outputs/reports/final_report.html)
- [outputs/reports/final_report.pdf](outputs/reports/final_report.pdf)
- [outputs/reports/pipeline_execution_report.json](outputs/reports/pipeline_execution_report.json)

## Honest Notes

- The automated pipeline no longer claims a tuned random forest is the best model. The latest verified artifact is `LightGBM`.
- `PR-AUC` is treated as a first-class metric and is saved alongside `F1`.
- `pipeline_summary.txt` and `pipeline_execution_report.json` now distinguish between phases run in the current session and artifacts reused from disk.
- `run_pipeline.py --report` now also exports `final_report.html` and `final_report.pdf` for easier hand-in.
- Semi-supervised outputs are now based on actual runs, not placeholders.
- Automated association mining is intentionally narrower than the full exploratory module so the pipeline remains reproducible in constrained environments.
- If your submission requires DOCX specifically, convert the generated `final_report.html` or `final_report.pdf` as the final hand-in artifact.
