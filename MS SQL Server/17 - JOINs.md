# 🔗 JOINs in MS SQL Server

> **Navigation:** [[00 - Index]] → JOINs
> **Related:** [[16 - Subqueries and Correlated Subqueries]] | [[07 - DML Operations]] | [[14 - Set Operations]]

---

## 📌 What Are JOINs?

JOINs **combine rows from two or more tables** based on a related column. They are the foundation of relational database querying.

### The Six JOIN Types

```
INNER JOIN       → Only matching rows from both tables
LEFT JOIN        → All rows from LEFT table + matching from right
RIGHT JOIN       → All rows from RIGHT table + matching from left
FULL OUTER JOIN  → All rows from BOTH tables
CROSS JOIN       → Every row × every row (Cartesian product)
SELF JOIN        → A table joined to itself
```

---

## 🔹 1. INNER JOIN

Returns **only rows where a match exists** in both tables.

```sql
-- Basic INNER JOIN
SELECT 
    e.FirstName, e.LastName, e.Salary,
    d.DeptName, d.Location
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
-- Only shows employees that HAVE a department (skips NULLs)
```

### Multi-Table INNER JOIN
```sql
-- Orders with customer names and product details
SELECT 
    o.OrderID, o.OrderDate, o.Status,
    c.FullName AS CustomerName,
    p.ProductName, oi.Quantity, oi.UnitPrice, oi.LineTotal
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID
INNER JOIN OrderItems oi ON o.OrderID = oi.OrderID
INNER JOIN Products p ON oi.ProductID = p.ProductID
ORDER BY o.OrderDate DESC;
```

### INNER JOIN with Aggregate
```sql
-- Total revenue per category
SELECT 
    c.CategoryName,
    COUNT(DISTINCT o.OrderID) AS TotalOrders,
    SUM(oi.LineTotal) AS TotalRevenue
FROM Categories c
INNER JOIN Products p ON c.CategoryID = p.CategoryID
INNER JOIN OrderItems oi ON p.ProductID = oi.ProductID
INNER JOIN Orders o ON oi.OrderID = o.OrderID
WHERE o.Status = 'Delivered'
GROUP BY c.CategoryName
ORDER BY TotalRevenue DESC;
```

---

## 🔹 2. LEFT JOIN (LEFT OUTER JOIN)

Returns **all rows from the left table** and matching rows from the right. Unmatched right-side columns show as `NULL`.

```sql
-- All customers, even those with no orders
SELECT 
    c.FullName, c.Email,
    o.OrderID, o.OrderDate, o.TotalAmount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
ORDER BY c.FullName;

-- Customers WITHOUT orders (LEFT JOIN + NULL check)
SELECT c.FullName, c.Email, c.City
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;  -- ← The magic filter
```

### LEFT JOIN for "Not Found" Patterns
```sql
-- Products that have never been ordered
SELECT p.ProductName, p.Price, cat.CategoryName
FROM Products p
LEFT JOIN OrderItems oi ON p.ProductID = oi.ProductID
INNER JOIN Categories cat ON p.CategoryID = cat.CategoryID
WHERE oi.OrderItemID IS NULL;

-- Products with no reviews
SELECT p.ProductName, p.Price
FROM Products p
LEFT JOIN Reviews r ON p.ProductID = r.ProductID
WHERE r.ReviewID IS NULL;
```

### Multiple LEFT JOINs
```sql
-- Orders with optional payment and shipment info
SELECT 
    o.OrderID, o.OrderDate, o.Status, o.TotalAmount,
    c.FullName AS Customer,
    ISNULL(p.PaymentMethod, 'Not Paid') AS Payment,
    ISNULL(p.PaymentStatus, 'N/A') AS PaymentStatus,
    ISNULL(s.Carrier, 'Not Shipped') AS Carrier,
    s.TrackingNumber
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID
LEFT JOIN Payments p ON o.OrderID = p.OrderID
LEFT JOIN Shipments s ON o.OrderID = s.OrderID
ORDER BY o.OrderDate DESC;
```

---

## 🔹 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns **all rows from the right table** and matching rows from the left. Rarely used — most developers rewrite as LEFT JOIN by swapping table order.

```sql
-- All departments, even those with no employees
SELECT 
    e.FirstName, e.LastName,
    d.DeptName
FROM Employees e
RIGHT JOIN Departments d ON e.DepartmentID = d.DeptID;

-- Equivalent LEFT JOIN (preferred):
SELECT 
    e.FirstName, e.LastName,
    d.DeptName
FROM Departments d
LEFT JOIN Employees e ON d.DeptID = e.DepartmentID;
```

---

## 🔹 4. FULL OUTER JOIN

Returns **all rows from both tables**. NULLs fill in where no match exists on either side.

```sql
-- Show all customers and all orders, including unmatched from both sides
SELECT 
    c.FullName,
    o.OrderID, o.OrderDate
FROM Customers c
FULL OUTER JOIN Orders o ON c.CustomerID = o.CustomerID;
```

### Find Orphaned Records
```sql
-- Find mismatches: customers without orders AND orders without valid customers
SELECT 
    c.CustomerID, c.FullName,
    o.OrderID, o.CustomerID AS OrderCustID
FROM Customers c
FULL OUTER JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE c.CustomerID IS NULL OR o.OrderID IS NULL;
```

---

## 🔹 5. CROSS JOIN (Cartesian Product)

Returns **every combination** of rows from both tables. No ON clause needed.

```sql
-- All possible product-category combinations (6 products × 5 categories = 30 rows)
SELECT p.ProductName, c.CategoryName
FROM Products p
CROSS JOIN Categories c;
```

### Practical Uses of CROSS JOIN
```sql
-- Generate a calendar of all employees × all months
;WITH Months AS (
    SELECT 1 AS MonthNum UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL
    SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL
    SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL
    SELECT 10 UNION ALL SELECT 11 UNION ALL SELECT 12
)
SELECT 
    e.EmployeeID, e.FirstName,
    m.MonthNum, DATENAME(MONTH, DATEFROMPARTS(2026, m.MonthNum, 1)) AS MonthName
FROM Employees e
CROSS JOIN Months m
ORDER BY e.EmployeeID, m.MonthNum;

-- Show each employee's salary as percentage of company total
SELECT 
    e.FirstName, e.Salary,
    t.CompanyTotal,
    CAST(e.Salary * 100.0 / t.CompanyTotal AS DECIMAL(5,2)) AS PctOfTotal
FROM Employees e
CROSS JOIN (SELECT SUM(Salary) AS CompanyTotal FROM Employees) t;
```

> [!warning]
> CROSS JOIN can produce **massive result sets**. 1,000 rows × 1,000 rows = 1,000,000 rows! Always use intentionally.

---

## 🔹 6. SELF JOIN

A table joined to **itself**. Uses aliases to distinguish the two "copies."

### Manager-Employee Relationship
```sql
-- Show each employee with their manager's name
SELECT 
    e.FirstName + ' ' + e.LastName AS Employee,
    e.Salary,
    m.FirstName + ' ' + m.LastName AS Manager
FROM Employees e
LEFT JOIN Employees m ON e.ManagerID = m.EmployeeID;
-- LEFT JOIN to include the CEO (who has no manager)
```

### Find Employees Earning More Than Their Manager
```sql
SELECT 
    e.FirstName + ' ' + e.LastName AS Employee,
    e.Salary AS EmpSalary,
    m.FirstName + ' ' + m.LastName AS Manager,
    m.Salary AS MgrSalary
FROM Employees e
INNER JOIN Employees m ON e.ManagerID = m.EmployeeID
WHERE e.Salary > m.Salary;
```

### Find Colleagues (Same Department)
```sql
-- All pairs of employees in the same department
SELECT 
    e1.FirstName AS Employee1,
    e2.FirstName AS Employee2,
    e1.DepartmentID
FROM Employees e1
INNER JOIN Employees e2 ON e1.DepartmentID = e2.DepartmentID
WHERE e1.EmployeeID < e2.EmployeeID  -- Avoid duplicates and self-pairs
ORDER BY e1.DepartmentID;
```

---

## 🔹 7. CROSS APPLY and OUTER APPLY

`APPLY` lets you call a **table-valued function** or correlated subquery for each row from the left table. It's like a correlated CROSS/LEFT JOIN.

### CROSS APPLY (like INNER JOIN)
```sql
-- Top 3 most expensive products per category
SELECT 
    c.CategoryName,
    top3.ProductName,
    top3.Price
FROM Categories c
CROSS APPLY (
    SELECT TOP 3 ProductName, Price
    FROM Products p
    WHERE p.CategoryID = c.CategoryID  -- ← Correlated!
    ORDER BY Price DESC
) AS top3;
-- Only shows categories that HAVE products (like INNER JOIN)
```

### OUTER APPLY (like LEFT JOIN)
```sql
-- Top 3 products per category, including categories with no products
SELECT 
    c.CategoryName,
    ISNULL(top3.ProductName, 'No products') AS ProductName,
    top3.Price
FROM Categories c
OUTER APPLY (
    SELECT TOP 3 ProductName, Price
    FROM Products p
    WHERE p.CategoryID = c.CategoryID
    ORDER BY Price DESC
) AS top3;
-- Shows ALL categories, even those without products (like LEFT JOIN)
```

### APPLY with Table-Valued Function
```sql
-- Use with an inline TVF (see [[04 - User Defined Functions]])
SELECT 
    d.DeptName,
    emp.FullName,
    emp.Salary
FROM Departments d
CROSS APPLY dbo.fn_GetEmployeesByDept(d.DeptID) emp;
```

---

## 🔹 8. JOIN Conditions and Multiple Conditions

### Compound JOIN Condition
```sql
-- Join on multiple columns
SELECT *
FROM OrderItems oi
INNER JOIN PriceHistory ph 
    ON oi.ProductID = ph.ProductID
    AND oi.OrderDate BETWEEN ph.EffectiveFrom AND ph.EffectiveTo;
```

### JOIN with Additional Filter in ON vs WHERE

```sql
-- ⚠️ These produce DIFFERENT results with LEFT JOIN:

-- Filter in WHERE (filters AFTER join — removes unmatched rows)
SELECT c.FullName, o.OrderID, o.Status
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.Status = 'Delivered';
-- ❌ Only shows customers with delivered orders (defeats LEFT JOIN!)

-- Filter in ON (filters DURING join — preserves unmatched rows)
SELECT c.FullName, o.OrderID, o.Status
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID AND o.Status = 'Delivered';
-- ✅ Shows ALL customers; only delivered orders are joined (NULLs for others)
```

> [!important]
> With **INNER JOIN**, filter in ON vs WHERE gives the **same result**. With **LEFT/RIGHT JOIN**, it matters!

---

## 🔹 9. JOIN Types Visual Reference

```
Table A: {1, 2, 3, 4}     Table B: {3, 4, 5, 6}

INNER JOIN:          {3, 4}           (only matching)

LEFT JOIN:           {1, 2, 3, 4}     (all from A + matching B)
                      ↓  ↓
                    NULL NULL for B columns on rows 1, 2

RIGHT JOIN:          {3, 4, 5, 6}     (all from B + matching A)
                            ↓  ↓
                          NULL NULL for A columns on rows 5, 6

FULL OUTER JOIN:     {1, 2, 3, 4, 5, 6}  (everything)
                      NULLs on both sides where no match

CROSS JOIN:          {(1,3),(1,4),(1,5),(1,6),
                      (2,3),(2,4),(2,5),(2,6),
                      (3,3),(3,4),(3,5),(3,6),
                      (4,3),(4,4),(4,5),(4,6)}  = 4 × 4 = 16 rows
```

---

## 🔹 10. JOIN Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Always use table aliases (`e`, `d`, `o`) | Use full table names everywhere |
| Use explicit JOIN syntax (`INNER JOIN`) | Use implicit joins in WHERE (`FROM A, B WHERE A.id = B.id`) |
| Put filters in WHERE for INNER JOIN | Mix join logic with filter logic in ON |
| Use LEFT JOIN for optional relationships | Use RIGHT JOIN (rewrite as LEFT instead) |
| Use LEFT JOIN + IS NULL to find "not in" | Use NOT IN with subqueries (NULL danger) |
| Index foreign key columns | Leave FK columns unindexed |
| Qualify all columns with alias (`e.Salary`) | Use unqualified names (ambiguous columns) |

### Implicit vs Explicit JOIN Syntax
```sql
-- ❌ OLD/IMPLICIT syntax (avoid — hard to read, error-prone)
SELECT e.FirstName, d.DeptName
FROM Employees e, Departments d
WHERE e.DepartmentID = d.DeptID;

-- ✅ EXPLICIT syntax (always use this)
SELECT e.FirstName, d.DeptName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
```

---

## 🔹 11. Quick Reference Table

| JOIN Type | Returns | NULL Rows? | Use Case |
|-----------|---------|------------|----------|
| `INNER JOIN` | Only matching rows | ❌ | Related data that must exist |
| `LEFT JOIN` | All left + matching right | Right side NULLs | Optional relationships |
| `RIGHT JOIN` | All right + matching left | Left side NULLs | Rarely used (use LEFT instead) |
| `FULL OUTER JOIN` | All from both | Both sides NULLs | Find orphaned records |
| `CROSS JOIN` | Cartesian product | N/A | Generate combinations |
| `SELF JOIN` | Table × itself | Depends on type | Hierarchies, comparisons |
| `CROSS APPLY` | Per-row correlated table | ❌ | Top-N per group, TVFs |
| `OUTER APPLY` | Per-row + unmatched | ✅ NULLs for no match | Same as CROSS APPLY but keeps all |

---

## 🏷️ Tags
#sql #joins #innerjoin #leftjoin #crossjoin #selfjoin #apply #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[16 - Subqueries and Correlated Subqueries]] | [[07 - DML Operations]]
