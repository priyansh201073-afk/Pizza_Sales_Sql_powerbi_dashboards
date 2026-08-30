# Pizza Sales Analysis & Business Intelligence Dashboard

End-to-end business analytics project analyzing a full year of pizza sales data using **SQL** and **Power BI**, covering revenue trends, product performance, and customer ordering patterns to support sales and operations decision-making.

## Overview

- **Dataset:** 21,350 orders | 49,574 pizzas sold | Jan 2015 – Dec 2015
- **Tools used:** SQL (aggregations, JOINs, GROUP BY, window-style ranking, filtering), Power BI (DAX, data modeling, interactive visuals), Excel (source data)
- **Goal:** Turn raw transactional pizza order data into KPI reporting and visual insights that a sales/operations team could act on.

## Dashboard

![Pizza Sales Dashboard – Overview](dashboard-overview.png)

![Pizza Sales Dashboard – Top/Bottom Performers](dashboard-topbottom.png)

## Key KPIs

| Metric | Value |
|---|---|
| Total Revenue | $817.86K |
| Total Orders | 21,350 |
| Average Order Value | $38.31 |
| Avg Pizzas per Order | 2.32 |
| Total Pizzas Sold | 49,574 |

## Key Insights

- **Revenue driver:** The Thai Chicken Pizza contributes the most to total revenue, while the Classic Deluxe Pizza leads in total quantity ordered.
- **Underperformers:** The Brie Carrie Pizza is the lowest contributor across revenue, quantity, and total orders.
- **Demand timing:** Orders peak on weekends, especially Friday and Saturday evenings; January and July are the highest-volume months.
- **Category mix:** The Classic category drives the largest share of both sales and total orders.
- **Size preference:** Large-size pizzas generate the highest sales value among all sizes.

## SQL Analysis

All queries used to calculate the KPIs and build the underlying dataset for the dashboard are in [`pizza_sales_queries.sql`](pizza_sales_queries.sql), covering:

- Core KPI calculations (revenue, orders, average order value, etc.)
- Daily and monthly order trends
- Sales share by pizza category and size
- Top 5 / bottom 5 pizzas by revenue, quantity, and order count
- Filterable query patterns (by category/size)

## Files in this Repository

| File | Description |
|---|---|
| `Pizza_Sales.pbix` | Power BI dashboard file |
| `pizza_sales_queries.sql` | SQL queries used for KPI and trend analysis |
| `pizza_sales_excel_file.xlsx` | Source dataset |
| `dashboard-overview.png` | Dashboard screenshot – KPIs, top/bottom sellers |
| `dashboard-topbottom.png` | Dashboard screenshot – trends, category & size breakdown |

## Author

**Priyanshu Kumar**
Business Analyst | Data Analytics
