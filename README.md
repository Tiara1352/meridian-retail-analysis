# Meridian Retail Sales Analysis

## The problem
Meridian Retail wants to understand how its sales perform across time, places, products, customer segments and channels. Which months, states, categories and channels bring in the most revenue, and what do discounts cost the business?

## The data
405 order records from January to October 2026, recorded by order ID, date, customer segment, state, product, quantity, unit price, unit cost, discount rate, payment method and sales channel. After cleaning, 397 valid orders are used in the totals. This is fictional training data.

## What I did
- Cleaned the data, removing duplicates and correcting dates, labels and categories, with every change logged
- Added calculated columns for gross sales, discount, net revenue, cost, estimated gross profit, profit margin and month
- Built PivotTables for net revenue by month, state, category, product, segment and channel
- Created a dashboard with 3 KPI cards and 3 charts
- Wrote findings and recommendations for the seven questions

## Dashboard



![Dashboard](dashboard.png)



## Key findings
- **Net revenue totals ₦9,430,550**, with estimated gross profit of ₦3,240,550 across 397 valid orders.
- **Electronics leads the categories:** ₦3,582,500 (38% of net revenue), with Power Bank alone earning ₦2,469,375.
- **Lagos leads the states:** ₦2,879,060 in net revenue and ₦973,860 in estimated gross profit. Lagos and Oyo together account for 52% of revenue.
- **October was the strongest month** at ₦1,097,230, while March was the weakest at ₦564,240.
- **Corporate customers contribute the most:** ₦3,262,820 (34.6%), with the highest average order value at ₦24,349.
- **Physical Store earns the most through channels:** ₦5,048,115 (53.5%) against ₦4,382,435 for Online.

## Recommendations
- Because USB Cable and Water Bottle keep a higher margin than Power Bank, promote them in displays and campaigns to lift profit per naira.
- Because March trails October by about ₦530,000, run a targeted campaign in March and track it against the same month in future.
- Because Electronics has the lowest margin despite its volume, review purchase costs, starting with Power Bank.

## Limits
- The data covers only January to October 2026, so seasonal patterns for the full year can't be shown.
- Profit is an estimate before other business expenses such as rent and salaries.
- Three records were removed and one valid row is excluded from the totals, as recorded in the Cleaning_Log. The facilitator's corrections to RT0348 and RT0365 are applied throughout.
- One order (RT0381) has no date, so it appears in the overall totals but not in the monthly view.

## Files
- [Excel workbook](Meridian_Retail_Project_YourFullName.xlsx)
- [Written report](Meridian_Report.docx)
