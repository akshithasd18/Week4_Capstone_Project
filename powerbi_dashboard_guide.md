# Power BI Dashboard Guide

## Load data
1. Open Power BI Desktop.
2. Select **Get Data → Excel** and choose `sales_analysis.xlsx` (or **Text/CSV** and choose `cleaned_sales_data.csv`).
3. Load the `Cleaned Data` sheet/table.
4. Confirm `Date` is Date type and sales/profit fields are numeric.

## Suggested dashboard layout
- KPI cards: Total Sales, Total Profit, Units Sold, Average Sales per Record.
- Clustered bar chart: Sales by Country.
- Bar chart: Sales by Segment.
- Bar chart: Sales by Product.
- Line chart: Sales by Date (use Date hierarchy or Year-Month).
- Slicers: Country, Segment, Product, Year, Discount Band.

## Suggested DAX measures
```DAX
Total Sales = SUM('Cleaned Data'[Sales])
Total Profit = SUM('Cleaned Data'[Profit])
Units Sold = SUM('Cleaned Data'[Units Sold])
Average Sales = AVERAGE('Cleaned Data'[Sales])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

## Finish
Format currency/number fields, add clear titles, test slicers, then save as `week4_sales_dashboard.pbix`. The `.pbix` must be created in Power BI Desktop; this project package provides the prepared data and build guide.
