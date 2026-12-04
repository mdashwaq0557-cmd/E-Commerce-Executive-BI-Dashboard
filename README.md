# E-Commerce Executive BI Dashboard

**Sales Performance | Customer Analytics | Operational Efficiency**

## Project overview

An executive business intelligence dashboard developed as part of the Project 6 internship assignment. The report converts e-commerce transaction data into management KPIs, interactive visuals, business insights and actionable recommendations for the 2024 analysis period.

## Dashboard preview

![Power BI dashboard](Screenshots/Dashboard_Preview.png)

## Business objectives

- Monitor recorded sales revenue, order volume and customer purchasing activity.
- Compare monthly revenue and geographical market performance.
- Evaluate product categories by revenue and units sold.
- Understand order completion, cancellation and return patterns.
- Translate analytical findings into practical management actions.

## Tools and techniques

- Microsoft Power BI Desktop
- Power Query and CSV data preparation
- DAX measures and calculated date table
- Relational data modeling, interactive slicers and data visualization

## Dataset and KPI summary

| Metric | Value |
|---|---:|
| Recorded sales revenue | 311,111 |
| Total orders | 1,000 |
| Recorded sales orders | 695 |
| Purchasing customers | 267 |
| Units sold | 4,848 |

The dataset covers 2024. Currency is not specified in the source. Revenue and purchasing metrics are based on completed orders with recorded line items, while order status metrics cover all orders.

## Dashboard features

- Monthly revenue trend
- Revenue by country
- Units sold by category
- Revenue by category
- Order status distribution
- Month, country and category slicers
- Four business insights and three business recommendations

## Key business insights

1. Hair leads category revenue with a 32.7% contribution.
2. Italy is the largest recorded market, with revenue of 70,719.
3. 80.5% of orders are completed; 19.5% are cancelled or returned.
4. 73.4% of purchasing customers placed multiple recorded sales orders.

## Business recommendations

- Prioritize Hair product availability and investigate opportunities to strengthen Skin category sales.
- Evaluate targeted marketing opportunities in Germany and France, accounting for differences in customer counts.
- Investigate cancellation and return reasons to improve order fulfilment and customer experience.

## Data quality and scope

The project analysis identified 110 completed orders without recorded line items. Their revenue cannot be inferred, so they are retained in operational order counts but excluded from recorded sales metrics. Recommendations are proposed actions, not measured business improvements.

## How to use

1. Open the Power BI report (`.pbix`) in Power BI Desktop.
2. If required, update the CSV source paths in Power Query and refresh the report.
3. Use the month, country and category slicers to explore the dashboard. Order-level status metrics should not be filtered by product category in the reporting model.

## Dataset source

E-Commerce Sales & Customer Analytics Dataset (Kaggle, as specified in the internship assignment). Add the original dataset URL and license information before publishing source data.
