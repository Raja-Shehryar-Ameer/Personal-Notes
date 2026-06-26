# ⚡ Indexes and Performance in MS SQL Server

> **Navigation:** [[00 - Index]] → Indexes and Performance
> **Related:** [[08 - DDL Operations]] | [[18 - Views]] | [[12 - Transactions]]

---

## 📌 What is an Index?

An index is a **data structure** that dramatically speeds up data retrieval. It works like the index at the back of a book — instead of reading every page, you look up a keyword and go straight to the right page.

Without indexes, SQL Server must perform a **Table Scan** — reading every single row to find matches. With indexes, it can jump directly to the relevant data using a **B-Tree** (balanced tree) structure.

### The Tradeoff

| | Without Indexes | With Indexes |
|--|----------------|-------------|
| SELECT speed | ❌ Slow (scans all rows) | ✅ Fast (seeks directly) |
| INSERT speed | ✅ Fast (just append) | ⚠️ Slower (must update index) |
| UPDATE speed | ❌ Slow (find + update) | ⚠️ Faster find, but must update index too |
| DELETE speed | ❌ Slow (find + delete) | ⚠️ Faster find, but must update index too |
| Storage | ✅ No extra space | ❌ Extra disk space for index structure |

> [!important]
> Indexes speed up **reads** but slow down **writes**. The key is finding the right balance for your workload.

---

## 🔹 1. Heaps vs Clustered Tables

### Heap (No Clustered Index)
A table without a clustered index is called a **heap**. Rows are stored in **no particular order** — wherever there's free space.

```sql
-- This table is a HEAP (no clustered index)
CREATE TABLE LogEntries (
    LogID INT,                -- No PRIMARY KEY, no clustered index
    Message VARCHAR(500),
    LogDate DATETIME
);
-- Data is unsorted, scattered across data pages
```

### Clustered Table
A table with a clustered index stores rows in the **sorted order** of the index key. The data IS the index.

```sql
-- This automatically creates a clustered index
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,  -- Clustered index on EmployeeID (default)
    FirstName VARCHAR(50),
    Salary DECIMAL(10,2)
);
-- Rows are physically stored sorted by EmployeeID
```

> [!note]
> Almost every table should have a clustered index. Heaps are generally only acceptable for staging/temp data.

---

## 🔹 2. Clustered Indexes

A clustered index defines the **physical storage order** of the table. There can be **only one** per table because data can only be sorted one way.

### How It Works (B-Tree Structure)
```
                    [Root Node]
                   EmployeeID: 500
                  /              \
        [Branch Node]       [Branch Node]
        ID: 100, 250        ID: 500, 750
       /     |     \       /     |     \
    [Leaf]  [Leaf]  [Leaf]  [Leaf]  [Leaf]  [Leaf]
    Rows    Rows    Rows    Rows    Rows    Rows
    1-99   100-249 250-499 500-749 750-999 1000+
    
    Leaf nodes = ACTUAL DATA ROWS (sorted by EmployeeID)
```

### Creating Clustered Indexes
```sql
-- Method 1: Primary Key (creates clustered index by default)
CREATE TABLE Products (
    ProductID INT IDENTITY(1,1) PRIMARY KEY,  -- Clustered
    ProductName VARCHAR(100)
);

-- Method 2: Primary Key with explicit NONCLUSTERED, then separate CLUSTERED
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY NONCLUSTERED,      -- PK but NOT clustered
    OrderDate DATETIME,
    CustomerID INT
);
CREATE CLUSTERED INDEX CIX_Orders_OrderDate ON Orders(OrderDate);
-- Data is now physically sorted by OrderDate, not OrderID

-- Method 3: Explicit CREATE
CREATE CLUSTERED INDEX CIX_Employees_EmpID ON Employees(EmployeeID);
```

### Choosing the Best Clustered Index Key

| ✅ Good Clustered Key | ❌ Bad Clustered Key |
|----------------------|---------------------|
| `INT IDENTITY` (narrow, ever-increasing) | `UNIQUEIDENTIFIER` (NEWID() — random, causes page splits) |
| `DATE`/`DATETIME` (for time-series data) | Wide composite keys (e.g., 5 VARCHAR columns) |
| Unique and not null | Frequently updated columns |
| Narrow (4 bytes ideal) | Non-unique (adds 4-byte uniquifier overhead) |

> [!warning]
> Using `NEWID()` (random GUIDs) as a clustered index key causes **massive page splits** and fragmentation because new rows are inserted at random positions. Use `NEWSEQUENTIALID()` instead if you must use GUIDs.

---

## 🔹 3. Non-Clustered Indexes

A non-clustered index is a **separate structure** from the data. It stores the index key columns plus a **pointer** back to the data row (either a clustered index key or RID for heaps).

```
                    [Root Node]
                   LastName: 'K'
                  /              \
        [Branch Node]       [Branch Node]
        'A' - 'J'           'K' - 'Z'
       /     |     \       /     |     \
    [Leaf]  [Leaf]  [Leaf]  [Leaf]  [Leaf]  [Leaf]
    'A'-'C' 'D'-'F' 'G'-'J' 'K'-'M' 'N'-'R' 'S'-'Z'
    + Pointer to data row (EmployeeID for lookup)
```

### Creating Non-Clustered Indexes
```sql
-- Basic single-column index
CREATE NONCLUSTERED INDEX IX_Employees_LastName 
ON Employees(LastName);

-- Composite index (multi-column)
CREATE NONCLUSTERED INDEX IX_Employees_Dept_LastName 
ON Employees(DepartmentID, LastName);

-- Descending order
CREATE NONCLUSTERED INDEX IX_Orders_Date_Desc
ON Orders(OrderDate DESC);

-- Maximum: 999 non-clustered indexes per table
-- Maximum: 32 columns per index key (but keep it narrow!)
```

### Column Order Matters in Composite Indexes!
```sql
-- Index on (DepartmentID, LastName)
CREATE NONCLUSTERED INDEX IX_Dept_Name ON Employees(DepartmentID, LastName);

-- ✅ Index IS used (leftmost column in WHERE)
SELECT * FROM Employees WHERE DepartmentID = 5;

-- ✅ Index IS used (both columns)
SELECT * FROM Employees WHERE DepartmentID = 5 AND LastName = 'Khan';

-- ❌ Index NOT used efficiently (skips leftmost column)
SELECT * FROM Employees WHERE LastName = 'Khan';
-- Must scan entire index because DepartmentID is first
```

> [!tip]
> Think of a composite index like a **phone book** sorted by (LastName, FirstName). You can quickly find all "Khans" but NOT all people named "Ali" (you'd have to scan every last name).

---

## 🔹 4. Included Columns (Covering Indexes)

When SQL Server finds a row using a non-clustered index but needs **additional columns** not in the index, it must perform a **Key Lookup** — going back to the clustered index to fetch the missing columns. This is expensive.

**Included columns** are stored at the leaf level of the index but NOT used for sorting/seeking.

```sql
-- The query:
SELECT EmployeeID, FirstName, Salary 
FROM Employees 
WHERE DepartmentID = 5;

-- ❌ Basic index → requires Key Lookup for FirstName and Salary
CREATE NONCLUSTERED INDEX IX_Emp_Dept 
ON Employees(DepartmentID);

-- ✅ Covering index → ALL needed columns are in the index
CREATE NONCLUSTERED INDEX IX_Emp_Dept_Covering 
ON Employees(DepartmentID)
INCLUDE (FirstName, Salary);
-- No Key Lookup needed! Index contains everything the query needs.
```

### When to Use INCLUDE
```sql
-- Rule: KEY columns = columns in WHERE, JOIN, ORDER BY
--       INCLUDE columns = columns in SELECT that aren't filtered/sorted

-- Query: SELECT FirstName, Email FROM Employees WHERE DepartmentID = 5 ORDER BY LastName
CREATE NONCLUSTERED INDEX IX_Emp_Optimal
ON Employees(DepartmentID, LastName)  -- WHERE + ORDER BY → key columns
INCLUDE (FirstName, Email);            -- SELECT only → include columns
```

---

## 🔹 5. Filtered Indexes

A filtered index covers only a **subset of rows** matching a WHERE clause. Smaller, faster, and uses less storage.

```sql
-- Only index active employees (if 90% are inactive, this is 10x smaller!)
CREATE NONCLUSTERED INDEX IX_ActiveEmployees 
ON Employees(LastName, DepartmentID)
WHERE IsActive = 1;

-- Only index pending orders
CREATE NONCLUSTERED INDEX IX_PendingOrders 
ON Orders(OrderDate, CustomerID)
WHERE Status = 'Pending';

-- Unique emails, allowing multiple NULLs
CREATE UNIQUE NONCLUSTERED INDEX UQ_Email 
ON Employees(Email)
WHERE Email IS NOT NULL;
```

> [!note]
> Filtered indexes are only used when the query's WHERE clause **matches or is a subset of** the filter condition. If your query says `WHERE IsActive = 0`, the filtered index above won't be used.

---

## 🔹 6. Unique Indexes

Guarantees no duplicate values in the index key. SQL Server uses unique indexes to enforce `UNIQUE` constraints and `PRIMARY KEY` constraints.

```sql
-- Explicit unique index
CREATE UNIQUE NONCLUSTERED INDEX UQ_Employees_Email 
ON Employees(Email);

-- Unique composite (combination must be unique)
CREATE UNIQUE NONCLUSTERED INDEX UQ_Reviews_Product_Customer
ON Reviews(ProductID, CustomerID);
-- Same customer can review different products
-- Same product can be reviewed by different customers
-- But same customer CANNOT review the same product twice
```

---

## 🔹 7. Columnstore Indexes

Traditional indexes store data **row by row**. Columnstore indexes store data **column by column**, achieving massive compression and speed for analytical/aggregation queries.

```sql
-- Non-clustered columnstore (for mixed workloads)
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Orders 
ON Orders(OrderDate, TotalAmount, Status, CustomerID);

-- Clustered columnstore (entire table stored in columnar format)
CREATE CLUSTERED COLUMNSTORE INDEX CCI_OrderHistory 
ON OrderHistory;
-- Best for data warehouse fact tables with billions of rows
```

### When to Use Columnstore
| ✅ Ideal For | ❌ Not For |
|-------------|-----------|
| Aggregations (SUM, AVG, COUNT) | Point lookups (WHERE ID = 5) |
| Full table scans/reports | Frequent single-row INSERT/UPDATE |
| Data warehouse fact tables | Small tables (< 100K rows) |
| Compression (10x space savings) | OLTP workloads |

---

## 🔹 8. Full-Text Indexes

For **natural language searches** across large text columns — far more powerful than `LIKE '%keyword%'`.

```sql
-- 1. Create a full-text catalog
CREATE FULLTEXT CATALOG ProductCatalog AS DEFAULT;

-- 2. Create a full-text index
CREATE FULLTEXT INDEX ON Products(ProductName, Description)
KEY INDEX PK_Products        -- Must reference a unique index
ON ProductCatalog;

-- 3. Search using CONTAINS
SELECT ProductName, Description
FROM Products
WHERE CONTAINS(Description, 'wireless AND bluetooth');

-- 4. Search using FREETEXT (more flexible, finds related words)
SELECT ProductName, Description
FROM Products
WHERE FREETEXT(Description, 'good quality headphones');

-- 5. Ranked search
SELECT ProductName, ft.RANK
FROM Products p
INNER JOIN FREETEXTTABLE(Products, Description, 'premium quality') ft
ON p.ProductID = ft.[KEY]
ORDER BY ft.RANK DESC;
```

---

## 🔹 9. Understanding Execution Plans

The execution plan shows **exactly how SQL Server processes your query**. Enable it with **Ctrl+M** in SSMS or:

```sql
SET STATISTICS IO ON;     -- Show logical/physical reads
SET STATISTICS TIME ON;   -- Show CPU and elapsed time

SELECT * FROM Employees WHERE LastName = 'Khan';

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

### Key Operations in Execution Plans

| Operation | Icon | What It Means | Good? | Fix |
|-----------|------|---------------|-------|-----|
| **Table Scan** | 📋 | Reading every row (heap) | ❌ | Add a clustered index |
| **Clustered Index Scan** | 📋 | Reading every row (clustered table) | ❌ | Add a non-clustered index on WHERE columns |
| **Index Scan** | 📋 | Reading every entry in a non-clustered index | ⚠️ | Check if WHERE clause matches index |
| **Index Seek** | 🎯 | Jumping directly to matching rows via B-Tree | ✅ | This is the goal! |
| **Key Lookup** | 🔑 | Going back to clustered index for extra columns | ⚠️ | Add missing columns to INCLUDE |
| **Nested Loop Join** | 🔄 | For each row in outer, seek in inner | ✅ for small result sets | Use when outer table is small |
| **Hash Match Join** | #️⃣ | Builds hash table, probes for matches | ✅ for large unsorted sets | Normal for large joins without index |
| **Merge Join** | ⟷ | Both inputs sorted, merge together | ✅ for pre-sorted data | Best when both sides are indexed |
| **Sort** | ↕️ | Sorting in memory or tempdb | ⚠️ | Add index matching ORDER BY |

### Reading STATISTICS IO
```sql
-- Output example:
-- Table 'Employees'. Scan count 1, logical reads 158, physical reads 0

-- logical reads = pages read from cache (lower is better)
-- physical reads = pages read from disk (should be 0 after first run)
-- scan count = number of times the table was accessed
```

---

## 🔹 10. SARGable vs Non-SARGable Queries

**SARGable** = Search ARGument ABLE — the query can use an index seek.

```sql
-- ✅ SARGable (CAN use index on OrderDate)
SELECT * FROM Orders WHERE OrderDate >= '2026-01-01' AND OrderDate < '2026-07-01';

-- ❌ Non-SARGable (CANNOT use index — function wraps the column)
SELECT * FROM Orders WHERE YEAR(OrderDate) = 2026;
SELECT * FROM Orders WHERE CONVERT(VARCHAR, OrderDate, 103) = '12/06/2026';
SELECT * FROM Orders WHERE DATEPART(MONTH, OrderDate) = 6;

-- ❌ Non-SARGable (leading wildcard)
SELECT * FROM Employees WHERE LastName LIKE '%Khan';

-- ✅ SARGable (trailing wildcard)
SELECT * FROM Employees WHERE LastName LIKE 'Khan%';

-- ❌ Non-SARGable (math on column)
SELECT * FROM Employees WHERE Salary * 12 > 600000;

-- ✅ SARGable (math on constant)
SELECT * FROM Employees WHERE Salary > 600000 / 12;

-- ❌ Non-SARGable (ISNULL wraps column)
SELECT * FROM Orders WHERE ISNULL(Status, 'Pending') = 'Pending';

-- ✅ SARGable
SELECT * FROM Orders WHERE Status = 'Pending' OR Status IS NULL;
```

> [!caution]
> **Any function applied to a column in WHERE** prevents index usage. Always keep columns "clean" on one side of the comparison.

---

## 🔹 11. Index Maintenance — Fragmentation

As data is inserted, updated, and deleted, index pages become **fragmented** — pages are out of order or half-empty. This degrades performance.

### Check Fragmentation
```sql
SELECT 
    OBJECT_NAME(ips.object_id) AS TableName,
    i.name AS IndexName,
    ips.index_type_desc,
    ips.avg_fragmentation_in_percent,
    ips.avg_page_space_used_in_percent,
    ips.page_count
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED') ips
INNER JOIN sys.indexes i ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.avg_fragmentation_in_percent > 5
  AND ips.page_count > 100       -- Skip tiny indexes
ORDER BY ips.avg_fragmentation_in_percent DESC;
```

### Reorganize vs Rebuild

| | REORGANIZE | REBUILD |
|--|-----------|---------|
| When | Fragmentation 5% - 30% | Fragmentation > 30% |
| How | Defragments leaf level in place | Drops and recreates entire index |
| Online? | ✅ Always online | ⚠️ Offline by default (Enterprise: online option) |
| Blocking | Minimal | Can block queries (unless ONLINE = ON) |
| Transaction log | Small | Large (full rebuild logged) |

```sql
-- Reorganize a specific index
ALTER INDEX IX_Employees_LastName ON Employees REORGANIZE;

-- Rebuild a specific index
ALTER INDEX IX_Employees_LastName ON Employees REBUILD;

-- Rebuild with online option (Enterprise Edition)
ALTER INDEX IX_Employees_LastName ON Employees REBUILD WITH (ONLINE = ON);

-- Rebuild ALL indexes on a table
ALTER INDEX ALL ON Employees REBUILD;

-- Update statistics after rebuild
UPDATE STATISTICS Employees;
```

---

## 🔹 12. Statistics

SQL Server uses **statistics** to estimate how many rows a query will return, which determines the query plan chosen.

```sql
-- View statistics for a table
EXEC sp_helpstats 'Employees', 'ALL';

-- View detailed stats
DBCC SHOW_STATISTICS('Employees', 'IX_Employees_LastName');

-- Manually update statistics
UPDATE STATISTICS Employees;               -- All stats for the table
UPDATE STATISTICS Employees IX_Employees_LastName;  -- Specific index

-- Auto-update is usually sufficient
ALTER DATABASE CompanyDB SET AUTO_UPDATE_STATISTICS ON;      -- Default
ALTER DATABASE CompanyDB SET AUTO_CREATE_STATISTICS ON;      -- Default
```

> [!tip]
> If queries suddenly slow down without schema changes, **outdated statistics** are often the cause. Run `UPDATE STATISTICS` on the affected tables.

---

## 🔹 13. Index Usage and Missing Indexes

### Check Which Indexes Are Used
```sql
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc,
    s.user_seeks,      -- Times used for seek (good!)
    s.user_scans,      -- Times used for scan (less ideal)
    s.user_lookups,    -- Times used for key lookup
    s.user_updates,    -- Times index was maintained due to DML
    s.last_user_seek,
    s.last_user_scan
FROM sys.dm_db_index_usage_stats s
INNER JOIN sys.indexes i ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE s.database_id = DB_ID()
  AND OBJECT_NAME(s.object_id) NOT LIKE 'sys%'
ORDER BY s.user_seeks + s.user_scans + s.user_lookups DESC;
```

### Find Unused Indexes (Candidates for Removal)
```sql
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc,
    s.user_updates AS WritesCaused,  -- Cost of maintaining this index
    s.user_seeks + s.user_scans AS Reads  -- Benefit provided
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id AND i.index_id = s.index_id AND s.database_id = DB_ID()
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
  AND i.type_desc = 'NONCLUSTERED'
  AND (s.user_seeks + s.user_scans) IS NULL OR (s.user_seeks + s.user_scans) = 0
ORDER BY s.user_updates DESC;
-- These indexes are costing writes but providing zero reads — consider dropping
```

### Find Missing Indexes
```sql
SELECT 
    ROUND(migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans), 0) AS ImprovementScore,
    mid.statement AS [Table],
    mid.equality_columns AS [Equality Columns],
    mid.inequality_columns AS [Inequality Columns],
    mid.included_columns AS [Include Columns],
    migs.user_seeks,
    migs.user_scans,
    CONCAT(
        'CREATE NONCLUSTERED INDEX IX_Missing_', 
        REPLACE(REPLACE(mid.statement, '[', ''), ']', ''),
        ' ON ', mid.statement, ' (',
        ISNULL(mid.equality_columns, ''), 
        CASE WHEN mid.inequality_columns IS NOT NULL 
             THEN ', ' + mid.inequality_columns ELSE '' END,
        ') ',
        CASE WHEN mid.included_columns IS NOT NULL 
             THEN 'INCLUDE (' + mid.included_columns + ')' ELSE '' END
    ) AS SuggestedCreateSQL
FROM sys.dm_db_missing_index_groups mig
INNER JOIN sys.dm_db_missing_index_group_stats migs ON mig.index_group_handle = migs.group_handle
INNER JOIN sys.dm_db_missing_index_details mid ON mig.index_handle = mid.index_handle
WHERE mid.database_id = DB_ID()
ORDER BY ImprovementScore DESC;
```

---

## 🔹 14. Performance Best Practices

### Index Design Rules

| Rule | Description |
|------|-------------|
| 1. Index WHERE columns | Columns in `WHERE`, `JOIN ON`, and `ORDER BY` benefit most |
| 2. Narrow keys | Keep clustered index key small (4-8 bytes). It's stored in every non-clustered index |
| 3. Selective columns | High cardinality (many unique values) = better index candidates |
| 4. Cover your queries | Use `INCLUDE` to avoid Key Lookups |
| 5. Don't over-index | Each index adds overhead to INSERT/UPDATE/DELETE |
| 6. Monitor and maintain | Check fragmentation and usage stats monthly |

### Query Performance Checklist

```sql
-- ✅ 1. Avoid SELECT * (return only needed columns)
SELECT FirstName, Salary FROM Employees WHERE DeptID = 5;

-- ✅ 2. Use SARGable WHERE clauses (no functions on columns)
WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01'

-- ✅ 3. Use EXISTS instead of COUNT for existence checks
IF EXISTS (SELECT 1 FROM Orders WHERE CustomerID = 101) ...

-- ✅ 4. Use SET NOCOUNT ON in stored procedures
SET NOCOUNT ON;

-- ✅ 5. Avoid cursors — use set-based operations
-- See [[20 - Cursors]] for when cursors are unavoidable

-- ✅ 6. Use appropriate transaction isolation level
-- See [[12 - Transactions]] — READ COMMITTED SNAPSHOT for OLTP

-- ✅ 7. Parameterize queries (avoid SQL injection + enable plan reuse)
EXEC sp_executesql N'SELECT * FROM Emp WHERE DeptID = @d', N'@d INT', @d = 5;
```

---

## 🔹 15. Quick Reference

```
┌──────────────────────────────────────────────────────────┐
│                   Index Decision Tree                     │
│                                                           │
│   Does the table have a clustered index?                  │
│     NO  → Create one on PK or most queried column         │
│     YES → Continue                                        │
│                                                           │
│   Is the query doing a Table/Index Scan?                  │
│     YES → Create non-clustered index on WHERE columns     │
│                                                           │
│   Is there a Key Lookup?                                  │
│     YES → Add missing SELECT columns to INCLUDE           │
│                                                           │
│   Is most of the data filtered out?                       │
│     YES → Consider a Filtered Index                       │
│                                                           │
│   Are aggregations slow on large tables?                  │
│     YES → Consider Columnstore or Indexed View            │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

---

## 🏷️ Tags
#sql #indexes #performance #clustered #nonclustered #executionplan #sargable #statistics #fragmentation #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[08 - DDL Operations]] | [[18 - Views]] | [[12 - Transactions]]
