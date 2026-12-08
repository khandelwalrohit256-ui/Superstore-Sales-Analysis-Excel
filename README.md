# Superstore Sales & Profitability Analysis (MS Excel)

## Project Overview
This project analyzes retail sales, profitability, and order trends using the **Sample Superstore** dataset from Kaggle. The goal is to identify top-performing categories, loss-making sub-categories, and yearly growth patterns using Microsoft Excel.

## Dataset Details
- **Source:** Kaggle (`Sample - Superstore`)
- **Size:** 9,994 rows × 21 columns
- **Key Fields:** Order Date, Category, Sub-Category, Sales, Discount, Profit

## Data Cleaning Steps (MS Excel)
1. **Removed Duplicates:** Used `Data > Remove Duplicates` (`Alt + A + M`) on `Order ID` to ensure unique records.
2. **Null & Blank Check:** Applied `Filter` (`Ctrl + Shift + L`) and `Go To Special` (`Ctrl + G`) to verify zero missing values.
3. **Formatting:** Standardized `Sales` and `Profit` to USD Currency (`$`) and `Order Date` to proper Date format.

## Visualizations & Analysis
1. **Clustered Column Chart:** Category-wise Sales vs. Profit comparison.
2. **Sorted Bar Chart:** Sub-Category profitability ranking (smallest to largest).
3. **Histogram:** Sales frequency distribution grouped in `$500` bins.
4. **Quartile Analysis (5-Number Summary):** Profit spread and outlier detection using `MIN`, `Q1`, `MEDIAN`, `Q3`, and `MAX`.
5. **Line Chart with Markers:** Yearly order volume trend (2014–2017).

## Key Business Insights
- **Top Category:** Technology generates the highest sales and profit (`$145,454+`), with a strong median profit (`$25.02`).
- **Loss-Making Areas:** Furniture has thin margins; **Tables (`-$17,725`)**, **Bookcases**, and **Supplies** drive the biggest losses due to heavy discounting.
- **Order Distribution:** Right-skewed distribution—**8,832 out of 9,994 orders** fall in the `$0–$500` range.
- **Growth Trend:** Consistent year-over-year growth, rising from **1,993 orders (2014)** to **3,312 orders (2017)**.

## Tools Used
- Microsoft Excel (PivotTables, PivotCharts, Statistical Formulas)
- PowerPoint (Executive Presentation)
