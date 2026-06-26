# 🔗 Set Operations in MS SQL Server

> **Navigation:** [[00 - Index]] → Set Operations
> **Related:** [[07 - DML Operations]] | [[15 - CTEs (Common Table Expressions)]]

---

## 📌 What Are Set Operations?

Set operations **combine the result sets** of two or more `SELECT` statements into a single result set. They work like mathematical set theory — union, intersection, and difference.

### The Four Set Operators

| Operator | Meaning | Duplicates | Math Symbol |
|----------|---------|------------|-------------|
| `UNION` | All rows from both queries | ❌ Removed | A ∪ B |
| `UNION ALL` | All rows from both queries | ✅ Kept | A ∪ B (with dupes) |
| `INTERSECT` | Only rows that exist in **both** queries | ❌ Removed | A ∩ B |
| `EXCEPT` | Rows in first query that are **not** in second | ❌ Removed | A − B |

### Rules for Set Operations

> [!important]
> All set operations require:
> 1. **Same number of columns** in each SELECT
> 2. **Compatible data types** in corresponding column positions
> 3. Column **names come from the first** SELECT
> 4. **ORDER BY** can only appear at the very end (applies to final result)

```sql
-- ✅ Valid: same column count, compatible types
SELECT FirstName, Salary FROM Employees
UNION
SELECT ShopName, Rating FROM Sellers;  -- VARCHAR + DECIMAL is compatible

-- ❌ Invalid: different column counts
SELECT FirstName, LastName, Salary FROM Employees
UNION
SELECT ShopName, Rating FROM Sellers;  -- ERROR: 3 columns vs 2 columns
```

---

## 🔹 1. UNION — Combine and Remove Duplicates

`UNION` returns all **distinct** rows from both queries.

### Basic UNION
```sql
-- Get all unique cities from both Customers and Sellers
SELECT City FROM Customers
UNION
SELECT City FROM Sellers;

-- Result (duplicates removed):
-- Islamabad
-- Karachi
-- Lahore
-- Peshawar
-- Rawalpindi
```

### UNION with Multiple Columns
```sql
-- All people in the system (customers + sellers)
SELECT FullName AS PersonName, Email, City, 'Customer' AS PersonType
FROM Customers
UNION
SELECT OwnerName, Email, City, 'Seller'
FROM Sellers
ORDER BY PersonName;  -- ORDER BY applies to the final combined result
```

### UNION with Filtering
```sql
-- High-value stakeholders: customers who spent > 100K OR sellers with rating > 4
SELECT c.FullName AS Name, c.City, 'Big Spender' AS Label
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
GROUP BY c.FullName, c.City
HAVING SUM(o.TotalAmount) > 100000

UNION

SELECT s.OwnerName, s.City, 'Top Seller'
FROM Sellers s
WHERE s.Rating > 4.0

ORDER BY City, Name;
```

### UNION with More Than 2 Queries
```sql
-- All contact emails in the system
SELECT Email, 'Customer' AS Source FROM Customers
UNION
SELECT Email, 'Seller' FROM Sellers
UNION
SELECT Email, 'Admin' FROM AdminUsers
ORDER BY Source, Email;
```

### How UNION Removes Duplicates
```sql
-- Table A: {1, 2, 3, 3}
-- Table B: {3, 4, 5}

SELECT Val FROM TableA    -- 1, 2, 3, 3
UNION
SELECT Val FROM TableB;   -- 3, 4, 5

-- Result: 1, 2, 3, 4, 5  (duplicate 3s removed — from BOTH tables)
```

> [!note]
> `UNION` performs an implicit `DISTINCT` on the combined result. This requires **sorting** internally, which can be expensive on large datasets.

---

## 🔹 2. UNION ALL — Combine and Keep Duplicates

`UNION ALL` returns **all rows** from both queries, including duplicates. It's **faster** than `UNION` because it skips the duplicate elimination step.

### Basic UNION ALL
```sql
-- All cities (with duplicates)
SELECT City FROM Customers
UNION ALL
SELECT City FROM Sellers;

-- Result (duplicates kept):
-- Islamabad
-- Islamabad   ← duplicate
-- Karachi
-- Lahore
-- Lahore      ← duplicate
-- Rawalpindi
```

### When to Use UNION ALL vs UNION

| Use UNION ALL When... | Use UNION When... |
|----------------------|-------------------|
| You **know** there are no duplicates | You **need** to remove duplicates |
| Source tables are disjoint | Sources may overlap |
| Performance matters on large data | Correctness matters more than speed |
| You want to count total occurrences | You want distinct values only |

```sql
-- ✅ UNION ALL is safe here because IDs are from different identity sequences
SELECT EmployeeID, 'Employee' AS Type FROM Employees
UNION ALL
SELECT CustomerID, 'Customer' FROM Customers;

-- ❌ Use UNION here because both could have same city
SELECT City FROM Customers
UNION
SELECT City FROM Sellers;
```

### Performance Comparison
```sql
-- UNION: sorts to eliminate duplicates → O(n log n)
SELECT ProductName FROM Products WHERE CategoryID = 1
UNION
SELECT ProductName FROM Products WHERE CategoryID = 2;

-- UNION ALL: simple concatenation → O(n)
SELECT ProductName FROM Products WHERE CategoryID = 1
UNION ALL
SELECT ProductName FROM Products WHERE CategoryID = 2;

-- If you know CategoryID 1 and 2 are mutually exclusive, use UNION ALL!
```

### Practical: Aggregating with UNION ALL
```sql
-- Monthly summary from multiple years
SELECT 
    YEAR(OrderDate) AS OrderYear,
    MONTH(OrderDate) AS OrderMonth,
    COUNT(*) AS OrderCount,
    SUM(TotalAmount) AS Revenue
FROM Orders
GROUP BY YEAR(OrderDate), MONTH(OrderDate)

UNION ALL

-- Add a grand total row
SELECT 
    NULL, NULL,
    COUNT(*),
    SUM(TotalAmount)
FROM Orders

ORDER BY OrderYear, OrderMonth;
```

---

## 🔹 3. INTERSECT — Common Rows Only

`INTERSECT` returns only rows that exist in **both** result sets.

### Basic INTERSECT
```sql
-- Cities that have BOTH customers AND sellers
SELECT City FROM Customers
INTERSECT
SELECT City FROM Sellers;

-- Result: only cities present in both tables
-- Islamabad
-- Lahore
```

### Practical Examples
```sql
-- Products that have been both ordered AND reviewed
SELECT ProductID FROM OrderItems
INTERSECT
SELECT ProductID FROM Reviews;

-- Customers who are also sellers (matching by email)
SELECT Email FROM Customers
INTERSECT
SELECT Email FROM Sellers;
```

### Multi-Column INTERSECT
```sql
-- Find (ProductID, CustomerID) pairs where customer both ordered AND reviewed the product
SELECT oi.ProductID, o.CustomerID
FROM OrderItems oi
INNER JOIN Orders o ON oi.OrderID = o.OrderID

INTERSECT

SELECT ProductID, CustomerID
FROM Reviews;
-- Returns products that a specific customer both bought and reviewed
```

### INTERSECT vs INNER JOIN

```sql
-- INTERSECT approach
SELECT City FROM Customers
INTERSECT
SELECT City FROM Sellers;

-- Equivalent JOIN approach
SELECT DISTINCT c.City
FROM Customers c
INNER JOIN Sellers s ON c.City = s.City;

-- Equivalent EXISTS approach
SELECT DISTINCT City
FROM Customers c
WHERE EXISTS (SELECT 1 FROM Sellers s WHERE s.City = c.City);
```

| Feature | INTERSECT | INNER JOIN |
|---------|-----------|------------|
| Removes duplicates | ✅ Automatic | ❌ Need DISTINCT |
| NULL handling | NULLs match NULLs | NULLs DON'T match |
| Multiple columns | Compares ALL columns | You specify join condition |
| Different column names | ✅ Matches by position | ❌ Must specify matching |
| Can return extra columns | ❌ Only common columns | ✅ Any columns from either table |

> [!tip]
> `INTERSECT` treats two NULLs as equal (they match). This is different from `=` comparison where `NULL = NULL` is `UNKNOWN`.

---

## 🔹 4. EXCEPT — Difference (Subtraction)

`EXCEPT` returns rows from the **first** query that do **not** appear in the **second** query. Order matters!

### Basic EXCEPT
```sql
-- Cities that have customers but NO sellers
SELECT City FROM Customers
EXCEPT
SELECT City FROM Sellers;

-- Result: cities only in Customers table
-- Peshawar
-- Faisalabad
```

### Order Matters!
```sql
-- A EXCEPT B ≠ B EXCEPT A

-- Customer cities NOT in Seller cities
SELECT City FROM Customers
EXCEPT
SELECT City FROM Sellers;
-- Peshawar, Faisalabad (customer-only cities)

-- Seller cities NOT in Customer cities
SELECT City FROM Sellers
EXCEPT
SELECT City FROM Customers;
-- Rawalpindi (seller-only city)
```

### Practical Examples
```sql
-- Products that have been ordered but NEVER reviewed
SELECT DISTINCT oi.ProductID
FROM OrderItems oi
EXCEPT
SELECT ProductID FROM Reviews;

-- Customers who registered but NEVER placed an order
SELECT CustomerID FROM Customers
EXCEPT
SELECT DISTINCT CustomerID FROM Orders;

-- Categories with products but NO sales
SELECT DISTINCT CategoryID FROM Products
EXCEPT
SELECT DISTINCT p.CategoryID
FROM OrderItems oi
INNER JOIN Products p ON oi.ProductID = p.ProductID;
```

### EXCEPT with Multiple Columns
```sql
-- Products listed but NOT ordered (by ID and Name)
SELECT ProductID, ProductName FROM Products
EXCEPT
SELECT p.ProductID, p.ProductName
FROM OrderItems oi
INNER JOIN Products p ON oi.ProductID = p.ProductID;
```

### EXCEPT vs NOT EXISTS vs NOT IN

```sql
-- All three are logically equivalent (for non-NULL data):

-- Method 1: EXCEPT
SELECT CustomerID FROM Customers
EXCEPT
SELECT CustomerID FROM Orders;

-- Method 2: NOT EXISTS
SELECT CustomerID FROM Customers c
WHERE NOT EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerID = c.CustomerID
);

-- Method 3: NOT IN (⚠️ dangerous with NULLs)
SELECT CustomerID FROM Customers
WHERE CustomerID NOT IN (
    SELECT CustomerID FROM Orders WHERE CustomerID IS NOT NULL
);
```

> [!warning] NOT IN with NULLs
> If the subquery in `NOT IN` returns any NULL values, the **entire result becomes empty**!
> ```sql
> SELECT 1 WHERE 5 NOT IN (1, 2, NULL);  -- Returns NOTHING (not FALSE, but UNKNOWN)
> ```
> Always prefer `EXCEPT` or `NOT EXISTS` over `NOT IN`.

---

## 🔹 5. Combining Multiple Set Operations

### Operator Precedence
`INTERSECT` has **higher precedence** than `UNION` and `EXCEPT`.

```sql
-- INTERSECT runs before UNION (like * before + in math)
SELECT City FROM Customers
UNION
SELECT City FROM Sellers
INTERSECT
SELECT City FROM Suppliers;

-- Equivalent to:
SELECT City FROM Customers
UNION
(SELECT City FROM Sellers INTERSECT SELECT City FROM Suppliers);

-- Use parentheses to control order explicitly:
(SELECT City FROM Customers UNION SELECT City FROM Sellers)
INTERSECT
SELECT City FROM Suppliers;
```

### Practical: Complex Set Operations
```sql
-- Products that are either:
-- 1. Ordered AND reviewed (popular + rated)
-- 2. Never ordered (need promotion)

(
    SELECT p.ProductID, p.ProductName, 'Popular & Rated' AS Status
    FROM Products p
    WHERE p.ProductID IN (SELECT ProductID FROM OrderItems)
      AND p.ProductID IN (SELECT ProductID FROM Reviews)
)
UNION
(
    SELECT p.ProductID, p.ProductName, 'Needs Promotion'
    FROM Products p
    WHERE p.ProductID NOT IN (SELECT DISTINCT ProductID FROM OrderItems)
)
ORDER BY Status, ProductName;
```

---

## 🔹 6. Set Operations with ORDER BY

```sql
-- ORDER BY can only appear ONCE, at the very end
SELECT FirstName AS Name, 'Employee' AS Type FROM Employees
UNION ALL
SELECT FullName, 'Customer' FROM Customers
UNION ALL
SELECT OwnerName, 'Seller' FROM Sellers
ORDER BY Type, Name;  -- Sorts the entire combined result

-- ❌ WRONG: ORDER BY in middle
SELECT FirstName FROM Employees
ORDER BY FirstName     -- ❌ ERROR!
UNION
SELECT FullName FROM Customers;

-- ✅ Use TOP with ORDER BY if you need to sort a sub-result
SELECT TOP 5 FirstName AS Name FROM Employees ORDER BY Salary DESC
UNION ALL
SELECT TOP 5 FullName FROM Customers ORDER BY JoinDate DESC;
-- Note: final result order is NOT guaranteed without a final ORDER BY
```

---

## 🔹 7. Set Operations vs JOINs — When to Use What

| Scenario | Use Set Operation | Use JOIN |
|----------|-------------------|---------|
| Combine similar data from different tables | ✅ `UNION` / `UNION ALL` | ❌ |
| Find common values between tables | ✅ `INTERSECT` | ⚠️ Possible but verbose |
| Find values in one table but not another | ✅ `EXCEPT` | ⚠️ Possible with `LEFT JOIN WHERE NULL` |
| Combine different columns from related tables | ❌ | ✅ `JOIN` |
| Need columns from both tables in output | ❌ | ✅ `JOIN` |
| Aggregate data across combined sets | ✅ `UNION ALL` then GROUP BY | ❌ |

---

## 🔹 8. Complete Real-World Example

### Monthly Report: Revenue by Source
```sql
-- Combine online and in-store sales into one report
;WITH AllSales AS (
    SELECT 
        'Online' AS Channel,
        YEAR(OrderDate) AS SaleYear,
        MONTH(OrderDate) AS SaleMonth,
        SUM(TotalAmount) AS Revenue,
        COUNT(*) AS OrderCount
    FROM OnlineOrders
    GROUP BY YEAR(OrderDate), MONTH(OrderDate)
    
    UNION ALL
    
    SELECT 
        'In-Store',
        YEAR(SaleDate),
        MONTH(SaleDate),
        SUM(Amount),
        COUNT(*)
    FROM StoreSales
    GROUP BY YEAR(SaleDate), MONTH(SaleDate)
)
SELECT 
    Channel,
    SaleYear,
    DATENAME(MONTH, DATEFROMPARTS(SaleYear, SaleMonth, 1)) AS MonthName,
    Revenue,
    OrderCount,
    SUM(Revenue) OVER (PARTITION BY Channel ORDER BY SaleYear, SaleMonth) AS CumulativeRevenue
FROM AllSales
ORDER BY SaleYear, SaleMonth, Channel;
```

---

## 🔹 9. Quick Reference

```
┌──────────────────────────────────────────────────┐
│                Set Operations                     │
│                                                   │
│   A = {1, 2, 3, 4}        B = {3, 4, 5, 6}      │
│                                                   │
│   A UNION B     = {1, 2, 3, 4, 5, 6}  (all)     │
│   A UNION ALL B = {1,2,3,4,3,4,5,6}  (all+dupes)│
│   A INTERSECT B = {3, 4}              (common)   │
│   A EXCEPT B    = {1, 2}              (A only)   │
│   B EXCEPT A    = {5, 6}              (B only)   │
│                                                   │
└──────────────────────────────────────────────────┘
```

---

## 🏷️ Tags
#sql #set #union #intersect #except #unionall #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[07 - DML Operations]] | [[15 - CTEs (Common Table Expressions)]]
