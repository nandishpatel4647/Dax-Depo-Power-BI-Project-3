DAX Depo
Project Summary

DAX Depo is a Power BI analytics project focused on implementing DAX-driven calculations and data modeling techniques to analyze sales and return performance. The project mainly highlights backend logic using DAX, while insights are displayed exclusively through the Matrix visual, as per the project constraint.

Project Purpose

Develop calculated columns and measures using DAX

Analyze sales, cost, profit, quantity, and return metrics

Implement time-based analysis such as YTD, YoY, and MoM

Maintain clean and structured DAX by organizing measures in a separate Measure Table

Present all analytical results using only Matrix visual

Dataset Structure
Fact Tables

Sales_Fact – Contains transactional sales data

Returns_Fact – Stores information related to returned orders

Dimension Tables

Customer_Dim – Customer details

Product_Dim – Product information

Date_Dim – Calendar table for time intelligence

Region_Dim – Regional classification

Data Modeling Approach

A Star Schema data model is implemented

Sales_Fact acts as the central table connected to all dimension tables

Returns_Fact is linked to Sales_Fact using SalesID

Date_Dim is marked as the official Date Table to support time intelligence calculations

Calculated Columns
Profit (Sales_Fact)

Calculates profit for each transaction by subtracting cost from sales amount.

Profit = SalesAmount − Cost

Return Flag (Sales_Fact)

Identifies whether a transaction has been returned or not.

Customer Full Name (Customer_Dim)

Combines first name and last name into a single column and converts the text to uppercase.

Measure Organization

A dedicated table named Measures is created to store all DAX measures.
This approach improves readability, scalability, and maintenance of the report.

Core Measures

Total Sales

Total Cost

Total Profit

Total Quantity Sold

Average Sales per Transaction

Total Returned Orders

Return Rate (%)

Advanced Analytics
Time Intelligence Measures

Sales Last Year (LY)

Year-over-Year (YoY) Growth

Month-over-Month (MoM) Growth

Running Total of Sales

Year-to-Date (YTD) Sales

Filter Context Handling

Sales calculated by removing region filters

Sales calculated while respecting report-level filters

Additional Logic

Sales classification into Low / Medium / High categories

Profit calculated using SUMX for row-level accuracy

DAX Functions Applied

Aggregation Functions: SUM, AVERAGE, COUNTROWS

Context Functions: CALCULATE, FILTER, ALL

Iterator Functions: SUMX

Logical Functions: IF, SWITCH

Time Intelligence: TOTALYTD, SAMEPERIODLASTYEAR, PREVIOUSMONTH

Visualization Strategy

Only Matrix visual is used throughout the report

No charts or graphical visuals are included

Data is analyzed across Region, Date, Product, and Customer dimensions

Tools & Technologies

Power BI Desktop

DAX (Data Analysis Expressions)
