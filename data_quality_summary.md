# AirLoop Broadband: Data Quality and Exploratory Analysis

**Project:** EdVyro Data Analytics, Data Quality and Exploratory Analysis  
**Dataset:** Fictional AirLoop Broadband customer export supplied in the project pack  
**Purpose:** Produce a reproducible, analysis-ready customer churn dataset and document quality decisions.

## Executive summary

The source file contained **3,063 rows and 19 columns**. Cleaning removed **45 exact duplicate rows** and **18 additional repeated customer-ID records**, retaining the record with the newest `last_updated`. The final dataset has **3,000 rows** and **3,000 unique customer IDs**.

The observed churn share in the cleaned extract is **28.80%**. This is a descriptive statistic for the supplied fictional export, not a forecast or a causal conclusion. Average monthly charges are **₹797.06** and the median is **₹699.00**. Median tenure is **11 months**.

The most frequently recorded churn reason is **Price** (239 records among churned customers with a recorded reason). See the figures for churn status, reason counts and observed churn rate by plan.

## Data-quality audit

- **Schema and types:** The raw file was loaded as text first so currency strings and mixed date formats were not silently coerced. Dates were standardized to ISO `YYYY-MM-DD`; numeric fields were parsed explicitly.
- **Missing values:** Blank values were preserved as missing. Missing payment method, age band, total charges, and non-churn churn dates/reasons were not filled with invented values. Per-column counts are in `reports/column_profile.csv`.
- **Duplicates:** Exact duplicate rows were removed. Where a customer ID appeared more than once, the row with the newest `last_updated` was retained, matching the supplied self-check instructions.
- **Category consistency:** Known city aliases/capitalization variants and contract/churn label variants were standardized to the data dictionary's labels.
- **Numeric validity:** Currency prefixes/commas were removed from monthly charges. Impossible values outside the stated ranges were blanked rather than replaced. The count for each range rule is in `reports/cleaning_log.csv`.
- **Dates and consistency:** Mixed date formats were parsed and written in ISO format. Churn dates that were invalid, before signup, after 31 October 2026, or attached to a non-churned record were blanked. Churn reasons were blanked for non-churned customers.
- **Outliers:** Speed-test percentages above 110% were treated as unusual but plausible because the data dictionary explicitly says values above 110 are unusual, not impossible. Values outside 1–150 were blanked.
- **No blanket row deletion:** Rows were not dropped just because one field was missing.

## Initial patterns

1. The churn-status chart compares the number of customers marked Yes and No.
2. The churn-reason chart ranks recorded cancellation reasons. Missing reasons are not counted as a reason.
3. The plan chart compares the observed proportion marked churned within each plan. Differences are descriptive and should be checked alongside contract type, tenure, pricing and support experience before any business action.

## Limitations

This is a synthetic practice dataset. Some fields remain missing after cleaning, and this report does not impute them. The analysis is exploratory and does not establish that any variable causes churn. Rates may change if the provider's reporting window or business rules differ.

## Reproducibility

1. Install dependencies: `pip install pandas numpy matplotlib jupyter`.
2. Open `notebooks/01_data_quality_analysis.ipynb` from this project folder.
3. Run all cells from top to bottom. The notebook reads `data/airloop_customers_raw.csv`, writes `data/airloop_customers_clean.csv`, and saves the figures.
4. Validate the cleaned file with `python check_clean.py data/airloop_customers_clean.csv`.

## Deliverables

- `notebooks/01_data_quality_analysis.ipynb`: reproducible audit, cleaning, validation and exploratory analysis.
- `data/airloop_customers_clean.csv`: cleaned dataset.
- `reports/data_quality_summary.md`: this report.
- `reports/cleaning_log.csv` and `reports/column_profile.csv`: traceable decisions and profiling.
- `figures/`: labelled exploratory charts.
