# Retail Sales Data Analysis using Microsoft Excel

An end-to-end retail sales analytics project built using **Microsoft
Excel only**. The project demonstrates data cleaning, KPI calculation,
business analysis, and dashboard reporting using a synthetic retail
sales dataset.

## Project Overview

This project analyses retail sales transactions to understand revenue,
profitability, product and category performance, regional performance,
customer segments, sales channels, payment methods, and salesperson
performance.

-   **Tool:** Microsoft Excel
-   **Dataset:** Synthetic retail sales practice data
-   **Currency:** Indian Rupees (INR)
-   **Analysis period:** 2025
-   **Final cleaned records:** 500

> **Data note:** The workbook uses synthetic practice data. It does not
> contain actual company or customer sales records.

## Dashboard

The `Dashboard` worksheet presents the key performance indicators:

  KPI                                Result
  ------------------------ ----------------
  Total Sales                ₹13,691,138.33
  Total Profit                ₹2,931,350.01
  Total Units                         1,746
  Average Sales per Line         ₹27,382.28
  Profit Margin                       21.4%
  Orders / Order Lines                  500

The dashboard includes visual analysis of: - Monthly sales trend - Sales
by category - Profit by region - Sales by channel

## Business Questions

The workbook addresses questions such as:

1.  What is the total sales revenue?
2.  What is the total profit?
3.  Which product category generates the highest sales?
4.  Which region generates the highest profit?
5.  Which month has the highest sales?
6.  What are the top 10 products by sales?
7.  Which customer segment contributes the most revenue?
8.  Which sales channel performs better?
9.  Which payment method is most commonly used?
10. How does discount relate to profit?
11. Which salesperson generates the highest sales?
12. What is the average order-line value?

## Data Cleaning

The workbook preserves the original data in `Raw_Data` and documents the
cleaning process in `Project_Guide`.

Data quality actions recorded in the `Insights` worksheet: - Removed 1
exact duplicate row. - Replaced 3 blank City values with `Unknown`. -
Replaced 2 blank Salesperson values with `Unassigned`. - No missing
values were reported in the other columns.

The `Cleaned_Data` worksheet contains 500 records and includes helper
fields for Month, Year, and Profit Margin.

## Key Findings

Based on the cleaned 500-record dataset:

-   **Total sales:** ₹13,691,138.33; **total profit:** ₹2,931,350.01;
    overall profit margin: **21.4%**.
-   **North** was the highest-sales region, with ₹4,053,804.13 in sales
    and ₹859,192.64 in profit.
-   **Electronics** was the top category by sales, contributing
    ₹11,388,005.88.
-   **May 2025** was the strongest month, with ₹1,900,054.93 in sales.
-   **Laptop** was the leading product by sales, at ₹6,868,879.83.
-   **CUST0075** was the highest-revenue customer, at ₹652,561.90.
    Customer ranking is based on Customer ID.
-   **Online** led sales channels, with ₹6,925,983.87 in sales.
-   **Cash** was the most-used payment method by order-line count, with
    109.
-   **Consumer** generated the highest segment sales, at ₹4,854,868.66.
-   **Sara** led salesperson sales, at ₹3,193,913.01.

## Workbook Structure

  Worksheet                   Purpose
  --------------------------- ------------------------------------------------
  `Dashboard`                 KPI summary and charts
  `Raw_Data`                  Original source data
  `Raw_Data (2)`              Additional copy of the original data
  `Data_Dictionary`           Column definitions and data types
  `Business_Questions`        Questions addressed by the analysis
  `Project_Guide`             Step-by-step project instructions
  `Cleaned_Data`              Cleaned 500-record dataset
  `Regional_Sales`            Sales and profit by region
  `Category_Sales`            Sales and profit by category
  `Monthly_Sales`             Monthly sales and profit
  `Top10_Products`            Top products by sales
  `Top10_Customers`           Top customers by sales
  `Sales_Channel`             Online and store performance
  `Payment_Method`            Payment method analysis
  `Customer_Segment`          Sales by customer segment
  `Salesperson_Performance`   Salesperson performance
  `Insights`                  Evidence-based findings and data quality notes

## Excel Skills Demonstrated

-   Sorting and filtering
-   Removing duplicate records
-   Handling missing values
-   Data type and number formatting
-   Excel Tables
-   `SUM`, `AVERAGE`, `IFERROR`, `TEXT`, and `YEAR`
-   Helper columns and KPI calculations
-   PivotTable-based analysis
-   Charts and dashboard presentation

## How to Use

1.  Download `Excel_Retail_Sales_Analytics_Completed.xlsx` from this
    repository.
2.  Open the workbook in Microsoft Excel.
3.  Start with the `Dashboard` worksheet for the KPI summary.
4.  Review `Project_Guide` to understand the workflow.
5.  Explore `Cleaned_Data` and the analysis worksheets for supporting
    details.
6.  Read `Insights` for the main findings.

## Project Files

Suggested repository contents:

``` text
Retail-Sales-Data-Analysis-Excel/
├── Excel_Retail_Sales_Analytics_Completed.xlsx
├── README.md
└── screenshots/
    └── dashboard.png
```

Add the dashboard screenshot to the `screenshots` folder if you want it
displayed on this README.

## Conclusion

This project demonstrates how Microsoft Excel can be used to clean a
retail dataset, answer business questions, calculate performance
indicators, and communicate findings through an analytics dashboard.

------------------------------------------------------------------------

**Disclaimer:** This is a learning and portfolio project based on
synthetic practice data. It is not affiliated with or representative of
any real retailer.
