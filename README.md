# Supply Chain & Inventory Analytics

## Project Overview

This project focuses on analyzing supply chain and inventory operations to identify inefficiencies, improve inventory management, and support data-driven business decisions.

The analysis examines inventory levels, product demand, stockouts, overstocking, supplier performance, warehouse efficiency, and order fulfillment.

The central business question is:

**How can a company maintain optimal inventory levels while reducing stockouts, excess inventory, and fulfillment delays?**

The project uses Python and data analytics techniques to transform operational datasets into meaningful insights and practical recommendations.

## Project Scope

The analysis covers:

- 520 products
- 55 suppliers
- 8 warehouses
- 26 months of operational data (March 2024 – April 2026)
- Approximately 38,500 inventory snapshots
- Approximately 10,500 orders
- Approximately 9,500 shipments

## Project Objectives

- Evaluate overall inventory performance.
- Identify products and categories with frequent stockouts.
- Detect overstocked and slow-moving products.
- Analyze product demand and demand variability.
- Evaluate inventory turnover and Days Inventory Outstanding (DIO).
- Assess safety stock and reorder requirements.
- Measure supplier reliability and delivery performance.
- Compare warehouse efficiency and capacity utilization.
- Analyze order fulfillment and delivery delays.
- Classify products using ABC analysis.
- Develop actionable recommendations for inventory optimization.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Version Control | Git and GitHub |
| Reporting | Excel, Power BI |

## Project Workflow

### 1. Data Preparation

The analysis uses cleaned datasets generated in the previous data-cleaning notebook.

The datasets cover:

- Products
- Suppliers
- Warehouses
- Inventory
- Orders
- Shipments

### 2. Data Integration and Feature Engineering

Merged inventory, product, warehouse, supplier, order, and shipment information to create analysis-ready datasets.

Created additional features, including:

- Inventory Value
- Stockout Indicator
- Overstock Indicator
- Reorder Requirement Indicator
- Monthly Reporting Period
- Actual Supplier Lead Time
- Delivery Delay
- Order Month

### 3. Inventory KPI Analysis

Calculated key performance indicators to evaluate operational efficiency.

| KPI | Purpose |
|---|---|
| Inventory Turnover | Measures how efficiently inventory is sold and replenished. |
| Days Inventory Outstanding (DIO) | Estimates how long inventory remains in stock. |
| Stockout Rate | Measures the frequency of zero-stock inventory snapshots. |
| Fill Rate | Measures the percentage of orders successfully delivered. |
| Backorder Rate | Measures the percentage of orders awaiting fulfillment. |
| On-Time Delivery Rate | Evaluates supplier delivery reliability. |
| Average Lead Time | Measures the average time between shipment and delivery. |
| Total Inventory Value | Measures the financial value of inventory. |

### 4. Demand Analysis

- Examined monthly demand trends.
- Identified the highest-demand products.
- Evaluated demand variability.
- Classified products according to demand patterns.

### 5. Stockout Analysis

- Identified products with zero available stock.
- Compared stockout rates across categories.
- Evaluated stockout patterns across warehouses.
- Investigated the relationship between demand and replenishment.

### 6. Overstock Analysis

- Identified products with excessive inventory.
- Evaluated excess inventory value.
- Examined slow-moving products.
- Highlighted opportunities to reduce unnecessary inventory costs.

### 7. Safety Stock and Reorder Analysis

- Evaluated existing safety stock levels.
- Compared current safety stock with estimated requirements.
- Identified products requiring additional safety stock.
- Flagged products below their reorder levels.

### 8. Supplier Performance Analysis

Evaluated supplier performance using:

- Total shipments.
- On-time delivery rate.
- Average actual lead time.
- Average delivery delay.
- Supplier region and rating.

Identified high-performing and underperforming suppliers to support supplier evaluation and renegotiation decisions.

### 9. Warehouse Performance Analysis

Compared warehouses based on:

- Total orders.
- Fill rate.
- Backorder rate.
- Stockout rate.
- Storage capacity.
- Capacity utilization.

### 10. Fulfillment Analysis

Analyzed order-to-delivery time and monthly fulfillment performance to identify operational delays and fulfillment risks.

### 11. ABC Inventory Analysis

Applied ABC analysis using annual consumption value:

- **Class A:** Products responsible for approximately the first 80% of cumulative consumption value.
- **Class B:** Products contributing to the next 15%.
- **Class C:** Products contributing to the remaining 5%.

This classification helps prioritize inventory control according to product importance and financial value.

### 12. Time-Series Analysis

Examined monthly stockout events and supplier on-time delivery rates across the 26-month analysis period to identify operational trends.

## Key Business Findings

The analysis identified several important operational patterns:

1. **Stockouts are concentrated among fast-moving products.** A mid-to-high-teens percentage of product/warehouse/month inventory snapshots show zero stock. Replenishment timing and reorder frequency are important areas for improvement.

2. **Overstocking ties up working capital.** Several slow-moving products hold excessive inventory compared with their reorder levels, creating opportunities to reduce unnecessary holding costs.

3. **Supplier reliability varies considerably.** On-time delivery performance ranges approximately from 50% to 90% among suppliers with sufficient shipment volume. Actual versus stated lead-time differences provide a useful basis for supplier evaluation.

4. **Warehouse capacity is not the primary constraint.** All warehouses operate below their stated capacity, suggesting that stockout problems are more closely related to replenishment timing and reorder-point sizing.

5. **Inventory value is concentrated in a smaller group of products.** ABC analysis indicates that approximately the top fifth of the product catalog accounts for the majority of consumption value.

6. **Operational issues are structural.** Stockout events and supplier delivery performance do not show strong upward or downward trends across the analyzed period.

## Business Recommendations

Based on the analysis:

- Increase review frequency for high-demand and Class A products.
- Reassess reorder points and safety stock levels.
- Reduce excess inventory for slow-moving products.
- Prioritize supplier negotiations using actual delivery performance.
- Monitor supplier lead-time deviations.
- Improve replenishment planning for products with recurring stockouts.
- Apply different inventory management strategies to ABC product categories.
- Optimize existing warehouse resources before investing in additional capacity.

## Repository Structure

```text
Supply-Chain-Analytics/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_supply_chain_data_cleaning.ipynb
│   └── 02_supply_chain_analysis.ipynb
│
├── images/
│
├── reports/
│
├── README.md
└── requirements.txt
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Supply-Chain-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Prepare the Datasets

Run the data-cleaning notebook first:

```text
01_supply_chain_data_cleaning.ipynb
```

It should generate the cleaned datasets in:

```text
data/processed/
```

The analysis notebook expects these files:

- suppliers_clean.csv
- warehouses_clean.csv
- products_clean.csv
- inventory_clean.csv
- orders_clean.csv
- shipments_clean.csv

### 5. Run the Analysis

Open the second notebook:

```text
02_supply_chain_analysis.ipynb
```

Execute the notebook cells in order to reproduce the analysis and visualizations.

**Note:** The analysis notebook also exports KPI, ABC, supplier performance, and warehouse performance summary tables to `data/processed/`.

## Limitations

- The analysis depends on the quality and completeness of the supplied operational datasets.
- Safety stock calculations use a statistical heuristic rather than a complete inventory optimization model.
- Correlation and observed relationships do not establish causation.
- Estimated inventory costs and operational impacts should be validated against actual business records before implementation.

## Future Improvements

- Develop an interactive Power BI supply chain dashboard.
- Implement demand forecasting models.
- Build automated inventory replenishment recommendations.
- Develop supplier risk scoring.
- Introduce predictive stockout detection.
- Optimize safety stock using supplier-specific lead-time variability.
- Build an end-to-end supply chain analytics application.

## Author

**Muhammad Naveed Ahmad**

Data Analyst | Data Scientist | Aspiring AI Engineer

BS Mathematics with Data Science

---

This project demonstrates practical skills in data cleaning, data integration, feature engineering, exploratory data analysis, KPI development, statistical analysis, data visualization, and business problem-solving using Python.
