# Online Retail Sales Dashboard (Excel)

An end-to-end Excel analysis of the UCI Online Retail dataset: 541,909 transactions from a UK online gift retailer, December 2010 to December 2011.

![Dashboard](dashboard.png)

## What it answers
- Total revenue, units sold, average revenue per line, and order lines
- Top 10 products by revenue
- Top 10 countries by revenue
- Monthly revenue trend
- Country and month slicers that drive every KPI and chart

## Key insights
- The UK drives 82% of revenue (6.99M of 8.49M). The next largest market, the Netherlands, is only 3%.
- The top 10 products generate just 7.8% of revenue, so sales are spread across a long tail.
- November 2011 is the peak month. December 2011 covers only 9 days, so the drop is not a real decline.
- Average revenue per order line is 21.71 across 391,148 lines.

## Data cleaning
- Started from 541,909 raw rows.
- Removed cancelled invoices (invoice numbers starting with C, 9,288 lines), negative quantities, zero or negative prices, and rows with a missing CustomerID.
- Added a Revenue column (Quantity x UnitPrice) and a Month column.
- Removed 5,192 duplicate rows, leaving 392,690 rows.
- Built the PivotTables on the clean table and linked the KPI cards to pivot cells so the slicers update everything.

## Tools
Excel: PivotTables, PivotCharts, slicers, number formatting, dashboard layout.

## Dataset
UCI Machine Learning Repository, Online Retail
https://archive.ics.uci.edu/dataset/352/online+retail
