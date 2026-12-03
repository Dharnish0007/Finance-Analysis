# Finance-Analysis
Finance dashboard in Power BI analysing revenue, expenses, profit/loss and budget vs actual across regions and departments (Excel data, DAX measures).

# Finance Dashboard (Power BI)

An interactive Power BI dashboard that analyses company finances: revenue, expenses, profit/loss, margin, and budget vs actual performance.

## Overview
- Sample finance data (Jan-Dec 2026, INR) created in Excel
- Data modelled in Power BI with a star-style schema
- 3-page dashboard with KPIs, trends, and budget analysis

## Dataset
| File | Description |
|------|-------------|
| `Finance_Transactions.xlsx` | 240 rows: Date, Region, Department, Category, Revenue, COGS, Expenses, Gross Profit, Net Profit, Profit Margin % |
| `Finance_Budget.xlsx` | 60 rows: Month, Department, Budget Amount |

*Data is synthetic and created for practice.*

## Data Model
- `Calendar` (Date, Month, MonthNo) and `Departments` tables
- One-to-many relationships to Transactions and Budget

## DAX Measures
- Total Revenue, Total Expenses, Net Profit Amt
- Margin %, Budget, Variance, Budget Achievement %

## Dashboard Pages
1. **Overview**: KPI cards, monthly profit/loss trend, revenue vs expenses by department, budget vs actual, region and month slicers
2. **Detailed Analysis**: region-wise profit, department profit/loss, category revenue, region x month matrix
3. **Budget Analysis**: budget vs actual by department and month, variance trend, waterfall chart

## Tools
Excel, Power BI, DAX

<img width="1155" height="660" alt="{640F7C54-A353-483F-89FC-31F142A4C7AF}" src="https://github.com/user-attachments/assets/d3c477c3-abc1-47cb-8192-1bcca6f2ea62" />




## Key Insights
- Add your findings here (e.g., top department by profit, loss-making departments, best month)

## Author
Dharnish K | [LinkedIn](https://linkedin.com/in/dharnish-k-a4296b283) | [GitHub](https://github.com/Dharnish0007)
