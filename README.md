# Sales Orders Dashboard | Power BI

An interactive Power BI dashboard that analyzes sales orders by year, status, category and territory.

![Dashboard](dashboard.png)

## Tools
Power BI · Power Query · DAX · Star Schema Data Modeling

## What I Did
1. **Data Preparation:** Cleaned and transformed the raw data in Power Query, then built 1 fact table and 4 dimension tables.
2. **Data Modeling:** Connected the tables in a Star Schema and built a Product hierarchy (Category → SubCategory → Product) for drill down.
3. **DAX Measures:** Created a dedicated measures table: # Orders, # Order Details, Total SubTotal, Total Tax, Total Freight and Total Due.
4. **Visualization:** Built 6 KPI cards, orders trend by year, orders by status, order quantity by category, and orders vs. total due by territory, with Year, Month and Territory slicers.

## Data Model

![Data Model](data-model.png)

## Interactivity

**Drill down** from Category to SubCategory and Product:

![Drill Down](drill-down.png)

**Custom tooltip page** on the Orders by Status and Orders vs. Total Due charts:

![Tooltip](tooltip.png)

**Cross-filtering** with slicers:

![Filtered View](filtered-view.png)

![Filtered View 2](filtered-view2.png)

## Key Insights
- Orders peaked in 2013 with 708 orders.
- Canada leads all territories in number of orders.
- Bikes is the top category by quantity ordered.
