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

# PPRA Open Contracting Dataset — Stage 1 Output Guide

## What We Just Saw in Simple Words

When we ran the first preview cell in `inspect_data.ipynb`, Python opened the first 5 rows of each file inside `kenya_ppra_full.csv/full` without loading the entire multi-megabyte dataset at once.

Think of the five files like different pages of a public procurement notebook:

* **`main.csv` (~87.78 MB, 15 columns):** The **tender overview**—who is buying (`buyer_id`, `buyer_name`, such as Kakamega County Government or Office of the Prime Cabinet Secretary), what they are buying (`tender_title`), whether it is `works`, `services`, or `goods` (`tender_mainProcurementCategory`), how they are buying it (`tender_procurementMethod`, such as `open` or `direct`), and tender dates.
* **`awards.csv` (~23.69 MB, 9 columns):** The **winning award details**—how much was awarded (`value_amount`) in Kenya Shillings (`KES`), contract start/end dates, and links back to the tender (`main_ocid`, `main_id`).
* **`awards_suppliers.csv` (~11.13 MB, 5 columns):** The **winners list**—which supplier (`name`, such as *Bush and Beach Travel and Safaris Limited*) is linked to which award (`awards_id`) and tender (`main_ocid`).
* **`contracts.csv` (~30.58 MB, 12 columns):** The **signed contract stage**—links to the award (`awardID`) and tender (`main_ocid`), contract value (`value_amount` in `KES`), `dateSigned`, and contract period dates.
* **`parties.csv` (~159.33 MB, 16 columns):** The **directory of buyers and suppliers**—lists organizations (`id`, `name`), their `roles` (`buyer` or `supplier`), address details, and supplier contact/registration details.

---

## Visual Output Snapshots (Stage 1 Inspection)

### 1. VS Code Explorer & Notebook View
![VS Code Explorer with raw PPRA files](docs/screenshots/Screenshot%20%28378%29.png)

![VS Code Explorer and inspect_data.ipynb](docs/screenshots/Screenshot%20%28379%29.png)

### 2. `main.csv` Preview (Buyers, Categories, Methods & Dates)
![main.csv sample output](docs/screenshots/Screenshot%20%28380%29.png)

![main.csv tender period and award criteria columns](docs/screenshots/Screenshot%20%28381%29.png)

### 3. `awards.csv` and `awards_suppliers.csv` Previews
![awards.csv and awards_suppliers.csv sample output](docs/screenshots/Screenshot%20%28382%29.png)

### 4. `contracts.csv` and `parties.csv` Previews
![contracts.csv and parties.csv sample output](docs/screenshots/Screenshot%20%28383%29.png)

![parties.csv address and supplier contact columns](docs/screenshots/Screenshot%20%28384%29.png)

---

## Stage 1 Concepts in Plain Language

* **Row Grain (What One Row Represents):** Each table has a different "unit" per row—one row in `main.csv` represents a tender release record, one row in `awards.csv` represents an award entry, one row in `awards_suppliers.csv` pairs an award with a supplier, one row in `contracts.csv` represents a contract record, and one row in `parties.csv` represents a buyer or supplier tied to a tender release (`main_ocid`). Because one tender can have multiple awards, suppliers, or contracts, we must be careful not to double-count money when joining tables.
* **Units & Currency:** Monetary amounts (`value_amount`) appear in **Kenya Shillings (`KES`)**, and timestamps include `+03:00` (East Africa Time).
* **Reporting Periods (Annual, Quarterly, Cumulative):** Dates in `main.csv`, `awards.csv`, and `contracts.csv` let us group records by calendar year, quarter, or Kenyan fiscal year (July–June), and track cumulative totals over time. Missing values (`NaN`)—especially in optional fields like descriptions, end dates, or addresses—are normal in real public data and must be checked before calculating averages or totals.
* **Stage 1 Deliverables:**
  1. **Data Dictionary:** Column names, meanings, data types, and missing-value notes for each of the 5 files.
  2. **Profiling Notebook:** `01_data_understanding.ipynb` covering row counts, data types, unique values, descriptive statistics, and date/currency checks.
  3. **Coverage Matrix:** Which tables have dates, amounts (`KES`), buyer/supplier names, and join keys (`main_ocid`, `id`, `awardID`, `awards_id`).

 # PPRA Open Contracting Dataset — Row Counts & Data Types (`dtypes`) Guide

## Visual Snapshot (Row Counts & Column Types)

![Exact row counts and column data types for main.csv and awards.csv](docs/Screenshot%20%28386%29.png)
---

## What This Output Tells Us in Simple Words

Running the row-count and data-type (`dtypes`) check reveals two big things before we start cleaning:

* **How Large the Tables Are:** `main.csv` has **262,961 rows** across **15 columns**, and `awards.csv` has **110,408 rows** across **9 columns** in the visible portion. The remaining tables (`awards_suppliers.csv`, `contracts.csv`, and `parties.csv`) also have tens of thousands to hundreds of thousands of rows, which is why checking samples first keeps VS Code fast[cite: 13].
* **How Data Types (`dtypes`) Look Right Now:**
  * Most text, ID, and date columns—such as `id`, `date`, `ocid`, `buyer_name`, `tender_title`, `tender_mainProcurementCategory`, `tender_procurementMethod`, `tender_tenderPeriod_startDate`, and `tender_tenderPeriod_endDate`—are currently stored as text (`str` / `object`)[cite: 13].
  * Numeric identifier/amount columns—such as `buyer_id` (`int64`), `tender_awardCriteria` (`float64`), and `value_amount` (`float64`)—are stored as numbers[cite: 13].
* **What We Will Fix Later During Cleaning:**
  * Date columns currently stored as text (`str`) will need to be converted into real datetime formats so we can group by year, quarter, or fiscal year.
  * IDs like `buyer_id` should be handled carefully so leading zeros or long identifiers aren't accidentally altered, and `value_amount` should be checked for missing values or zeros before summing or calculating averages[cite: 13].
  * Long text outputs in Jupyter (`print(sample.dtypes.to_string())`) can truncate in the middle when printing multiple files at once, so printing one file at a time or using a clean summary table makes reading easier[cite: 13].
  # PPRA Open Contracting Dataset — Missing Values (`NaN`) Guide

## Visual Snapshot (10,000-Row Missing-Value Check)

![Missing-value percentages across main.csv, awards.csv, and awards_suppliers.csv](docs/Screenshot%20%28387%29.png)[cite: 10]

---

## What This Output Tells Us in Simple Words

When we checked the first **10,000 rows** of each file for missing values (`NaN`), we saw a very clear pattern: **core tracking and money fields are nearly or completely filled, while optional or extra detail fields are often blank**.

Here is what stood out in the visible output:

* **`main.csv` (Tender Overview):**
  * Core fields like `id`, `tag`, `date`, and `buyer_id` had **0.00% missing values** in the sample[cite: 10].
  * Category and tender period dates were almost completely present (`tender_mainProcurementCategory` at **0.17%** missing; `tender_tenderPeriod_startDate` and `tender_tenderPeriod_endDate` at **0.12%** missing)[cite: 10].
  * `tender_awardCriteria` was missing **77.84%** of the time, meaning many tender records do not list award criteria in this field[cite: 10].
* **`awards.csv` (Award Amounts & Links):**
  * Essential columns like `id`, `title`, `value_currency`, `value_amount`, and `main_id` had **0.00% missing values** in the sample—great news for financial analysis[cite: 10].
  * `description` was missing **84.40%** of the time, while `contractPeriod_startDate` (**30.43%** missing) and `contractPeriod_endDate` (**11.16%** missing) were blank on some records[cite: 10].
* **`awards_suppliers.csv` (Supplier Details):**
  * Supplier profile and contact details had noticeable gaps in the sample—such as `contactPoint_name` (**47.02%** missing), `identifier_legalName` (**34.26%** missing), and `address_locality` / `address_countryName` (**34.25%** missing each), with the top of the list truncated in the cell view[cite: 10].

---

## Why This Matters Before Analysis

* **Safe vs. Caution Columns:** We can rely heavily on complete identifier and financial fields (like `value_amount`, `value_currency`, `id`, and `main_id`), while treating sparse columns (like `description` or `tender_awardCriteria`) cautiously rather than assuming a blank means zero or invalid[cite: 10].
* **Date & Location Filtering:** Because some period start/end dates and address/contact fields have missing entries, we should check how many rows remain non-null whenever we filter by date range or supplier location[cite: 10].
* **Cleaner Cell Viewing:** When printing summaries for multiple files at once, Jupyter can truncate long outputs—inspecting one file at a time or printing compact tables keeps every line visible[cite: 10].

## Unique Values & Join Key Check (10,000-Row Sample)

![Unique values and missing counts across key identifier columns in all five PPRA CSV files](docs/Screenshot%20%28388%29.png)

### What This Check Tells Us Before Joining Tables

Across the first **10,000 rows** of every table, every checked identifier column had **0 missing values**, and the counts of unique values reveal **one-to-many** relationships that we must respect before summing `KES` amounts:

* **`main.csv`:** `id`, `ocid`, and `tender_id` are all unique (`10,000` each) in the sample, while `buyer_id` has `401` unique buyers across those tenders.
* **`awards.csv`:** `id` is unique (`10,000`), while `main_ocid` and `main_id` each have `8,517` unique values—indicating some tenders have multiple awards.
* **`awards_suppliers.csv`:** `awards_id` has `10,000` unique values, `id` has `9,158`, and `main_ocid` / `main_id` each have `8,613`—indicating suppliers and tenders can span multiple rows.
* **`contracts.csv`:** `id` and `awardID` each have `10,000` unique values, while `main_ocid` and `main_id` each have `8,517`—mirroring tender-to-award-to-contract hierarchies.
* **`parties.csv`:** `id` has `6,869` unique values and `main_ocid` / `main_id` each have `3,419` unique values, showing organizations and tenders repeat across party rows.

**Why this matters:** Joining `main.csv` directly to multi-row child tables without understanding granularity can repeat rows and inflate financial totals (`value_amount` in `KES`). Always confirm join keys and aggregation levels before computing totals.
## Financial Distribution & Currency Check (`awards.csv`, 25,000-Row Sample)

![Currency counts and descriptive statistics for value_amount across 25,000 rows of awards.csv](docs/Screenshot%20%28389%29.png)

### What This Tells Us Before Modeling or Summarizing Spend

Across the first **25,000 rows** of `awards.csv`, every record is in **KES**, and the distribution of `value_amount` is heavily right-skewed:

* **Currency Consistency:** All **25,000** sampled rows list `value_currency` as `KES`, with no missing or alternative currencies in this slice.
* **Typical vs. Average Award:** The **median (`50%`)** is **KES 500,000.00** (interquartile range: **KES 110,237.50** at `25%` to **KES 2,700,000.00** at `75%`), whereas the **mean** is **KES 11,834,094.97** with a standard deviation of **KES 306,468,271.58**.
* **High-Value Outliers & Zeros:** The **99th percentile** reaches **KES 144,402,491.33**, and the maximum value in the sample reaches **KES 42,516,053,525.00**. There are also **249** rows with `0.00` and **0** negative rows.

**Why this matters:** Because a small number of multi-million- and multi-billion-KES awards pull up the mean so strongly, reporting **both median and mean** (and inspecting zero-value records carefully) gives a much more honest picture of Kenyan procurement than relying on averages alone.
## Date Range & Timezone Check (`main.csv`, 25,000-Row Sample in EAT `+03:00`)

![Date parsing check, earliest and latest EAT timestamps, and yearly record counts for main.csv](docs/Screenshot%20%28390%29.png)

### What This Tells Us About Time-Based Analysis

Converting `date` timestamps in `main.csv` to East Africa Time (`Africa/Nairobi`, `+03:00`) across the first **25,000 rows** shows clean formatting alongside important year-by-year quirks:

* **Zero Parse Errors:** All **25,000** sampled dates parsed cleanly with **0** invalid entries.
* **Span in Sample:** Timestamps run from **2018-07-31 16:23:37+03:00** to **2026-05-10 21:07:36+03:00**.
* **Yearly Counts & Missing Year in Sample:** Counts are distributed across `2018` (`453`), `2019` (`5,198`), `2021` (`3,352`), `2022` (`1,391`), `2023` (`1,871`), `2024` (`1,704`), `2025` (`8,156`), and `2026` (`2,875`), with **no rows for `2020`** in this slice and **2026** ending on May 10, 2026.

**Why this matters:** Because `2026` in this sample only runs through May and some years have uneven record counts (and `2020` does not appear in the first 25,000 rows), we should inspect full-table date coverage before comparing raw annual totals or growth rates.

## Stage 2: Data Cleaning Setup (`clean_data.ipynb`)

![Setup cell in clean_data.ipynb confirming RAW_DIR exists and creating data/cleaned](docs/Screenshot%20%28391%29.png)

I created `clean_data.ipynb` so data cleaning stays separate from initial exploration in `inspect_data.ipynb`. In the first cell, I set up path variables with `pathlib.Path`, confirmed `kenya_ppra_full.csv/full` is available (`RAW_DIR exists: True`), and created `data/cleaned` (`C:\Users\USER\OneDrive\New folder\Desktop\KENYA_PROCUREMENT_AND_PUBLIC_SPENDING\data\cleaned`) to hold cleaned outputs without touching the source files.

### Why I Set It Up This Way
* Keeping raw inputs and cleaned exports in separate folders avoids accidental overwrites while rerunning cells.
* Using `Path` with `mkdir(parents=True, exist_ok=True)` keeps folder creation safe whether `data/cleaned` already exists or not.
* Starting with a path check catches directory or working-folder mistakes right away before loading multi-thousand-row tables[cite: 5].

## Date & Timestamp Audit in `EAT` (`Africa/Nairobi`, `+03:00`)

![Date parsing check across main.csv, awards.csv, and contracts.csv in clean_data.ipynb](docs/Screenshot%20%28413%29.png)

I ran a timestamp check on the first **10,000 rows** of `main.csv`, `awards.csv`, and `contracts.csv`, parsing date strings into UTC first, converting valid timestamps to East Africa Time (`+03:00`), and checking for any non-null values that failed to parse[cite: 6].

### Key Findings from the 10,000-Row Sample
* **Zero Parse Errors:** Every non-null date field across all three tables had `0` parse errors when converted to `EAT` (`+03:00`).
* **`main.csv`:**
  * `date` (`10,000` non-null) spans from `2018-07-31 16:23:37` to `2025-02-05 15:01:59`.
  * `tender_tenderPeriod_startDate` (`9,988` non-null) shows an earliest value in year `0004` (`0004-04-28 00:00:01`) up to `2025-07-01 00:00:01`.
  * `tender_tenderPeriod_endDate` (`9,988` non-null) runs from `1999-11-30 00:00:00` to `2024-12-17 00:00:00`.
* **`awards.csv`:**
  * `contractPeriod_startDate` (`6,957` non-null) spans from `1025-05-19 00:33:00` to `2026-10-16 00:00:00`.
  * `contractPeriod_endDate` (`8,884` non-null) spans from `2018-03-23 00:00:00` to `2040-04-17 00:00:00`.
* **`contracts.csv`:**
  * `period_startDate` (`9,616` non-null) ranges from `1025-05-19 00:33:00` to `2026-10-16 00:00:00`.
  * `period_endDate` (`8,884` non-null) ranges from `2018-03-23 00:00:00` to `2040-04-17 00:00:00`.
  * `dateSigned` (`9,230` non-null) ranges from `2017-06-30 00:00:00` to `2026-10-15 00:00:00`[cite: 6].

### Why This Matters Before Grouping by Year
* While timestamps parse cleanly without format crashes, period columns contain historical typos or far-future end dates (such as year `0004`, `1025`, or `2040`) alongside missing values[cite: 6].
* In the next cleaning steps, we will separate reliable event dates (like `date` and `dateSigned`) from period dates, flag out-of-range years instead of blindly dropping rows, and check financial fields (`value_amount`) for zeros and extreme outliers[cite: 6].
## Financial Field Validation (`awards.csv` & `contracts.csv`, 25,000-Row Sample)

![Currency normalization and numeric validation for value_amount across awards.csv and contracts.csv](docs/Screenshot%20%28414%29.png)

I validated `value_currency` and `value_amount` across the first **25,000 rows** of both `awards.csv` and `contracts.csv` in `clean_data.ipynb`. Currency labels were stripped and uppercased, and `value_amount` was converted with `pd.to_numeric(..., errors="coerce")` to check for non-numeric text, zero entries, negative numbers, and contracts at or above **KES 1 billion**[cite: 6].

### Validation Findings
* **Consistent Currency (`KES`):** All `25,000` sampled rows in both `awards.csv` and `contracts.csv` normalized cleanly to `'KES'`[cite: 6].
* **Clean Numeric Conversion:** Every non-null `value_amount` (`25,000` rows per file) converted to numeric with `0` coercion errors and `0` negative entries[cite: 6].
* **Zeros & Billion-KES Contracts:** Both slices contain `249` rows with `0.00` and `31` contracts valued at `>= 1,000,000,000` (`1B KES`), with a maximum value of `42,516,053,525.00`[cite: 6].
* **Matched Distributions Across Tables:** Both `awards.csv` and `contracts.csv` share the same sample summary (`median`: `500,000.00` KES, `mean`: `11,834,094.97` KES), confirming that contract values mirror award values at this granularity[cite: 6].

### How This Guides the Cleaning Pipeline
* Rather than deleting zero-value records or capping multi-billion-KES contracts—which can represent framework agreements or major public infrastructure awards—we will preserve the raw `value_amount` values and add explicit indicator flags (`is_zero_value` and `is_mega_contract_1b`) during export[cite: 6].
* Because `awards.csv` and `contracts.csv` carry matching values for the same procurement records, downstream spend aggregations will sum from a single table at a verified grain to prevent double-counting[cite: 6].
## Duplicate Check & Cleaned Dataset Export (`data/cleaned/`)

![Duplicate check, pandas string dtype warning, and cleaned CSV exports in clean_data.ipynb](docs/Screenshot%20%28415%29.png)

I ran the final export step in `clean_data.ipynb` across the 25,000-row slices of all five PPRA tables (`main.csv`, `awards.csv`, `awards_suppliers.csv`, `contracts.csv`, and `parties.csv`) to remove exact duplicates, standardize whitespace, convert key dates to `EAT` (`+03:00`), add validation flags (`is_zero_value` and `is_mega_contract_1b`) on numeric `value_amount` columns, and write cleaned CSVs to `data/cleaned/`[cite: 7].

### What the Output Shows
* **Zero Exact Duplicates:** Every one of the five tables reported `dupes dropped: 0` across the 25,000-row sample, retaining all `25,000` rows per file in `cleaned_main.csv`, `cleaned_awards.csv`, `cleaned_awards_suppliers.csv`, `cleaned_contracts.csv`, and `cleaned_parties.csv`[cite: 7].
* **Pandas 3 String Dtype Warning:** `select_dtypes(include="object")` triggered a `Pandas4Warning` noting that in newer `pandas` string handling, `'str'` dtypes are included when `'object'` is specified, and recommending explicit string dtype selection for forward compatibility[cite: 7].

### Why This Wrap-Up Matters for the Next Stage
* All five cleaned files are now staged in `data/cleaned/` with consistent formatting, `EAT` timestamps on key event dates, and explicit zero/billion-KES flags rather than dropped rows[cite: 7].
* Updating `select_dtypes(include="object")` to `select_dtypes(include=["object", "string"])` (or filtering string columns explicitly) will keep the notebook warning-free as we move into downstream aggregation and analysis.

## Visual Check 1: Yearly Record Distribution (`cleaned_main.csv`, `EAT +03:00`)

![Record Counts by Year in cleaned_main.csv converted to EAT +03:00](docs/yearly_record_counts_eat.png)

To verify how procurement records are distributed across time after converting `date` to East Africa Time (`Africa/Nairobi`, `+03:00`), I plotted yearly record counts for the **25,000-row** cleaned slice in `cleaned_main.csv` (`docs/yearly_record_counts_eat.png`).

### What the Chart Shows for Procurement Analysis
* **Heaviest Volume in 2025 & 2019:** `2025` accounts for the largest single-year share (just over `8,100` records), followed by `2019` (`~5,200` records) and `2021` (`~3,350` records).
* **Active Recent Reporting (`2025–2026`):** `2026` already holds nearly `2,900` records in this slice, reflecting ongoing PPRA portal submissions alongside the transition toward Kenya's Electronic Government Procurement System (`e-GPS`).
* **Lower Counts in `2018` and `2022–2024`:** `2018` starts small (`~450` records, matching the mid-2018 launch of PPIP open contracting data), while `2022` through `2024` sit between roughly `1,400` and `1,850` records each in the first 25,000 rows.
* **Missing `2020` in the Sample Slice:** No `2020` bars appear in this first 25,000-row extract, meaning the raw file is not sorted strictly chronologically and `2020` records sit deeper in the full dataset.

### Analytical Takeaway
* Because row order in `main.csv` mixes multiple reporting years rather than running sequentially from 2018 to 2026, any year-over-year spending comparison should be run on the full table (or stratified by year) and mapped to Kenya's **July 1 – June 30** fiscal calendar before drawing trend conclusions.

## Visual Check 2: Award Value Skew, Zero-Value Records & Mega-Contracts (`cleaned_awards.csv`)

![Award count comparison between zero and positive values alongside a log-scaled award distribution with a 1B KES threshold](docs/award_value_skew_and_zeros.png)

To see how monetary awards behave in practice across Kenya's public procurement records, I plotted `cleaned_awards.csv` (`25,000` rows) across two views in `clean_data.ipynb`: a direct count of **zero-value (`0 KES`) vs. positive-value (`> 0 KES`) awards** on the left, and a **log-scaled distribution of positive award amounts** marked against a **KES 1 billion (`1,000,000,000`)** reference line on the right[cite: 5].

### What the Chart Shows for Public Procurement Analysis
* **Majority Positive Awards with a Noticeable Zero-Value Slice:** Out of `25,000` cleaned awards, `24,751` carry a positive `KES` amount while `249` sit at `0 KES`
* **Extreme Right Skew in Spending:** Even on a compressed log axis, award values span many orders of magnitude—from small routine tenders up past the **1B KES** threshold (`31` mega-contracts in this slice, peaking above **KES 42.5 billion**)
* **Why Averages Alone Mislead:** A handful of multi-billion-shilling awards pulls the sample mean (`KES 11,834,094.97`) far above the typical award (`KES 500,000.00` median)[cite: 5]

### The Real-World Procurement Problem We Are Solving
In public procurement oversight and budget monitoring, two pitfalls distort conclusions if data cleaning skips context:
* **Dropping or misreading `0 KES` awards:** Zero-value entries can reflect framework/call-off arrangements, unpriced/placeholder entries, or reporting gaps—deleting them blindly hides completeness issues, while treating them as ordinary completed payouts distorts average contract size
* **Dropping or ignoring `>= 1B KES` mega-contracts:** High-value infrastructure, medical, or supply awards are genuine outliers in volume, not data-entry mistakes—removing them would erase where large shares of public money are concentrated, whereas keeping them unflagged makes simple averages unrepresentative of typical procurements

### How Our Cleaning Solution Handles Both
Rather than throwing away records or altering raw amounts, `cleaned_awards.csv` preserves the original `value_amount` (`KES`) and adds explicit boolean audit columns (`is_zero_value` and `is_mega_contract_1b`) so downstream analysis can:
* Report **both totals and medians/percentiles** (and inspect mega-contracts separately from routine tenders)
* Audit `0 KES` records transparently without silently losing rows from the procurement trail
## Visual Check 3: Top 10 Procuring Entities by Tender Volume (`cleaned_main.csv`)

![Horizontal bar chart showing the top 10 procuring entities by tender record count in cleaned_main.csv](docs/top_10_buyers_record_count.png)

To validate entity-level completeness and see which public institutions generate the highest tender volume after whitespace standardization, I ranked the top 10 buyers in `cleaned_main.csv` (`25,000` rows) and saved the chart to `docs/top_10_buyers_record_count.png`[cite: 6].

### What the Chart Shows for Kenyan Public Procurement
* **Infrastructure & Roads Lead Tender Volume:** **Kenya Rural Roads Authority (KeRRA)** ranks first with `1,402` tender records—roughly `45%` higher than the second-ranked entity—reflecting frequent constituency-level road maintenance and civil works tenders[cite: 6].
* **Strong County Government Representation:** Seven of the top 10 procuring entities are county governments—**Makueni** (`964`), **Nyandarua** (`685`), **Nakuru** (`607`), **Kakamega** (`466`), **Kitui** (`460`), **Kwale** (`453`), and **Bungoma** (`451`)—highlighting high-frequency decentralized procurement across devolved units[cite: 6].
* **State Corporations & Statutory Agencies:** **South Nyanza Sugar Company Limited** (`594` records) and **NATIONAL AIDS CONTROL COUNCIL** (`473` records) round out the top 10 alongside infrastructure and county buyers[cite: 6].

### Data Quality & Cleaning Takeaway
* Standardizing whitespace on buyer names kept multi-word institution labels intact for clean grouping, while casing differences (such as title-case county names vs. uppercase `NATIONAL AIDS CONTROL COUNCIL`) show that normalizing letter case (or matching via `buyer_id`) is essential before aggregating spend across entities so duplicate name variants are never split[cite: 6].
* High tender count measures **procurement frequency**, not necessarily **highest shilling spend**—combining `cleaned_main.csv` with `cleaned_awards.csv` in the next stage will reveal whether high-volume buyers also lead in total `KES` awarded[cite: 6].
## Visual Check 4: Party Roles & Name Completeness (`cleaned_parties.csv`)

![Side-by-side chart showing party record counts by role and organization name completeness in cleaned_parties.csv](docs/parties_roles_and_name_completeness.png)

Before joining suppliers and procuring entities across tables, I audited `cleaned_parties.csv` (`25,000` rows) to confirm how party roles break down and whether organization names are populated after trimming whitespace (`docs/parties_roles_and_name_completeness.png`)[cite: 6].

### What the Output Shows
* **Two Active Roles (`supplier` & `buyer`):** Every row in this slice falls cleanly into either `supplier` (`16,474` records, or `65.9%`) or `buyer` (`8,526` records, or `34.1%`), with no malformed or uncategorized role strings[cite: 6].
* **Suppliers Outnumber Buyers Nearly 2-to-1:** Having roughly twice as many supplier entries as buyer entries reflects multi-lot awards and recurring participation by multiple vendors across tenders[cite: 6].
* **99.99% Name Completeness:** Out of `25,000` rows, `24,998` carry a populated organization name and only `2` rows (`0.008%`) have a missing or blank name[cite: 6].

### How This Guides Table Joins & Spend Analysis
* Because `cleaned_parties.csv` mixes buyers and suppliers in a single table, any downstream join must filter on `roles == "supplier"` (or `roles == "buyer"`) alongside the tender/award keys so buyer names are never accidentally counted as winning vendors[cite: 6].
* For the `2` records missing a party name, joining on party/buyer IDs—or falling back to `buyer_name` in `cleaned_main.csv` when `roles == "buyer"`—keeps those rows traceable without dropping transactions[cite: 6].
## Stage 3: Feature Engineering (`feature_engineering.ipynb`)

### Step 1: Cleaned Dataset Verification & Schema Audit

![Feature engineering Step 1 notebook cell verifying shapes and columns of all five cleaned datasets](docs/Screenshot%20%28420%29.png)

Before computing procurement metrics, `feature_engineering.ipynb` loads all five cleaned tables from `data/cleaned/` (`25,000` rows each) and initializes `data/features/` for engineered outputs[cite: 4].

* **`cleaned_main.csv`** (`25,000` rows × `15` columns): Core tender/record metadata including `id`, `tag`, `date`, `ocid`, `language`, `initiationType`, `buyer_id`, and `buyer_name`
* **`cleaned_awards.csv`** (`25,000` rows × `11` columns): Award entries with `id`, `title`, `value_amount`, `value_currency`, `contractPeriod_startDate`, `main_ocid`, `main_id`, and `contractPeriod_endDate`
* **`cleaned_awards_suppliers.csv`** (`25,000` rows × `5` columns): Award-to-supplier links via `id`, `name`, `main_ocid`, `main_id`, and `awards_id`
* **`cleaned_contracts.csv`** (`25,000` rows × `14` columns): Contract records with `id`, `title`, `awardID`, `value_amount`, `value_currency`, `period_startDate`, `main_ocid`, and `main_id`
* **`cleaned_parties.csv`** (`25,000` rows × `16` columns): Entity records covering `id`, `name`, `roles`, `main_ocid`, `main_id`, and geographic fields (`address_region`, `address_locality`, `address_countryName`)[cite: 4]

### Why This Schema Check Matters Before Feature Calculation
* **Consistent Relational Keys:** `main_ocid` and `main_id` appear across `awards`, `suppliers`, `contracts`, and `parties` (alongside `ocid` in `main`), giving clear join keys to link buyers, suppliers, awards, and dates without guessing column names
* **Controlled Granularity:** Because `suppliers`, `contracts`, and `parties` can hold multiple child rows per tender or award, verifying shapes and keys up front prevents accidental row multiplication when calculating award counts, expenditure shares, and supplier totals[cite: 4]
### Step 2: Buyer Award Totals, Counts & Expenditure Shares (`buyer_features.csv`)

![Feature engineering Step 2 notebook output displaying total award spend, unique buyer count, and top buyer expenditure shares](docs/Screenshot%20%28421%29.png)

Step 2 aggregates award amounts from `cleaned_awards.csv` by procuring entity and writes the engineered table to `data/features/buyer_features.csv` across `415` unique buyer groups, representing `KES 295,852,374,281.98` in total award spend (`15,850` rows mapped to `Unmatched Buyer` totaling `KES 161.77B` or `54.68%` of recorded value, alongside `190` zero-value records and `20` awards of `KES 1B+`).

### What the Output Shows
* **Spend Concentration vs. Tender Volume:** High-value awards drive massive spend even from a small number of records—for instance, **Sports, Arts and Social Development Fund** (`KES 42.52B`, `14.37%` share across `2` awards with `1` mega-award `>= KES 1B`) and **Kenya National Highway Authority** (`KES 21.70B`, `7.33%` share across `130` awards with `5` mega-awards) rank at the top of matched entities, whereas **Kwale County Government** logs `204` awards at `KES 1.73B` (`0.59%` share).
* **Institution & County Footprint:** National infrastructure and funds (**KeNHA**, **Kenya Urban Roads Authority** at `KES 4.09B` / `1.38%`, **KEMSA** at `KES 3.50B` / `1.18%`), tertiary and TVET institutions (**The Nyeri National Polytechnic** at `KES 7.93B` / `2.68%`, **Chuka University** at `KES 6.08B` / `2.05%`), state enterprises (**The East African Portland Cement Company** at `KES 2.39B` / `0.81%`), and counties (**Meru County Government** at `KES 2.13B` / `0.72%`, **Kwale County Government**) all surface with distinct spend-to-count profiles.
* **Key Linkage Audit Finding (`Unmatched Buyer`):** Over half of total award value (`54.68%`) lands under `Unmatched Buyer` (`15,850` records), signaling a key-alignment opportunity (`main_ocid` vs. `ocid`, `main_id`, or `buyer_id` / `parties.csv` fallback) rather than dropping high-value awards silently.

### Business & Governance Solution
* **Spend-vs.-Frequency Risk & Oversight Triage:** Pairing `buyer_total_award_kes`, `buyer_award_count`, and `buyer_expenditure_share` with `buyer_mega_1b_count` and `buyer_zero_award_count` lets oversight teams separate high-frequency routine procurement from concentrated mega-contract exposure and zero-value/placeholder entries.
* **Audit-Safe Key Reconciliation:** Retaining `Unmatched Buyer` as an explicit bucket prevents silent data loss and gives a clear diagnostic target before finalizing entity-level public spending dashboards or audit queries.
### Step 3: Supplier Award Totals, Counts & Market Shares (`supplier_features.csv`)

![Feature engineering Step 3 notebook output showing top suppliers by award value, unique award counts, mega-award counts, and expenditure shares](docs/Screenshot%20%28422%29.png)

Step 3 aggregates award amounts across `16,837` unique supplier groups against the `KES 295,852,374,281.98` total award reference and writes the resulting table to `data/features/supplier_features.csv`[cite: 4].

### What the Output Shows
* **Single Mega-Awards Drive Top Spend:** Several top-ranked vendors reach multi-billion-shilling totals from just `1` award (`>= KES 1B`), including **LINZI FINCO LLP** (`KES 42.52B`, `14.37%` share, `1` award), **China Wu Yi Co. Ltd** (`KES 7.50B`, `2.53%` share, `1` award), **CHINA STATE CONSTRUCTION ENGINEERING CORP. (KE...** (`KES 4.99B`, `1.69%` share, `1` award), **HOMESTEAD ENTERPRISES** (`KES 4.87B`, `1.65%` share, `1` award), **Rubis Energy Kenya** (`KES 3.87B`, `1.31%` share, `1` award), **STECOL CORPORATION LIMITED** (`KES 2.17B`, `0.73%` share, `1` award), and **Tosha Holdings Limited** (`KES 1.89B`, `0.64%` share, `1` award)[cite: 4].
* **Repeat Winners Across Multiple Awards:** Other high-value vendors combine repeat award wins with mega-contract exposure, notably **CIC General Insurance Limited** (`KES 14.96B`, `5.06%` share across `11` awards, `1` mega-award), **WEST TRAVEL & TOURS LTD** (`KES 7.90B`, `2.67%` share across `8` awards, `1` mega-award), and **TODDY CIVIL ENGINEERING COMPANY LIMITED** (`KES 2.09B`, `0.71%` share across `3` awards, `1` mega-award)[cite: 4].
* **Zero-Value Guardrail Holds Clean:** Every one of the top `10` suppliers records `0` zero-value awards (`supplier_zero_award_count == 0`) while each holds `1` mega-award (`>= KES 1B`)[cite: 4].

### Business & Governance Solution
* **One-Off Mega-Award vs. Repeat-Vendor Scrutiny:** Separating single-award mega-winners (`supplier_award_count == 1` and `supplier_mega_1b_count >= 1`) from multi-award vendors (`CIC General Insurance Limited`, `WEST TRAVEL & TOURS LTD`) helps procurement auditors distinguish concentrated high-value capital/supply awards from recurring framework or service relationships[cite: 4].
* **Concentration & Sector Benchmarking:** Pairing `supplier_share_pct` with `supplier_award_count` across construction, energy, insurance, and travel/logistics highlights where public spend clusters and guides competition and vendor-concentration reviews[cite: 4].
### Step 4: Procurement-Method Value & Count Shares (`procurement_method_features.csv`)

![Feature engineering Step 4 notebook output showing procurement method totals, award counts, mega-award counts, value shares, and count shares](docs/Screenshot%20%28423%29.png)

Step 4 evaluates all `25,000` award records (`KES 295,852,374,281.98` total spend) across procurement methods and exports the resulting share table to `data/features/procurement_method_features.csv`[cite: 4].

### What the Output Shows
* **Value vs. Volume Asymmetry in `direct` Procurement:** Although `direct` procurement accounts for just `343` awards (`1.37%` count share), it captures `KES 47.45B` (`16.04%` value share) and includes `1` mega-award (`>= KES 1B`), averaging roughly `KES 138.33M` per award compared with `open` tender (`8,543` awards, `34.17%` count share, `KES 82.07B` or `27.74%` value share, and `10` mega-awards, averaging roughly `KES 9.61M` per award)[cite: 4].
* **Minimal Spend Footprint for `selective` Tendering:** `selective` procurement records `264` awards (`1.06%` count share), `KES 4.57B` (`1.54%` value share), and `0` mega-awards[cite: 4].
* **Unmatched Key Bucket:** `Unmatched Method` captures `15,850` awards (`63.40%` count share), `KES 161.77B` (`54.68%` value share), and `20` mega-awards where tender join keys did not align with `main_df`[cite: 4].

### Business & Governance Solution
* **Competition & Non-Competitive Spend Audit:** Comparing `proc_method_value_share_pct` against `proc_method_count_share_pct` immediately flags high-value non-competitive awards (`direct` and `selective`) that carry disproportionate financial weight relative to their record count so oversight reviews can verify statutory justification and market competition[cite: 4].
* **Join-Key Governance Before Final Reporting:** Because `Unmatched Method` mirrors the same `15,850` records and `KES 161.77B` seen in buyer mapping, resolving cross-table key alignment (`ocid` / `main_ocid` / `main_id`) will unlock method and buyer attribution across more than half of total spend[cite: 4].
### Step 5: Tender-to-Award Duration, Period Growth & Ratio Features (`temporal_and_ratio_features.csv`)

![Feature engineering Step 5 notebook output showing temporal metrics, cycle durations, and period-over-period growth](docs/Screenshot%20%28424%29.png)

![Feature engineering Step 5 notebook output showing cycle duration distributions, reversed date counts, and ratio metrics](docs/Screenshot%20%28425%29.png)

Step 5 evaluates comparable tender-to-award cycle durations, monthly spend/count trajectories, and guardrailed value ratios, exporting the monthly feature table to `data/features/temporal_and_ratio_features.csv` across `1,409` valid comparable durations, `4,769` reversed or out-of-order date pairs, and an overall award-to-contract spend ratio of `1.0000`[cite: 4, 5].

### What the Output Shows
* **Cycle Duration Behavior:** Where valid comparable date pairs exist (`2026-02` through `2026-06` in the tail slice), median tender-to-award duration ranges from `35.01` days (`2026-05`, `27` valid pairs) to `101.60` days (`2026-06`, `7` valid pairs), while `2026-07` onward shows `0` valid comparable pairs (`NaN`)[cite: 4, 5].
* **Reversed Date Pairs & Period Label Hygiene:** Reversed/out-of-order date pairs cluster in earlier months (`65` in `2026-02`, `65` in `2026-03`, `27` in `2026-04`), and a malformed period label (`24-10`) appears at the bottom of the sorted period list due to two-digit year formatting in raw dates[cite: 4, 5].
* **Monthly Spend Swings & Ratio Guardrail:** Monthly spend shifts sharply—jumping `+988.41%` (`+KES 8.53B`) in `2026-04` to `KES 9.39B` before dropping `-97.70%` (`-KES 9.17B`) in `2026-05`—while `overall_award_to_contract_ratio` holds at `1.0` (`1.0000`) under safe division[cite: 4, 5].

### Business & Governance Solution
* **Cycle-Time & Date-Order Quality Gate:** Filtering out reversed or non-comparable date pairs (`4,769` flagged rows) prevents distorted cycle-time averages and highlights specific periods (`2026-02` to `2026-04`) and date formats (`24-10`) for source-data validation[cite: 4, 5].
* **Spike & Drop Investigation:** Pairing month-over-month spend and award-count growth (`mom_spend_growth_pct`, `mom_count_growth_pct`) with average award value (`period_avg_award_kes`) helps oversight teams distinguish bulk high-value award waves from broad increases in procurement activity[cite: 4, 5].
### Step 6: Feature Catalog & Integrity Audit (`feature_catalog_summary.csv`)

![Feature engineering Step 6 notebook output verifying four engineered feature files, total rows, zero infinite values, and missing-cell counts](docs/Screenshot%20%28426%29.png)

Step 6 audits all four engineered feature datasets in `data/features/` (`17,369` total rows across all tables) and exports a master manifest to `data/features/feature_catalog_summary.csv` with `0` infinite values across every numeric column[cite: 6].

### What the Output Shows
* **Complete Feature Inventory:** All four feature tables are verified on disk:
  * `buyer_features.csv`: `415` rows × `8` columns (`39.17` KB, `0` infinite values, `0` null cells)
  * `supplier_features.csv`: `16,837` rows × `7` columns (`1,250.54` KB, `0` infinite values, `0` null cells)
  * `procurement_method_features.csv`: `4` rows × `8` columns (`0.55` KB, `0` infinite values, `0` null cells)
  * `temporal_and_ratio_features.csv`: `113` rows × `12` columns (`14.64` KB, `0` infinite values, `73` null cells)[cite: 6]
* **Division-by-Zero Guardrail Verified:** Every table passes with `0` infinite values, confirming `safe_divide` and numeric coercion prevented `inf` / `-inf` artifacts[cite: 6].
* **Expected Missingness in Temporal Table:** The `73` null cells in `temporal_and_ratio_features.csv` align with expected edge cases such as first-period month-over-month deltas and periods lacking valid comparable tender-to-award date pairs[cite: 5, 6].

### Business & Governance Solution
* **Ready-to-Consume Analytical Layer:** Consolidating buyer, supplier, procurement-method, and monthly temporal/ratio features into clean, audited CSV files gives dashboards, SQL marts, and statistical models a consistent, version-controlled input layer[cite: 6].
* **Reproducible Quality Gate:** Re-running Step 6 after any upstream edit acts as an automated release check before publishing notebooks, reports, or stakeholder summaries[cite: 6].
## Exploratory Data Analysis (`eda.ipynb`)

### Step 1: EDA Environment Setup & Dataset Inventory

![EDA Step 1 notebook output showing loaded cleaned and feature datasets along with the EDA output directory](docs/Screenshot%20%28427%29.png)

Step 1 initializes `eda.ipynb`, defines reusable column-mapping (`find_col`) and non-parametric percentile-summary (`summarize_skewed_series`) utilities for right-skewed monetary columns, prepares the `data/eda` output folder, and inventories all available cleaned and engineered datasets[cite: 6].

### What the Output Shows
* **Balanced Cleaned Layer:** Loads `5` cleaned datasets (`cleaned_awards.csv`, `cleaned_awards_suppliers.csv`, `cleaned_contracts.csv`, `cleaned_main.csv`, and `cleaned_parties.csv`), each containing `25,000` rows across `5` to `16` columns[cite: 6].
* **Engineered Feature Layer Ready:** Loads `5` feature datasets (`buyer_features.csv`, `feature_catalog_summary.csv`, `procurement_method_features.csv`, `supplier_features.csv`, and `temporal_and_ratio_features.csv`) ranging from `4` to `16,837` rows[cite: 6].
* **Dedicated EDA Output Folder:** Creates `data/eda` so summary tables and findings export cleanly without cluttering `data/cleaned` or `data/features`[cite: 6].

### Business & Governance Solution
* **Median & Percentile Guardrails for Skewed Public Money:** Public budgets, expenditure lines, and procurement awards typically follow heavy-tailed distributions where a few large items pull the mean upward; summarizing `p10` through `p99`, `IQR`, and `mean_to_median_ratio` establishes typical values alongside extreme-tail exposure[cite: 6].
* **Single Source of Truth Across Pipeline Layers:** Auditing row counts, column schemas, and file sizes upfront prevents silent schema mismatches before diving into cross-dataset fiscal and procurement comparisons[cite: 6].
### Step 2: Procurement Awards, Contracts, Methods, Buyers & Suppliers EDA (`eda_procurement_monetary_percentiles.csv`)

![EDA Step 2 notebook output showing top buyers and suppliers by total award value](docs/Screenshot%20%28432%29.png)

![EDA Step 2 notebook output showing top suppliers and procurement method totals](docs/Screenshot%20%28430%29.png)

![EDA Step 2 notebook output showing procurement methods and the start of skewed monetary percentiles](docs/Screenshot%20%28428%29.png)

![EDA Step 2 notebook output showing full percentile thresholds and mean-to-median skew ratios](docs/Screenshot%20%28429%29.png)

Step 2 evaluates right-skewed monetary distributions across procurement awards, contracts, buyers, suppliers, and procurement methods using medians and percentiles, saving the summary to `data/eda/eda_procurement_monetary_percentiles.csv`[cite: 6, 7, 8, 10].

### What the Output Shows
* **Severe Right-Skew Across Individual Awards:** Among `24,751` positive awards (`KES 295.85B` total), the median award (`p50`) is `KES 520,000.00` while the mean is `KES 11,953,148.33` (`mean_to_median_ratio` of `22.99`), with `p90` at `KES 8,600,000.00`, `p99` at `KES 145,322,820.96`, and `max` at `KES 42,516,053,525.00`[cite: 6, 7].
* **Extreme Concentration Among Buyers & Suppliers:** Across `414` positive buyers (`median` `KES 14,618,196.50`, `mean` `KES 714,619,261.55`, skew ratio `48.89`), `Sports, Arts and Social Development Fund` (`KES 42.52B` across `2` awards, `14.37%` share) and `Kenya National Highway Authority` (`KES 21.70B` across `130` awards, `7.33%` share) rank at the top of matched entities; among `12,985` positive suppliers (`median` `KES 990,000.00`, `mean` `KES 16,749,898.65`, skew ratio `16.92`), `LINZI FINCO LLP` alone accounts for `KES 42.52B` (`14.37%` share) from `1` award[cite: 6, 7, 8, 10].
* **Non-Competitive Value Density:** `direct` procurement accounts for only `1.37%` of award count (`343` awards) yet `16.04%` of total value (`KES 47.45B`), whereas `open` accounts for `34.17%` of count (`8,543` awards) and `27.74%` of value (`KES 82.07B`)[cite: 6, 8].

### Business & Governance Solution
* **Prioritize Outliers & High-Value Direct Awards:** Because typical awards sit near `KES 520,000` while the top `1%` (`p99+`) drives massive capital exposure, oversight reviews should target mega-awards, concentrated single-award suppliers, and high-value `direct` procurements rather than relying on average award size[cite: 6, 7, 8, 10].
* **Remediate Unmatched Records (`54.68%` of Spend):** `Unmatched Buyer` and `Unmatched Method` each hold `15,850` awards totaling `KES 161.77B` (`54.68%`), making join-key reconciliation essential before drawing final institution-level conclusions[cite: 6, 8, 10].
### Step 3: National & County Budgets, Expenditure, Recurrent/Development Split & Revenue Scan (`eda_national_county_fiscal_summary.csv`)

![EDA Step 3 notebook output showing fiscal keyword scan results, locked file handling, and buyer expenditure share percentiles](docs/Screenshot%20%28433%29.png)

Step 3 scans `25` readable tables across the workspace for national and county budget, actual expenditure, recurrent versus development allocation, and revenue fields—gracefully skipping locked files like `kenya_ppra_full.csv`—and exports the percentile summary to `data/eda/eda_national_county_fiscal_summary.csv`[cite: 10].

### What the Output Shows
* **Resilient Workspace Scan & Duplicate Path Overlap:** Across `25` scanned tables, `kenya_ppra_full.csv` was safely skipped due to a `PermissionError` lock without halting execution, while `4` matching expenditure-share columns surfaced (`buyer_expenditure_share` and `buyer_expenditure_share_pct` appearing once via `features/buyer_features` and once via `data/features/buyer_features.csv`)[cite: 10].
* **Extreme Buyer Share Skewness (`414` Buyers):** Across the `414` matched buyers (`sum` of `1.0` share / `100.0%` share), the median (`p50`) buyer holds just `0.000049` (`0.004941%`) of total procurement expenditure, `p75` is `0.000232` (`0.023200%`), `p90` is `0.001344` (`0.134360%`), and `p99` reaches `0.019672` (`1.967200%`), producing a `mean_to_median_ratio` of `48.8856`[cite: 10].
* **Missing External Macro/County Fiscal Tables in Current CSV Scan:** Dedicated national and county budget, actual expenditure, recurrent/development split, and revenue columns were not present inside the currently readable CSV files in the scan[cite: 10].

### Business & Governance Solution
* **Fault-Tolerant Audit Pipeline & Deduplicated Lineage:** Handling file locks gracefully (`PermissionError`) and deduplicating `rglob` vs. preloaded keys prevents pipeline crashes and double-counting in summary manifests[cite: 10].
* **Skew-Aware Budget & Expenditure Benchmarking:** Because buyer expenditure shares exhibit a `48.89x` mean-to-median skew (with `99%` of buyers below `~1.97%` share each), pairing procurement expenditure shares with dedicated National Treasury / Controller of Budget (CoB) national and county budget, recurrent/development, actual expenditure, and revenue tables will enable apples-to-apples budget-absorption and fiscal-concentration audits[cite: 10].
### Step 4: Cross-Cutting EDA Synthesis & Deliverables Export (`eda_key_findings.csv` & `eda_findings_report.md`)

![EDA Step 4 notebook output showing export of consolidated findings CSV and Markdown report along with key percentile and skew metrics](docs/Screenshot%20%28434%29.png)

Step 4 consolidates the Step 2 procurement percentile metrics and Step 3 fiscal/expenditure-share scan results into two structured deliverables inside `data/eda/`: `eda_key_findings.csv` (`10` rows) and `eda_findings_report.md`.

### What the Output Shows
* **Unified 10-Row Findings Catalog:** Combines `6` `Procurement & Spend` metrics (`Awards (> 0 KES)`, `Awards (incl. 0 KES)`, `Contracts (> 0 KES)`, `Buyer Totals (> 0 KES)`, `Supplier Totals (> 0 KES)`, and `Procurement Method Totals (> 0 KES)`) with `4` `Fiscal & Expenditure Share` metrics from `buyer_features`[cite: 8].
* **Consistent Skew Diagnostics Across Layers:** Confirms heavy right-skew across procurement records (e.g., `22.9868x` mean-to-median ratio for positive awards, `48.8856x` for buyer totals, and `48.8856x` for buyer expenditure shares across `414` buyers)[cite: 8].
* **Portable Reporting Artifacts:** Produces both a machine-readable CSV (`data/eda/eda_key_findings.csv`) and a human-readable report (`data/eda/eda_findings_report.md`) without external table-formatting dependencies[cite: 8].

### Business & Governance Solution
* **Auditable Handoff for Downstream Modeling & Oversight:** Packaging medians (`p50`), upper-tail thresholds (`p99`), and skew ratios into standardized CSV and Markdown deliverables gives reviewers, auditors, and downstream risk/anomaly models a single source of truth from the EDA phase[cite: 8].
* **Clear Baseline Before Macro Fiscal Integration:** Establishes baseline procurement and expenditure concentration benchmarks now while leaving a clean extension path to ingest dedicated national and county budget, actual expenditure, recurrent/development split, and revenue datasets[cite: 8].
### Phase 6 — Step 1: Distribution Moments, Dispersion, Skewness, Kurtosis & Percentiles (`statistical_moments_summary.csv`)

![Phase 6 Step 1 notebook output showing export of statistical moments summary and distribution diagnostics across procurement and buyer/supplier metrics](docs/Screenshot%20%28436%29.png)

Step 1 of `statistical_analysis.ipynb` computes sample sizes, central tendency, dispersion, shape diagnostics, and upper-tail percentiles across seven procurement and entity-level series, saving the full table to `data/stats/statistical_moments_summary.csv`.

### What the Output Shows
* **Extreme Right-Skew & Leptokurtic Tail Behavior:** Positive awards (`n = 24,751`) show a mean of `KES 11,953,148.33` (`1.195315e+07`) versus a median of `KES 520,000.00` (`5.200000e+05`), a sample standard deviation of `KES 308,003,731.58` (`CV = 25.77`), Fisher skewness of `112.97`, excess kurtosis of `14,919.77`, and a `99th` percentile (`p99`) of `KES 145,322,820.96` (`1.453228e+08`)[cite: 8].
* **Consistent Award & Contract Tail Structure:** Including zero-value awards (`n = 25,000`) lowers the median slightly to `KES 500,000.00` while raising skewness to `113.53` and excess kurtosis to `15,069.59`, while positive contracts (`n = 24,751`) mirror the positive awards distribution[cite: 8].
* **Heavy Entity Concentration Across Buyers & Suppliers:** Buyer totals (`n = 414`) and buyer expenditure shares (`n = 414`) exhibit `CV = 11.61`, skewness of `18.17`, and excess kurtosis of `348.04` (with `p99` share at `1.967200e-02`), while supplier totals (`n = 12,985`) show `CV = 24.91`, skewness of `86.27`, excess kurtosis of `8,438.71`, and `p99` at `KES 210,101,860.48` (`2.101019e+08`)[cite: 8].

### Business & Governance Solution
* **Reject Parametric / Normal Assumptions on Raw Spend:** With Fisher skewness above `18` across entity totals and above `112` across awards/suppliers—paired with excess kurtosis in the hundreds to tens of thousands—standard mean-and-SD thresholds or z-scores would systematically misclassify normal upper-tail variation or mask concentrated anomalies[cite: 8].
* **Anchor Thresholds on Non-Parametric Percentiles & Tail Audits:** Pairing medians (`p50`), interquartile ranges, and upper percentiles (`p95`/`p99`) with focused scrutiny on extreme right-tail awards and top-concentrated buyers/suppliers provides a statistically sound foundation for correlation analysis, hypothesis testing, and risk scoring[cite: 8].
### Phase 6 — Step 2: Pearson & Spearman Correlations + Hypothesis Tests (`statistical_correlations_summary.csv` & `statistical_hypothesis_tests.csv`)

![Phase 6 Step 2 notebook output showing correlation results across buyers and suppliers and Spearman hypothesis tests H3 and H4 with effect sizes and 95% confidence intervals](docs/Screenshot%20%28437%29.png)

Step 2 of `statistical_analysis.ipynb` evaluates linear (Pearson $r$) and monotonic rank (Spearman $\rho$) relationships alongside formal hypothesis tests (`H3` and `H4`) with explicit sample sizes, effect sizes, and `95%` confidence intervals, exporting `data/stats/statistical_correlations_summary.csv` (`3` rows) and `data/stats/statistical_hypothesis_tests.csv` (`2` rows).

### What the Output Shows
* **Strong Monotonic & Linear Buyer Volume Association:** Across `n = 414` buyers, buyer award count and total buyer award value show a strong monotonic association (`Spearman rho = 0.6528`, `95% CI: [0.5938, 0.7048]`, `p = 1.2341e-51`) and high linear correlation (`Pearson r = 0.9557`, `p = 6.3191e-221`), while mega-awards (`>= 1B`, `n = 415`) show a moderate rank correlation (`Spearman rho = 0.2379`, `95% CI: [0.1449, 0.3267]`, `p = 9.5034e-07`) and very high raw-scale correlation (`Pearson r = 0.9705`, `p = 2.1695e-257`) driven by extreme top-end deals[cite: 4].
* **Weak Rank Association but Significant Positive Trend Among Suppliers:** Across `n = 12,985` suppliers, award count versus total award value yields a small rank correlation (`Spearman rho = 0.0527`, `95% CI: [0.0355, 0.0699]`, `p = 1.8464e-09`) and a near-zero linear correlation (`Pearson r = 0.0165`, `p = 0.0597`), showing that high supplier contract value frequently comes from large individual awards rather than sheer award volume alone[cite: 4].
* **Method-Level Tests Absent in Current Output:** Tests `H1` and `H2` do not appear in the exported hypothesis table in this run because no procurement method column was detected on `cleaned_awards.csv` or joined from the checked auxiliary tables[cite: 4].

### Business & Governance Solution
* **Separate High-Frequency Buyers from High-Value / Mega-Deal Suppliers:** Because supplier spend correlates only weakly by rank (`rho = 0.0527`) with award count, oversight and procurement-risk teams should monitor **high-value single/mega awards** and **concentrated buyer pipelines** rather than assuming frequent winners automatically capture the largest KES totals[cite: 4].
* **Report Both Rank Effect Sizes and Confidence Intervals:** Pairing Spearman $\rho$ and `95%` confidence intervals with Pearson $r$ prevents over-interpreting raw linear correlations inflated by extreme right-tail outliers (`>= KES 1B`) while preserving full statistical transparency for audit and policy reviews[cite: 4].
### Phase 6 — Step 3: Reproducible Statistical Analysis Report (`reproducible_statistical_report.md`)

![Phase 6 Step 3 notebook output showing export of reproducible_statistical_report.md and the SHA-256 artifact reproducibility manifest](docs/Screenshot%20%28438%29.png)

Step 3 of `statistical_analysis.ipynb` compiles the moments, correlations, and hypothesis-test tables into a self-contained report at `data/stats/reproducible_statistical_report.md` alongside a SHA-256 artifact manifest.

### What the Output Shows
* **Verified Reproducible Report Export:** Writes `data/stats/reproducible_statistical_report.md` complete with runtime versions, deterministic random-seed notes, executive findings, formatted summary tables, and methodology notes[cite: 4].
* **SHA-256 Integrity Fingerprints Across All Three Statistical Tables:** Records exact row counts and 12-character SHA-256 checksums for `statistical_moments_summary.csv` (`7` rows, `364496de09b4`), `statistical_correlations_summary.csv` (`3` rows, `85ff7eb533aa`), and `statistical_hypothesis_tests.csv` (`2` rows, `0c7d5f99e413`)[cite: 4].
* **Audit-Ready Provenance Trail:** Links every reported statistic back to a hashed CSV file so reviewers or automated checks can verify that the report matches the underlying data without manual re-calculation[cite: 4].

### Business & Governance Solution
* **Defensible, Repeatable Audit & Policy Reporting:** Public procurement oversight, internal audit teams, and executive decision-makers get a standardized report where every percentile, correlation, and hypothesis result carries traceable inputs and cryptographic fingerprints[cite: 4].
* **Smooth Transition to Risk Scoring & Macro Fiscal Integration:** Having a locked, reproducible statistical baseline in `data/stats/` ensures downstream risk/anomaly scoring and national/county budget/revenue comparisons build on verified non-parametric evidence[cite: 4].
### Phase 6 — Step 4: Statistical Distribution, Concentration & Rank Correlation Diagnostics (`statistical_analysis_charts.png`)

![Four-panel statistical diagnostic figure showing log10 award distribution, Lorenz spend concentration, log-log buyer spend vs award count, and Spearman vs Pearson correlation forest plot with 95% confidence intervals](docs/statistical_analysis_charts.png)

Step 4 of `statistical_analysis.ipynb` renders a four-panel visual summary combining award-level distribution shape, cumulative spend inequality, buyer-level scaling behavior, and non-parametric vs. parametric correlation estimates with `95%` confidence intervals.

### What the Output Shows
* **Skewed Award Distribution (`Panel A`):** Across `n = 24,751` positive awards on a $\log_{10}(\text{KES})$ scale, the median (`p50`) sits at `KES 520,000`, while the mean (`KES 11.95M`), `p95` (`KES 20.93M`), and `p99` (`KES 145.32M`) extend far to the right, visually confirming extreme positive skew and heavy upper-tail mass
* **Extreme Spend Concentration (`Panel B`):** The empirical Lorenz curve hugs the bottom axis up to roughly the `90th` percentile of awards before shooting sharply upward near the top tail, where the **top 1% of awards accounts for 68.2% of total KES value**
* **Buyer Scaling & Mega-Award Separation (`Panel C`):** Across `n = 414` buyers on a log-log scale, buyer award count and total spend follow a strong monotonic upward trend (`Spearman rho = 0.6528`, `95% CI: [0.59, 0.70]`), while buyers holding at least one `>= KES 1B` mega-award cluster at the highest spend levels (`Pearson r = 0.9557`)
* **Rank vs. Linear Correlation Gap (`Panel D`):** Comparing `Spearman rho` (`95%` Fisher-$z$ CI) against `Pearson r` (`95%` CI) shows that mega-award association drops from `Pearson r = 0.97` to `Spearman rho = 0.24` once ranks replace raw KES magnitudes, whereas supplier award count shows a small positive rank link (`rho ~ 0.05`) and near-zero linear correlation (`r ~ 0.02`)[cite: 4]

### Business & Governance Solution
* **Prioritize Top-Decile & Top-Percentile Audits Over Routine Volume Checks:** Because the top `1%` of awards captures `68.2%` of total KES value and mega-award buyers drive steep linear spikes, oversight and risk teams get far higher audit yield by targeting extreme high-value awards and concentrated mega-award buyers rather than treating all transactions equally
* **Use Rank-Based Metrics Alongside Tail Flags for Fair Comparisons:** Relying on raw linear correlations or mean-based benchmarks obscures rank-level behavior across everyday buyers and suppliers; pairing Spearman $\rho$ (`95%` CIs) with explicit percentile and `>= KES 1B` flags keeps risk scoring grounded and defensible[cite: 4]

### Econometrics — Step 1: Data Loading, Schema & Coverage Audit (`econometrics.ipynb`)

![Econometrics data loading and schema audit showing cleaned_awards.csv with 25,000 rows and 11 columns](docs/Screenshot%20(452).png)

Step 1A of `econometrics.ipynb` loads the cleaned procurement tables from `data/cleaned/` and previews `cleaned_awards.csv` (`25,000` rows × `11` columns, `KES`) before building any panel dataset[cite: 3].

### What the Output Shows
- **Cleaned File Inventory:** Confirms `cleaned_awards.csv`, `cleaned_awards_suppliers.csv`, `cleaned_contracts.csv`, `cleaned_main.csv`, and `cleaned_parties.csv` are available in `data/cleaned/`
- **Award Schema & Flags:** Displays `id`, `title`, `value_amount`, `value_currency`, `contractPeriod_startDate`, `main_ocid`, `main_id`, `contractPeriod_endDate`, `description`, `is_zero_value`, and `is_mega_contract_1b`, with missing (`NaN`) end dates and descriptions on sample rows[cite: 3]

### Business & Governance Solution
- **Prevent Silent Join & Schema Drift:** Confirming OCDS keys, currencies, and indicator columns upfront stops downstream panel builders from assuming complete contract periods or direct county fields[cite: 3].

---

![Econometrics coverage and spend quality audit showing date fields, missing county column, and value_amount counts](docs/Screenshot%20(453).png)

Step 1B of `econometrics.ipynb` audits period fields, county coverage, and `value_amount` quality to test whether a county-year panel can be aggregated directly from `cleaned_awards.csv`[cite: 3, 4].

### What the Output Shows
- **Date & County Gap:** Identifies `contractPeriod_startDate` and `contractPeriod_endDate` as period fields, while flagging that no explicit county column exists in `cleaned_awards.csv` (requiring `buyer_features.csv` / party mapping)
- **Spend Quality Counts:** Reports `0` nulls, `249` zeros, `0` negatives, and `24,751` positive awards across `value_amount`[cite: 3, 4]

### Business & Governance Solution
- **Gate Panel Regressions on Entity Mapping:** Reconciling buyer-to-county lookups and separating zero-value rows (`249` records) before pooled OLS or fixed effects prevents biased estimates from unmapped national entities or non-spend entries[cite: 3, 4].
### Econometrics — Step 2: Entity Mapping & Join Coverage Audit (`econometrics.ipynb`)

![Econometrics entity mapping and join coverage audit showing OCDS key overlap, party roles, and entity_tier spend shares](docs/Screenshot%20(455).png)

Step 2 of `econometrics.ipynb` tests whether `cleaned_awards.csv` can join to buyer metadata in `cleaned_main.csv` and geographic fields in `cleaned_parties.csv` before locking the panel structure[cite: 5].

### What the Output Shows
* **Partial OCDS Key Overlap:** Both `awards.main_ocid -> main.ocid` and `awards.main_id -> main.id` match `36.6%` of records (`21,193` unique award keys vs. `25,000` rows in `cleaned_main.csv`)[cite: 5].
* **Geographic Blind Spot in Parties:** `cleaned_parties.csv` (`25,000` rows) splits into `16,474` suppliers and `8,526` buyers, and all non-null address fields (`65.9%`, `1` unique value) belong to suppliers—leaving no usable county column for buyers[cite: 5].
* **Entity-Tier Coverage Split:**
  * `County Government`: `2,495` rows (`10.0%` share), `10` unique years, `KES 14.92B` (`5.0%` of total spend)[cite: 5].
  * `National / Other`: `6,655` rows (`26.6%` share), `10` unique years, `KES 119.16B` (`40.3%` of total spend)[cite: 5].
  * `Unmatched`: `15,850` rows (`63.4%` share), `14` unique years, `KES 161.77B` (`54.7%` of total spend)[cite: 5].

### Business & Governance Solution
* **Prevent Biased County Panel Regressions:** Because `63.4%` of rows (`54.7%` of KES spend) remain unmatched on `main_ocid` and buyer addresses are absent from `cleaned_parties.csv`, forcing an all-award `47`-county panel would introduce severe selection and measurement bias[cite: 5].
* **Anchor Econometrics on Entity-Tiered Subsamples:** Proceed with a matched buyer/entity-year panel (retaining `County Government` vs. `National / Other` indicators) and run county-level fixed effects only as a documented subsample sensitivity check alongside explicit unmatched-share reporting[cite: 5].
### Econometrics — Step 3: Entity-Year Panel Construction & Pooled OLS Baseline (`econometrics.ipynb`)

![Econometrics entity-year panel summary and Pooled OLS regression output with entity-clustered standard errors](docs/Screenshot%20(456).png)

Step 3 of `econometrics.ipynb` aggregates matched OCDS procurement awards into an entity-year panel (`1,128` entity-year observations across `413` unique entities) and estimates a baseline **Pooled OLS** regression with `entity_tier` controls, `panel_year` indicators, and standard errors clustered by `entity_id` to predict $\ln(1 + \text{KES})$ spend.

### What the Output Shows
* **Panel Footprint & Tier Balance:** Covers `1,128` rows and `12` columns across `413` unique procuring entities, split between `National / Other` (`974` entity-years) and `County Government` (`154` entity-years).
* **Data Hygiene Flag (`1025` Year Outlier):** The reported year range spans `1025` to `2026`, signaling at least one malformed/typo timestamp in the raw date fields that should be filtered to valid modern procurement years before final fixed-effects reporting.
* **Model Fit:** Achieves $R^2 = 0.4231$ (Adjusted $R^2 = 0.4158$, $N = 1,128$), capturing roughly `42%` of cross-sectional and temporal variation in log total spend.
* **Key Econometric Coefficients (Entity-Clustered SE):**
  * **Entity Tier Gap:** Relative to the reference `County Government` baseline, `National / Other` entities show a lower conditional log spend (`coef = -0.9918`, `SE = 0.228`, $z = -4.357$, $p < 0.001$), reflecting composition differences once mega-share, zero-share, and year effects are controlled.
  * **Mega-Award Leverage:** A higher share of `>= KES 1B` awards strongly increases log spend (`coef = 9.8751`, `SE = 0.901`, $z = 10.961$, $p < 0.001$).
  * **Zero-Value Drag:** A higher share of zero-value awards sharply depresses log spend (`coef = -12.1240`, `SE = 1.809`, $z = -6.703$, $p < 0.001$).
  * **Year Dynamics:** Annual indicators from `2018` through `2025` are statistically significant ($p \le 0.007$), peaking in `2020` (`coef = 2.9455`, `SE = 0.531`) before moderating in `2024` (`0.6793`) and rebounding in `2025` (`1.1128`).
  * **Truncated Term Note:** `log_award_count` sits inside the truncated `...` middle rows of the printed table, so the full summary table should be inspected or exported before citing its exact elasticity.

### Business & Governance Solution
* **Quarantine Date Anomalies Prior to Fixed Effects:** Filtering out implausible years (such as `1025`) prevents calendar-year dummies from absorbing data-entry corruption instead of genuine macro/fiscal shocks.
* **Pair Composition Flags With Entity Fixed Effects in Audits:** Because mega-award share (`+9.88`) and zero-value share (`-12.12`) dominate conditional spend levels—and `County Government` vs. `National / Other` baselines diverge—oversight teams should evaluate anomalies within each entity's own historical trajectory (Entity + Year FE) rather than relying solely on pooled comparisons[cite: 4].
### Econometrics — Step 4: Year Hygiene, VIF Diagnostics, Clean Pooled OLS & Influence Checks (`econometrics.ipynb`)

![Econometrics Step 4 diagnostics showing VIF scores, clean Pooled OLS coefficients with entity-clustered standard errors, and top Cook's distance outliers](docs/Screenshot%20(457).png)

Step 4 of `econometrics.ipynb` filters out the implausible `1025` timestamp anomaly, tests multicollinearity across the continuous predictors, re-estimates **Pooled OLS** with standard errors clustered by `entity_id`, and surfaces the most influential entity-year records using Cook's distance[cite: 3].

### What the Output Shows
* **Year Hygiene Filter:** Retains `1,127` of `1,128` entity-year rows after quarantining `panel_year = 1025`, removing date-entry corruption before Fixed Effects reporting[cite: 3].
* **No Multicollinearity Concern:** Variance Inflation Factors are all near `1.00` (`log_award_count`: `1.002281`, `mega_share`: `1.002328`, `zero_share`: `1.000055`), confirming the regressors carry independent information[cite: 3].
* **Clean Pooled OLS Coefficients (Entity-Clustered SE):**
  * **Entity-Tier Gap:** `National / Other` records lower conditional log spend than the `County Government` reference group (`coef = -0.9918`, `SE = 0.228`, $z = -4.358$, $p < 0.001$)[cite: 3].
  * **Award Volume Elasticity:** Higher award counts strongly raise log spend (`log_award_count`: `coef = 1.2054`, `SE = 0.077`, $z = 15.575$, $p < 0.001$)[cite: 3].
  * **Mega-Award Leverage:** A higher share of `>= KES 1B` awards sharply lifts log spend (`mega_share`: `coef = 9.8751`, `SE = 0.901`, $z = 10.966$, $p < 0.001$)[cite: 3].
  * **Annual Indicators:** Conditional year shifts are strongest from `2019` to `2022` (peaking in `2020` at `2.1418`, $p = 0.002$), while `2023`–`2026` are mostly statistically indistinguishable from the baseline (`2026` is borderline at `0.9326`, $p = 0.076$)[cite: 3].
* **High-Influence Records (Cook's Distance):** Terminal truncation hides the `4/N` threshold and the `zero_share` / Two-Way FE rows, but the visible top-leverage entity-years include **Kenya Ports Authority** (`2021`, `10` awards, `KES 0.0`, Cook's D `0.083188`), **Kenya National Highway Authority** (`2020`, `5` awards, `KES 562.0`, Cook's D `0.080184`), **Marsabit County Government** (`2022`, `2` awards, `KES 0.0`, Cook's D `0.055610`), and **Chuka University** (`2022`, `1` award, `KES 527,174,760.0`, Cook's D `0.048425`)[cite: 3].

### Business & Governance Solution
* **Audit Zero-Value Mega-Entity Rows:** High-leverage records with `KES 0.0` totals (such as Kenya Ports Authority in `2021` and Marsabit County Government in `2022`) point to missing or unpopulated award amounts in OCDS exports and should be verified before policy claims[cite: 3].
* **Pair Clean Pooled OLS With Two-Way FE Sensitivity:** Because VIF is clean and award volume (`+1.21`) plus mega-share (`+9.88`) dominate conditional spend, export the full untruncated `zero_share` and demeaned Fixed Effects tables to confirm the slopes hold within each procuring entity over time[cite: 3].
### Econometrics — Step 5: Model Comparison, Residual Diagnostics & Reproducible Export (`econometrics.ipynb`)

![Econometrics Step 5 output showing VIF diagnostics, Pooled OLS vs. Two-Way Fixed Effects comparison table, Breusch-Pagan test, and Cook's distance summary](docs/Screenshot%20(458).png)

Step 5 of `econometrics.ipynb` compares **Pooled OLS** against **Two-Way Fixed Effects (entity + year demeaned)** with entity-clustered standard errors, tests residual heteroskedasticity, summarizes influential entity-year outliers, and exports the comparison table to `reports/econometrics_model_comparison.csv`[cite: 4].

### What the Output Shows
* **No Multicollinearity:** VIF values remain near `1.00` across `log_award_count` (`1.002281`), `mega_share` (`1.002328`), and `zero_share` (`1.000055`)[cite: 4].
* **Robust Within-Entity Slopes (Pooled OLS vs. Two-Way FE, $N = 1,127$):**
  * `log_award_count`: `1.2054` (`SE = 0.0774`, $p < 0.0001$) in Pooled OLS vs. `1.1718` (`SE = 0.0789`, $p < 0.0001$) in Two-Way FE[cite: 4].
  * `mega_share`: `9.8751` (`SE = 0.9005`, $p < 0.0001$) in Pooled OLS vs. `8.2628` (`SE = 0.7981`, $p < 0.0001$) in Two-Way FE[cite: 4].
  * `zero_share`: `-12.1240` (`SE = 1.8079`, $p < 0.0001$) in Pooled OLS vs. `-12.8093` (`SE = 2.6023`, $p < 0.0001$) in Two-Way FE[cite: 4].
* **Heteroskedasticity Confirmed:** Breusch-Pagan rejects homoskedasticity (`LM = 72.97`, $p = 2.269 \times 10^{-10}$; `F = 5.93`, $p = 1.008 \times 10^{-10}$), validating entity-clustered standard errors[cite: 4].
* **Influence & Zero-Spend Audit:** `39` of `1,127` entity-years (`3.5%`) exceed the Cook's distance threshold (`4/N = 0.00355`), including `6` zero-KES records[cite: 4].

### Business & Governance Solution
* **Keep Entity-Clustered Fixed Effects as Primary Inference:** Absorbing permanent entity and year shocks trims `mega_share` by ~16% while keeping all three predictors highly significant, protecting oversight flags from entity-size confounding[cite: 4].
* **Audit High-Leverage Zero-KES Rows & Version Outputs:** Commit `reports/econometrics_model_comparison.csv` alongside `econometrics.ipynb` and verify the `6` influential zero-spend entity-years against source OCDS disclosures before publishing policy briefs[cite: 4].
### Econometrics — Step 6: Zero-KES Outlier Audit & Sensitivity Analysis (`econometrics.ipynb`)

![Econometrics Step 6 output showing VIF checks, model comparison, Breusch-Pagan test, 6 flagged zero-KES entity-years, and sensitivity Two-Way Fixed Effects](docs/Screenshot%20(459).png)

Step 6 of `econometrics.ipynb` audits the `6` high-leverage zero-spend (`KES 0`) entity-years flagged above the Cook's distance threshold (`4/N = 0.00355`), re-estimates the **Two-Way Fixed Effects** model on the trimmed panel (`N = 1,121`), and exports `reports/econometrics_zero_kes_audit.csv` alongside `reports/econometrics_model_comparison.csv`[cite: 4].

### What the Output Shows
* **Core Diagnostics Unchanged:** VIF remains near `1.00` (`log_award_count`: `1.002281`, `mega_share`: `1.002328`, `zero_share`: `1.000055`), Breusch-Pagan confirms heteroskedasticity (`LM = 72.97`, $p = 2.269 \times 10^{-10}$; `F = 5.93`, $p = 1.008 \times 10^{-10}$), and Pooled OLS vs. Two-Way FE slopes match the Step 5 baseline[cite: 4].
* **Flagged Zero-KES Entity-Years (`6` rows, all `zero_share = 1.0000`, `mega_awards = 0`):**
  * **Kenya Ports Authority** (`entity_id`: `5141.0`, `National / Other`, `2021`, `10` awards, Cook's D `0.0832`)
  * **Marsabit County Government** (`entity_id`: `5447.0`, `County Government`, `2022`, `2` awards, Cook's D `0.0556`)
  * **Marsabit County Government** (`entity_id`: `5447.0`, `County Government`, `2026`, `1` award, Cook's D `0.0388`)
  * **PRECIOUS BLOOD KILUNGU** (`entity_id`: `7339.0`, `National / Other`, `2025`, `5` awards, Cook's D `0.0293`)
  * **Kitui Water & Sanitation Company** (`entity_id`: `5433.0`, `National / Other`, `2025`, `1` award, Cook's D `0.0094`)
  * **KISEB** (`entity_id`: `5794.0`, `National / Other`, `2024`, `1` award, Cook's D `0.0053`)[cite: 4]
* **Sensitivity Two-Way FE ($N = 1,121$, Entity-Clustered SE):**
  * **`mega_share` Is Highly Robust:** Moves only slightly from `8.2628` (`SE = 0.7981`) in the full FE model to `8.2105` (`SE = 0.7838`, $p < 0.0001$) after excluding the `6` zero-KES rows[cite: 4].
  * **`zero_share` Is Sensitive to Those 6 Rows:** Drops from `-12.8093` (`SE = 2.6023`) to `-1.2212` (`SE = 1.1646`, $p = 0.2944$) and loses statistical significance once those extreme unpriced entity-years are removed[cite: 4].
  * **Truncated Row Note:** `log_award_count` is hidden by the `...` truncation in the printed sensitivity table, so inspect or export the full sensitivity DataFrame before citing its trimmed elasticity[cite: 4].

### Business & Governance Solution
* **Treat `mega_share` as the Primary Structural Signal & `zero_share` as an Audit Flag:** Because within-entity mega-award leverage (`~8.21–8.26`) survives outlier removal while `zero_share` collapses in significance (`p = 0.2944`), oversight teams should rely on `mega_share` for systemic spend modeling and use `reports/econometrics_zero_kes_audit.csv` for targeted disclosure/data-completeness reviews[cite: 4].
* **Verify Source OCDS Records Before Policy Claims:** Confirm whether the `6` quarantined rows (especially repeat Marsabit County Government entries and Kenya Ports Authority) reflect genuine zero-value framework awards or missing contract-amount exports[cite: 4].
### Econometrics — Step 7: Full Sensitivity Comparison & Entity-Tier Interaction (`econometrics.ipynb`)

![Econometrics Step 7 output showing Breusch-Pagan test, untruncated Two-Way Fixed Effects sensitivity comparison table, and Entity Tier by Mega-Share interaction results](docs/Screenshot%20(461).png)

Step 7 of `econometrics.ipynb` closes out the econometrics modeling phase by printing the **untruncated Two-Way Fixed Effects sensitivity comparison** (including `log_award_count`), testing whether the `mega_share` spend elasticity differs between **County Government** and **National / Other** entities, and exporting `reports/econometrics_sensitivity_comparison.csv`[cite: 3].

### What the Output Shows
* **Heteroskedasticity Baseline Confirmed:** Breusch-Pagan test remains `LM = 72.97` ($p = 2.269 \times 10^{-10}$) and `F = 5.93` ($p = 1.008 \times 10^{-10}$), validating entity-clustered standard errors[cite: 3].
* **Full Sensitivity Comparison (Two-Way FE, Entity-Clustered SE):**
  * `log_award_count`: `1.1718` (`SE = 0.0789`, $p < 0.0001$) in full FE vs. `1.1359` (`SE = 0.0753`, $p < 0.0001$) after dropping the `6` influential zero-KES rows (`-3.0680%` change)
  * `mega_share`: `8.2628` (`SE = 0.7981`, $p < 0.0001$) in full FE vs. `8.2105` (`SE = 0.7838`, $p < 0.0001$) in sensitivity FE (`-0.6322%` change)
  * `zero_share`: `-12.8093` (`SE = 2.6023`, $p < 0.0001$) in full FE vs. `-1.2212` (`SE = 1.1646`, $p = 0.2944$) in sensitivity FE (`90.4666%` shift toward zero, losing significance)[cite: 3]
* **Entity Tier × Mega-Share Interaction (Pooled OLS, Baseline = `County Government`):**
  * `C(entity_tier)[T.National / Other]`: `-0.9842` (`SE = 0.2283`, $p < 0.0001$) — lower baseline log-spend when `mega_share = 0`
  * `mega_share`: `13.0680` (`SE = 0.9855`, $p < 0.0001$) — mega-contract spend elasticity for `County Government` entities
  * `C(entity_tier)[T.National / Other]:mega_share`: `-3.2959` (`SE = 1.3098`, $p = 0.0119$) — significantly flatter mega-contract slope for `National / Other` entities (`~9.7721` combined)[cite: 3]

### Business & Governance Solution
* **Prioritize County-Level Mega-Contract Oversight:** Because `mega_share` drives a steeper marginal spend jump inside `County Government` (`13.0680`) than `National / Other` (`9.7721`), procurement oversight and competitive-bidding audits on contracts `≥ 1B KES` will yield disproportionate fiscal impact at the county level[cite: 3].
* **Lock Econometrics Artifacts & Move to Visualization:** With `econometrics_model_comparison.csv`, `econometrics_zero_kes_audit.csv`, and `econometrics_sensitivity_comparison.csv` reproducible and exported, the core modeling pipeline is complete and ready for publication-ready charts (Forest plots, Cook's distance quadrants, and tier trend lines) in `docs/charts/`[cite: 3].
### Visual Summary — Coefficient Stability Forest Plot (`docs/charts/01_forest_plot_models.png`)

![Kenya Procurement Econometrics: Coefficient Stability Across Specifications](docs/charts/01_forest_plot_models.png)

This forest plot compares point estimates and 95% entity-clustered confidence intervals across **Pooled OLS** ($N = 1,127$), **Full Two-Way Fixed Effects** ($N = 1,127$), and **Sensitivity Two-Way Fixed Effects** ($N = 1,121$, excluding the 6 high-leverage zero-KES entity-years)[cite: 4].

### What the Chart Shows
* **Volume Elasticity (`log_award_count`):** Tightly clustered around `1.14–1.21` across all three specifications, staying well above zero with no material shift after outlier removal.
* **Mega-Contract Leverage (`mega_share`, ≥ 1B KES):** Remains strongly positive and consistent (`~8.21` in Sensitivity FE, `~8.26` in Full Two-Way FE, and `~9.88` in Pooled OLS), confirming that high-value contract share is a structural driver of spend.
* **Zero-Spend Sensitivity (`zero_share`):** Strongly negative in Pooled OLS (`~-12.12`) and Full Two-Way FE (`~-12.81`), but shifts sharply toward zero (`~-1.22`) with a 95% CI crossing `0` in Sensitivity FE, showing that the headline penalty is driven by a handful of extreme zero-KES entity-years.

### Business & Governance Solution
* **Anchor Oversight on `mega_share` and Volume:** Treat mega-contract concentration as a primary fiscal-risk indicator across both Pooled and Two-Way FE baselines.
* **Treat `zero_share` as an Audit Queue, Not a Standalone Penalty:** Quarantine and verify the 6 flagged zero-KES entity-years against source OCDS disclosures before publishing enforcement or compliance claims.
### Visual Summary — Influence Diagnostics & Zero-KES Audit (`docs/charts/02_cooks_zero_kes_quadrant.png`)

![Influence Diagnostics: Flagged Zero-KES Entity-Years Above 4/N](docs/charts/02_cooks_zero_kes_quadrant.png)

This diagnostic scatter plots **Cook's distance** (log scale) against **zero-value award share** (`zero_share`), highlighting the `6` quarantined zero-KES entity-years above the `4/N = 0.00355` influence cutoff[cite: 5].

### What the Chart Shows
* **Extreme Leverage at `zero_share = 1.0`:** All `6` flagged zero-spend entity-years sit at `zero_share = 1.0` and well above the `4/N` dashed threshold (`Kenya Ports Authority (2021)`, `Marsabit County (2022)`, `Marsabit County (2026)`, `PRECIOUS BLOOD KILUNGU (2025)`, `Kitui Water & Sanitation (2025)`, and `KISEB (2024)`)[cite: 5].
* **Majority of Panel Remains Low-Leverage:** Most non-zero-spend entity-years cluster near `zero_share = 0`, with only a small handful of intermediate-share observations crossing `4/N`[cite: 5].
* **Label Readability Note:** The stacked red markers at `zero_share = 1.0` cause minor text overlap around the `Marsabit County` annotations, so consider `adjustText` or staggered callouts before final publication[cite: 5].

### Business & Governance Solution
* **Quarantine & Audit Before Enforcement:** Use `reports/econometrics_zero_kes_audit.csv` to verify whether those `6` records are legitimate zero-value framework awards or incomplete OCDS amount disclosures[cite: 5].
* **Report Both Samples in Briefs:** Pair the `N = 1,127` baseline with the `N = 1,121` sensitivity run so reviewers see why `zero_share` loses significance once those outliers are excluded[cite: 5].
### Visual Summary — Entity Tier × Mega-Share Interaction (`docs/charts/03_tier_mega_interaction.png`)

![Mega-Contract Spend Elasticity Differs by Entity Tier (p = 0.0119)](docs/charts/03_tier_mega_interaction.png)

This interaction plot compares the marginal log-spend lift associated with `mega_share` (contracts ≥ 1B KES) across **County Government** and **National / Other** procuring entities, based on the `entity_tier * mega_share` specification ($p = 0.0119$)[cite: 5].

### What the Chart Shows
* **Steeper County-Level Leverage:** **County Government** entities exhibit a slope of `13.07`, outpacing **National / Other** entities (`9.77`) across the full `0.0–1.0` share range[cite: 5].
* **Widening Fiscal Gap:** The shaded wedge between the two trajectories expands steadily as `mega_share` rises, reaching a `~3.30` log-spend spread at `mega_share = 1.0`[cite: 5].
* **Relative Framing:** Because the y-axis plots relative lift ($\Delta \text{log\_total\_kes}$) from a `0` share baseline, it isolates marginal mega-contract sensitivity rather than intercept differences[cite: 5].

### Business & Governance Solution
* **Prioritize County Mega-Tender Audits:** Concentrate competitive-bidding checks, value-for-money reviews, and contract-variation audits on county-level awards ≥ 1B KES where spend elasticity is highest[cite: 5].
* **Pair With Baseline Controls:** Combine this slope chart with your baseline tier-intercept table in `README.md` so reviewers see both starting spend levels and marginal mega-contract lift[cite: 5].
### Visual Summary — Regression Diagnostics Panel (`docs/charts/04_diagnostics_panel.png`)

![Multicollinearity Check (VIF ≈ 1.00) and Heteroskedasticity Pattern (BP LM = 72.97, p < 0.001)](docs/charts/04_diagnostics_panel.png)

This two-panel diagnostic figure validates the core OLS assumptions on the cleaned entity-year panel (`N = 1,127`), pairing a **Variance Inflation Factor (VIF)** multicollinearity check with a **Residuals vs. Fitted** plot for the Pooled OLS specification.

### What the Chart Shows
* **Zero Multicollinearity (Left Panel):** All three continuous predictors—`zero_share`, `mega_share`, and `log_award_count`—sit right at **VIF ≈ 1.00**, well below the standard `VIF = 5` red dashed threshold, confirming each regressor carries independent variation[cite: 6].
* **Clear Heteroskedasticity (Right Panel):** Residuals fan out heavily around fitted `log_total_kes` values between `13` and `20`, with extreme negative/positive outliers extending past `-10` and `+10`—visually matching the Breusch-Pagan test result (`LM = 72.97, p < 0.001`)[cite: 6].
* **Sparse Low-Value Tail:** A small cluster of low-fitted-value observations (around `1` to `6`) sits below the zero line, aligning with the quarantined zero-KES entity-years audited in Step 6[cite: 6].

### Business & Governance Solution
* **Defend Model Inference With Clustered Standard Errors:** Because residuals are non-constant while predictors remain orthogonal, reporting **entity-clustered standard errors** in both Pooled OLS and Two-Way Fixed Effects directly addresses heteroskedasticity and within-entity serial correlation[cite: 6].
* **Keep All Three Predictors:** There is no need to drop or combine `log_award_count`, `mega_share`, or `zero_share` for collinearity; each captures a distinct procurement dimension[cite: 6].
### SQLite Staging Setup & Helper (`kibo_analytics.ipynb`)

![SQLite helper function and version check in kibo_analytics.ipynb](docs/Screenshot%20(474).png)
![Staging tables creation and sqlite_master verification in kibo_analytics.ipynb](docs/Screenshot%20(473).png)

This module initializes the SQLite database (`kibo_analytics.sqlite`), defines a reusable `run_sql()` execution helper with foreign-key enforcement and rollback protection, and creates four raw `TEXT` staging tables (`stg_customers`, `stg_products`, `stg_orders`, `stg_order_items`) for idempotent ingestion[cite: 7, 8].

### What the Output Shows
* **Runtime & Connection Guard:** Verified `SQLite 3.50.4` against `kibo_analytics.sqlite` using `run_sql()` with `PRAGMA foreign_keys = ON`, parameterized queries, `DataFrame` fetching, and `try/except/finally` rollback/close handling[cite: 8].
* **Staging Tables Created (`4` tables):**
  * `stg_customers`
  * `stg_order_items`
  * `stg_orders`
  * `stg_products`[cite: 7]
* **Schema Isolation Note:** These tables live inside `kibo_analytics.ipynb` alongside the procurement notebooks in the workspace; keep a short note in `README.md` clarifying that Kibo analytics is a separate SQLite staging/warehouse track from the OCDS procurement panel[cite: 7, 8].

### Business & Governance Solution
* **Land Raw Fields as `TEXT` Before Typing:** Storing identifiers, dates, prices, and flags as `TEXT` in `stg_*` prevents ingestion failures from dirty exports, currency symbols, or mixed date formats before downstream validation[cite: 7].
* **Standardize Transaction & Audit Logging:** Keep `run_sql()` as the single SQLite entry point so future `INSERT`/transform steps inherit consistent error rollback, connection cleanup, and catalog verification[cite: 7, 8].
### Typed Relational Warehouse & Supplier KPIs (`kibo_analytics.ipynb`)

![Typed relational transformation, QA audit, and supplier KPIs in kibo_analytics.ipynb](docs/Screenshot%20(477).png)

Promotes the staged `stg_products` and `stg_orders` tables inside `kibo_analytics.sqlite` into typed `dim_products` and `fact_purchase_orders` tables with foreign-key enforcement, `stock_gap` inventory buffers, Julian-day delivery lead-time metrics, and post-load data-quality checks[cite: 5].

### What the Output Shows
* **Data-Quality Audit:** `70` rows in `dim_products`, `85` rows in `fact_purchase_orders`, `0` orphan `product_id` references, and `56` products below their reorder threshold (`stock_gap < 0`)[cite: 5].
* **Supplier Performance (Top 4 Active Suppliers):**
  * Supplier `4`: `34` orders, `34,850` units ordered, `-1.0` days average delivery variance (early on average)
  * Supplier `3`: `17` orders, `5,100` units ordered, `1.0` day average delay
  * Supplier `2`: `17` orders, `1,700` units ordered, `3.0` days average delay
  * Supplier `1`: `17` orders, `8,500` units ordered, `0.0` days average variance (on schedule)[cite: 5]

### Business & Governance Solution
* **Prioritize Reorder Triage:** With `56` of `70` products sitting below reorder level, pair `stock_gap < 0` alerts with `delivery_variance_days` so late suppliers (such as Supplier `2` at `+3.0` days) get earlier lead-time buffers[cite: 5].
* **Keep Track Boundaries Explicit:** Note in `README.md` that this SQLite warehouse track (`kibo_analytics.sqlite`) is separate from the OCDS Kenyan public procurement econometrics pipeline in the same repository[cite: 5].
### SQL Views & CSV Exports (`kibo_analytics.ipynb`)

![SQLite view exports, reorder alerts preview, and supplier scorecard in kibo_analytics.ipynb](docs/Screenshot%20(486).png)

Materializes `v_reorder_alerts` and `v_supplier_scorecard` inside `kibo_analytics.sqlite` and exports reproducible summary reports to `reports/kibo_reorder_alerts.csv` (`56` rows) and `reports/kibo_supplier_scorecard.csv` (`4` rows)[cite: 3].

### What the Output Shows
* **Reorder Alerts (`reports/kibo_reorder_alerts.csv`):** `56` products sit below their reorder level (`stock_gap = -800`, `est_gap_cost = 960.0` across the top `10` Packaging Carton Box SKUs in Warehouse `1` under Supplier `4`, with `avg_supplier_delay_days` showing `NaN` on unmatched product joins)[cite: 3].
* **Supplier Scorecard (`reports/kibo_supplier_scorecard.csv`):**
  * Supplier `4`: `34` orders, `34,850` units, `5.0` expected / `4.0` actual lead days (`-1.0` avg delay, `0` late, `17` on-time/early)[cite: 3]
  * Supplier `3`: `17` orders, `5,100` units, `7.0` expected / `8.0` actual lead days (`+1.0` avg delay, `17` late, `0` on-time/early)[cite: 3]
  * Supplier `2`: `17` orders, `1,700` units, `10.0` expected / `13.0` actual lead days (`+3.0` avg delay, `17` late, `0` on-time/early)[cite: 3]
  * Supplier `1`: `17` orders, `8,500` units, `15.0` expected / `15.0` actual lead days (`0.0` avg delay, `0` late, `17` on-time/early)[cite: 3]

### Data-Quality & Governance Notes
* **Audit the `NaN` join gap:** `product_id = 5` shows `po_count = 17` yet `avg_supplier_delay_days = NaN`, and `on_time_or_early_orders` sums to `17` for Supplier `4` against `34` total orders—verify date formatting or `NULL` `delivery_variance_days` rows in `fact_purchase_orders` before relying on those averages[cite: 3].
* **Escalate chronic late suppliers:** Suppliers `2` and `3` logged `100%` late orders (`17` of `17` each), so pair reorder triggers with lead-time buffers or backup sourcing[cite: 3].

### Business & Economic Solution
* **Minimize Stockout Opportunity Cost (Reorder Triage):** With `56` of `70` SKUs below threshold, allocate working capital by ranking restocks on `est_gap_cost` (`960.0` each for the top `10` Packaging Carton Box SKUs—a **`9,600.0` immediate replenishment exposure** on just those 10 lines) rather than ordering evenly across all SKUs[cite: 3]. That protects revenue-generating inventory first without tying up excess cash.
* **Reprice Supplier Reliability Risk:** Suppliers `2` and `3` delivered **100% late** (`+3.0` days and `+1.0` day average delays across `17` orders each)[cite: 3]. In economic terms, chronic delay is an implicit surcharge paid through extra safety stock and potential stockouts. Shift marginal volume toward Supplier `4` (`-1.0` day early, `34,850` units) and Supplier `1` (`0.0` delay, `8,500` units), or enforce service-level penalties/discounts on Suppliers `2` and `3`[cite: 3].
* **Eliminate Information Asymmetry Before Contracting:** Because `avg_supplier_delay_days` returns `NaN` on `product_id = 5` and `17` of Supplier `4`'s `34` orders lack delivery variance counts, clean those missing delivery dates **before** renegotiating contracts—decisions based on partial ledgers risk penalizing or rewarding the wrong vendor[cite: 3].
### Data-Quality Audit & ETL Null Normalization (`kibo_analytics.ipynb`)

![Audit of stringified NULL delivery dates in fact_purchase_orders](docs/Screenshot%20(487)_2.png)
![Post-fix verification of true SQL NULLs and scored orders in fact_purchase_orders](docs/Screenshot%20(488).png)

Documents the root-cause audit of `delivery_variance_days` in `fact_purchase_orders` and the ETL fix in `kibo_analytics.sqlite` that normalizes stringified `'NULL'`/`'N/A'` values into true SQL `NULL`s[cite: 5, 6].

### What the Outputs Show
* **Pre-Fix Audit (`Screenshot (487)_2.png`):** Out of `85` orders, `51` `Delivered` and `17` `Delayed` orders had variance scores, while `17` `Processing` orders (all `product_id = 5`, Supplier `4`, ordered `2026-07-15`, expected `2026-07-20`) contained literal `'NULL'` text in `actual_delivery_date`—causing `missing_actual_date` to read `0` even though `delivery_variance_days` was `None`[cite: 5].
* **Post-Fix Verification (`Screenshot (488).png`):** After rebuilding `fact_purchase_orders` via `cleaned_orders` and `PRAGMA foreign_keys = ON`, `Processing` now registers `17` true SQL `NULL`s (`true_null_actual_date = 17`, `scored_orders = 0`), while `Delivered` (`51` scored) and `Delayed` (`17` scored) retain full variance coverage (`68` total scored orders)[cite: 6].

### Business & Economic Solution
* **Prevent False SLA & Scorecard Penalties:** Separating the `17` open `Processing` orders (`scored_orders = 0`) from the `68` completed/delayed orders stops Supplier `4` from being misread as having missing or failing delivery records on half its volume[cite: 5, 6].
* **Protect Working Capital on Critical SKUs:** Because all `17` open `Processing` lines sit on `product_id = 5` (Packaging Carton Box), procurement should track open-order aging alongside `stock_gap` so delayed replenishment triggers safety-stock buffers or secondary sourcing before stockouts hit revenue[cite: 5, 6].
* **Enforce Data-Contract Hygiene Before Renegotiation:** Normalizing sentinel strings (`'NULL'`, `'N/A'`, `''`) at ingestion eliminates silent `JULIANDAY()` gaps so vendor scorecards and contract incentives rest on auditable ledger states[cite: 5, 6].
### Refreshed SQL Views & Reconciled CSV Exports (`kibo_analytics.ipynb`)

![Refreshed reorder alerts and reconciled supplier scorecard in kibo_analytics.ipynb](docs/Screenshot%20(489).png)

Rebuilds `v_reorder_alerts` and `v_supplier_scorecard` in `kibo_analytics.sqlite` after `NULL` normalization and re-exports `reports/kibo_reorder_alerts.csv` (`56` rows) and `reports/kibo_supplier_scorecard.csv` (`4` rows) with explicit `open_processing_orders` and `scored_orders` visibility.

### What the Output Shows
* **Reorder Alerts (`reports/kibo_reorder_alerts.csv`):** All `56` low-stock SKUs remain ranked by `stock_gap` and `est_gap_cost`, with `product_id = 5` (Packaging Carton Box, Warehouse `1`, Supplier `4`) showing `stock_gap = -800`, `est_gap_cost = 960.0`, `po_count = 17`, `open_processing_orders = 17`, and `avg_supplier_delay_days = NaN` because all `17` orders are still in flight (SKUs `10`–`50` show `0` open orders and `NaN` delay).
* **Reconciled Supplier Scorecard (`reports/kibo_supplier_scorecard.csv`):**
  * **Supplier `4`:** `34` total orders = `17` `open_processing_orders` + `17` `scored_orders` (`34,850` units, `5.0` expected / `4.0` actual lead days, `-1.0` avg delay, `0` late, `17` on-time/early)
  * **Supplier `3`:** `17` total orders (`0` open, `17` scored, `5,100` units, `7.0` expected / `8.0` actual lead days, `+1.0` avg delay, `17` late, `0` on-time/early)
  * **Supplier `2`:** `17` total orders (`0` open, `17` scored, `1,700` units, `10.0` expected / `13.0` actual lead days, `+3.0` avg delay, `17` late, `0` on-time/early)
  * **Supplier `1`:** `17` total orders (`0` open, `17` scored, `8,500` units, `15.0` expected / `15.0` actual lead days, `0.0` avg delay, `0` late, `17` on-time/early)[cite: 5]

### Business & Economic Solution
* **Avoid Duplicate Working-Capital Commitments:** Separating `open_processing_orders` from `po_count` prevents buyers from cutting redundant purchase orders on `product_id = 5` while `17` replenishment lines are already in flight—yet the `-800` gap still warrants ETA tracking on those open orders before the `2026-07-20` expected window slips.
* **Preserve Contract Accountability:** Every supplier row now satisfies `total_orders = open_processing_orders + scored_orders` and `scored_orders = late_orders + on_time_or_early_orders`, giving procurement an auditable basis to reward Supplier `4` (`-1.0` day early) and Supplier `1` (`0.0` variance) while repricing or penalizing Suppliers `2` and `3` (`100%` late).
* **Surface True Unscored Risk in Triage:** Keeping `avg_supplier_delay_days` as `NaN` when zero orders are completed—rather than masking open pipelines as `0` days delay—prevents false confidence during inventory and economics reviews[cite: 5].
### Visual Summary: Reorder Triage & Supplier Reliability (`kibo_analytics.ipynb`)

![Two-panel summary of top low-stock SKUs by estimated gap cost and supplier average delivery delay](docs/kibo_supply_chain_summary.png)

Distills `v_reorder_alerts` and `v_supplier_scorecard` into an executive two-panel chart saved to `docs/kibo_supply_chain_summary.png` for quick capital-allocation and vendor-risk review[cite: 6].

### What the Chart Shows
* **Top Low-Stock SKUs by Estimated Gap Cost (Left Panel):** Eight `Industrial Ball Bearing` SKUs (`ID 1`, `ID 11`, `ID 16`, `ID 21`, `ID 26`, `ID 31`, `ID 36`, `ID 41`) top the replenishment exposure ranking at roughly `2,300` each in estimated gap cost—with zero `open POs` annotated on those top eight lines[cite: 6].
* **Supplier Scorecard — Avg Delivery Delay (Right Panel):**
  * **Supplier `2`:** `+3.0d` (`100% late`)
  * **Supplier `3`:** `+1.0d` (`100% late`)
  * **Supplier `1`:** `+0.0d` (`0% late`)
  * **Supplier `4`:** `-1.0d` (`0% late`)[cite: 6]

### Business & Economic Solution
* **Prioritize Unhedged High-Cost Shortages:** With eight `Industrial Ball Bearing` SKUs carrying the largest `est_gap_cost` (`~18,400` combined exposure across those top 8 lines) and no open PO callouts, working capital should be deployed to these critical SKUs before spreading orders thinly across lower-cost items[cite: 6].
* **Price Chronic Delay into Vendor Allocation:** Suppliers `2` (`+3.0d`, `100% late`) and `3` (`+1.0d`, `100% late`) impose a hidden lead-time tax that forces higher safety stock; shift marginal volume toward Suppliers `4` (`-1.0d`, `0% late`) and `1` (`0.0d`, `0% late`) or attach SLA delay penalties to late vendors[cite: 6].

### Minor Chart Polish Note
* In the right panel, the `-1.0d (0% late)` label for **Supplier `4`** overlaps the y-axis label text—expanding `ax2.set_xlim(-1.8, 3.8)` (or placing negative labels inside the green bar in white text) will keep it crisp before presenting to stakeholders[cite: 6].
### ML Step 2 Schema Audit: PPRA Parties Dataset (`machine_learning.ipynb`)

![Schema audit output for kenya_ppra_full.csv/full/parties.csv in machine_learning.ipynb](docs/Screenshot%20(501).png)

Runs the Step 2 inventory check in `machine_learning.ipynb` (Python `3.14.0`), which fell back to `kenya_ppra_full.csv\full\parties.csv` (**818,997** rows × **16** columns) because no `data/processed/county_budget_procurement.csv` file was present.

### What the Output Shows
* **Entity & Identifier Coverage:** Contains OCDS party records (`id`, `name`, `roles`, `main_ocid`, `main_id`, `address_region`, `address_locality`, `address_countryName`, `identifier_id`, `identifier_scheme`, `identifier_legalName`, and contact fields).
* **High Contact/Address Missingness:**
  * `contactPoint_telephone`: **87.09%** missing
  * `contactPoint_email`: **85.75%** missing
  * `address_postalCode`: **85.19%** missing
  * `address_streetAddress`: **84.68%** missing
* **Candidate Column Scan:** Detected `group_cols` (`id`, `main_ocid`, `main_id`, `identifier_id`, `identifier_scheme`, `identifier_legalName`), with `time_cols` (`[]`) and `target_cols` (`[]`) empty—confirming this table is a party directory rather than a budget-absorption panel[cite: 3].

### Procurement & Modeling Implications
* **Route to Screening & Entity Resolution, Not Absorption Regression:** Because `parties.csv` lacks fiscal dates and absorption targets, use `main_ocid` and `identifier_legalName` for grouped splits (`GroupKFold`), supplier/entity deduplication, and anomaly/screening features—while pointing `DATA_PATH` explicitly to the county budget/execution table for regression.
* **Treat Contact Fields as Sparse Signals:** Drop raw phone/email/street columns from dense linear models or encode them strictly as completeness indicators (`has_contact_email`, `has_address_region`) to capture disclosure risk in public procurement screening[cite: 3].
### ML Steps 3–4: Disclosure Features, Leakage-Safe Splits & Screening Baseline (`machine_learning.ipynb`)

![Step 3 disclosure features and GroupKFold output](docs/Screenshot%20(503).png)
![Step 4 Isolation Forest out-of-fold screening output](docs/Screenshot%20(502).png)

Extends `machine_learning.ipynb` (Python `3.14.0`) from the raw PPRA party audit (`818,997` rows × `16` columns) into disclosure-completeness engineering and a 5-fold `GroupKFold` screening comparison (`main_ocid` grouping to prevent same-tender leakage), while locating the candidate fiscal panel `data\eda\eda_national_county_fiscal_summary.csv` for the upcoming regression track.

### What the Outputs Show
* **Step 3 — Disclosure Features & Split Balance**
  * Computed binary completeness flags (`has_email`, `has_phone`, `has_address`, `has_identifier`) and `disclosure_score` (mean **1.102** across all `818,997` party rows)
  * Balanced 5-fold `GroupKFold` validation sizes: `[163800, 163800, 163799, 163799, 163799]`
  * Discovered the budget/panel candidate `data\eda\eda_national_county_fiscal_summary.csv`
* **Step 4 — Transparent Rule vs. Out-of-Fold `IsolationForest` (42.2s)**
  * Balanced out-of-fold scoring across all 5 folds (`163,800`, `163,800`, `163,799`, `163,799`, `163,799` rows)
  * Rule flag rate (`disclosure_score <= 1`): **84.67%** (`693,469` rows)
  * Top-quantile `IsolationForest` flag rate: **15.33%** (`125,528` rows), with **0.00%** overlap against the rule alert (`rule_flag=1, iso_flag=0`: `693,469`; `rule_flag=0, iso_flag=1`: `125,528`)[cite: 2, 3]

### Procurement & Modeling Implications
* **Why Overlap Is 0.00%:** Because `84.67%` of party records are low-disclosure (`rule_flag=1`), the majority class forms the dense core while the minority high-disclosure records (`rule_flag=0`) sit in sparser corners—so `IsolationForest` treats rare completeness as the top anomaly tail rather than agreeing with an opacity rule[cite: 2, 3].
* **Next Modeling Routing:** Point the regression track directly at `data\eda\eda_national_county_fiscal_summary.csv`, and add `LOF` plus precision/recall-style alert diagnostics on a grouped entity/county table before finalizing the model card[cite: 3].