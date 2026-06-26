# 🪟 Window Functions in MS SQL Server

> **Navigation:** [[00 - Index]] → Window Functions
> **Previous:** [[10 - String Functions]]

---

## 📌 What Are Window Functions?

Window functions perform calculations **across a set of rows** that are somehow related to the current row — without collapsing them into a single row (unlike `GROUP BY`). They use the `OVER()` clause.

```
Regular Aggregate:  10 rows → 1 row  (collapses)
Window Function:    10 rows → 10 rows (preserves each row + adds computed column)
```

### The OVER() Clause Anatomy
```sql
function_name(...) OVER (
    [PARTITION BY column1, column2, ...]    -- Groups/resets the window
    [ORDER BY column3 [ASC|DESC], ...]      -- Orders within the partition
    [ROWS/RANGE frame_specification]        -- Defines the window frame
)
```

---

## 🔹 1. ROW_NUMBER

Assigns a **unique sequential number** to each row within a partition. No ties — always unique.

```sql
-- Basic row numbering
SELECT 
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum,
    FirstName, LastName, Salary, DepartmentID
FROM Employees;

-- Result:
-- RowNum | FirstName | Salary  | DepartmentID
-- 1      | Sara      | 120000  | 3
-- 2      | Ali       | 100000  | 5
-- 3      | Ahmed     | 85000   | 5
-- 4      | Fatima    | 80000   | 3
```

### ROW_NUMBER with PARTITION BY
```sql
-- Row number WITHIN each department
SELECT 
    ROW_NUMBER() OVER (
        PARTITION BY DepartmentID 
        ORDER BY Salary DESC
    ) AS DeptRank,
    FirstName, LastName, Salary, DepartmentID
FROM Employees;

-- Result:
-- DeptRank | FirstName | Salary  | DeptID
-- 1        | Sara      | 120000  | 3      ← Dept 3 restarts
-- 2        | Fatima    | 80000   | 3
-- 1        | Ali       | 100000  | 5      ← Dept 5 restarts
-- 2        | Ahmed     | 85000   | 5
```

### Practical: Pagination
```sql
-- Get page 3 of results (25 rows per page)
;WITH CTE AS (
    SELECT 
        ROW_NUMBER() OVER (ORDER BY LastName, FirstName) AS RowNum,
        *
    FROM Employees
    WHERE IsActive = 1
)
SELECT * FROM CTE
WHERE RowNum BETWEEN 51 AND 75;  -- Page 3

-- Modern approach: OFFSET/FETCH (SQL Server 2012+)
SELECT *
FROM Employees
WHERE IsActive = 1
ORDER BY LastName, FirstName
OFFSET 50 ROWS FETCH NEXT 25 ROWS ONLY;
```

### Practical: Remove Duplicates (Keep Latest)
```sql
;WITH CTE AS (
    SELECT 
        ROW_NUMBER() OVER (
            PARTITION BY Email 
            ORDER BY CreatedDate DESC
        ) AS RN,
        *
    FROM Employees
)
-- Keep only the latest record per email
DELETE FROM CTE WHERE RN > 1;
```

---

## 🔹 2. RANK

Assigns rank with **gaps for ties**. Tied rows get the same rank, next rank skips.

```sql
SELECT 
    RANK() OVER (ORDER BY Salary DESC) AS SalaryRank,
    FirstName, Salary
FROM Employees;

-- Result:
-- Rank | FirstName | Salary
-- 1    | Sara      | 120000
-- 2    | Ali       | 100000
-- 2    | Usman     | 100000  ← Tied at rank 2
-- 4    | Ahmed     | 85000   ← Rank 3 is SKIPPED
-- 5    | Fatima    | 80000
```

---

## 🔹 3. DENSE_RANK

Assigns rank **without gaps**. Tied rows get the same rank, next rank continues sequentially.

```sql
SELECT 
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRank,
    FirstName, Salary
FROM Employees;

-- Result:
-- DenseRank | FirstName | Salary
-- 1         | Sara      | 120000
-- 2         | Ali       | 100000
-- 2         | Usman     | 100000  ← Tied at rank 2
-- 3         | Ahmed     | 85000   ← Rank 3 (no gap!)
-- 4         | Fatima    | 80000
```

### Comparison: ROW_NUMBER vs RANK vs DENSE_RANK

```sql
SELECT 
    FirstName, Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum,
    RANK()       OVER (ORDER BY Salary DESC) AS Rank,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRank
FROM Employees;

-- FirstName | Salary  | RowNum | Rank | DenseRank
-- Sara      | 120000  | 1      | 1    | 1
-- Ali       | 100000  | 2      | 2    | 2
-- Usman     | 100000  | 3      | 2    | 2         ← Key differences here
-- Ahmed     | 85000   | 4      | 4    | 3         ← RANK skips, DENSE_RANK doesn't
-- Fatima    | 80000   | 5      | 5    | 4
```

| Function | Ties | Gaps | Use Case |
|----------|------|------|----------|
| `ROW_NUMBER` | Each gets unique number | N/A | Pagination, dedup, unique ordering |
| `RANK` | Same rank for ties | ✅ Yes | Competition-style ranking |
| `DENSE_RANK` | Same rank for ties | ❌ No | Top-N distinct values |

### Practical: Top 3 Salaries Per Department
```sql
;WITH RankedEmps AS (
    SELECT 
        DENSE_RANK() OVER (
            PARTITION BY DepartmentID 
            ORDER BY Salary DESC
        ) AS SalaryRank,
        FirstName, LastName, Salary, DepartmentID
    FROM Employees
)
SELECT * FROM RankedEmps
WHERE SalaryRank <= 3
ORDER BY DepartmentID, SalaryRank;
```

---

## 🔹 4. NTILE

Distributes rows into a specified number of **approximately equal groups**.

```sql
-- Divide employees into 4 quartiles by salary
SELECT 
    NTILE(4) OVER (ORDER BY Salary) AS Quartile,
    FirstName, Salary
FROM Employees;

-- Quartile | FirstName | Salary
-- 1        | Amir      | 30000   ← Bottom 25%
-- 1        | Bilal     | 35000
-- 2        | Fatima    | 50000   ← 25-50%
-- 2        | Ahmed     | 55000
-- 3        | Ali       | 80000   ← 50-75%
-- 3        | Sara      | 85000
-- 4        | Usman     | 100000  ← Top 25%
-- 4        | Kamran    | 120000
```

### Practical: Percentile-Based Analysis
```sql
;WITH SalaryPercentiles AS (
    SELECT 
        NTILE(100) OVER (ORDER BY Salary) AS Percentile,
        FirstName, LastName, Salary
    FROM Employees
)
SELECT * FROM SalaryPercentiles
WHERE Percentile >= 90;  -- Top 10% earners
```

---

## 🔹 5. LAG and LEAD

Access data from **previous** (`LAG`) or **next** (`LEAD`) rows without self-joins.

### LAG — Previous Row
```sql
SELECT 
    OrderDate,
    TotalAmount,
    LAG(TotalAmount)    OVER (ORDER BY OrderDate) AS PrevAmount,
    LAG(TotalAmount, 2) OVER (ORDER BY OrderDate) AS TwoBefore,     -- 2 rows back
    LAG(TotalAmount, 1, 0) OVER (ORDER BY OrderDate) AS PrevOrZero  -- Default if NULL
FROM Orders;

-- OrderDate   | TotalAmount | PrevAmount | TwoBefore | PrevOrZero
-- 2026-06-01  | 5000        | NULL       | NULL      | 0
-- 2026-06-02  | 7500        | 5000       | NULL      | 5000
-- 2026-06-03  | 6200        | 7500       | 5000      | 7500
```

### LEAD — Next Row
```sql
SELECT 
    OrderDate,
    TotalAmount,
    LEAD(TotalAmount)    OVER (ORDER BY OrderDate) AS NextAmount,
    LEAD(TotalAmount, 2) OVER (ORDER BY OrderDate) AS TwoAhead
FROM Orders;

-- OrderDate   | TotalAmount | NextAmount | TwoAhead
-- 2026-06-01  | 5000        | 7500       | 6200
-- 2026-06-02  | 7500        | 6200       | NULL
-- 2026-06-03  | 6200        | NULL       | NULL
```

### Practical: Day-over-Day Change
```sql
SELECT 
    OrderDate,
    TotalSales,
    LAG(TotalSales) OVER (ORDER BY OrderDate) AS PrevDaySales,
    TotalSales - LAG(TotalSales) OVER (ORDER BY OrderDate) AS SalesChange,
    CASE 
        WHEN LAG(TotalSales) OVER (ORDER BY OrderDate) = 0 THEN NULL
        ELSE ROUND(
            (TotalSales - LAG(TotalSales) OVER (ORDER BY OrderDate)) * 100.0 
            / LAG(TotalSales) OVER (ORDER BY OrderDate), 2
        )
    END AS PercentChange
FROM DailySales
ORDER BY OrderDate;
```

### Practical: Calculate Time Between Events
```sql
-- Time between employee logins
SELECT 
    EmployeeID,
    LoginTime,
    LAG(LoginTime) OVER (PARTITION BY EmployeeID ORDER BY LoginTime) AS PrevLogin,
    DATEDIFF(HOUR, 
        LAG(LoginTime) OVER (PARTITION BY EmployeeID ORDER BY LoginTime),
        LoginTime
    ) AS HoursSinceLastLogin
FROM LoginHistory;
```

---

## 🔹 6. FIRST_VALUE and LAST_VALUE

### FIRST_VALUE
```sql
-- Show each employee's salary alongside the department's highest salary
SELECT 
    FirstName, Salary, DepartmentID,
    FIRST_VALUE(FirstName) OVER (
        PARTITION BY DepartmentID 
        ORDER BY Salary DESC
    ) AS TopEarnerName,
    FIRST_VALUE(Salary) OVER (
        PARTITION BY DepartmentID 
        ORDER BY Salary DESC
    ) AS TopSalary
FROM Employees;
```

### LAST_VALUE
```sql
-- LAST_VALUE needs explicit ROWS clause!
SELECT 
    FirstName, Salary, DepartmentID,
    LAST_VALUE(Salary) OVER (
        PARTITION BY DepartmentID 
        ORDER BY Salary DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS LowestSalary
FROM Employees;
```

> [!warning]
> `LAST_VALUE` defaults to `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which often gives unexpected results. Always specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

---

## 🔹 7. Window Aggregate Functions

Regular aggregate functions can be used as window functions.

```sql
SELECT 
    FirstName, Salary, DepartmentID,
    
    -- Department aggregates (shown on every row)
    SUM(Salary)   OVER (PARTITION BY DepartmentID) AS DeptTotalSalary,
    AVG(Salary)   OVER (PARTITION BY DepartmentID) AS DeptAvgSalary,
    COUNT(*)      OVER (PARTITION BY DepartmentID) AS DeptEmpCount,
    MIN(Salary)   OVER (PARTITION BY DepartmentID) AS DeptMinSalary,
    MAX(Salary)   OVER (PARTITION BY DepartmentID) AS DeptMaxSalary,
    
    -- Overall aggregates
    SUM(Salary)   OVER () AS CompanyTotalSalary,
    AVG(Salary)   OVER () AS CompanyAvgSalary,
    
    -- Percentage calculations
    CAST(Salary * 100.0 / SUM(Salary) OVER (PARTITION BY DepartmentID) AS DECIMAL(5,2)) 
        AS PctOfDeptTotal,
    CAST(Salary * 100.0 / SUM(Salary) OVER () AS DECIMAL(5,2)) 
        AS PctOfCompanyTotal
        
FROM Employees;
```

### Running Totals (Cumulative Sum)
```sql
SELECT 
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        ORDER BY OrderDate 
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningTotal
FROM Orders;

-- OrderDate   | TotalAmount | RunningTotal
-- 2026-06-01  | 5000        | 5000
-- 2026-06-02  | 7500        | 12500
-- 2026-06-03  | 6200        | 18700
-- 2026-06-04  | 8000        | 26700
```

### Moving Average
```sql
-- 7-day moving average
SELECT 
    OrderDate,
    TotalSales,
    AVG(TotalSales) OVER (
        ORDER BY OrderDate 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS MovingAvg7Day,
    
    -- 30-day moving average
    AVG(TotalSales) OVER (
        ORDER BY OrderDate 
        ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
    ) AS MovingAvg30Day
FROM DailySales;
```

### Year-to-Date Running Total
```sql
SELECT 
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        PARTITION BY YEAR(OrderDate)  -- Reset each year
        ORDER BY OrderDate
    ) AS YTD_Total
FROM Orders;
```

---

## 🔹 8. Window Frame Specification

The frame defines **which rows** within the partition are included in the calculation.

### Syntax
```sql
ROWS | RANGE BETWEEN
    {UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW}
AND
    {UNBOUNDED FOLLOWING | n FOLLOWING | CURRENT ROW}
```

### Frame Types

| Frame | Meaning |
|-------|---------|
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | All rows from partition start to current (default for ORDER BY) |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | Entire partition |
| `ROWS BETWEEN 3 PRECEDING AND CURRENT ROW` | Current row + 3 rows before |
| `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | Current row + 1 before + 1 after |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | Current row to partition end |

### ROWS vs RANGE

```sql
-- ROWS: physical row count
SUM(Salary) OVER (ORDER BY Salary ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)
-- Sums current row + exactly 1 row before

-- RANGE: logical value range (groups tied values)
SUM(Salary) OVER (ORDER BY Salary RANGE BETWEEN CURRENT ROW AND CURRENT ROW)
-- Sums ALL rows with the same Salary value
```

### Visualization
```
Data:  10  20  20  30  40  50
       ↑ Current row at 30

ROWS BETWEEN 2 PRECEDING AND CURRENT ROW:
       10  [20  20  30]  40  50  → includes exactly 3 rows

RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW:
       [10  20  20  30]  40  50  → includes all rows ≤ 30
```

---

## 🔹 9. PERCENT_RANK and CUME_DIST

### PERCENT_RANK
Relative rank as a percentage: `(rank - 1) / (total_rows - 1)`

```sql
SELECT 
    FirstName, Salary,
    PERCENT_RANK() OVER (ORDER BY Salary) AS PercentRank
FROM Employees;

-- FirstName | Salary  | PercentRank
-- Amir      | 30000   | 0.00
-- Bilal     | 45000   | 0.25
-- Ahmed     | 60000   | 0.50
-- Ali       | 85000   | 0.75
-- Sara      | 120000  | 1.00
```

### CUME_DIST
Cumulative distribution: `rows ≤ current / total_rows`

```sql
SELECT 
    FirstName, Salary,
    CUME_DIST() OVER (ORDER BY Salary) AS CumeDist
FROM Employees;

-- FirstName | Salary  | CumeDist
-- Amir      | 30000   | 0.20
-- Bilal     | 45000   | 0.40
-- Ahmed     | 60000   | 0.60
-- Ali       | 85000   | 0.80
-- Sara      | 120000  | 1.00
```

---

## 🔹 10. PERCENTILE_CONT and PERCENTILE_DISC

### PERCENTILE_CONT — Continuous (Interpolated)
```sql
-- Get the median salary (50th percentile)
SELECT DISTINCT
    DepartmentID,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary) 
        OVER (PARTITION BY DepartmentID) AS MedianSalary,
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY Salary) 
        OVER (PARTITION BY DepartmentID) AS Q1Salary,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY Salary) 
        OVER (PARTITION BY DepartmentID) AS Q3Salary
FROM Employees;
```

### PERCENTILE_DISC — Discrete (Actual Value)
```sql
-- Returns an actual value from the dataset
SELECT DISTINCT
    DepartmentID,
    PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY Salary) 
        OVER (PARTITION BY DepartmentID) AS MedianSalary
FROM Employees;
```

| Function | Returns | Example: [10, 20, 30, 40] at 0.5 |
|----------|---------|-----------------------------------|
| `PERCENTILE_CONT(0.5)` | Interpolated value | 25 (between 20 and 30) |
| `PERCENTILE_DISC(0.5)` | Actual dataset value | 20 or 30 (nearest) |

---

## 🔹 11. Named WINDOW Clause (SQL Server 2022+)

```sql
-- Define a window once, reuse it
SELECT 
    FirstName, Salary, DepartmentID,
    ROW_NUMBER() OVER w AS RowNum,
    RANK()       OVER w AS Rnk,
    DENSE_RANK() OVER w AS DenseRnk,
    SUM(Salary)  OVER w AS RunningTotal
FROM Employees
WINDOW w AS (PARTITION BY DepartmentID ORDER BY Salary DESC);
```

---

## 🔹 12. Complete Real-World Example

### Sales Dashboard Query
```sql
SELECT 
    s.SaleDate,
    s.SalesPersonName,
    s.Region,
    s.SaleAmount,
    
    -- Ranking
    ROW_NUMBER()  OVER (PARTITION BY s.Region ORDER BY s.SaleAmount DESC) AS RegionRank,
    DENSE_RANK()  OVER (ORDER BY s.SaleAmount DESC) AS OverallRank,
    
    -- Comparisons
    LAG(s.SaleAmount)  OVER (PARTITION BY s.SalesPersonName ORDER BY s.SaleDate) AS PrevSale,
    LEAD(s.SaleAmount) OVER (PARTITION BY s.SalesPersonName ORDER BY s.SaleDate) AS NextSale,
    
    -- Aggregates
    SUM(s.SaleAmount) OVER (PARTITION BY s.Region) AS RegionTotal,
    AVG(s.SaleAmount) OVER (PARTITION BY s.Region) AS RegionAvg,
    
    -- Running total within month
    SUM(s.SaleAmount) OVER (
        PARTITION BY s.Region, YEAR(s.SaleDate), MONTH(s.SaleDate)
        ORDER BY s.SaleDate
    ) AS MonthRunningTotal,
    
    -- Percentage of region total
    CAST(s.SaleAmount * 100.0 / SUM(s.SaleAmount) OVER (PARTITION BY s.Region) AS DECIMAL(5,2)) 
        AS PctOfRegion,
    
    -- 7-day moving average
    AVG(s.SaleAmount) OVER (
        PARTITION BY s.SalesPersonName
        ORDER BY s.SaleDate
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS MovingAvg7Day,
    
    -- Quartile assignment
    NTILE(4) OVER (ORDER BY s.SaleAmount) AS SalaryQuartile
    
FROM Sales s
ORDER BY s.Region, s.SaleDate;
```

---

## 🔹 13. Quick Reference Table

| Function | Category | Description |
|----------|----------|-------------|
| `ROW_NUMBER()` | Ranking | Unique sequential number |
| `RANK()` | Ranking | Rank with gaps for ties |
| `DENSE_RANK()` | Ranking | Rank without gaps |
| `NTILE(n)` | Ranking | Distribute into n groups |
| `LAG(col, n)` | Offset | Value from n rows before |
| `LEAD(col, n)` | Offset | Value from n rows after |
| `FIRST_VALUE(col)` | Offset | First value in window |
| `LAST_VALUE(col)` | Offset | Last value in window |
| `SUM() OVER()` | Aggregate | Running/partitioned sum |
| `AVG() OVER()` | Aggregate | Running/partitioned average |
| `COUNT() OVER()` | Aggregate | Running/partitioned count |
| `MIN() OVER()` | Aggregate | Partition minimum |
| `MAX() OVER()` | Aggregate | Partition maximum |
| `PERCENT_RANK()` | Distribution | Relative rank (0-1) |
| `CUME_DIST()` | Distribution | Cumulative distribution |
| `PERCENTILE_CONT()` | Distribution | Interpolated percentile |
| `PERCENTILE_DISC()` | Distribution | Discrete percentile |

---

## 🏷️ Tags
#sql #windowfunctions #ranking #analytics #rownumber #lag #lead #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[10 - String Functions]]
