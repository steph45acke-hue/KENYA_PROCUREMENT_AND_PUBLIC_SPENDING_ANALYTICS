# Reproducible Statistical Analysis Report — Kenya Public Procurement & Spending

- **Generated (UTC):** 2026-12-16 14:02 UTC
- **Runtime Environment:** Python `3.14.0` | NumPy `2.4.6` | pandas `3.0.3` | SciPy `1.18.0`
- **Reproducibility Controls:** Deterministic random seed `42` (`np.random.default_rng(42)`), Fisher unbiased skewness/excess kurtosis (`bias=False`), Fisher-$z$ `95%` correlation confidence intervals, and SHA-256 artifact fingerprints.

## 1. Executive Statistical Findings
- **Severe Departure from Gaussian Normality:** Positive awards (`n = 24,751`) exhibit a sample mean of `KES 11.95M` versus a median (`p50`) of `KES 520,000`, a sample standard deviation of `KES 308.00M` (`CV = 25.77`), Fisher skewness of `112.97`, and excess kurtosis of `14,919.77`. Parametric z-scores and mean-SD bounds are therefore invalid for raw monetary spend.
- **Entity-Level Concentration & Heavy Tails:** Buyer award totals (`n = 414`, `CV = 11.61`, skewness `18.17`, excess kurtosis `348.04`) and supplier award totals (`n = 12,985`, `CV = 24.91`, skewness `86.27`, excess kurtosis `8,438.71`) confirm extreme upper-tail concentration (`p99` reaches `KES 5.82B` for buyers and `KES 210.10M` for suppliers).
- **Rank vs. Linear Correlation Divergence:** Buyer award count correlates strongly with buyer total spend on both rank (`Spearman rho = 0.6528`, `95% CI: [0.5938, 0.7048]`, `p = 1.234e-51`) and linear (`Pearson r = 0.9557`) scales. Conversely, buyer mega-awards (`>= KES 1B`) show `Pearson r = 0.9705` vs. `Spearman rho = 0.2379` (`95% CI: [0.1449, 0.3267]`), demonstrating that linear correlation is heavily driven by a small cluster of mega-award buyers.
- **Supplier Award Volume vs. Value:** Across `n = 12,985` suppliers, award frequency shows only a weak monotonic association with total contract value (`Spearman rho = 0.0527`, `95% CI: [0.0355, 0.0699]`, `p = 1.846e-09`; `Pearson r = 0.0165`, `p = 0.0597`), indicating that large individual contracts drive supplier value far more than repeated small awards.

## 2. Distribution Moments, Dispersion, Shape & Percentiles

| Metric | n | Mean | Median (p50) | Variance | Std Dev | CV | Skewness | Excess Kurtosis | p25 / p75 / p90 / p99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Awards (> 0 KES) | 24,751 | 1.195e+07 | 5.2e+05 | 9.487e+16 | 3.08e+08 | 25.7676 | 112.97 | 14,919.77 | 1.16e+05 / 2.75e+06 / 8.6e+06 / 1.45e+08 |
| Awards (incl. 0 KES) | 25,000 | 1.183e+07 | 5e+05 | 9.392e+16 | 3.065e+08 | 25.8971 | 113.53 | 15,069.59 | 1.1e+05 / 2.7e+06 / 8.53e+06 / 1.44e+08 |
| Contracts (> 0 KES) | 24,751 | 1.195e+07 | 5.2e+05 | 9.487e+16 | 3.08e+08 | 25.7676 | 112.97 | 14,919.77 | 1.16e+05 / 2.75e+06 / 8.6e+06 / 1.45e+08 |
| Buyer Total Award (> 0 KES) | 414 | 7.146e+08 | 1.462e+07 | 6.879e+19 | 8.294e+09 | 11.6058 | 18.17 | 348.04 | 2.76e+06 / 6.86e+07 / 3.98e+08 / 5.82e+09 |
| Buyer Expenditure Share (> 0) | 414 | 0.002415 | 4.941e-05 | 7.859e-04 | 0.02803 | 11.6058 | 18.17 | 348.04 | 9.33e-06 / 0.000232 / 0.00134 / 0.0197 |
| Supplier Total Award (> 0 KES) | 12,985 | 1.675e+07 | 9.9e+05 | 1.741e+17 | 4.172e+08 | 24.9105 | 86.27 | 8,438.71 | 2.33e+05 / 3.51e+06 / 1.16e+07 / 2.1e+08 |
| Procurement Method Total (> 0 KES) | 4 | 7.396e+10 | 6.476e+10 | 4.432e+21 | 6.657e+10 | 0.9001 | 0.73 | 0.61 | 3.67e+10 / 1.02e+11 / 1.38e+11 / 1.59e+11 |

## 3. Correlation Analysis (Pearson r vs. Spearman rho)

| Variable Pair | n | Pearson r (p-value) | Spearman rho (p-value) | Spearman 95% CI |
| --- | --- | --- | --- | --- |
| Buyer Award Count vs. Buyer Total Award (KES) | 414 | 0.9557 (6.319e-221) | 0.6528 (1.234e-51) | [0.5938, 0.7048] |
| Buyer Mega-Awards (>=1B) vs. Buyer Total Award (KES) | 415 | 0.9705 (2.170e-257) | 0.2379 (9.503e-07) | [0.1449, 0.3267] |
| Supplier Award Count vs. Supplier Total Award (KES) | 12,985 | 0.0165 (5.973e-02) | 0.0527 (1.846e-09) | [0.0355, 0.0699] |

## 4. Formal Hypothesis Tests (Assumptions, Effect Sizes, 95% CIs & Sample Sizes)

| Test ID | Hypothesis | Test Used | Sample Size | Statistic | p-value | Effect Size | 95% CI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H3 | Buyer award count is monotonically associated with buyer total procurement value | Spearman rank-order correlation test (two-sided) | n_buyers=414 | Spearman rho = 0.6528 | 1.234e-51 | Spearman rho (rank correlation): 0.6528 | [0.5938, 0.7048] |
| H4 | Supplier award count is monotonically associated with supplier total award value | Spearman rank-order correlation test (two-sided) | n_suppliers=12,985 | Spearman rho = 0.0527 | 1.846e-09 | Spearman rho (rank correlation): 0.0527 | [0.0355, 0.0699] |

### Methodological Notes on Hypothesis Testing
- **Test Assumptions:** Because skewness (`18.17` to `113.53`) and excess kurtosis (`348.04` to `15,069.59`) strongly violate bivariate normality, non-parametric rank-order tests (`Spearman rho`) with Fisher-$z$ `95%` confidence intervals are used for `H3` (`n = 414` buyers) and `H4` (`n = 12,985` suppliers).
- **Audit & Governance Implication:** Downstream risk scoring and audit triage should weight **high-value single/mega awards (`>= p95` / `>= KES 1B`)** and **concentrated buyer pipelines** rather than relying solely on award frequency.

## 5. Reproducibility Manifest & Artifact Fingerprints

| Artifact | Rows | SHA256_12 |
| --- | --- | --- |
| data/stats/statistical_moments_summary.csv | 7 | 364496de09b4 |
| data/stats/statistical_correlations_summary.csv | 3 | 85ff7eb533aa |
| data/stats/statistical_hypothesis_tests.csv | 2 | 0c7d5f99e413 |
