# Retail Discount & Profit Leakage Analysis

An end-to-end exploratory data analysis and interactive Excel dashboard uncovering how aggressive discounting drives profit erosion across 9,944 retail orders in the Superstore dataset.

![Superstore Retail Discount & Profit Leakage Dashboard](excel_dashboard.png)

## Executive Summary
While overall revenue reached **$2,294,599.38** with **$286,097.56** in net profit (**12.47%** profit margin), deep discounting caused **-$156,025.85 in profit leakage** across **1,930 loss-making orders** (19% of total order volume).

| Metric | Value |
| :--- | :--- |
| **Total Sales** | $2,294,599.38 |
| **Total Profit** | $286,097.56 |
| **Overall Profit Margin** | 12.47% |
| **Loss Order Leakage** | -$156,025.85 (1,930 orders) |
| **Healthy Margin Orders** | 5,857 orders (59%) |
| **Low Margin Orders** | 2,157 orders (22%) |

## Feature Engineering & EDA Methodology (`samplestore.ipynb`)
Before building the Excel dashboard, the raw 9,994-row dataset was cleaned (dropping `postal_code` and removing 50 duplicate rows to retain **9,944 unique orders**) and enriched in Python:
* **3 Custom Engineered Columns:**
  * `profit_margin`: Order-level percentage profitability calculated as `(profit / sales) * 100`.
  * `discount_slab`: Binned discount tiers using `pd.cut` into `No Discount` (0%), `Low` (0–20%), `Medium` (20–40%), and `High` (40–80%).
  * `margin_category`: Categorized order health using `pd.cut` into `Loss` (<= 0%), `Low Margin` (0–20%), and `Healthy Margin` (> 20%).
* **3 Multi-Dimensional EDA Summary Tables (`Pandas groupby`):**
  1. **Discount Slab Breakdown:** Aggregated total sales, mean profit, and mean profit margin across the four discount slabs to pinpoint the 20% profitability cliff.
  2. **Customer Segment Performance:** Evaluated sales, profit, and mean margin across `Consumer` ($1.16M sales, 11.11% margin), `Corporate` ($706.0K sales, 12.07% margin), and `Home Office` ($429.2K sales, 14.22% margin).
  3. **State-Level Profit & Discount Impact:** Ranked all 49 states by net profit and average discount rate to isolate high-discount loss centers.

## Key Findings
* **The 20% Discount Cliff:** Orders with no discount average **+33.96%** profit margin and low discounts (up to 20%) hold **+17.41%**, but margins flip negative to **-16.71%** in the Medium slab and collapse to **-108.76%** in the High discount slab.
* **Discounts Erode Margin Without Lifting Volume:** Correlation analysis shows a **-0.86** relationship between `discount` and `profit_margin`, alongside a **-0.03** correlation with `sales`, confirming that steep discounts sacrifice margin without driving higher order revenue.
* **Sub-Category Profit Concentration:** **Copiers** ($55,618), **Phones** ($44,493), and **Accessories** ($41,921) generate the bulk of company profit, while **Tables** (-$17,725), **Bookcases** (-$3,399), and **Supplies** (-$1,189) operate at a net loss.
* **State & Regional Discount Drag:** **California** ($76,216) and **New York** ($74,006) lead profit with low average discounts (5.5%–7.3%), whereas **Texas** (-$25,753) and **Illinois** (-$12,593) suffer heavy losses from 37%–39% average discounting—dragging the **Central** region below the **South** in net profit despite higher sales ($501K vs. $392K).

## Visual Analysis
| Discount Slab Margin Impact | Sub-Category Profit Ladder |
| :---: | :---: |
| ![Discount Slab Margin](discount_slab_margin.png) | ![Sub-Category Profit](sub_category_profit.png) |

### Feature Correlation Matrix
![Correlation Heatmap](correlation_heatmap.png)

## Business Recommendations
1. **Cap Routine Discounts at 20%:** Require manager sign-off for any discount above 20%, particularly in Furniture (`Tables` and `Bookcases`), to prevent guaranteed unit-level losses.
2. **Audit High-Discount States & Central Region Promotions:** Tighten promotional guardrails in Texas and Illinois and shift Central region sales incentives from flat percentage discounts toward bundled cross-sells with high-margin Technology accessories.
3. **Reprice or Rationalize Loss-Leader SKUs:** Renegotiate supplier costs or adjust minimum order quantities on `Tables` and `Supplies` to stem recurring order leakage.

## Tech Stack & Repository Structure
* **Python (`samplestore.ipynb`):** Data cleaning, duplicate removal, custom feature engineering (`profit_margin`, `discount_slab`, `margin_category`), `groupby` EDA tables, and statistical visualizations using `pandas`, `matplotlib`, and `seaborn`.
* **Microsoft Excel (`clean_superstore.xlsx`):** Multi-tab architecture (`clean_superstore`, `pivot_analysis`, `dashboard`) featuring 6 Pivot Tables, calculated margin fields, dynamic KPI cards, and interactive Slicers (`Category`, `Region`, `Segment`).
* **Datasets (`sample_superstore.csv`, `clean_superstore.csv`):** Raw (9,994 rows) and deduplicated (9,944 rows) retail order records.

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/builtbyaryan/Retail-Discount-Profit-Leakage.git](https://github.com/builtbyaryan/Retail-Discount-Profit-Leakage.git)
