# Superstore Sales Analysis (Python + Power BI)

## Overview
An end-to-end analysis of Superstore data: cleaning and exploring it in Python, then presenting it in a Power BI dashboard.

## Tools
- Python (data cleaning, business questions, visualisation)
- Power BI Desktop
- DAX

## Workflow
1. **Data cleaning** (`Python/rawdata_cleaning.ipynb`): prepared the raw data for analysis.
2. **Business questions** (`Python/Business_Questions.ipynb`): answered key sales and profit questions.
3. **Visualisation** (`Python/data_visualisation.ipynb`): explored trends with charts.
4. **Dashboard**: connected the data to Power BI, added a date table and DAX measures.

## Project Files
| File | Description |
|---|---|
| `Python/rawdata_cleaning.ipynb` | Data cleaning notebook |
| `Python/Business_Questions.ipynb` | Business question analysis |
| `Python/data_visualisation.ipynb` | Chart creation |
| `Python/Superstore_Analysis.csv` | Dataset used in Power BI |
| `sales_data.csv` | Raw data |
| `Superstore_Dashboard.pbix` | Power BI dashboard |

## Python Visualisations
### Monthly Sales Trend
![Monthly sales trend](Python/monthly_sales_trend.png)

### Sales by Category
![Sales by category](Python/Sales_by_Category.png)

### Profit by Region
![Profit by region](Python/profit_by_region.png)

### Discount vs. Profit
![Discount vs profit](Python/Discount_VS_profit.png)

## Power BI Dashboard: Sales Overview
- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders, Sales YoY %
- Sales and profit by category
- Sales by customer segment
- Top 10 states by sales
- Monthly sales trend
- Slicers: Region, Year

![Sales Overview](images/sales_overview.png)

## Key Insights
- Total sales are about 2.30M, with 286.40K profit (about 12% margin).
- Technology leads in sales.
- Furniture sells nearly as much as the other categories but earns very little profit.
- The Consumer segment contributes about half of sales (50.56%).
- California and New York are the top two states by sales.

## How to Run
1. Install Jupyter and the libraries imported in the notebooks.
2. Run `Python/rawdata_cleaning.ipynb`, then `Python/Business_Questions.ipynb` and `Python/data_visualisation.ipynb`.
3. Open `Superstore_Dashboard.pbix` in Power BI Desktop.