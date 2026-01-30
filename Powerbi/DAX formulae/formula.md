# 📘 DAX Functions Reference – Power BI

This document provides a concise explanation and practical examples of **commonly used DAX (Data Analysis Expressions) functions** in Power BI.  
Each function includes a short description and a real-world example used in dashboard development.

---

## 1️⃣ SUM  
**Adds all numeric values in a column.**

```DAX
Total Sales =
SUM(Sales[SalesAmount])
📌 Used to calculate total sales, revenue, or quantities.

2️⃣ DISTINCTCOUNT
Counts unique values in a column.

Unique Customers =
DISTINCTCOUNT(Sales[CustomerID])
📌 Used to calculate the number of distinct customers or products.

3️⃣ DIVIDE
Safely divides two numbers and handles divide-by-zero errors.

Profit Margin =
DIVIDE([Total Profit], [Total Sales])
📌 Prevents errors when the denominator is zero.

4️⃣ CALCULATE
Evaluates an expression under a modified filter context.

Sales 2024 =
CALCULATE(
    [Total Sales],
    'Date'[Year] = 2024
)
📌 Core function for applying filters to calculations.

5️⃣ TOTALYTD
Calculates Year-To-Date values based on a date column.

Sales YTD =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)
📌 Used for cumulative yearly analysis.

6️⃣ SAMEPERIODLASTYEAR
Returns values for the same period in the previous year.

Sales Last Year =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Date'[Date])
)
📌 Used for Year-over-Year (YoY) comparison.

7️⃣ RANKX
Ranks items in a table based on an expression.

Product Rank =
RANKX(
    ALL(Product[ProductName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)
📌 Used to rank products, customers, or regions.

8️⃣ ALL
Removes filters from specified tables or columns.

Total Sales (All Products) =
CALCULATE(
    [Total Sales],
    ALL(Product)
)
📌 Used to calculate grand totals ignoring slicers.

9️⃣ IF
Returns one value if a condition is true and another if false.

Sales Status =
IF(
    [Total Sales] > 100000,
    "Good",
    "Average"
)
📌 Used for conditional logic and KPI labeling.

🔟 SWITCH
Evaluates an expression against multiple conditions.

Sales Performance =
SWITCH(
    TRUE(),
    [Total Sales] >= 200000, "Excellent",
    [Total Sales] >= 100000, "Good",
    [Total Sales] >= 50000, "Average",
    "Poor"
)
📌 Cleaner alternative to multiple nested IF statements.

1️⃣1️⃣ SELECTEDVALUE
Returns the selected value when only one value is filtered.

Selected Year =
SELECTEDVALUE('Date'[Year], "Multiple Years")
📌 Commonly used for dynamic titles and filter-based logic.