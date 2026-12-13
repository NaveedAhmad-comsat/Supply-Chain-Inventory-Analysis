# Supply Chain & Inventory Analytics

A complete, end-to-end supply chain and inventory analytics portfolio project — built as if for
a real retail/e-commerce operator managing products, suppliers, warehouses, inventory, orders,
and shipments. Covers database design, SQL analysis, Python EDA, Excel reporting, and a
Power BI executive dashboard.

## Project Overview

Management needs a single, evidence-based view of where inventory is misallocated, which
suppliers are unreliable, and where fulfillment breaks down — without guessing at the cause.
This project builds that view from raw transactional data through to an executive dashboard,
using the same central question throughout:

> **How can the company maintain the right inventory levels while reducing stockouts, excess
> inventory, and fulfillment delays?**

## Business Problem

Across 8 distribution centers, 520 SKUs, and 55 suppliers, the business was seeing a mix of
stockouts on popular products, excess inventory tying up capital on slow movers, and
inconsistent supplier delivery performance — but no consolidated way to see which was driving
which. This project audits 26 months of operational data to answer:

- Which products are frequently out of stock, and which are overstocked?
- Which suppliers perform best, and which have unreliable lead times?
- Which warehouses have inventory or fulfillment problems?
- What products require reordering right now, and at what quantity?
- Where should management focus first?

## Objectives

1. Design and populate a normalized MySQL database from realistic, relationally consistent data.
2. Audit and clean the data, documenting every issue found and every fix applied.
3. Calculate standard inventory and supply-chain KPIs and validate they are computed correctly.
4. Analyze demand, stockouts, overstocking, supplier performance, and warehouse performance.
5. Deliver the findings as SQL queries, a Python analysis notebook, an Excel workbook, and a
   Power BI dashboard spec — each answering the same business questions from a different angle.

## Dataset

Synthetically generated with realistic, relationally consistent demand → inventory → orders →
shipments logic (`data/raw/generate_data.py`), rather than independent random values.

| Entity | Volume |
|---|---|
| Suppliers | 55 |
| Warehouses | 8 |
| Products | 520 |
| Inventory snapshots | ~38,500 (monthly, per product/warehouse) |
| Orders | 10,500 |
| Shipments | ~9,500 |
| Time span | March 2024 – April 2026 (26 months) |

The raw data intentionally carries ~2-3% data-quality noise (inconsistent casing, sign errors,
missing values, duplicate records) to mirror a real production export. See
[`data/data_dictionary/data_dictionary.md`](data/data_dictionary/data_dictionary.md) for the
full field-by-field dictionary and the complete list of known issues.

## Database Schema

Normalized relational schema, `suppliers → products → inventory → orders → shipments`, with
warehouses connecting to inventory, orders, and shipments:

```
suppliers ──< products ──< inventory >── warehouses
                  │                          │
                  └──────< orders >──────────┘
                              │
                              └──< shipments >── suppliers, warehouses
```

Full DDL: [`mysql/02_create_tables.sql`](mysql/02_create_tables.sql).

## ERD

![Entity Relationship Diagram](images/erd_diagram.png)

## Tools

Python (Pandas, NumPy, Matplotlib, Seaborn) · MySQL 8+ · Power BI (DAX) · Excel (openpyxl,
formulas, conditional formatting) · Jupyter Notebooks

## Data Cleaning

Performed in [`notebooks/01_supply_chain_data_cleaning.ipynb`](notebooks/01_supply_chain_data_cleaning.ipynb)
and mirrored at the SQL layer in [`mysql/03_insert_data.sql`](mysql/03_insert_data.sql) so both
analytical layers agree:

- Standardized inconsistent text (category, region, order/shipping status casing)
- Corrected sign errors in `unit_cost` and order `quantity`
- Recovered missing `sold_quantity` values exactly from the stock-flow identity
  (`opening + received − sold = closing`), rather than a statistical estimate
- Imputed missing `expected_delivery_date` from each supplier's median transit time
- Removed duplicate business records (same data, different surrogate key)
- Retained every genuine outlier (long lead times, real stockouts, real backorders) — these are
  business signal, not defects

## Inventory KPIs

| KPI | Definition | Result |
|---|---|---|
| Total Inventory Value | Closing stock × unit cost, latest month | **$26,459,242** |
| Inventory Turnover (annualized) | Trailing-12mo COGS / avg. monthly inventory value | **12.57x** |
| Days Inventory Outstanding | 365 / Inventory Turnover | **29.0 days** |
| Stockout Rate | Zero-stock snapshots / total snapshots | **18.56%** |
| Fill Rate | Delivered orders / total orders | **62.27%** |
| Backorder Rate | Backordered orders / total orders | **10.68%** |
| On-Time Delivery Rate | On-time shipments / completed shipments | **79.90%** |
| Average Lead Time | Mean actual days, shipment → delivery | **7.1 days** |

*(17.55% of orders were still "Shipped"/in-transit at the data cutoff and are excluded from Fill
Rate's denominator of completed outcomes; they are not fulfillment failures.)*

## SQL Analysis

[`mysql/05_analysis_queries.sql`](mysql/05_analysis_queries.sql) contains 33 validated queries
across 8 sections (high-level KPIs, demand, stockouts, supplier performance, warehouse
performance, time-series trends, order/backorder analysis, and ABC/turnover), using JOINs,
CTEs, window functions (`RANK`, running `SUM() OVER`), `CASE`, `HAVING`, and MySQL 8 date
functions. All queries were executed and validated end-to-end against a live MySQL 8.0 instance
with zero errors. Five reusable views are defined in
[`mysql/04_views.sql`](mysql/04_views.sql).

## Python Analysis

[`notebooks/02_supply_chain_analysis.ipynb`](notebooks/02_supply_chain_analysis.ipynb) walks
through the full analysis end to end: KPI calculation, demand analysis, stockout/overstock
analysis, reorder point and safety stock review, supplier and warehouse performance, fulfillment
analysis, ABC classification, and time-series trends — with every chart tied to a specific
business question and every finding backed by the numbers that produced it (no narrative not
supported by the data).

## ABC Analysis

Products classified by annual consumption value (units sold × unit cost):

| Class | Products | % of Products | % of Consumption Value |
|---|---|---|---|
| A | 194 | 37.3% | **79.9%** |
| B | 140 | 26.9% | 15.1% |
| C | 186 | 35.8% | 5.0% |

**Implication:** inventory control effort should be weighted heavily toward Class A — tighter
review cadence and higher safety-stock investment — while Class C can tolerate looser, less
frequent review since the cost of an occasional stockout there is low relative to the carrying
cost of tight control.

## Supplier Analysis

Among suppliers with sufficient shipment volume to be statistically meaningful (20+ shipments),
on-time delivery rate ranges from **64.3%** (Global Supply Co., avg. 9.3-day lead time) to
**91.8%** (Nova Goods, avg. 6.9-day lead time) — a gap large enough to matter for renegotiation
or dual-sourcing decisions on the products these suppliers feed. Full scorecard in
`excel/supply_chain_analysis.xlsx` (Supplier Analysis tab) and `mysql/05_analysis_queries.sql`
(Q16–Q20).

## Warehouse Analysis

Stockout rate is highest at **DC-MO07** (19.8%) and **DC-WE05** (19.4%), both also showing the
lowest fill rates among the 8 distribution centers. Every warehouse operates well below its
stated capacity, so **capacity is not the constraint** — the fix is reorder-point sizing and
replenishment timing at the affected warehouses, not additional storage space.

## Power BI Dashboard

A `.pbix` binary can't be produced outside Power BI Desktop, so
[`powerbi/POWER_BI_GUIDE.md`](powerbi/POWER_BI_GUIDE.md) documents the complete data model,
table relationships, every DAX measure, and the page-by-page visual layout needed to reproduce
the dashboard exactly — Executive Overview, Inventory, Supplier Performance, and Warehouse &
Fulfillment pages, each with the intended filters and visuals.

## Key Findings

1. **Stockouts are concentrated, not systemic** — an 18.56% overall stockout rate is driven
   disproportionately by fast-moving products whose replenishment doesn't keep pace with a
   once-a-month review cycle, not by uniform under-stocking across the catalog.
2. **A meaningful share of inventory value sits in overstocked, slow-moving products**, tying up
   working capital without a matching sales benefit.
3. **Supplier reliability varies widely** (64%–92% on-time among high-volume suppliers) —
   the gap between *stated* and *actual* lead time is a better renegotiation signal than
   region or distance alone.
4. **Warehouse capacity is not the constraint** on stockouts; every DC runs well under capacity.
5. **Classic ABC concentration**: 37% of products (Class A) drive 80% of consumption value and
   warrant materially tighter inventory control than the long tail.
6. **No deterioration trend** — stockout and delivery performance are flat across the full
   26-month window, meaning the issues are structural and fixable, not a recent, temporary blip.

## Recommendations

1. **Move Class A / fast-moving products to a shorter review cycle** (bi-weekly instead of
   monthly) so replenishment keeps pace with demand between reviews — directly targets the
   concentrated stockout finding.
2. **Right-size or liquidate the top 15–20 overstocked SKUs** identified in the Inventory
   Analysis tab; several are carrying 3x+ their reorder level with no corresponding demand.
3. **Renegotiate or dual-source with the bottom-quartile suppliers by on-time rate**
   (e.g. Global Supply Co.), prioritized by actual-vs-stated lead time gap over raw distance.
4. **Re-derive safety stock for the ~10 products flagged as statistically under-protected**
   in the notebook's safety-stock review (Section 12), using observed demand variability
   rather than the original static assumption.
5. **Reallocate stock between DC-MO07/DC-WE05 (high stockout) and lower-stockout warehouses**
   before requesting additional capacity — capacity utilization data shows room exists elsewhere.
6. **Formalize the reorder-point below-threshold report** (already built into the Inventory
   Analysis SQL view and Excel tab) as a standing weekly operational report.
7. **Track fulfillment lag by warehouse monthly**, not just overall, since the fulfillment
   problem is concentrated at specific DCs rather than spread evenly.

Every recommendation above is traceable to a specific query, notebook section, or workbook tab
in this repository — none is asserted without the supporting number next to it.

## Project Structure

```
supply-chain-inventory-analytics/
├── data/
│   ├── raw/                  # generated source data + generator script
│   ├── processed/            # cleaned data + summary tables
│   └── data_dictionary/      # field dictionary + ERD generator
├── mysql/                    # 01-06: database, tables, load, views, queries, indexes
├── notebooks/                # 01: cleaning, 02: full analysis
├── powerbi/                  # data model, DAX, dashboard reproduction guide
├── excel/                    # 9-sheet workbook (formulas, conditional formatting, charts)
├── reports/                  # exported PDF summary
├── images/                   # ERD + all analysis charts
├── README.md
├── requirements.txt
└── .gitignore
```

## Skills Demonstrated

Relational database design & normalization · MySQL (joins, CTEs, window functions, views,
indexing) · Python data cleaning & EDA (Pandas, NumPy) · Statistical/business KPI definition ·
Data visualization (Matplotlib, Seaborn) · ABC & reorder-point inventory modeling · Supplier &
warehouse performance analysis · Excel (formulas, conditional formatting, native charts) ·
Power BI data modeling & DAX · Evidence-based business communication
