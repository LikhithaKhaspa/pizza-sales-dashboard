# 🍕 Pizza Sales Dashboard — Power BI Portfolio Project

## Overview
An end-to-end data analytics project analyzing a year of pizza sales data (Jan–Dec 2015). The workflow followed a typical analyst pipeline:
1. **SQL Server** — explored the raw data and wrote queries to calculate all core KPIs and chart-ready aggregations
2. **Power BI** — built an interactive dashboard on top of those insights, adding data modeling, DAX, and visual design

The dashboard surfaces key sales KPIs, trends, and best/worst performers to support business decision-making.

## Tools & Tech Stack
- **SQL Server / SSMS** — data storage, querying, and KPI calculations (Step 1)
- **Power BI Desktop** — data modeling, DAX, and dashboard visuals (Step 2)
- **DAX** — calculated columns (e.g., day-of-week ordering) and measures

## Project Structure
```
📁 pizza-sales-dashboard/
   📄 README.md
   📁 01-sql/
      📄 PIZZA_SALES_SQL_QUERIES.docx     # All SQL used to derive KPIs & charts
   📁 02-powerbi/
      📄 Sales Dashboard.pbip             # Power BI project entry point
      📁 Sales Dashboard.Report/          # Report pages, visuals, themes, icons
      📁 Sales Dashboard.SemanticModel/   # Data model, relationships, DAX
```

## Data Model
- **Fact table:** `pizza_sales` (order_id, order_date, order_time, pizza details, quantity, pricing)
- **Date table:** auto-generated date dimension for time-based filtering (day, month, quarter)
- Relationships built between the date table and `pizza_sales.order_date`

## Key Metrics (KPIs)
| Metric | Value |
|---|---|
| Total Revenue | 817.86K |
| Average Order Value | 38.31 |
| Total Pizzas Sold | 49,574 |
| Total Orders | 21,350 |
| Avg Pizzas per Order | 2.32 |

## Dashboard Pages
1. **Home / Sales Overview**
   - KPI cards (Revenue, AOV, Pizzas Sold, Orders, Avg Pizzas/Order)
   - Daily trend for total orders (Mon–Sun)
   - Monthly trend for total orders (Jan–Dec)
   - % of Sales by Pizza Category (donut)
   - % of Sales by Pizza Size (donut)
   - Total Pizzas Sold by Category (bar)

2. **Best / Worst Sellers**
   - Top 5 pizzas by Revenue, Quantity, and Total Orders
   - Bottom 5 pizzas by Revenue, Quantity, and Total Orders
   - Narrative callouts highlighting standout performers

## SQL Highlights
All KPI and chart queries are documented in `01-sql/PIZZA_SALES_SQL_QUERIES.docx`, covering:
- Revenue, AOV, total pizzas sold, total orders, avg pizzas/order
- Daily and monthly order trends
- Sales % breakdowns by category and size
- Top 5 / Bottom 5 pizzas by revenue, quantity, and orders
- Example filter patterns (by month, quarter) for ad-hoc slicing

## Key Insights
- Orders peak on **Friday and Saturday evenings**, suggesting weekend demand drives staffing/inventory needs.
- **July and January** are the highest-volume months.
- The **Classic category** and **Large size** pizzas contribute the most to revenue and order volume.
- A small number of pizzas (e.g., The Brie Carre) consistently underperform across revenue, quantity, and orders — candidates for menu review.

## How to Open
1. Navigate to `02-powerbi/` — ensure `Sales Dashboard.pbip` stays in the same folder as its `Report` and `SemanticModel` subfolders.
2. Double-click `Sales Dashboard.pbip` to open in Power BI Desktop.
3. Refresh data (Home → Refresh) if reconnecting to a live SQL Server instance.
4. Review `01-sql/PIZZA_SALES_SQL_QUERIES.docx` to see the underlying queries that power each KPI and chart.

## Skills Demonstrated
- SQL querying and aggregation (SUM, COUNT, GROUP BY, window-style TOP N)
- Data modeling and relationships in Power BI
- DAX for custom sorting and calculated fields
- Dashboard/UX design: KPI cards, icons, slicers, narrative insights
- End-to-end workflow: raw data → SQL → BI tool → business insights
