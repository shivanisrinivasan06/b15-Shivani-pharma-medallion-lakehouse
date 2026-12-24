# BioVanguard Pharma: Commercial Rx & HCP Lakehouse

An end-to-end Medallion Architecture on Databricks that turns raw pharma CSV feeds into governed, analytics-ready data for prescription sales, prescriber engagement, and data quality.

`Databricks Free Edition · Unity Catalog · Delta Lake · PySpark · AI/BI Dashboard · Genie`

## Business problem

Prescriber, drug, and prescription feeds arrive as disconnected CSV files containing duplicates, mixed date formats, invalid emails, currency symbols, negative-quantity anomalies, and unidentified prescribers. This leads to unreliable revenue reporting, missed follow-ups, and no audit trail. This project provides a single, traceable source for commercial reporting.

## Architecture

| Layer | Objects | Purpose |
| :--- | :--- | :--- |
| **Bronze** | `brz_hcp_master`, `brz_drug_catalog`, `brz_rx_transactions` | Raw text values with source file and ingestion timestamp (`_source_file`, `_ingestion_ts`) |
| **Silver** | `slv_hcp_master`, `slv_drug_catalog`, `slv_rx_transactions`, `slv_rx_quarantine` | Typed, standardized, and deduplicated data; negative/NULL quantities isolated |
| **Gold** | `gld_dim_hcp`, `gld_dim_drug`, `gld_fact_rx_sales`, `vw_commercial_rx_analytics` | Star schema reporting model (2 Dimensions + 1 Fact Table) and semantic BI view |
| **Audit** | `etl_control_table` | High-watermark tracking for incremental loads |

## Repository structure

    b15-shivani-pharma-medallion-lakehouse/
    ├── 01_bronze_ingestion.ipynb
    ├── 02_silver_cleansing.ipynb
    ├── 03_gold_modeling.ipynb
    ├── B15_Shivani_Pharma_Medallion_Doc_v1.0.docx
    ├── B15_Shivani_Evidence_Catalog.png
    ├── B15_Shivani_Evidence_Dashboard.png
    └── B15_Shivani_Evidence_Genie.png

## Getting started

1. Import the three notebooks (`01_bronze_ingestion`, `02_silver_cleansing`, `03_gold_modeling`) into a Databricks workspace.
2. Ensure the Unity Catalog `biovanguard_pharma` and schemas (`source_data`, `bronze`, `silver`, `gold`) are created, with the `raw` volume under `source_data`.
3. Upload the five source CSV files (`raw_drug_catalog.csv`, `raw_hcp_master_day1.csv`, `raw_hcp_master_day2.csv`, `raw_rx_transactions_day1.csv`, `raw_rx_transactions_day2.csv`) to `/Volumes/biovanguard_pharma/source_data/raw`.
4. Run `01_bronze_ingestion` to load Day 1 (`overwrite`) and Day 2 (`append`) raw files into Bronze (**58** raw Rx rows).
5. Run `02_silver_cleansing` to deduplicate, standardize, validate emails/dates, and isolate anomalies into `slv_rx_quarantine` (**52** valid rows, **3** quarantined, **3** duplicates removed).
6. Run `03_gold_modeling` to build `gld_dim_drug`, `gld_dim_hcp` (SCD Type 2), `gld_fact_rx_sales`, and `vw_commercial_rx_analytics`.

*Source CSV data is not included in this repository.*

## Key design decisions

- **Incremental processing:** High-watermarks stored in `etl_control_table` track processed timestamps so reruns process only new or updated records.
- **History (SCD Type 2):** Tracks changes to prescriber territory, tier, specialty, and city using surrogate keys (`hcp_sk`), `effective_start_date`, `effective_end_date`, and `is_active`. Point-in-time joins (`rx_date BETWEEN effective_start_date AND effective_end_date`) attribute each sale to the prescriber record valid on its date.
- **Returns & anomalies:** Negative or NULL quantities (such as `RX-5015`) are quarantined in `slv_rx_quarantine` rather than converted with `ABS()`, preserving accurate revenue reporting.
- **Unidentified prescribers:** Orphan references (such as `HCP-999`) are mapped to a seeded `UNKNOWN` surrogate record (`hcp_sk = 1`, `territory_code = 'UNASSIGNED'`) so revenue is not dropped by inner joins.
- **Deduplication:** Prescriptions keep the latest record per `rx_id` using `row_number()` window partitioning ordered by `created_ts`.
- **Standardization:** Strips currency symbols (`$` and `,`), normalizes casing and whitespace, handles mixed date formats, and validates emails with regex (`is_email_valid`).

## Business metrics

| Metric | Definition |
| :--- | :--- |
| **Gross sales** | `trx_qty × unit_wac_price` |
| **Expected rebate** | `gross_sales_amt × (rebate_pct / 100)` |
| **Net sales** | `gross_sales_amt − expected_rebate_amt − discount_amt` |
| **NRx share %** | `(nrx_qty ÷ trx_qty) × 100` |

## Results

Figures after both loads (1 to 9 December 2026) from `vw_commercial_rx_analytics`:

| Total Net Sales | Total TRx | Avg NRx Share % | Orphan Rx Count |
| :---: | :---: | :---: | :---: |
| **$797,288** | **1,387** | **32.4%** | **3** (`UNASSIGNED`) |

- **Bronze → Silver reconciliation:** 58 raw Bronze rows → 52 valid transactions, 3 quarantined anomalies, 3 duplicates removed.
- **Therapeutic areas:** Oncology and Immunology led net sales revenue.
- **Revenue bands:** Medium-band prescriptions (`$10K–$25K`) generated the largest share of revenue (`$420,989` across `27 Rx`), ahead of High (`$233,432`, `8 Rx`) and Low (`$142,866`, `17 Rx`).
- **Top prescriber:** Dr. Aravind Nair led the Top 10 HCPs by Net Sales at approximately **`$79.8K`**.

## Analytics

- **Dashboard:** Published **BioVanguard Commercial Rx Analytics** AI/BI Dashboard with KPI counters, Net Sales by Territory (grouped by tier), Daily Net Sales Trend, Net Sales by Therapeutic Area & Brand, Revenue Band Breakdown, and global filters.
- **Genie:** Natural-language analytics integrated with the dashboard, generating SQL and visuals such as the **Top 10 HCPs by Net Sales** bar chart.

## Author

**Shivani** · Data Engineering, Agilisium Batch 15
