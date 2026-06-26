# 🧩 Famous SQL Query Problems & Solutions

> **Navigation:** [[00 - Index]] → Famous SQL Problems
> **Related:** [[17 - JOINs]] | [[16 - Subqueries and Correlated Subqueries]] | [[15 - CTEs (Common Table Expressions)]] | [[11 - Window Functions]]

---

## 📌 Overview

This note is a **battle-tested collection** of the most commonly asked SQL problems in interviews, exams, and competitive coding platforms. Each problem includes the schema, expected output, and **multiple solution approaches** ranked by difficulty.

---

## 🔹 Problem 1: Second Highest Salary

> Find the employee(s) with the **second highest salary**. If there are ties, return all of them.

### Schema
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY, 
    Name VARCHAR(50), 
    Salary DECIMAL(10,2)
);
INSERT INTO Employees VALUES
(1,'Ali',100000),(2,'Sara',120000),(3,'Ahmed',80000),
(4,'Fatima',100000),(5,'Usman',120000),(6,'Zain',90000);
```

### Solution 1: DENSE_RANK (Best)
```sql
;WITH Ranked AS (
    SELECT *, DENSE_RANK() OVER (ORDER BY Salary DESC) AS Rnk
    FROM Employees
)
SELECT Name, Salary FROM Ranked WHERE Rnk = 2;
-- Ali: 100000, Fatima: 100000
```

### Solution 2: Subquery with MAX
```sql
SELECT Name, Salary
FROM Employees
WHERE Salary = (
    SELECT MAX(Salary) FROM Employees
    WHERE Salary < (SELECT MAX(Salary) FROM Employees)
);
```

### Solution 3: OFFSET/FETCH (returns only one distinct value)
```sql
SELECT DISTINCT Salary
FROM Employees
ORDER BY Salary DESC
OFFSET 1 ROW FETCH NEXT 1 ROW ONLY;
```

### Generalized: Nth Highest Salary
```sql
-- Replace N with any number
DECLARE @N INT = 3;  -- 3rd highest

;WITH Ranked AS (
    SELECT *, DENSE_RANK() OVER (ORDER BY Salary DESC) AS Rnk
    FROM Employees
)
SELECT Name, Salary FROM Ranked WHERE Rnk = @N;
```

---

## 🔹 Problem 2: Duplicate Emails / Duplicate Rows

> Find all duplicate email addresses. Then delete duplicates, keeping the row with the **lowest ID**.

### Find Duplicates
```sql
-- Method 1: GROUP BY + HAVING
SELECT Email, COUNT(*) AS DuplicateCount
FROM Employees
GROUP BY Email
HAVING COUNT(*) > 1;

-- Method 2: Self-Join
SELECT DISTINCT a.EmpID, a.Name, a.Email
FROM Employees a
INNER JOIN Employees b ON a.Email = b.Email AND a.EmpID <> b.EmpID;

-- Method 3: Window Function
SELECT * FROM (
    SELECT *, COUNT(*) OVER (PARTITION BY Email) AS Cnt
    FROM Employees
) t WHERE Cnt > 1;
```

### Delete Duplicates (Keep Lowest ID)
```sql
;WITH CTE AS (
    SELECT *, 
        ROW_NUMBER() OVER (PARTITION BY Email ORDER BY EmpID ASC) AS RowNum
    FROM Employees
)
DELETE FROM CTE WHERE RowNum > 1;
```

---

## 🔹 Problem 3: Employees Earning More Than Their Manager

> Find employees whose salary exceeds their manager's salary.

```sql
SELECT 
    e.Name AS Employee,
    e.Salary AS EmpSalary,
    m.Name AS Manager,
    m.Salary AS MgrSalary
FROM Employees e
INNER JOIN Employees m ON e.ManagerID = m.EmpID
WHERE e.Salary > m.Salary;
```

---

## 🔹 Problem 4: Department with Highest Average Salary

> Find the department(s) with the highest average salary.

### Solution 1: CTE + RANK
```sql
;WITH DeptAvg AS (
    SELECT 
        DepartmentID,
        AVG(Salary) AS AvgSalary,
        RANK() OVER (ORDER BY AVG(Salary) DESC) AS Rnk
    FROM Employees
    GROUP BY DepartmentID
)
SELECT d.DeptName, da.AvgSalary
FROM DeptAvg da
INNER JOIN Departments d ON da.DepartmentID = d.DeptID
WHERE Rnk = 1;
```

### Solution 2: Subquery with ALL
```sql
SELECT DepartmentID, AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY DepartmentID
HAVING AVG(Salary) >= ALL (
    SELECT AVG(Salary) FROM Employees GROUP BY DepartmentID
);
```

---

## 🔹 Problem 5: Top N Per Group (Top 3 Salaries Per Department)

> Find the 3 highest-paid employees in each department.

### Solution: DENSE_RANK + CTE
```sql
;WITH Ranked AS (
    SELECT 
        e.Name, e.Salary, d.DeptName,
        DENSE_RANK() OVER (PARTITION BY e.DepartmentID ORDER BY e.Salary DESC) AS Rnk
    FROM Employees e
    INNER JOIN Departments d ON e.DepartmentID = d.DeptID
)
SELECT DeptName, Name, Salary, Rnk
FROM Ranked
WHERE Rnk <= 3
ORDER BY DeptName, Rnk;
```

### Using CROSS APPLY (Alternative)
```sql
SELECT d.DeptName, top3.Name, top3.Salary
FROM Departments d
CROSS APPLY (
    SELECT TOP 3 Name, Salary
    FROM Employees e
    WHERE e.DepartmentID = d.DeptID
    ORDER BY Salary DESC
) top3;
```

---

## 🔹 Problem 6: Consecutive Days / Streak Detection

> Find employees who were present for **3 or more consecutive days**.

### Schema
```sql
CREATE TABLE Attendance (EmpID INT, AttendDate DATE);
INSERT INTO Attendance VALUES
(1,'2026-06-01'),(1,'2026-06-02'),(1,'2026-06-03'),(1,'2026-06-04'),
(1,'2026-06-06'),(1,'2026-06-07'),
(2,'2026-06-01'),(2,'2026-06-03'),(2,'2026-06-04'),(2,'2026-06-05');
```

### Solution: Island Detection (ROW_NUMBER Trick)
```sql
;WITH Grouped AS (
    SELECT 
        EmpID, AttendDate,
        DATEADD(DAY, -ROW_NUMBER() OVER (PARTITION BY EmpID ORDER BY AttendDate), AttendDate) AS GroupKey
    FROM Attendance
),
Streaks AS (
    SELECT 
        EmpID, 
        MIN(AttendDate) AS StreakStart, 
        MAX(AttendDate) AS StreakEnd,
        COUNT(*) AS ConsecutiveDays
    FROM Grouped
    GROUP BY EmpID, GroupKey
)
SELECT * FROM Streaks WHERE ConsecutiveDays >= 3;

-- EmpID | StreakStart | StreakEnd  | ConsecutiveDays
-- 1     | 2026-06-01 | 2026-06-04| 4
-- 2     | 2026-06-03 | 2026-06-05| 3
```

> [!tip] How the Island Trick Works
> If dates are consecutive, subtracting ROW_NUMBER produces the **same value** (the "group key"):
> ```
> Date       ROW_NUM   Date - ROW_NUM
> June 1     1         May 31  ← Same group
> June 2     2         May 31  ← Same group  
> June 3     3         May 31  ← Same group
> June 6     4         June 2  ← New group (gap detected!)
> ```

---

## 🔹 Problem 7: Running Total / Cumulative Sum

> Show each order with a **running total** of revenue.

```sql
SELECT 
    OrderID, OrderDate, TotalAmount,
    SUM(TotalAmount) OVER (ORDER BY OrderDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Orders
WHERE Status <> 'Cancelled'
ORDER BY OrderDate;
```

### Running Total That Resets Monthly
```sql
SELECT 
    OrderDate, TotalAmount,
    SUM(TotalAmount) OVER (
        PARTITION BY YEAR(OrderDate), MONTH(OrderDate)
        ORDER BY OrderDate
    ) AS MonthlyRunningTotal
FROM Orders;
```

---

## 🔹 Problem 8: Year-over-Year / Month-over-Month Growth

> Calculate month-over-month revenue growth percentage.

```sql
;WITH MonthlySales AS (
    SELECT 
        YEAR(OrderDate) AS Yr,
        MONTH(OrderDate) AS Mn,
        DATENAME(MONTH, OrderDate) AS MonthName,
        SUM(TotalAmount) AS Revenue
    FROM Orders
    WHERE Status <> 'Cancelled'
    GROUP BY YEAR(OrderDate), MONTH(OrderDate), DATENAME(MONTH, OrderDate)
)
SELECT 
    Yr, MonthName, Revenue,
    LAG(Revenue) OVER (ORDER BY Yr, Mn) AS PrevMonthRevenue,
    CASE 
        WHEN LAG(Revenue) OVER (ORDER BY Yr, Mn) IS NULL THEN NULL
        WHEN LAG(Revenue) OVER (ORDER BY Yr, Mn) = 0 THEN NULL
        ELSE CAST(
            (Revenue - LAG(Revenue) OVER (ORDER BY Yr, Mn)) * 100.0 
            / LAG(Revenue) OVER (ORDER BY Yr, Mn) AS DECIMAL(6,2)
        )
    END AS GrowthPct
FROM MonthlySales
ORDER BY Yr, Mn;
```

---

## 🔹 Problem 9: Pivot — Rows to Columns

> Show total sales per seller for each month as separate columns.

```sql
SELECT * FROM (
    SELECT 
        s.ShopName,
        DATENAME(MONTH, o.OrderDate) AS MonthName,
        o.TotalAmount
    FROM Orders o
    INNER JOIN OrderItems oi ON o.OrderID = oi.OrderID
    INNER JOIN Products p ON oi.ProductID = p.ProductID
    INNER JOIN Sellers s ON p.SellerID = s.SellerID
    WHERE YEAR(o.OrderDate) = 2026
) src
PIVOT (
    SUM(TotalAmount) FOR MonthName IN ([January],[February],[March],[April],[May],[June])
) pvt
ORDER BY ShopName;
```

---

## 🔹 Problem 10: Find Gaps in a Sequence

> Find missing OrderIDs in the sequence.

```sql
;WITH OrderSeq AS (
    SELECT 
        OrderID,
        LEAD(OrderID) OVER (ORDER BY OrderID) AS NextOrderID
    FROM Orders
)
SELECT 
    OrderID + 1 AS GapStart,
    NextOrderID - 1 AS GapEnd,
    NextOrderID - OrderID - 1 AS MissingCount
FROM OrderSeq
WHERE NextOrderID - OrderID > 1;
```

---

## 🔹 Problem 11: Median Salary

> Find the median salary (the middle value).

### Solution 1: PERCENTILE_CONT
```sql
SELECT DISTINCT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary) OVER () AS MedianSalary
FROM Employees;
```

### Solution 2: OFFSET/FETCH (Manual)
```sql
DECLARE @Count INT = (SELECT COUNT(*) FROM Employees);

SELECT AVG(Salary) AS MedianSalary
FROM (
    SELECT Salary
    FROM Employees
    ORDER BY Salary
    OFFSET (@Count - 1) / 2 ROWS
    FETCH NEXT 1 + (1 - @Count % 2) ROWS ONLY
) t;
```

---

## 🔹 Problem 12: Customers Who Bought All Products

> Find customers who have purchased **every** product in the Products table.

```sql
SELECT c.FullName
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
INNER JOIN OrderItems oi ON o.OrderID = oi.OrderID
GROUP BY c.CustomerID, c.FullName
HAVING COUNT(DISTINCT oi.ProductID) = (SELECT COUNT(*) FROM Products);
```

---

## 🔹 Problem 13: Recursive Manager Chain (Who Reports to Whom)

> Show the full reporting chain from CEO down to every employee.

```sql
;WITH OrgChart AS (
    -- Anchor: CEO (no manager)
    SELECT 
        EmpID, Name, ManagerID,
        0 AS Level,
        CAST(Name AS VARCHAR(500)) AS Chain
    FROM Employees
    WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive: each level of reports
    SELECT 
        e.EmpID, e.Name, e.ManagerID,
        oc.Level + 1,
        CAST(oc.Chain + ' → ' + e.Name AS VARCHAR(500))
    FROM Employees e
    INNER JOIN OrgChart oc ON e.ManagerID = oc.EmpID
)
SELECT 
    REPLICATE('  ', Level) + Name AS OrgChart,
    Level, Chain
FROM OrgChart
ORDER BY Chain;
```

---

## 🔹 Problem 14: Find Customers with No Orders

> Three equivalent approaches.

```sql
-- Method 1: LEFT JOIN + NULL check (most common)
SELECT c.FullName, c.Email
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;

-- Method 2: NOT EXISTS (best for large tables)
SELECT c.FullName, c.Email
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);

-- Method 3: EXCEPT
SELECT CustomerID FROM Customers
EXCEPT
SELECT CustomerID FROM Orders;
```

---

## 🔹 Problem 15: Unpivot — Columns to Rows

> Convert monthly columns back into rows.

```sql
-- Source table: MonthlySales (Product, Jan, Feb, Mar, ...)
SELECT Product, MonthName, SalesAmount
FROM MonthlySales
UNPIVOT (
    SalesAmount FOR MonthName IN ([Jan],[Feb],[Mar],[Apr],[May],[Jun])
) unpvt
ORDER BY Product, MonthName;
```

---

## 🔹 Problem 16: Dense Rank Salary Bands

> Categorize employees into salary bands and count them.

```sql
SELECT 
    CASE 
        WHEN Salary >= 100000 THEN 'A: 100K+'
        WHEN Salary >= 75000  THEN 'B: 75K-99K'
        WHEN Salary >= 50000  THEN 'C: 50K-74K'
        WHEN Salary >= 25000  THEN 'D: 25K-49K'
        ELSE 'E: Under 25K'
    END AS SalaryBand,
    COUNT(*) AS EmployeeCount,
    AVG(Salary) AS AvgInBand,
    MIN(Salary) AS MinInBand,
    MAX(Salary) AS MaxInBand
FROM Employees
GROUP BY CASE 
    WHEN Salary >= 100000 THEN 'A: 100K+'
    WHEN Salary >= 75000  THEN 'B: 75K-99K'
    WHEN Salary >= 50000  THEN 'C: 50K-74K'
    WHEN Salary >= 25000  THEN 'D: 25K-49K'
    ELSE 'E: Under 25K'
END
ORDER BY SalaryBand;
```

---

## 🔹 Problem 17: Self-Join — Matching Pairs

> Find all pairs of employees in the same city (no duplicates).

```sql
SELECT 
    e1.Name AS Employee1,
    e2.Name AS Employee2,
    e1.City
FROM Employees e1
INNER JOIN Employees e2 
    ON e1.City = e2.City 
    AND e1.EmpID < e2.EmpID  -- Prevent duplicates and self-pairs
ORDER BY e1.City;
```

---

## 🔹 Problem 18: Moving Average (7-Day / 30-Day)

> Calculate a 7-day moving average of daily sales.

```sql
SELECT 
    SaleDate,
    DailyRevenue,
    AVG(DailyRevenue) OVER (
        ORDER BY SaleDate 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS Avg7Day,
    AVG(DailyRevenue) OVER (
        ORDER BY SaleDate 
        ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
    ) AS Avg30Day
FROM DailySales
ORDER BY SaleDate;
```

---

## 🔹 Problem 19: Date-Based Reporting — Orders Per Weekday

> Count orders placed on each day of the week.

```sql
SELECT 
    DATENAME(WEEKDAY, OrderDate) AS DayName,
    DATEPART(WEEKDAY, OrderDate) AS DayNum,
    COUNT(*) AS OrderCount,
    SUM(TotalAmount) AS Revenue,
    AVG(TotalAmount) AS AvgOrderValue
FROM Orders
WHERE Status <> 'Cancelled'
GROUP BY DATENAME(WEEKDAY, OrderDate), DATEPART(WEEKDAY, OrderDate)
ORDER BY DayNum;
```

### Bonus: Fill Missing Dates (No Orders on Some Days)
```sql
;WITH AllDates AS (
    SELECT CAST('2026-01-01' AS DATE) AS dt
    UNION ALL
    SELECT DATEADD(DAY, 1, dt) FROM AllDates WHERE dt < '2026-06-30'
)
SELECT 
    ad.dt AS OrderDate,
    DATENAME(WEEKDAY, ad.dt) AS DayName,
    ISNULL(COUNT(o.OrderID), 0) AS OrderCount,
    ISNULL(SUM(o.TotalAmount), 0) AS Revenue
FROM AllDates ad
LEFT JOIN Orders o ON CAST(o.OrderDate AS DATE) = ad.dt AND o.Status <> 'Cancelled'
GROUP BY ad.dt, DATENAME(WEEKDAY, ad.dt)
ORDER BY ad.dt
OPTION (MAXRECURSION 366);
```

---

## 🔹 Problem 20: String Parsing — Extract Domain from Email

```sql
SELECT 
    Email,
    -- Extract domain: everything after @
    SUBSTRING(Email, CHARINDEX('@', Email) + 1, LEN(Email)) AS Domain,
    -- Extract username: everything before @
    LEFT(Email, CHARINDEX('@', Email) - 1) AS Username,
    -- Count emails per domain
    COUNT(*) OVER (PARTITION BY SUBSTRING(Email, CHARINDEX('@', Email) + 1, LEN(Email))) AS DomainCount
FROM Customers;
```

---

## 🔹 Problem 21: Date Difference — Employee Tenure with Formatting

```sql
SELECT 
    Name,
    HireDate,
    DATEDIFF(YEAR, HireDate, GETDATE()) 
        - CASE WHEN DATEADD(YEAR, DATEDIFF(YEAR, HireDate, GETDATE()), HireDate) > GETDATE() 
               THEN 1 ELSE 0 END AS Years,
    DATEDIFF(MONTH, HireDate, GETDATE()) % 12 AS Months,
    DATEDIFF(DAY, HireDate, GETDATE()) AS TotalDays,
    CONCAT(
        DATEDIFF(YEAR, HireDate, GETDATE()) - 
            CASE WHEN DATEADD(YEAR, DATEDIFF(YEAR, HireDate, GETDATE()), HireDate) > GETDATE() 
                 THEN 1 ELSE 0 END,
        ' yrs, ',
        DATEDIFF(MONTH, HireDate, GETDATE()) % 12,
        ' mos'
    ) AS TenureFormatted
FROM Employees
ORDER BY HireDate;
```

---

## 🔹 Problem 22: Dynamic Ranking with Ties — Competition Style

> In a competition, if two people tie for 1st, the next rank should be 3rd (not 2nd).

```sql
SELECT 
    Name, Score,
    RANK() OVER (ORDER BY Score DESC) AS CompetitionRank,
    DENSE_RANK() OVER (ORDER BY Score DESC) AS DenseRank,
    ROW_NUMBER() OVER (ORDER BY Score DESC) AS RowNum
FROM Contestants;

-- Score: 100, 100, 95, 90
-- RANK:  1,   1,   3,  4   ← Competition style (skips 2)
-- DENSE: 1,   1,   2,  3   ← No gaps
-- ROW#:  1,   2,   3,  4   ← Always unique
```

---

## 🔹 Problem 23: Conditional Aggregation (Pivot Without PIVOT)

> Show male/female counts and avg salary per department — in columns.

```sql
SELECT 
    d.DeptName,
    COUNT(*) AS TotalEmployees,
    SUM(CASE WHEN e.Gender = 'M' THEN 1 ELSE 0 END) AS Males,
    SUM(CASE WHEN e.Gender = 'F' THEN 1 ELSE 0 END) AS Females,
    AVG(CASE WHEN e.Gender = 'M' THEN e.Salary END) AS AvgMaleSalary,
    AVG(CASE WHEN e.Gender = 'F' THEN e.Salary END) AS AvgFemaleSalary
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID
GROUP BY d.DeptName
ORDER BY d.DeptName;
```

---

## 🔹 Problem 24: Percentage of Total

> Show each product's revenue as a percentage of total and category total.

```sql
SELECT 
    p.ProductName,
    c.CategoryName,
    SUM(oi.LineTotal) AS ProductRevenue,
    CAST(SUM(oi.LineTotal) * 100.0 / SUM(SUM(oi.LineTotal)) OVER () AS DECIMAL(5,2)) AS PctOfTotal,
    CAST(SUM(oi.LineTotal) * 100.0 / SUM(SUM(oi.LineTotal)) OVER (PARTITION BY c.CategoryID) AS DECIMAL(5,2)) AS PctOfCategory
FROM Products p
INNER JOIN Categories c ON p.CategoryID = c.CategoryID
INNER JOIN OrderItems oi ON p.ProductID = oi.ProductID
INNER JOIN Orders o ON oi.OrderID = o.OrderID
WHERE o.Status = 'Delivered'
GROUP BY p.ProductID, p.ProductName, c.CategoryID, c.CategoryName
ORDER BY c.CategoryName, ProductRevenue DESC;
```

---

## 🔹 Problem 25: String — Reverse Words in a Sentence

```sql
DECLARE @Input VARCHAR(200) = 'Hello World SQL Server';

-- SQL Server 2017+ (STRING_AGG + STRING_SPLIT)
SELECT STRING_AGG(value, ' ') WITHIN GROUP (ORDER BY ordinal DESC) AS Reversed
FROM STRING_SPLIT(@Input, ' ', 1);
-- Output: Server SQL World Hello
```

---

## 🔹 Quick Reference — Problem ↔ Technique Mapping

| Problem Type | Key Technique | Notes |
|-------------|---------------|-------|
| Nth Highest/Lowest | `DENSE_RANK()` + CTE | [[11 - Window Functions]] |
| Duplicates | `ROW_NUMBER()` + PARTITION BY | Delete with CTE |
| Top N Per Group | `DENSE_RANK()` PARTITION BY group | Or CROSS APPLY TOP N |
| Consecutive Days / Streaks | ROW_NUMBER island trick | Date − ROW_NUMBER = group key |
| Running Total | `SUM() OVER (ORDER BY ... ROWS ...)` | [[11 - Window Functions]] |
| Month-over-Month Growth | `LAG()` | [[11 - Window Functions]] |
| Gaps in Sequence | `LEAD()` | Compare current vs next |
| Median | `PERCENTILE_CONT(0.5)` | [[11 - Window Functions]] |
| Rows ↔ Columns | `PIVOT` / `UNPIVOT` | Or conditional aggregation |
| Hierarchies | Recursive CTE | [[15 - CTEs (Common Table Expressions)]] |
| "Not in" patterns | `LEFT JOIN + IS NULL` / `NOT EXISTS` / `EXCEPT` | [[16 - Subqueries and Correlated Subqueries]] |
| Percentage of Total | `SUM() OVER ()` as denominator | [[11 - Window Functions]] |
| String parsing | `CHARINDEX` + `SUBSTRING` | [[10 - String Functions]] |
| Date calculations | `DATEDIFF` + `DATEADD` | [[09 - Date Functions]] |

---

## 🏷️ Tags
#sql #problems #interview #practice #solutions #windowfunctions #cte #ranking #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[Lab Exam - Sample Paper]] | [[Lab Exam - Solutions]]
