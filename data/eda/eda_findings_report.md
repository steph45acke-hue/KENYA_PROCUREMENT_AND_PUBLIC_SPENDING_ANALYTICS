# Exploratory Data Analysis (EDA) Findings Report

*Generated:* 2026-12-14 13:38 UTC

## Executive Summary
- **Heavy-Tailed Procurement Distributions:** Across positive awards (`24,751` records totaling `KES 295.85B`), the median (`p50`) is `KES 520,000.00` while the `99th` percentile (`p99`) reaches `KES 145,322,820.96` and the maximum reaches `KES 42,516,053,525.00`, demonstrating why non-parametric percentiles are essential alongside totals.
- **High Entity & Method Concentration:** Buyer expenditure shares (`414` positive buyers) show a `48.89x` mean-to-median skew ratio, while `direct` procurement captures `16.04%` of total value (`KES 47.45B`) from only `1.37%` of award count (`343` awards).
- **Data Lineage & Unmatched Spend Exposure:** `Unmatched Buyer` and `Unmatched Method` each account for `15,850` awards (`KES 161.77B` / `54.68%` of total award value), and external national/county budget, actual expenditure, recurrent/development split, and revenue tables should be added to extend macro-to-procurement benchmarking.

## Consolidated EDA Metrics

| domain | metric | n_obs | median_p50_kes | p90_kes | p99_kes | mean_to_median_ratio |
| --- | --- | --- | --- | --- | --- | --- |
| Procurement & Spend | Awards (> 0 KES) | 24751 | 520000.0 | 8600000.0 | 145322820.96 | 22.9868 |
| Procurement & Spend | Awards (incl. 0 KES) | 25000 | 500000.0 | 8529202.4 | 144402491.33 | 23.6682 |
| Procurement & Spend | Contracts (> 0 KES) | 24751 | 520000.0 | 8600000.0 | 145322820.96 | 22.9868 |
| Procurement & Spend | Buyer Totals (> 0 KES) | 414 | 14618196.5 | 397508354.01 | 5820009232.23 | 48.8856 |
| Procurement & Spend | Supplier Totals (> 0 KES) | 12985 | 990000.0 | 11573500.5 | 210101860.48 | 16.9191 |
| Procurement & Spend | Procurement Method Totals (> 0 KES) | 4 | 64755937033.32 | 137860643434.66 | 159381742258.24 | 1.1422 |
| Fiscal & Expenditure Share | features/buyer_features :: buyer_expenditure_share | 414 | 4.9e-05 | 0.001344 | 0.019672 | 48.8856 |
| Fiscal & Expenditure Share | features/buyer_features :: buyer_expenditure_share_pct | 414 | 0.004941 | 0.13436 | 1.9672 | 48.8856 |
| Fiscal & Expenditure Share | data/features/buyer_features.csv :: buyer_expenditure_share | 414 | 4.9e-05 | 0.001344 | 0.019672 | 48.8856 |
| Fiscal & Expenditure Share | data/features/buyer_features.csv :: buyer_expenditure_share_pct | 414 | 0.004941 | 0.13436 | 1.9672 | 48.8856 |
