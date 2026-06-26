# 🔍 Subqueries and Correlated Subqueries

> **Navigation:** [[00 - Index]] → Subqueries
> **Related:** [[15 - CTEs (Common Table Expressions)]] | [[17 - JOINs]] | [[14 - Set Operations]]

---

## 📌 What Are Subqueries?

A subquery is a **query nested inside another query**. The inner query executes first (or per-row for correlated), and its result is used by the outer query.

### Types of Subqueries

| Type | Execution | Returns | Used With |
|------|-----------|---------|-----------|
| **Non-Correlated** (Independent) | Runs once | Value, list, or table | `=`, `IN`, `EXISTS`, `FROM` |
| **Correlated** (Dependent) | Runs once per outer row | Value per row | `=`, `EXISTS`, `WHERE`, `SELECT` |

### Where Can Subqueries Appear?

| Location | Example |
|----------|---------|
| `WHERE` clause | `WHERE Salary > (SELECT AVG(Salary) ...)` |
| `SELECT` list | `SELECT Name, (SELECT COUNT(*) ...) AS OrderCount` |
| `FROM` clause | `FROM (SELECT ... ) AS SubTable` |
| `HAVING` clause | `HAVING COUNT(*) > (SELECT ...)` |
| `INSERT ... SELECT` | `INSERT INTO ... SELECT * FROM (...)` |
| `UPDATE ... SET` | `SET Col = (SELECT ...)` |

---

## 🔹 1. Non-Correlated Subqueries (Independent)

These run **once**, independently of the outer query. The result is used as a constant or list.

### Scalar Subquery (Returns Single Value)
```sql
-- Find employees earning above average
SELECT FirstName, LastName, Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);
--              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
--              This runs ONCE and returns a single number (e.g., 55000)
--              Then the outer WHERE becomes: WHERE Salary > 55000
```

```sql
-- Show each employee with the company-wide max salary for comparison
SELECT 
    FirstName,
    Salary,
    (SELECT MAX(Salary) FROM Employees) AS MaxSalary,
    Salary - (SELECT MAX(Salary) FROM Employees) AS DiffFromMax
FROM Employees;
```

> [!warning]
> A scalar subquery MUST return **exactly one value**. If it returns multiple rows, you get an error:
> ```sql
> -- ❌ ERROR: subquery returned more than one value
> SELECT * FROM Employees WHERE Salary = (SELECT Salary FROM Employees WHERE DeptID = 5);
> -- FIX: use IN instead of =
> SELECT * FROM Employees WHERE Salary IN (SELECT Salary FROM Employees WHERE DeptID = 5);
> ```

### List Subquery (Returns Multiple Values — used with IN)
```sql
-- Find employees in departments located in Islamabad
SELECT FirstName, LastName, DepartmentID
FROM Employees
WHERE DepartmentID IN (
    SELECT DeptID FROM Departments WHERE Location = 'Islamabad'
);

-- Find products that have been ordered
SELECT ProductName, Price
FROM Products
WHERE ProductID IN (
    SELECT DISTINCT ProductID FROM OrderItems
);

-- Find products that have NEVER been ordered
SELECT ProductName, Price
FROM Products
WHERE ProductID NOT IN (
    SELECT DISTINCT ProductID FROM OrderItems
    WHERE ProductID IS NOT NULL  -- ALWAYS filter NULLs with NOT IN!
);
```

### Table Subquery (Returns a Table — used in FROM)
```sql
-- Also called a "derived table" or "inline view"
SELECT 
    DeptSummary.DeptName,
    DeptSummary.EmpCount,
    DeptSummary.AvgSalary
FROM (
    SELECT 
        d.DeptName,
        COUNT(*) AS EmpCount,
        AVG(e.Salary) AS AvgSalary,
        MAX(e.Salary) AS MaxSalary
    FROM Employees e
    INNER JOIN Departments d ON e.DepartmentID = d.DeptID
    GROUP BY d.DeptName
) AS DeptSummary                -- Derived tables MUST have an alias
WHERE DeptSummary.EmpCount >= 3;
```

### Multi-Level Nesting
```sql
-- Employees who earn more than the average salary of the 
-- department that has the highest average salary
SELECT FirstName, LastName, Salary
FROM Employees
WHERE Salary > (
    SELECT MAX(AvgSalary) FROM (
        SELECT AVG(Salary) AS AvgSalary
        FROM Employees
        GROUP BY DepartmentID
    ) AS DeptAvg
);
```

---

## 🔹 2. Correlated Subqueries (Dependent)

A correlated subquery **references columns from the outer query**. It runs **once for each row** processed by the outer query.

### How It Works
```
For EACH row in outer query:
    1. Pass the current row's value to the inner query
    2. Execute the inner query
    3. Use the result in the outer query's WHERE/SELECT
    4. Move to the next outer row
```

### Basic Correlated Subquery
```sql
-- Find employees who earn more than their department's average
SELECT e.FirstName, e.LastName, e.Salary, e.DepartmentID
FROM Employees e
WHERE e.Salary > (
    SELECT AVG(e2.Salary)
    FROM Employees e2
    WHERE e2.DepartmentID = e.DepartmentID  -- ← References outer query!
);
-- The subquery runs for EACH employee, calculating THEIR department's average
```

### Correlated Subquery in SELECT (Scalar Subquery per Row)
```sql
-- Show each employee with their department's average and count
SELECT 
    e.FirstName,
    e.Salary,
    e.DepartmentID,
    (SELECT AVG(e2.Salary) 
     FROM Employees e2 
     WHERE e2.DepartmentID = e.DepartmentID) AS DeptAvgSalary,
    (SELECT COUNT(*) 
     FROM Employees e2 
     WHERE e2.DepartmentID = e.DepartmentID) AS DeptEmpCount
FROM Employees e;

-- ✅ Better approach: use window functions (single pass instead of per-row)
SELECT 
    FirstName, Salary, DepartmentID,
    AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvgSalary,
    COUNT(*) OVER (PARTITION BY DepartmentID) AS DeptEmpCount
FROM Employees;
```

### Correlated Subquery with EXISTS
```sql
-- Find customers who have placed at least one order
SELECT c.FullName, c.Email, c.City
FROM Customers c
WHERE EXISTS (
    SELECT 1 
    FROM Orders o 
    WHERE o.CustomerID = c.CustomerID  -- ← Correlated!
);
-- EXISTS returns TRUE/FALSE — it stops scanning as soon as ONE match is found

-- Find customers who have NEVER placed an order
SELECT c.FullName, c.Email, c.City
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 
    FROM Orders o 
    WHERE o.CustomerID = c.CustomerID
);
```

---

## 🔹 3. EXISTS vs IN — When to Use Which

| Feature | EXISTS | IN |
|---------|--------|-----|
| Type | Correlated (usually) | Can be either |
| Returns | TRUE/FALSE | List of values |
| NULL handling | ✅ Safe | ⚠️ NOT IN breaks with NULLs |
| Short-circuits | ✅ Yes (stops at first match) | ❌ No (evaluates all) |
| Large subquery result | ✅ Better performance | ❌ Slower |
| Small subquery result | ⚠️ Slightly slower | ✅ Often faster |
| Empty outer table | ✅ Fast (no rows to check) | ✅ Same |

```sql
-- EXISTS: recommended for "does any row exist?" checks
SELECT * FROM Customers c
WHERE EXISTS (SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID);

-- IN: fine for small, known lists
SELECT * FROM Employees WHERE DepartmentID IN (1, 3, 5);

-- IN: be careful with subqueries that might return NULL
SELECT * FROM Customers
WHERE CustomerID NOT IN (
    SELECT CustomerID FROM Orders WHERE CustomerID IS NOT NULL  -- ← Critical!
);
```

> [!important]
> **Always prefer `NOT EXISTS` over `NOT IN`** for subqueries. `NOT IN` returns **zero results** if the subquery contains even one NULL value!

---

## 🔹 4. Correlated UPDATE

```sql
-- Update each product's price to 10% above its category average
UPDATE p
SET p.Price = (
    SELECT AVG(p2.Price) * 1.10
    FROM Products p2
    WHERE p2.CategoryID = p.CategoryID
)
FROM Products p
WHERE p.Price < (
    SELECT AVG(p2.Price)
    FROM Products p2
    WHERE p2.CategoryID = p.CategoryID
);
```

---

## 🔹 5. Correlated DELETE

```sql
-- Delete all but the most recent order per customer
DELETE FROM Orders
WHERE OrderID NOT IN (
    SELECT TOP 1 o2.OrderID
    FROM Orders o2
    WHERE o2.CustomerID = Orders.CustomerID  -- ← Correlated!
    ORDER BY o2.OrderDate DESC
);

-- Better approach using CTE:
;WITH RankedOrders AS (
    SELECT OrderID, ROW_NUMBER() OVER (
        PARTITION BY CustomerID ORDER BY OrderDate DESC
    ) AS RowNum
    FROM Orders
)
DELETE FROM RankedOrders WHERE RowNum > 1;
```

---

## 🔹 6. ALL, ANY, and SOME Operators

### ALL — Compare Against Every Value
```sql
-- Employees earning more than ALL employees in dept 5
-- (i.e., more than the MAX salary in dept 5)
SELECT FirstName, Salary
FROM Employees
WHERE Salary > ALL (
    SELECT Salary FROM Employees WHERE DepartmentID = 5
);

-- Equivalent to:
WHERE Salary > (SELECT MAX(Salary) FROM Employees WHERE DepartmentID = 5);
```

### ANY / SOME — Compare Against At Least One Value
```sql
-- Employees earning more than ANY employee in dept 5
-- (i.e., more than the MIN salary in dept 5)
SELECT FirstName, Salary
FROM Employees
WHERE Salary > ANY (
    SELECT Salary FROM Employees WHERE DepartmentID = 5
);

-- Equivalent to:
WHERE Salary > (SELECT MIN(Salary) FROM Employees WHERE DepartmentID = 5);

-- SOME is a synonym for ANY
WHERE Salary > SOME (SELECT Salary FROM Employees WHERE DepartmentID = 5);
```

### Quick Reference
```
> ALL  = greater than the MAXIMUM (must beat everyone)
> ANY  = greater than the MINIMUM (must beat at least one)
< ALL  = less than the MINIMUM
< ANY  = less than the MAXIMUM
= ALL  = must equal all values (only works if all values are same)
= ANY  = same as IN
```

---

## 🔹 7. Subquery in HAVING

```sql
-- Find departments where average salary exceeds the company average
SELECT 
    DepartmentID,
    AVG(Salary) AS DeptAvg
FROM Employees
GROUP BY DepartmentID
HAVING AVG(Salary) > (
    SELECT AVG(Salary) FROM Employees  -- Company-wide average
);

-- Departments with more employees than the average department size
SELECT 
    DepartmentID,
    COUNT(*) AS EmpCount
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(*) > (
    SELECT AVG(DeptCount) FROM (
        SELECT COUNT(*) AS DeptCount
        FROM Employees
        GROUP BY DepartmentID
    ) AS Sub
);
```

---

## 🔹 8. Subquery in INSERT and CREATE

### INSERT...SELECT with Subquery
```sql
-- Copy top earners into a bonus table
INSERT INTO BonusRecipients (EmployeeID, FullName, Salary, BonusAmount)
SELECT 
    EmployeeID,
    FirstName + ' ' + LastName,
    Salary,
    Salary * 0.10  -- 10% bonus
FROM Employees
WHERE Salary > (SELECT AVG(Salary) * 1.5 FROM Employees);
```

### SELECT INTO with Subquery
```sql
-- Create backup of employees earning above department average
SELECT e.*
INTO EmployeesAboveAvg
FROM Employees e
WHERE e.Salary > (
    SELECT AVG(e2.Salary)
    FROM Employees e2
    WHERE e2.DepartmentID = e.DepartmentID
);
```

---

## 🔹 9. Correlated Subqueries — Advanced Patterns

### Top-N Per Group (Without Window Functions)
```sql
-- Top 2 highest paid employees per department
SELECT e.FirstName, e.LastName, e.Salary, e.DepartmentID
FROM Employees e
WHERE (
    SELECT COUNT(DISTINCT e2.Salary)
    FROM Employees e2
    WHERE e2.DepartmentID = e.DepartmentID
      AND e2.Salary >= e.Salary
) <= 2
ORDER BY e.DepartmentID, e.Salary DESC;

-- ✅ Cleaner approach with window functions:
;WITH Ranked AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY DepartmentID ORDER BY Salary DESC) AS Rnk
    FROM Employees
)
SELECT * FROM Ranked WHERE Rnk <= 2;
```

### Running Total (Without Window Functions)
```sql
-- Running total using correlated subquery (educational — use window functions in practice)
SELECT 
    o.OrderDate,
    o.TotalAmount,
    (SELECT SUM(o2.TotalAmount)
     FROM Orders o2
     WHERE o2.OrderDate <= o.OrderDate) AS RunningTotal
FROM Orders o
ORDER BY o.OrderDate;

-- ✅ Better approach:
SELECT OrderDate, TotalAmount,
    SUM(TotalAmount) OVER (ORDER BY OrderDate) AS RunningTotal
FROM Orders;
```

### Find Duplicates
```sql
-- Find customers with duplicate emails
SELECT c.CustomerID, c.FullName, c.Email
FROM Customers c
WHERE EXISTS (
    SELECT 1 FROM Customers c2
    WHERE c2.Email = c.Email
      AND c2.CustomerID <> c.CustomerID  -- Different row, same email
);
```

---

## 🔹 10. Subqueries vs CTEs vs JOINs — Comparison

| Scenario | Best Approach | Why |
|----------|---------------|-----|
| "Is there at least one?" check | `EXISTS` subquery | Short-circuits, fast |
| Compare against a single value | Scalar subquery or [[15 - CTEs (Common Table Expressions)\|CTE]] | Clean, clear intent |
| Filter by a list of values | `IN` or `EXISTS` subquery | Natural fit |
| Exclude by a list of values | `NOT EXISTS` or `EXCEPT` | NULL-safe |
| Reference result multiple times | [[15 - CTEs (Common Table Expressions)\|CTE]] | Avoids re-evaluation |
| Combine columns from related tables | [[17 - JOINs\|JOIN]] | Designed for this |
| Per-row calculations | Correlated subquery or [[11 - Window Functions\|Window Function]] | Window functions are faster |
| Deeply nested logic | [[15 - CTEs (Common Table Expressions)\|CTE]] | Much more readable |

---

## 🔹 11. Performance Tips

| ✅ Do | ❌ Don't |
|-------|---------|
| Use `EXISTS` for existence checks | Use `COUNT(*) > 0` in subquery |
| Use `NOT EXISTS` for exclusion | Use `NOT IN` (NULL danger) |
| Use Window Functions for per-row aggregates | Use correlated subqueries for aggregates |
| Use CTEs for multi-step logic | Nest subqueries 3+ levels deep |
| Use `TOP 1` in correlated scalar subqueries | Return unnecessary rows |
| Index the columns used in subquery joins | Leave join columns unindexed |

---

## 🏷️ Tags
#sql #subqueries #correlated #exists #in #notin #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[15 - CTEs (Common Table Expressions)]] | [[17 - JOINs]] | [[11 - Window Functions]]
