# Sales Performance & Revenue Growth Dashboard 📊

## Project Objective
The objective of this project is to provide a comprehensive, interactive Power BI dashboard that allows business leaders and sales managers to track revenue growth, monitor profit margins, and evaluate the performance of sales executives against predefined targets. 

## Tools Used
* **Data Visualization & Analytics:** Power BI
* **Data Cleaning & ETL:** Power Query
* **Calculations:** DAX (Data Analysis Expressions)

## Dataset Description
The dataset comprises 100+ sales transactional records containing key attributes such as:
* **Geographical Data:** Region, State/City
* **Product Data:** Product Category, Product Name
* **Financial Metrics:** Units Sold, Selling Price, Cost, Target Sales
* **Categorical Data:** Sales Channel (Online/Offline), Customer Type

## Power Query Steps Applied
1. Promoted headers and removed null values to ensure data integrity.
2. Formatted financial columns (`Revenue`, `Cost`, `Profit`) to Fixed Decimal currency types.
3. Extracted `Month`, `Quarter`, and `Year` from the core `Date` column for time-series analysis.
4. Calculated percentage formats for `Profit Margin %` and `Achievement %`.

## DAX Measures
Several custom DAX measures were created for advanced analytics:
* `Total Revenue = SUM(Sales[Revenue])`
* `Total Profit = SUM(Sales[Profit])`
* `Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)`
* `Achievement % = DIVIDE(SUM(Sales[Actual Sales]), SUM(Sales[Target Sales]), 0)`

## Dashboard Features
* **Executive KPI Banner:** Quick overview of Revenue, Profit, Units Sold, and Target Achievement.
* **Trend Analysis:** Monthly revenue trajectory using Line Charts.
* **Categorical Breakdown:** Donut and Bar charts detailing sales by Channel and Product Category.
* **Deep Dive Matrix:** A detailed table allowing drill-downs into individual Sales Executive performance.

## Dashboard Screenshot
![Sales Dashboard](Dashboard_Preview.png)

## Key Business Insights
1. **High Margin Products:** Software products yield the highest profit margins (67%-75%) despite lower overall revenue volume compared to Hardware.
2. **Channel Shift:** The 'Online' sales channel is consistently outperforming 'Offline', indicating a strong digital market presence.
3. **Target Health:** Immediate visibility into underperforming regions via the Achievement % metric, allowing for proactive marketing intervention.
