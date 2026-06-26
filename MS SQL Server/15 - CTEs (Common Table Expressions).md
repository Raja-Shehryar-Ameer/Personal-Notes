# 🔄 CTEs (Common Table Expressions)

> **Navigation:** [[00 - Index]] → CTEs
> **Related:** [[14 - Set Operations]] | [[11 - Window Functions]] | [[04 - User Defined Functions]]

---

## 📌 What is a CTE?

A **Common Table Expression (CTE)** is a temporary, named result set defined within a single SQL statement. Think of it as an **inline view** or a **temporary table that exists only for one query**.

### Why Use CTEs?

| Benefit | Description |
|---------|-------------|
| **Readability** | Break complex queries into logical, named steps |
| **Reusability** | Reference the same CTE multiple times in one query |
| **Recursion** | The **only** way to write recursive queries in T-SQL |
| **Simplification** | Replace deeply nested subqueries |
| **Maintainability** | Easier to debug and modify step-by-step |

---

## 🔹 1. Basic CTE Syntax

```sql
;WITH CTE_Name (Column1, Column2, ...)  -- Column list is optional
AS
(
    -- CTE query definition
    SELECT Column1, Column2, ...
    FROM SomeTable
    WHERE SomeCondition
)
-- Main query that uses the CTE (MUST come immediately after)
SELECT * FROM CTE_Name;
```

> [!important]
> - The **semicolon before `WITH`** (`;WITH`) is a best practice. If a previous statement isn't terminated with `;`, the `WITH` keyword is ambiguous (SQL Server also uses `WITH` for table hints).
> - The **main query must immediately follow** the CTE definition. You cannot put other statements between the CTE and its consuming query.

---

## 🔹 2. Simple CTE Examples

### Replace a Subquery
```sql
-- Without CTE (nested subquery):
SELECT * FROM (
    SELECT 
        EmployeeID, FirstName, Salary,
        AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvgSalary
    FROM Employees
) sub
WHERE Salary > DeptAvgSalary;

-- With CTE (much cleaner):
;WITH EmployeeStats AS (
    SELECT 
        EmployeeID, FirstName, Salary, DepartmentID,
        AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvgSalary
    FROM Employees
)
SELECT EmployeeID, FirstName, Salary, DeptAvgSalary
FROM EmployeeStats
WHERE Salary > DeptAvgSalary;
```

### Basic Aggregation CTE
```sql
;WITH DeptSummary AS (
    SELECT 
        DepartmentID,
        COUNT(*) AS EmpCount,
        SUM(Salary) AS TotalSalary,
        AVG(Salary) AS AvgSalary,
        MIN(Salary) AS MinSalary,
        MAX(Salary) AS MaxSalary
    FROM Employees
    WHERE IsActive = 1
    GROUP BY DepartmentID
)
SELECT 
    d.DeptName,
    ds.EmpCount,
    ds.TotalSalary,
    ds.AvgSalary,
    ds.MinSalary,
    ds.MaxSalary
FROM DeptSummary ds
INNER JOIN Departments d ON ds.DepartmentID = d.DeptID
WHERE ds.EmpCount >= 3
ORDER BY ds.TotalSalary DESC;
```

---

## 🔹 3. Multiple CTEs

You can define **multiple CTEs** separated by commas. Later CTEs can reference earlier ones.

```sql
;WITH 
-- CTE 1: Active employees with department info
ActiveEmployees AS (
    SELECT 
        e.EmployeeID, e.FirstName, e.LastName, e.Salary,
        e.DepartmentID, d.DeptName
    FROM Employees e
    INNER JOIN Departments d ON e.DepartmentID = d.DeptID
    WHERE e.IsActive = 1
),

-- CTE 2: Department statistics (references CTE 1)
DeptStats AS (
    SELECT 
        DepartmentID,
        DeptName,
        COUNT(*) AS EmpCount,
        AVG(Salary) AS AvgSalary,
        MAX(Salary) AS MaxSalary
    FROM ActiveEmployees  -- ← References first CTE
    GROUP BY DepartmentID, DeptName
),

-- CTE 3: Top earners per department (references CTE 1)
TopEarners AS (
    SELECT 
        ae.DepartmentID,
        ae.FirstName + ' ' + ae.LastName AS TopEarnerName,
        ae.Salary AS TopSalary,
        ROW_NUMBER() OVER (PARTITION BY ae.DepartmentID ORDER BY ae.Salary DESC) AS Rnk
    FROM ActiveEmployees ae  -- ← References first CTE
)

-- Final query: combine CTE 2 and CTE 3
SELECT 
    ds.DeptName,
    ds.EmpCount,
    ds.AvgSalary,
    te.TopEarnerName,
    te.TopSalary,
    te.TopSalary - ds.AvgSalary AS AboveAvgBy
FROM DeptStats ds
LEFT JOIN TopEarners te ON ds.DepartmentID = te.DepartmentID AND te.Rnk = 1
ORDER BY ds.AvgSalary DESC;
```

> [!tip]
> Multiple CTEs act like a **pipeline** — each CTE can build on the previous one, making complex queries very readable.

---

## 🔹 4. CTE with DML Operations

CTEs can be used with [[07 - DML Operations|INSERT, UPDATE, DELETE]] — not just SELECT.

### CTE with UPDATE
```sql
-- Give a 15% raise to the lowest paid employee in each department
;WITH LowestPaid AS (
    SELECT 
        EmployeeID, Salary, DepartmentID,
        ROW_NUMBER() OVER (PARTITION BY DepartmentID ORDER BY Salary ASC) AS Rnk
    FROM Employees
    WHERE IsActive = 1
)
UPDATE LowestPaid
SET Salary = Salary * 1.15
WHERE Rnk = 1;
```

### CTE with DELETE
```sql
-- Delete duplicate emails, keeping the row with the lowest ID
;WITH Duplicates AS (
    SELECT 
        EmployeeID, Email,
        ROW_NUMBER() OVER (PARTITION BY Email ORDER BY EmployeeID ASC) AS RowNum
    FROM Employees
)
DELETE FROM Duplicates
WHERE RowNum > 1;
-- Keeps the first occurrence (RowNum = 1), deletes all others
```

### CTE with INSERT
```sql
;WITH MonthlySummary AS (
    SELECT 
        YEAR(OrderDate) AS OrderYear,
        MONTH(OrderDate) AS OrderMonth,
        COUNT(*) AS OrderCount,
        SUM(TotalAmount) AS Revenue
    FROM Orders
    WHERE Status = 'Delivered'
    GROUP BY YEAR(OrderDate), MONTH(OrderDate)
)
INSERT INTO RevenueReport (ReportYear, ReportMonth, OrderCount, Revenue, GeneratedAt)
SELECT OrderYear, OrderMonth, OrderCount, Revenue, GETDATE()
FROM MonthlySummary;
```

---

## 🔹 5. Recursive CTEs

Recursive CTEs are the **most powerful feature** — they reference themselves to build hierarchical or iterative results.

### Structure of a Recursive CTE
```sql
;WITH RecursiveCTE AS (
    -- ANCHOR MEMBER: the starting point (base case)
    SELECT columns
    FROM BaseTable
    WHERE StartCondition

    UNION ALL

    -- RECURSIVE MEMBER: references the CTE itself
    SELECT columns
    FROM BaseTable
    INNER JOIN RecursiveCTE ON JoinCondition  -- Self-reference!
)
SELECT * FROM RecursiveCTE
OPTION (MAXRECURSION 100);  -- Safety limit (default: 100)
```

### Example 1: Employee Hierarchy (Org Chart)
```sql
;WITH OrgChart AS (
    -- Anchor: CEO (no manager)
    SELECT 
        EmployeeID, 
        FirstName + ' ' + LastName AS FullName,
        ManagerID, 
        0 AS Level,
        CAST(FirstName + ' ' + LastName AS VARCHAR(500)) AS HierarchyPath
    FROM Employees
    WHERE ManagerID IS NULL  -- Top-level (CEO)

    UNION ALL

    -- Recursive: subordinates
    SELECT 
        e.EmployeeID, 
        e.FirstName + ' ' + e.LastName,
        e.ManagerID, 
        oc.Level + 1,
        CAST(oc.HierarchyPath + ' → ' + e.FirstName + ' ' + e.LastName AS VARCHAR(500))
    FROM Employees e
    INNER JOIN OrgChart oc ON e.ManagerID = oc.EmployeeID
)
SELECT 
    REPLICATE('    ', Level) + FullName AS OrgChart,  -- Indented display
    Level,
    HierarchyPath
FROM OrgChart
ORDER BY HierarchyPath;

-- Output:
-- Ahmad Ali (CEO)                Level 0
--     Sara Khan (VP Engineering) Level 1
--         Usman Raza (Dev Lead)  Level 2
--             Fatima Noor (SDE)  Level 3
--     Bilal Ahmed (VP Sales)     Level 1
```

### Example 2: Number Series Generator
```sql
-- Generate numbers 1 to 100
;WITH NumberSeries AS (
    SELECT 1 AS Num                  -- Anchor: start at 1
    UNION ALL
    SELECT Num + 1 FROM NumberSeries -- Recursive: increment
    WHERE Num < 100                  -- Termination condition
)
SELECT Num FROM NumberSeries
OPTION (MAXRECURSION 100);
```

### Example 3: Date Series Generator
```sql
-- Generate all dates in 2026
;WITH DateSeries AS (
    SELECT CAST('2026-01-01' AS DATE) AS dt    -- Anchor
    UNION ALL
    SELECT DATEADD(DAY, 1, dt) FROM DateSeries  -- Recursive
    WHERE dt < '2026-12-31'                     -- Stop condition
)
SELECT 
    dt AS CalendarDate,
    DATENAME(WEEKDAY, dt) AS DayName,
    DATEPART(WEEK, dt) AS WeekNum,
    DATENAME(MONTH, dt) AS MonthName,
    CASE WHEN DATEPART(WEEKDAY, dt) IN (1, 7) THEN 'Weekend' ELSE 'Weekday' END AS DayType
FROM DateSeries
OPTION (MAXRECURSION 366);  -- 365 or 366 days
```

### Example 4: Bill of Materials (BOM) Explosion
```sql
-- Product composed of sub-parts, which have their own sub-parts
;WITH BOM AS (
    -- Anchor: top-level product
    SELECT 
        ComponentID, ComponentName, ParentID,
        Quantity, UnitCost,
        1 AS BOMLevel,
        Quantity AS TotalQty,
        CAST(Quantity * UnitCost AS DECIMAL(18,2)) AS TotalCost
    FROM Components
    WHERE ParentID IS NULL AND ComponentID = 1  -- Start from product #1

    UNION ALL

    -- Recursive: sub-components
    SELECT 
        c.ComponentID, c.ComponentName, c.ParentID,
        c.Quantity, c.UnitCost,
        b.BOMLevel + 1,
        b.TotalQty * c.Quantity,
        CAST(b.TotalQty * c.Quantity * c.UnitCost AS DECIMAL(18,2))
    FROM Components c
    INNER JOIN BOM b ON c.ParentID = b.ComponentID
)
SELECT 
    REPLICATE('  ', BOMLevel - 1) + ComponentName AS Component,
    BOMLevel, TotalQty, UnitCost, TotalCost
FROM BOM
ORDER BY BOMLevel, ComponentName;
```

### Example 5: Category Tree (Nested Categories)
```sql
;WITH CategoryTree AS (
    -- Anchor: top-level categories
    SELECT 
        CategoryID, CategoryName, ParentCategoryID,
        0 AS Depth,
        CAST(CategoryName AS VARCHAR(500)) AS FullPath
    FROM Categories
    WHERE ParentCategoryID IS NULL

    UNION ALL

    -- Recursive: child categories
    SELECT 
        c.CategoryID, c.CategoryName, c.ParentCategoryID,
        ct.Depth + 1,
        CAST(ct.FullPath + ' > ' + c.CategoryName AS VARCHAR(500))
    FROM Categories c
    INNER JOIN CategoryTree ct ON c.ParentCategoryID = ct.CategoryID
)
SELECT 
    REPLICATE('  ', Depth) + CategoryName AS Category,
    FullPath,
    Depth
FROM CategoryTree
ORDER BY FullPath;

-- Output:
-- Electronics
--   Computers
--     Laptops
--     Desktops
--   Mobile Phones
--     Smartphones
--     Feature Phones
-- Clothing
--   Men
--   Women
```

### Example 6: Fibonacci Sequence
```sql
;WITH Fibonacci AS (
    SELECT 
        1 AS N, 
        CAST(0 AS BIGINT) AS FibN, 
        CAST(1 AS BIGINT) AS NextFib
    
    UNION ALL
    
    SELECT 
        N + 1, 
        NextFib, 
        FibN + NextFib
    FROM Fibonacci
    WHERE N < 50
)
SELECT N, FibN AS FibonacciNumber
FROM Fibonacci
OPTION (MAXRECURSION 50);

-- N  | FibonacciNumber
-- 1  | 0
-- 2  | 1
-- 3  | 1
-- 4  | 2
-- 5  | 3
-- 6  | 5
-- 7  | 8
-- ...
```

---

## 🔹 6. MAXRECURSION Option

Controls the maximum recursion depth (default: 100).

```sql
-- Default: 100 recursions max
;WITH Numbers AS (
    SELECT 1 AS N
    UNION ALL
    SELECT N + 1 FROM Numbers WHERE N < 200
)
SELECT * FROM Numbers;
-- ERROR: max recursion 100 reached!

-- Fix: increase limit
;WITH Numbers AS (
    SELECT 1 AS N
    UNION ALL
    SELECT N + 1 FROM Numbers WHERE N < 200
)
SELECT * FROM Numbers
OPTION (MAXRECURSION 200);  -- Allows up to 200

-- Unlimited recursion (DANGEROUS — can cause infinite loop!)
OPTION (MAXRECURSION 0);
```

> [!warning]
> `MAXRECURSION 0` means **unlimited**. Only use when you are 100% sure your termination condition is correct. A missing or wrong termination condition will make the query run forever!

---

## 🔹 7. CTE Scope Rules

```sql
-- CTE only exists for the IMMEDIATELY FOLLOWING statement
;WITH MyCTE AS (
    SELECT 1 AS Val
)
SELECT * FROM MyCTE;  -- ✅ Works

SELECT * FROM MyCTE;  -- ❌ ERROR: MyCTE is no longer defined

-- CTE cannot be nested INSIDE subqueries
;WITH MyCTE AS (SELECT 1 AS Val)
SELECT * FROM (
    SELECT * FROM MyCTE    -- ✅ Works (CTE referenced inside subquery)
) sub;

-- Multiple references in one query
;WITH EmpCTE AS (
    SELECT EmployeeID, Salary, DepartmentID FROM Employees
)
SELECT 
    a.EmployeeID, a.Salary,
    b.AvgSalary
FROM EmpCTE a
CROSS JOIN (
    SELECT AVG(Salary) AS AvgSalary FROM EmpCTE  -- ✅ Same CTE referenced again
) b
WHERE a.Salary > b.AvgSalary;
```

---

## 🔹 8. CTEs vs Subqueries vs Temp Tables vs Table Variables

| Feature | CTE | Subquery | Temp Table (#) | Table Variable (@) |
|---------|-----|----------|----------------|-------------------|
| Scope | Single statement | Single location | Session | Batch |
| Reusability in query | ✅ Multiple refs | ❌ Must repeat | ✅ Any query | ✅ Any query |
| Recursion | ✅ Yes | ❌ No | ❌ No | ❌ No |
| Indexing | ❌ No | ❌ No | ✅ All types | ⚠️ PK/Unique only |
| Statistics | ❌ No | ❌ No | ✅ Yes | ❌ No |
| Performance (large data) | ⚠️ Re-evaluated each ref | ⚠️ Re-evaluated | ✅ Materialized | ⚠️ Small data only |
| Persists across statements | ❌ No | ❌ No | ✅ Yes | ✅ Yes (batch) |
| In [[04 - User Defined Functions\|Functions]] | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes |

### When to Use Each

| Scenario | Best Choice |
|----------|-------------|
| Break a complex query into steps | CTE |
| Reference result multiple times in ONE query | CTE |
| Hierarchical/recursive data | CTE (recursive) |
| Intermediate results used across MULTIPLE queries | Temp Table |
| Small lookup data in a batch | Table Variable |
| Need indexes for performance | Temp Table |
| Inside a function | CTE or Table Variable |

> [!important]
> CTEs are **NOT materialized** — they are inlined into the query plan. If you reference a CTE multiple times, it may be **executed multiple times**. For large CTEs referenced repeatedly, consider a temp table instead.

---

## 🔹 9. CTE in Views and Functions

### CTE in a View
```sql
CREATE VIEW vw_TopEarners
AS
    WITH RankedEmps AS (
        SELECT 
            EmployeeID, FirstName, LastName, Salary, DepartmentID,
            DENSE_RANK() OVER (PARTITION BY DepartmentID ORDER BY Salary DESC) AS DeptRank
        FROM Employees
        WHERE IsActive = 1
    )
    SELECT EmployeeID, FirstName, LastName, Salary, DepartmentID, DeptRank
    FROM RankedEmps
    WHERE DeptRank <= 3;
GO

SELECT * FROM vw_TopEarners ORDER BY DepartmentID, DeptRank;
```

### CTE in a Function
```sql
CREATE FUNCTION dbo.fn_GetSubordinates(@ManagerID INT)
RETURNS TABLE
AS
RETURN
(
    WITH SubordinateCTE AS (
        -- Direct reports
        SELECT EmployeeID, FirstName, LastName, ManagerID, 1 AS Level
        FROM Employees
        WHERE ManagerID = @ManagerID

        UNION ALL

        -- Indirect reports (recursive)
        SELECT e.EmployeeID, e.FirstName, e.LastName, e.ManagerID, s.Level + 1
        FROM Employees e
        INNER JOIN SubordinateCTE s ON e.ManagerID = s.EmployeeID
    )
    SELECT * FROM SubordinateCTE
);
GO

-- Usage: all subordinates of manager #1
SELECT * FROM dbo.fn_GetSubordinates(1) ORDER BY Level, LastName;
```

---

## 🔹 10. CTE Anti-Patterns and Common Mistakes

### ❌ Missing Semicolon Before WITH
```sql
SELECT * FROM Employees

WITH CTE AS (SELECT 1 AS Val)  -- ❌ ERROR: WITH is ambiguous
SELECT * FROM CTE;

-- ✅ Fix: add semicolon
SELECT * FROM Employees;

;WITH CTE AS (SELECT 1 AS Val)
SELECT * FROM CTE;
```

### ❌ Infinite Recursion
```sql
;WITH InfiniteLoop AS (
    SELECT 1 AS N
    UNION ALL
    SELECT N + 1 FROM InfiniteLoop  -- No WHERE clause = infinite!
)
SELECT * FROM InfiniteLoop;
-- ERROR: max recursion 100 exhausted

-- ✅ Fix: always include a termination condition
;WITH SafeLoop AS (
    SELECT 1 AS N
    UNION ALL
    SELECT N + 1 FROM SafeLoop WHERE N < 50  -- ← Termination!
)
SELECT * FROM SafeLoop;
```

### ❌ Using CTE After Another Statement
```sql
;WITH MyCTE AS (SELECT 1 AS Val)
PRINT 'Hello';          -- ❌ ERROR: CTE must be followed by SELECT/INSERT/UPDATE/DELETE
SELECT * FROM MyCTE;

-- ✅ Fix: CTE → consuming query must be immediate
;WITH MyCTE AS (SELECT 1 AS Val)
SELECT * FROM MyCTE;
PRINT 'Hello';
```

### ❌ Expecting CTE to be Materialized
```sql
;WITH ExpensiveCTE AS (
    SELECT *, ROW_NUMBER() OVER (ORDER BY NEWID()) AS Rnd
    FROM LargeTable  -- 10 million rows
)
-- ⚠️ This CTE runs TWICE (once per reference)
SELECT a.*, b.TotalCount
FROM ExpensiveCTE a
CROSS JOIN (SELECT COUNT(*) AS TotalCount FROM ExpensiveCTE) b
WHERE a.Rnd <= 100;

-- ✅ Fix: use temp table for large data referenced multiple times
SELECT *, ROW_NUMBER() OVER (ORDER BY NEWID()) AS Rnd
INTO #TempResult
FROM LargeTable;

SELECT a.*, b.TotalCount
FROM #TempResult a
CROSS JOIN (SELECT COUNT(*) AS TotalCount FROM #TempResult) b
WHERE a.Rnd <= 100;

DROP TABLE #TempResult;
```

---

## 🔹 11. Complete Real-World Examples

### Paginated Search Results
```sql
;WITH FilteredProducts AS (
    SELECT 
        p.ProductID, p.ProductName, p.Price,
        c.CategoryName, s.ShopName,
        AVG(r.Rating) AS AvgRating,
        COUNT(r.ReviewID) AS ReviewCount,
        ROW_NUMBER() OVER (ORDER BY p.Price DESC) AS RowNum,
        COUNT(*) OVER () AS TotalResults
    FROM Products p
    INNER JOIN Categories c ON p.CategoryID = c.CategoryID
    INNER JOIN Sellers s ON p.SellerID = s.SellerID
    LEFT JOIN Reviews r ON p.ProductID = r.ProductID
    WHERE p.IsAvailable = 1
      AND p.Price BETWEEN 1000 AND 50000
      AND c.CategoryName = 'Electronics'
    GROUP BY p.ProductID, p.ProductName, p.Price, c.CategoryName, s.ShopName
)
SELECT *
FROM FilteredProducts
WHERE RowNum BETWEEN 21 AND 40  -- Page 2 (20 per page)
ORDER BY RowNum;
```

### Running Totals with Reset
```sql
;WITH DailySales AS (
    SELECT 
        CAST(OrderDate AS DATE) AS SaleDate,
        SUM(TotalAmount) AS DailyRevenue
    FROM Orders
    WHERE Status = 'Delivered'
    GROUP BY CAST(OrderDate AS DATE)
),
MonthlyCumulative AS (
    SELECT 
        SaleDate,
        DailyRevenue,
        YEAR(SaleDate) AS SaleYear,
        MONTH(SaleDate) AS SaleMonth,
        SUM(DailyRevenue) OVER (
            PARTITION BY YEAR(SaleDate), MONTH(SaleDate)
            ORDER BY SaleDate
        ) AS MTD_Revenue,  -- Month-to-Date
        SUM(DailyRevenue) OVER (
            PARTITION BY YEAR(SaleDate)
            ORDER BY SaleDate
        ) AS YTD_Revenue   -- Year-to-Date
    FROM DailySales
)
SELECT 
    SaleDate,
    FORMAT(DailyRevenue, 'N0') AS DailyRev,
    FORMAT(MTD_Revenue, 'N0') AS MonthToDate,
    FORMAT(YTD_Revenue, 'N0') AS YearToDate
FROM MonthlyCumulative
ORDER BY SaleDate;
```

### Find Gaps in Sequences
```sql
-- Find missing OrderIDs (gaps in identity sequence)
;WITH OrderSequence AS (
    SELECT 
        OrderID,
        LEAD(OrderID) OVER (ORDER BY OrderID) AS NextOrderID
    FROM Orders
)
SELECT 
    OrderID AS LastIDBeforeGap,
    NextOrderID AS FirstIDAfterGap,
    NextOrderID - OrderID - 1 AS MissingCount
FROM OrderSequence
WHERE NextOrderID - OrderID > 1
ORDER BY OrderID;
```

---

## 🔹 12. Quick Reference

| Pattern | Use Case |
|---------|----------|
| `WITH cte AS (...) SELECT` | Break complex queries into steps |
| `WITH cte AS (...) UPDATE` | Update based on computed results |
| `WITH cte AS (...) DELETE` | Delete duplicates, prune data |
| Multiple CTEs (`,` separated) | Build pipeline of transformations |
| Recursive CTE (`UNION ALL` self-ref) | Hierarchies, sequences, graphs |
| CTE + `ROW_NUMBER()` | Pagination, dedup, top-N |
| CTE in VIEW | Reusable complex logic |
| CTE in TVF | Parameterized recursive queries |

---

## 🏷️ Tags
#sql #cte #recursive #hierarchy #with #commonTableExpression #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[14 - Set Operations]] | [[11 - Window Functions]] | [[07 - DML Operations]]
