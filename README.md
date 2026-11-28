# KENYA PROCUREMENT AND PUBLIC SPENDING ANALYTICS

## Project Overview

**KENYA_PROCUREMENT_AND_PUBLIC_SPENDING_ANALYTICS** is an end-to-end data analytics, statistical modeling, and interactive reporting project focused on public procurement disclosures and public spending patterns in Kenya.

The project organizes procurement and expenditure records into a structured analytical workflow combining **Python**, **SQL**, **statistical and econometric analysis**, and **Streamlit** so public spending patterns, contract values, and procurement structures can be explored transparently and systematically.

---

## Reason Behind This

Public procurement and government expenditure sit at the center of economic service delivery, infrastructure execution, and fiscal accountability. For a **Statistics and Economics** workflow, public spending data offers a rich real-world environment to connect:

* **Quantitative & Statistical Theory:** Moving beyond textbook examples into real-world distributions, skewed contract values, peer comparisons, and time-series patterns.
* **Relational Data Engineering:** Structuring multi-dimensional procurement and spending records into clean tables and analytical SQL queries rather than relying on scattered spreadsheets.
* **Decision-Ready Communication:** Turning complex numbers and statistical checks into clear visual summaries and structured insights that non-technical readers can follow.

---

## Problem We Are Trying to Solve

Public procurement and spending datasets are often large, fragmented, heavily right-skewed (where a small share of large contracts accounts for a large share of total value), and difficult to interpret without proper aggregation and statistical context. Raw tables alone rarely answer practical questions such as:

* Where is public spending concentrated across entities, categories, and financial years?
* How do contract or spending amounts compare against typical peer benchmarks rather than raw averages alone?
* Which records show unusual statistical deviations or concentration patterns that warrant closer review?

This project addresses that gap by building a reproducible pipeline that cleans and structures data, computes transparent statistical and SQL metrics, flags statistical outliers objectively for further review, and presents findings clearly.

---

## Research Questions We Are Trying to Answer

1. **Spending & Procurement Structure:** How are public procurement and spending distributed across financial years, procuring entities, categories (e.g., works, goods, services), and procurement methods?
2. **Concentration & Inequality:** To what extent is total procurement value concentrated among specific entities, categories, or high-value awards?
3. **Statistical Outliers & Anomalies:** Which transactions or spending lines deviate substantially from peer-group medians or expected ranges based on transparent statistical thresholds (such as IQR or z-scores/ratios)?
4. **Trends & Forecasting:** What multi-period trends appear over time, and what short-term trajectories or scenarios are suggested by historical patterns—alongside key data limitations and caveats?