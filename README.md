# Meridian Supply Co. — Commercial Profitability & Discount Audit

An interactive **Tableau** executive dashboard and **Situation–Complication–Resolution (SCR)** business audit evaluating four years of commercial B2B order data (January 2023 – December 2026) across **9,994 US orders** and **17 product sub-categories**.

**Tools:** Tableau Desktop, Tableau Public · **Skills:** calculated fields, dashboard design, KPI analysis, data storytelling (SCR)

**[Explore the Live Interactive Dashboard on Tableau Public →](https://public.tableau.com/app/profile/amal.aravind/viz/Meridian_Executive_Audit/MeridianExecutiveDashboard)**

![Meridian Executive Audit Dashboard](images/dashboard_preview.png)

---

## Executive Summary (SCR Framework)

* **Situation:** Across four US territories (**Central, East, South, and West**), Meridian Supply Co. generated **$2,297,200.86** in total sales and **$286,397.02** in net profit (**12.5% profit ratio**), growing annual sales by **+51%** from $484,248 (2023) to $733,215 (2026).
* **Complication:** Margin growth has stalled, driven largely by aggressive discounting (**15.6% average discount**). Orders discounted above 20% (**1,393 Heavy Discount orders**) generated **$362,770.15** in sales but lost **-$135,376.06** (**-37.3% profit ratio**), erasing **32.1%** of the profit earned across all other orders.
* **Resolution:** Implementing a hard **20% company-wide discount cap**, enforcing a **below-cost margin floor** on Furniture (**Tables** and **Bookcases**), and establishing a **20% state-level average discount ceiling** is projected to recover **+$135.4K to +$178.6K** in profit over a four-year window (about $34K–$45K per year) and lift the enterprise profit ratio from **12.5% to 18.4%–21.8%**.

---

## Headline KPIs & Discount Tier Breakdown

| Discount Tier | Distinct Orders | Total Sales | Total Profit | Profit Ratio |
| :--- | :---: | :---: | :---: | :---: |
| **No Discount (0%)** | 4,798 | $1,087,908.47 | $320,987.60 | 29.5% |
| **Standard Discount (1% to 20%)** | 3,803 | $846,522.24 | $100,785.47 | 11.9% |
| **Heavy Discount (Above 20%)** | 1,393 | $362,770.15 | -$135,376.06 | -37.3% |
| **Grand Total (US Orders)** | **9,994** | **$2,297,200.86** | **$286,397.02** | **12.5%** |

---

## Key Analytical Findings

### 1. Product Portfolio & Pricing Audit
* **Loss-Making Sub-Categories (3 of 17):** **Tables** ($206,965.53 sales; **-$17,725.48** profit; **-8.6%** ratio at 26.1% avg. discount), **Bookcases** ($114,880.00 sales; **-$3,472.56** profit; **-3.0%** ratio at 21.1% avg. discount), and **Supplies** ($46,673.54 sales; **-$1,189.10** profit; **-2.5%** ratio) combine for **-$22,387.14** in losses.
* **Discount–Margin Correlation:** Across all 17 sub-categories, the correlation between average discount and profit ratio is **-0.52**, with all four Furniture lines falling below the 18.4% sub-category average margin.
* **High-Margin Anchors:** **Copiers** represent only 6.5% of sales ($149,528) but contribute **19.4% of total profit** ($55,617.82; 37.2% profit ratio).

### 2. Geographic & Seasonal Diagnostics
* **State-Level Divergence (`r = -0.96`):** Every one of the **10 loss-making states** (combined **-$98,246.74** loss) averages **28.4% to 39.0% discount**, led by **Texas** (**-$25,729.36** at 37.0% avg. discount), **Ohio** (**-$16,971.38** at 32.5%), and **Pennsylvania** (**-$15,559.96** at 32.9%). Conversely, top profit states **California** ($76,381.39), **New York** ($74,038.55), and **Washington** ($33,402.65) keep average discounts between **5.5% and 7.3%**.
* **Seasonality & Year-End Margin Compression:** Q4 consistently drives **37.1%–38.8%** of annual sales, but Q4 margins compress most visibly in **Q4 2026**, where the highest quarterly sales ($280,054) yielded only a **9.8% profit ratio** compared to **14.6%** across Q1–Q3 2026, most likely due to heavier promotional discounting (monthly discount was not tracked). Only two months in 48 posted net losses: **July 2023 (-$841.48)** and **January 2024 (-$3,281.01)**.

---

## Strategic Action Plan & Projected Profit Uplift

| Policy Scenario | Operational Rule | Projected 4-Year Profit | Net Uplift | Profit Ratio |
| :--- | :--- | :---: | :---: | :---: |
| **Baseline (Current)** | Uncapped discounting above 20% | $286,397.02 | — | 12.5% |
| **A. Break-Even Repricing** | Retain Heavy-tier volume repriced to 0% margin | $421,773.08 | **+$135,376.06** | 18.4% |
| **B. Standard Margin Migration** | Reprice Heavy-tier volume to Standard-tier 11.9% margin | $464,963.87 | **+$178,566.85** | 20.2% |
| **C. Volume Walks Away** | Eliminate unprofitable Heavy-tier orders entirely | $421,773.08 | **+$135,376.06** | 21.8% |

> Profit scenarios are estimates based on four years of historical data, not forecasts. Cost drivers such as freight were not available in the dataset.

---

## Dashboard Architecture & Individual Views

* **Canvas & Layout:** Fixed desktop layout (`1366 × 768`) built exclusively with tiled **Vertical** and **Horizontal** layout containers and `8px` outer padding.
* **Calculated Fields:**
  * `Profit Ratio`: `SUM([Profit]) / SUM([Sales])`
  * `Discount Tier`: Conditional segmentation into `No Discount (0%)`, `Standard Discount (1% to 20%)`, and `Heavy Discount (Above 20%)`
  * `Order Outcome`: `IF [Profit] > 0 THEN "Profitable" ELSE "Loss-Making" END`

### Individual Worksheet Views

| | |
|---|---|
| ![Executive KPIs](images/executive_kpis.png) | ![Sub-Category Performance](images/subcategory_performance.png) |
| ![Discount Tier Summary](images/discount_tier_summary.png) | ![Discount vs. Profitability](images/discount_vs_profitability.png) |
| ![State Profitability Map](images/state_profitability_map.png) | ![Monthly Sales & Profit Trend](images/monthly_sales_profit_trend.png) |

---

## Repository Files

* **[Live Interactive Dashboard (Tableau Public)](https://public.tableau.com/app/profile/amal.aravind/viz/Meridian_Executive_Audit/MeridianExecutiveDashboard)** — Interactive web version with cross-filtering and global dropdowns.
* [`Meridian_Executive_Audit.twbx`](Meridian_Executive_Audit.twbx) — Packaged Tableau Workbook with embedded US Orders extract and all six analytical views.
* [`Meridian_Executive_Analytical_Report.pdf`](Meridian_Executive_Analytical_Report.pdf) — Complete 5-page executive SCR analytical report.
* [`data/`](data/) — Source dataset (`Orders` table).

> **Data note:** The dataset is the Sample Superstore Orders table. "Meridian Supply Co." is a case-study name. The source file includes a small number of Canadian rows; all analysis is filtered to Country/Region = United States (9,994 orders).

*Earlier exploratory version: [Superstore Executive Profitability Report](https://github.com/codeByAmal/superstore-executive-profitability-tableau)*
