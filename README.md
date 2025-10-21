# Kevin Cookie Company Sales Performance Profitability Analysis
## Executive Summary
Kevin Cookie Company operates globally, selling four core cookie products—Fortune Cookie, Sugar, Oatmeal Raisin, and Snickerdoodle—across key markets including the United States, Canada, Mexico, France, and Germany. This analysis evaluates historical sales performance from 2018 through 2024 to uncover trends, assess product and regional profitability, and provide data-driven recommendations for strategic growth and operational efficiency.
###Business Problem
Despite consistent sales activity, Kevin Cookie Company lacks a consolidated view of:

* Which products and regions generate the highest **Profit margins**.
* Whether **revenue anomalies** (e.g., high units sold but low revenue) reflect data errors or pricing inconsistencies.
* How **seasonality** and **product mix** influence overall profitability.
* Opportunities to **optimize underperforming SKUs** or expand high-margin offerings.

Without actionable insights, the company risks inefficient resource allocation and missed growth opportunities.
## Methodology
The analysis leveraged the Cookie Sales dataset (532027806-Kevin-Cookie-Company-Financials (3).xlsx), which includes:

* **Transactional records** by country, product, date, units sold, revenue per cookie, cost per cookie, and derived profit.
* **Time granularity** (monthly from 2018–2024) enabling trend and seasonality analysis.
* **Consistent cost and pricing** structures per product type.
## Key steps included:

* **Data validation** to identify and reconcile discrepancies (e.g., mismatched revenue vs. units × price).
* **Profit margin calculation** at product, country, and time levels.
* **Trend analysis** using aggregated monthly and yearly performance.
* **Comparative benchmarking** across regions and product lines.
## Skills & Tools Used
* **Data Cleaning & Validation**: Excel, Microsoft Power BI
* **Financial Analysis**: Gross profit, margin %, YoY growth
* **Visualization**: Pivot tables, time-series charts (for internal dashboards)
* **Business Strategy**: Product portfolio optimization, market prioritization
## Key Results
1. ### Product Profitability
![img.png](img.png)
2. ### Top-Performing Markets (2023–2024)
* **United States:** Highest total profit, driven by Oatmeal Raisin and Sugar.
* **France:** Strong Snickerdoodle and Oatmeal Raisin adoption.
* **Mexico:** High volume in low-margin Fortune Cookies—opportunity to upsell premium products.
3. ### Data Quality Issues Identified
* Multiple records showed revenue ≠ **units sold × price (e.g., 2,750 units sold** but only $1,660 revenue for Oatmeal Raisin in Feb 2020).
* These anomalies were corrected or flagged for finance team review.
4. ### Seasonal Trends
* **Q4 (Oct–Dec):** Peak sales across all products—especially Oatmeal Raisin and Snickerdoodle.
* **Q2 (Apr–Jun):** Strong Fortune Cookie demand in Europe.
## Business Recommendations
### ✅ Short-Term Actions
* Reallocate Marketing Budget: Shift focus from Fortune Cookie (low $ profit) to Oatmeal Raisin and Snickerdoodle in high-potential regions (e.g., Mexico, Germany).
* Correct Pricing Inconsistencies: Audit and standardize POS/pricing systems to ensure revenue = units × price.
* Launch Bundle Promotions: Pair high-margin Snickerdoodles with Fortune Cookies to increase basket size.
### 📈 Strategic Initiatives
* Expand Oatmeal Raisin Distribution in Germany and Canada where margins exceed 55%.
* Introduce Limited-Edition Flavors in Q4 to capitalize on holiday demand.
* Discontinue or Revise Underperforming SKUs if low revenue persists (e.g., Sugar cookies in France during summer).
### Next Steps
![img_1.png](img_1.png)
## cookies_sale.pbix
The Power BI report "cookies_sale.pbix" complements this analysis by providing interactive visualizations that allow stakeholders to explore sales performance dynamically. Through various charts and graphs,
![dashboard.png](dashboard.png)
it provides a high-level visual summary of Kevin Cookie Company’s sales performance from 2018 to 2024, including:
**Total Profit by Year and Quarter** (e.g., $6.73M in one period, $11.59M cumulative)
### **Aggregated metrics:**
* Sum of Units Sold
* Sum of Cost
* Sum of Revenue
* Sum of Profit
### Revenue by Country:
* United States: ~$10.026M
* Germany: ~$6.21M
* France: ~$5.779M
* Mexico: ~$4.95M
* Canada: ~$3.592M
### Sales by Product:
* Chocolate Chip
* White Chocolate Macadamia Nut
* Oatmeal Raisin
* Snickerdoodle
* Sugar
* Fortune Cookie
* (Macadamia Nut appears truncated/incomplete)

This aligns with the detailed transactional data in the Excel file and can guide the design of **Power BI dashboards** with the following visualizations:

### 📊 Recommended Power BI Dashboard Layout
#### 1. Executive Summary (Top KPIs)
* Total Revenue (2018–2024): ~$28.04M
* Total Profit: ~$11.59M
* Total Units Sold: ~16.46M
* Avg. Profit Margin: ~41%
#### 2. Profit Trend Over Time
* Line chart: Monthly/Quarterly Profit (2018–2024)
* Highlight seasonality (e.g., Q4 spikes)
#### 3. Revenue & Profit by Country
* Horizontal bar chart or map visual
* Rank: US > Germany > France > Mexico > Canada
#### 4. Product Performance
* Stacked bar or treemap:
* Revenue by Product
* Profit by Product
#### Key insight: Chocolate Chip and Oatmeal Raisin likely drive volume; White Chocolate Macadamia Nut has high per-unit margin
#### 5. Product × Country Matrix
* Table or heatmap showing which products perform best in which markets
(e.g., Snickerdoodle strong in France, Fortune Cookie dominant in Mexico by volume)
#### 6. Profit Margin Analysis
* Scatter plot: Price vs. Profit per Unit, sized by total units sold
* Identify high-margin, high-volume winners
