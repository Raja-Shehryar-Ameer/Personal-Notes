# 🖼️ Views in MS SQL Server

> **Navigation:** [[00 - Index]] → Views
> **Related:** [[08 - DDL Operations]] | [[17 - JOINs]] | [[04 - User Defined Functions]] | [[19 - Indexes and Performance]]

---

## 📌 What is a View?

A View is a **virtual table** whose contents are defined by a `SELECT` query. It doesn't store data itself (unless it's an Indexed View) — the data is dynamically retrieved from the underlying base tables each time the view is queried.

Think of it as a **saved query with a name** that you can use exactly like a table.

### Why Use Views?

| Benefit | Description |
|---------|-------------|
| **Security** | Hide sensitive columns (salaries, passwords) — grant access to the view, not the table |
| **Simplicity** | Wrap complex multi-table JOINs behind a simple name |
| **Consistency** | Everyone uses the same business logic (e.g., what counts as "Active Customer") |
| **Abstraction** | If underlying tables change, update the view — applications don't break |
| **Reusability** | Define once, use in many queries, reports, and procedures |

---

## 🔹 1. Creating Views — Syntax and Basics

### Full Syntax
```sql
CREATE VIEW [schema_name.]view_name
    [(column_alias_1, column_alias_2, ...)]  -- Optional column aliases
    [WITH ENCRYPTION]                         -- Hide view definition
    [WITH SCHEMABINDING]                      -- Lock dependent table schemas
AS
    SELECT_statement
    [WITH CHECK OPTION];                      -- Enforce filter on DML
GO
```

### Basic View
```sql
CREATE VIEW vw_ActiveEmployees
AS
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    DepartmentID,
    HireDate,
    Salary
FROM Employees
WHERE IsActive = 1;
GO

-- Query it just like a table
SELECT * FROM vw_ActiveEmployees;

-- Use in JOINs
SELECT v.FirstName, d.DeptName
FROM vw_ActiveEmployees v
INNER JOIN Departments d ON v.DepartmentID = d.DeptID;

-- Use in WHERE
SELECT * FROM vw_ActiveEmployees WHERE Salary > 50000;
```

### View with Column Aliases
```sql
-- Method 1: Column list after view name
CREATE VIEW vw_EmployeeSummary (EmpID, FullName, Department, AnnualSalary)
AS
SELECT 
    e.EmployeeID,
    e.FirstName + ' ' + e.LastName,
    d.DeptName,
    e.Salary * 12
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
GO

-- Method 2: Aliases in SELECT (more common)
CREATE VIEW vw_EmployeeSummary2
AS
SELECT 
    e.EmployeeID AS EmpID,
    e.FirstName + ' ' + e.LastName AS FullName,
    d.DeptName AS Department,
    e.Salary * 12 AS AnnualSalary
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
GO
```

### View with Complex Multi-Table JOINs
```sql
CREATE VIEW vw_OrderDetails
AS
SELECT 
    o.OrderID,
    o.OrderDate,
    o.Status,
    c.FullName AS CustomerName,
    c.City AS CustomerCity,
    p.ProductName,
    cat.CategoryName,
    s.ShopName AS SellerName,
    oi.Quantity,
    oi.UnitPrice,
    oi.LineTotal,
    o.TotalAmount,
    ISNULL(pay.PaymentMethod, 'Unpaid') AS PaymentMethod,
    ISNULL(pay.PaymentStatus, 'N/A') AS PaymentStatus,
    ISNULL(sh.Carrier, 'Not Shipped') AS Carrier,
    sh.TrackingNumber,
    sh.ShipmentStatus
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID
INNER JOIN OrderItems oi ON o.OrderID = oi.OrderID
INNER JOIN Products p ON oi.ProductID = p.ProductID
INNER JOIN Categories cat ON p.CategoryID = cat.CategoryID
INNER JOIN Sellers s ON p.SellerID = s.SellerID
LEFT JOIN Payments pay ON o.OrderID = pay.OrderID
LEFT JOIN Shipments sh ON o.OrderID = sh.OrderID;
GO

-- Now a 7-table JOIN is as simple as:
SELECT * FROM vw_OrderDetails WHERE Status = 'Delivered';
```

---

## 🔹 2. Altering and Dropping Views

### ALTER VIEW
`ALTER VIEW` completely **replaces** the view definition. You must rewrite the entire SELECT.

```sql
ALTER VIEW vw_ActiveEmployees
AS
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Email,          -- Added new column
    DepartmentID,
    HireDate,
    Salary
FROM Employees
WHERE IsActive = 1;
GO
```

### CREATE OR ALTER (SQL Server 2016 SP1+)
```sql
-- Creates the view if it doesn't exist, alters it if it does
CREATE OR ALTER VIEW vw_ActiveEmployees
AS
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
WHERE IsActive = 1;
GO
```

### DROP VIEW
```sql
-- Drop a single view
DROP VIEW vw_ActiveEmployees;

-- Safe drop (SQL Server 2016+)
DROP VIEW IF EXISTS vw_ActiveEmployees;

-- Drop multiple views at once
DROP VIEW vw_View1, vw_View2, vw_View3;
```

> [!tip]
> Use `CREATE OR ALTER` in scripts instead of `DROP` + `CREATE`. Dropping a view removes all its permissions, which you'd have to re-grant. `ALTER` preserves permissions.

---

## 🔹 3. Updatable Views (DML Through Views)

You can perform `INSERT`, `UPDATE`, and `DELETE` on views, and the changes apply to the **underlying base tables**.

### Rules for Updatable Views

> [!important]
> A view is updatable ONLY if:
> 1. The DML affects **exactly one base table** at a time
> 2. No aggregates (`SUM`, `AVG`, `COUNT`, `MIN`, `MAX`)
> 3. No `GROUP BY`, `HAVING`, `DISTINCT`, or `TOP` (with `WITH TIES`)
> 4. No `UNION`, `INTERSECT`, or `EXCEPT`
> 5. No computed/derived columns (like `FirstName + LastName`)
> 6. No subqueries in SELECT list
> 7. All NOT NULL columns without defaults must be in the view

### UPDATE Through a View
```sql
CREATE VIEW vw_EmployeeBasic
AS
SELECT EmployeeID, FirstName, LastName, Salary, DepartmentID
FROM Employees
WHERE IsActive = 1;
GO

-- ✅ Works: updates the base Employees table
UPDATE vw_EmployeeBasic
SET Salary = 75000
WHERE EmployeeID = 101;

-- Verify
SELECT * FROM Employees WHERE EmployeeID = 101;
-- Salary is now 75000
```

### INSERT Through a View
```sql
-- ✅ Works if all required columns are in the view or have defaults
INSERT INTO vw_EmployeeBasic (FirstName, LastName, Salary, DepartmentID)
VALUES ('Zain', 'Haider', 55000, 3);
-- Inserts into the base Employees table
```

### DELETE Through a View
```sql
-- ✅ Works: deletes from the base table
DELETE FROM vw_EmployeeBasic
WHERE EmployeeID = 150;
```

### What Fails?
```sql
CREATE VIEW vw_EmployeeWithDept
AS
SELECT 
    e.EmployeeID,
    e.FirstName + ' ' + e.LastName AS FullName,  -- Computed column
    d.DeptName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
GO

-- ❌ Cannot update computed column
UPDATE vw_EmployeeWithDept SET FullName = 'Ali Khan' WHERE EmployeeID = 1;
-- ERROR: Column 'FullName' is not updatable

-- ❌ Cannot insert — multi-table view, which table?
INSERT INTO vw_EmployeeWithDept (FullName, DeptName) VALUES ('Ali', 'IT');
-- ERROR

-- ✅ Can update non-computed columns from ONE base table
UPDATE vw_EmployeeWithDept SET DeptName = 'Engineering' WHERE EmployeeID = 1;
-- Updates the Departments table
```

---

## 🔹 4. WITH CHECK OPTION

Ensures that data modified through a view **still satisfies the view's WHERE clause** after the operation.

```sql
CREATE VIEW vw_IslamabadCustomers
AS
SELECT CustomerID, FullName, Email, City
FROM Customers
WHERE City = 'Islamabad'
WITH CHECK OPTION;
GO

-- ✅ Works: city is 'Islamabad' (matches filter)
INSERT INTO vw_IslamabadCustomers (FullName, Email, City)
VALUES ('Hamza Ali', 'hamza@test.com', 'Islamabad');

-- ❌ FAILS: city is 'Lahore' — violates the view's WHERE clause
INSERT INTO vw_IslamabadCustomers (FullName, Email, City)
VALUES ('Sara Khan', 'sara@test.com', 'Lahore');
-- ERROR: The attempted insert or update failed because the target view 
-- specifies WITH CHECK OPTION and one or more rows violated the check.

-- ❌ FAILS: update would move the row out of the view
UPDATE vw_IslamabadCustomers
SET City = 'Karachi'
WHERE CustomerID = 1;
-- ERROR: violates CHECK OPTION
```

### Without CHECK OPTION — Data "Disappears"
```sql
CREATE VIEW vw_IslamabadCustomers_NoCheck
AS
SELECT CustomerID, FullName, City
FROM Customers
WHERE City = 'Islamabad';
GO

-- ⚠️ This works but the inserted row is invisible in the view!
INSERT INTO vw_IslamabadCustomers_NoCheck (FullName, City)
VALUES ('Sara Khan', 'Lahore');
-- Row inserted into base table, but you'll NEVER see it through this view

-- ⚠️ This "removes" the row from the view by changing its city
UPDATE vw_IslamabadCustomers_NoCheck
SET City = 'Karachi'
WHERE CustomerID = 1;
-- Row still exists in base table but disappears from the view
```

> [!caution]
> Without `WITH CHECK OPTION`, users can insert or update data through a view that the view itself won't show. This is confusing and can cause data integrity issues. Always use `WITH CHECK OPTION` on views that allow DML if you want consistency.

---

## 🔹 5. WITH ENCRYPTION

Hides the view definition so users cannot see the underlying SQL query.

```sql
CREATE VIEW vw_SensitiveReport
WITH ENCRYPTION
AS
SELECT EmployeeID, FirstName, Salary, SSN_Last4
FROM Employees
WHERE IsActive = 1;
GO

-- Try to see the definition
SELECT OBJECT_DEFINITION(OBJECT_ID('vw_SensitiveReport'));
-- Returns NULL

EXEC sp_helptext 'vw_SensitiveReport';
-- ERROR: The text for object 'vw_SensitiveReport' is encrypted.
```

> [!warning]
> Encryption is **not security** — determined users with admin access can still reverse-engineer it. But it prevents casual viewing. Also, you **lose the ability to ALTER** the view without the original source code. Always keep a backup copy of the SQL script.

---

## 🔹 6. WITH SCHEMABINDING

Prevents changes to the underlying tables that would break the view.

```sql
CREATE VIEW vw_SalesSummary
WITH SCHEMABINDING  -- Locks the schema
AS
SELECT 
    o.OrderID,
    o.OrderDate,
    o.TotalAmount,
    c.FullName
FROM dbo.Orders o               -- ← MUST use two-part names (schema.table)
INNER JOIN dbo.Customers c ON o.CustomerID = c.CustomerID;
GO
```

### What SCHEMABINDING Prevents
```sql
-- ❌ Cannot drop a table used by the view
DROP TABLE Orders;
-- ERROR: Cannot DROP TABLE 'Orders' because it is being referenced by object 'vw_SalesSummary'

-- ❌ Cannot drop/rename columns used by the view
ALTER TABLE Orders DROP COLUMN TotalAmount;
-- ERROR: Cannot alter column because it is referenced by object 'vw_SalesSummary'

-- ✅ CAN add new columns (doesn't break the view)
ALTER TABLE Orders ADD Priority INT;  -- This works fine
```

### Requirements for SCHEMABINDING
1. All tables must use **two-part names** (`dbo.TableName`, not just `TableName`)
2. Cannot use `SELECT *` — must list columns explicitly
3. Cannot reference views/functions that aren't also schema-bound
4. Required for creating **Indexed Views**

---

## 🔹 7. Indexed Views (Materialized Views)

Normally, a view is just a saved query — it re-executes every time you query it. An **Indexed View** physically stores the result set on disk, turning the virtual table into a real one.

### When to Use Indexed Views

| ✅ Use When | ❌ Avoid When |
|-------------|-------------|
| Aggregations queried frequently | Base data changes very frequently |
| Complex JOINs run often on large tables | View uses features like OUTER JOIN, subqueries, UNION |
| Report/dashboard queries | Small tables (overhead not worth it) |
| Read-heavy workloads | Write-heavy workloads (index maintenance cost) |

### Requirements
1. Must be created with `SCHEMABINDING`
2. Must use two-part names (`dbo.Table`)
3. If `GROUP BY` is used, MUST include `COUNT_BIG(*)`
4. Cannot use: `OUTER JOIN`, subqueries, CTEs, `EXISTS`, `UNION`, `EXCEPT`, `INTERSECT`
5. Cannot use: `MIN`, `MAX`, `TOP`, `DISTINCT` in the view definition
6. `SUM` allowed only on non-nullable expressions (use `ISNULL` to handle NULLs)
7. Cannot reference other views
8. First index MUST be `UNIQUE CLUSTERED`

### Step-by-Step Example
```sql
-- Step 1: Create the view WITH SCHEMABINDING
CREATE VIEW dbo.vw_ProductSalesSummary
WITH SCHEMABINDING
AS
SELECT 
    p.ProductID,
    p.ProductName,
    SUM(ISNULL(oi.LineTotal, 0)) AS TotalRevenue,
    SUM(ISNULL(oi.Quantity, 0)) AS TotalUnitsSold,
    COUNT_BIG(*) AS TransactionCount    -- Required when using GROUP BY
FROM dbo.Products p
INNER JOIN dbo.OrderItems oi ON p.ProductID = oi.ProductID
GROUP BY p.ProductID, p.ProductName;
GO

-- Step 2: Create the UNIQUE CLUSTERED INDEX (this materializes the data)
CREATE UNIQUE CLUSTERED INDEX CIX_vw_ProductSales_ProductID
ON dbo.vw_ProductSalesSummary (ProductID);
GO

-- Step 3: (Optional) Add non-clustered indexes for additional queries
CREATE NONCLUSTERED INDEX IX_vw_ProductSales_Revenue
ON dbo.vw_ProductSalesSummary (TotalRevenue DESC)
INCLUDE (ProductName, TotalUnitsSold);
GO
```

### Querying Indexed Views
```sql
-- Querying directly (always uses the materialized data)
SELECT * FROM dbo.vw_ProductSalesSummary 
WHERE TotalRevenue > 100000
ORDER BY TotalRevenue DESC;

-- Enterprise Edition: optimizer may use indexed view automatically
-- even if you query the base tables directly!
SELECT p.ProductName, SUM(oi.LineTotal) 
FROM Products p INNER JOIN OrderItems oi ON p.ProductID = oi.ProductID
GROUP BY p.ProductName;
-- SQL Server might use vw_ProductSalesSummary instead of reading base tables!

-- Standard Edition: must use NOEXPAND hint
SELECT * FROM dbo.vw_ProductSalesSummary WITH (NOEXPAND)
WHERE TotalRevenue > 100000;
```

### How Indexed Views Stay Updated
```sql
-- SQL Server AUTOMATICALLY maintains the indexed view!
-- When you INSERT/UPDATE/DELETE in the base table:
INSERT INTO OrderItems (OrderID, ProductID, Quantity, UnitPrice)
VALUES (5000, 1, 5, 999.00);
-- The indexed view vw_ProductSalesSummary is updated automatically

-- This adds overhead to writes — the tradeoff for faster reads
```

> [!note]
> Indexed views add overhead to `INSERT`/`UPDATE`/`DELETE` on the base tables because SQL Server must also update the materialized data. Use them when **reads vastly outnumber writes**.

---

## 🔹 8. Partitioned Views

Partitioned views combine data from **multiple tables** (often on different servers) that each contain a subset of the data, making them appear as a single table.

### Local Partitioned View
```sql
-- Three tables, each holding one year of data
CREATE TABLE Orders_2024 (
    OrderID INT PRIMARY KEY CHECK (OrderID BETWEEN 1 AND 999999),
    OrderDate DATE CHECK (YEAR(OrderDate) = 2024),
    TotalAmount DECIMAL(12,2)
);

CREATE TABLE Orders_2025 (
    OrderID INT PRIMARY KEY CHECK (OrderID BETWEEN 1000000 AND 1999999),
    OrderDate DATE CHECK (YEAR(OrderDate) = 2025),
    TotalAmount DECIMAL(12,2)
);

CREATE TABLE Orders_2026 (
    OrderID INT PRIMARY KEY CHECK (OrderID BETWEEN 2000000 AND 2999999),
    OrderDate DATE CHECK (YEAR(OrderDate) = 2026),
    TotalAmount DECIMAL(12,2)
);

-- Partitioned view combines them
CREATE VIEW vw_AllOrders
AS
SELECT * FROM Orders_2024
UNION ALL
SELECT * FROM Orders_2025
UNION ALL
SELECT * FROM Orders_2026;
GO

-- Queries with a WHERE clause on the partitioning column only scan the relevant table!
SELECT * FROM vw_AllOrders WHERE OrderID = 1500000;
-- SQL Server knows this is in Orders_2025 (due to CHECK constraints)
```

> [!tip]
> The `CHECK` constraints on each table are essential — they tell the query optimizer which table to scan. Without them, SQL Server must scan all tables.

---

## 🔹 9. Views vs CTEs vs Derived Tables vs TVFs

| Feature | View | [[15 - CTEs (Common Table Expressions)\|CTE]] | Derived Table | [[04 - User Defined Functions\|Inline TVF]] |
|---------|------|------|---------------|------------|
| Persisted | ✅ Stored as database object | ❌ Single statement | ❌ Single query | ✅ Stored as database object |
| Parameterized | ❌ No | ❌ No | ❌ No | ✅ Yes |
| Reusable | ✅ Any query | ⚠️ One statement | ❌ One query | ✅ Any query |
| Indexable | ✅ Indexed Views | ❌ | ❌ | ❌ |
| Permissions | ✅ Can GRANT/DENY | ❌ | ❌ | ✅ Can GRANT/DENY |
| Recursive | ❌ | ✅ | ❌ | ✅ (with CTE inside) |

### When to Use Which
```sql
-- Use a VIEW when: logic is reused across many queries/applications
CREATE VIEW vw_ActiveCustomers AS SELECT * FROM Customers WHERE IsActive = 1;

-- Use a CTE when: breaking up one complex query into steps
;WITH ranked AS (SELECT *, ROW_NUMBER() OVER (...) AS rn FROM ...) SELECT * FROM ranked WHERE rn = 1;

-- Use a Derived Table when: simple one-off subquery
SELECT * FROM (SELECT *, ROW_NUMBER() OVER (...) AS rn FROM Emp) t WHERE rn = 1;

-- Use an Inline TVF when: you need a parameterized view
CREATE FUNCTION fn_GetOrdersByCity(@City VARCHAR(50)) RETURNS TABLE AS
RETURN (SELECT * FROM Orders o JOIN Customers c ON ... WHERE c.City = @City);
```

---

## 🔹 10. System Catalog Views

SQL Server provides built-in views to inspect database metadata.

### Finding Views
```sql
-- All views in the database
SELECT name, create_date, modify_date
FROM sys.views
ORDER BY modify_date DESC;

-- View definition (source code)
SELECT OBJECT_DEFINITION(OBJECT_ID('vw_ActiveEmployees')) AS ViewSQL;

-- Or using sp_helptext
EXEC sp_helptext 'vw_ActiveEmployees';

-- View columns
SELECT c.name AS ColumnName, t.name AS DataType, c.max_length, c.is_nullable
FROM sys.columns c
INNER JOIN sys.types t ON c.user_type_id = t.user_type_id
WHERE c.object_id = OBJECT_ID('vw_ActiveEmployees');
```

### Dependencies
```sql
-- What tables does this view depend on?
SELECT 
    referenced_entity_name AS DependsOnTable,
    referenced_minor_name AS DependsOnColumn
FROM sys.dm_sql_referenced_entities('dbo.vw_OrderDetails', 'OBJECT');

-- What objects depend on this table? (find views that use a table)
SELECT 
    referencing_entity_name AS DependentView
FROM sys.dm_sql_referencing_entities('dbo.Orders', 'OBJECT');
```

### Common System Views
```sql
-- Table metadata
SELECT * FROM INFORMATION_SCHEMA.TABLES;
SELECT * FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'Employees';
SELECT * FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS;
SELECT * FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE;
SELECT * FROM INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS;

-- View-specific metadata
SELECT * FROM INFORMATION_SCHEMA.VIEWS;
SELECT * FROM INFORMATION_SCHEMA.VIEW_COLUMN_USAGE;
SELECT * FROM INFORMATION_SCHEMA.VIEW_TABLE_USAGE;
```

---

## 🔹 11. Practical Real-World View Examples

### Dashboard View
```sql
CREATE OR ALTER VIEW vw_DashboardSummary
AS
WITH SellerStats AS (
    SELECT 
        p.SellerID,
        COUNT(DISTINCT p.ProductID) AS ProductsListed,
        COUNT(DISTINCT CASE WHEN o.Status = 'Delivered' THEN oi.ProductID END) AS ProductsSold,
        SUM(CASE WHEN o.Status = 'Delivered' THEN oi.LineTotal ELSE 0 END) AS Revenue
    FROM Products p
    LEFT JOIN OrderItems oi ON p.ProductID = oi.ProductID
    LEFT JOIN Orders o ON oi.OrderID = o.OrderID
    GROUP BY p.SellerID
)
SELECT 
    s.ShopName,
    s.City,
    s.Rating AS SellerRating,
    ss.ProductsListed,
    ss.ProductsSold,
    ss.Revenue,
    CASE 
        WHEN ss.Revenue >= 500000 THEN 'Platinum'
        WHEN ss.Revenue >= 100000 THEN 'Gold'
        WHEN ss.Revenue >= 50000  THEN 'Silver'
        ELSE 'Bronze'
    END AS SellerTier
FROM Sellers s
LEFT JOIN SellerStats ss ON s.SellerID = ss.SellerID;
GO
```

### Security View (Column Masking)
```sql
-- HR can see full data
CREATE VIEW vw_Employees_HR
AS
SELECT * FROM Employees;
GO
GRANT SELECT ON vw_Employees_HR TO HR_Role;

-- Managers see limited columns (no salary)
CREATE VIEW vw_Employees_Manager
AS
SELECT EmployeeID, FirstName, LastName, DepartmentID, HireDate, IsActive
FROM Employees;
GO
GRANT SELECT ON vw_Employees_Manager TO Manager_Role;

-- Public portal sees minimal info
CREATE VIEW vw_Employees_Public
AS
SELECT FirstName, DepartmentID
FROM Employees
WHERE IsActive = 1;
GO
GRANT SELECT ON vw_Employees_Public TO Public_Role;

-- Deny direct table access
DENY SELECT ON Employees TO Manager_Role;
DENY SELECT ON Employees TO Public_Role;
```

---

## 🔹 12. Common Mistakes with Views

| Mistake | Problem | Fix |
|---------|---------|-----|
| `SELECT *` in view | Doesn't update when table gets new columns | List columns explicitly |
| Using `ORDER BY` without `TOP` | `ORDER BY` not allowed in views without `TOP`/`OFFSET` | Add `TOP 100 PERCENT` or remove ORDER BY |
| Forgetting `GO` after view | `CREATE VIEW` must be the only statement in a batch | Always add `GO` after the view |
| Nested views (view referencing view) | Performance degrades, hard to debug | Flatten into one view or use CTE |
| No `SCHEMABINDING` on indexed views | Cannot create index on the view | Add `WITH SCHEMABINDING` |

```sql
-- ❌ ORDER BY in view (without TOP)
CREATE VIEW vw_Test AS
SELECT * FROM Employees ORDER BY Salary DESC;
-- ERROR: ORDER BY is not valid in views unless TOP, OFFSET, or FOR XML is also specified

-- ✅ Fix: add TOP 100 PERCENT (or remove ORDER BY)
CREATE VIEW vw_Test AS
SELECT TOP 100 PERCENT * FROM Employees ORDER BY Salary DESC;
-- Note: SQL Server may ignore this ORDER BY anyway — always ORDER BY when querying the view
```

---

## 🔹 13. Quick Reference

| Operation | Syntax |
|-----------|--------|
| Create | `CREATE VIEW vw_Name AS SELECT ...` |
| Alter | `ALTER VIEW vw_Name AS SELECT ...` |
| Create or Alter | `CREATE OR ALTER VIEW vw_Name AS SELECT ...` |
| Drop | `DROP VIEW IF EXISTS vw_Name` |
| Prevent schema changes | `WITH SCHEMABINDING` |
| Hide SQL code | `WITH ENCRYPTION` |
| Enforce DML filter | `WITH CHECK OPTION` |
| Materialize (index) | Create `UNIQUE CLUSTERED INDEX` on schemabound view |
| View definition | `SELECT OBJECT_DEFINITION(OBJECT_ID('vw_Name'))` |
| List all views | `SELECT * FROM sys.views` |

---

## 🏷️ Tags
#sql #views #indexedviews #schemabinding #checkoption #encryption #partitionedviews #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[08 - DDL Operations]] | [[17 - JOINs]] | [[19 - Indexes and Performance]]
