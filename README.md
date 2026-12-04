# 📊 Online Retail Sales Dashboard (Excel)

## 📌 Project Overview
An end-to-end Excel analysis of a UK online gift retailer's transactions, December 2010 to December 2011. The goal was to turn 541,909 raw transaction rows into a one-page interactive dashboard that answers four questions: how much the business sells, which products drive revenue, which markets matter, and how revenue moves across the year. Part of my data analyst portfolio.

## 📂 Dataset Description
- Source: UCI Machine Learning Repository, Online Retail
- 541,909 rows, 8 columns: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country
- Period: 01/12/2010 to 09/12/2011
- One UK-based online gift retailer

## 📊 Key Statistics
- Total revenue: 8,491,574
- Units sold: 4,986,574
- Average revenue per line: 21.71
- Order lines: 391,148

## 🛠️ Tools & Technologies
- Excel PivotTables and PivotCharts
- Slicers for Country and Month
- Calculated columns: Revenue and Month
- KPI cards linked to pivot cells

## 🧹 Data Cleaning Steps
- Started from 541,909 raw rows
- Removed cancelled invoices (invoice numbers starting with C, 9,288 lines)
- Removed negative quantities (returns) and zero or negative prices
- Removed rows with a missing CustomerID
- Added a Revenue column (Quantity x UnitPrice) and a Month column
- Removed 5,192 duplicate rows, leaving 392,690 rows
- Rebuilt the PivotTables on the clean table

## 📈 Dashboard Highlights
![Dashboard](dashboard.png)

- 4 KPI cards: revenue, units sold, average line value, order lines
- Top 10 products by revenue
- Monthly revenue trend
- Top 10 countries by revenue
- Country and month slicers that filter every KPI and chart

## 🔍 Key Insights
- The UK drives 82% of revenue (6.99M of 8.49M). The next largest market, the Netherlands, is only 3%.
- The top 10 products generate just 7.8% of revenue, so sales are spread across a long tail.
- November 2011 is the peak month. December 2011 covers only 9 days, so the drop is not a real decline.

## 📁 Project Structure
- README.md
- dashboard.png

## 👤 Author
Mahmoud Mousa
https://www.linkedin.com/in/mahmoud-mousa75
