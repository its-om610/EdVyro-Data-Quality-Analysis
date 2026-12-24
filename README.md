# Data Quality and Exploratory Analysis: AirLoop Broadband

This repository contains the completed deliverables for the EdVyro Data Analytics task. The dataset is fictional practice data supplied in the task pack.

## Deliverables
- `notebooks/01_data_quality_analysis.ipynb`: reproducible cleaning, profiling, validation and exploratory analysis.
- `data/airloop_customers_clean.csv`: cleaned customer dataset.
- `data/airloop_customers_raw.csv`: original input dataset for reproducibility.
- `reports/data_quality_summary.md`: executive summary, decisions, patterns and limitations.
- `reports/cleaning_log.csv`: documented cleaning rules and affected-row counts.
- `reports/column_profile.csv`: raw/clean missingness and distinct-value profile.
- `figures/`: exploratory charts.
- `check_clean.py`: supplied self-check script.

## Run locally
Install `pandas`, `numpy`, `matplotlib`, and `jupyter`. From the repository root run:

```bash
jupyter notebook notebooks/01_data_quality_analysis.ipynb
python check_clean.py data/airloop_customers_clean.csv
```

## Data-quality approach
Load as text first; remove exact duplicate rows; retain the newest export per customer ID; normalize known city, contract and churn labels; parse currency and dates explicitly; blank impossible numeric values rather than guessing; preserve unknown values as missing; and document each decision.

## Summary
- Raw rows: 3,063
- Clean rows: 3,000
- Unique customer IDs: 3,000
- Exact duplicate rows removed: 45
- Additional duplicate customer records resolved by newest export: 18
- Observed churn share: 28.80%

See `reports/data_quality_summary.md` for detailed interpretation and limitations.
