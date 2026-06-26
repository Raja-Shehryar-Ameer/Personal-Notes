# 📘 MS SQL Server — Master Index

> **A complete reference guide** covering T-SQL fundamentals, functions, stored procedures, triggers, and advanced window functions. Each note is self-contained but interlinked for seamless navigation.

---

## 🗂️ Table of Contents

### 🔤 Fundamentals
| # | Topic | Description |
|---|-------|-------------|
| 01 | [[01 - Print Statement]] | Outputting messages, debugging, and formatted output |
| 02 | [[02 - Variables]] | DECLARE, SET, SELECT, table variables, temp tables |
| 03 | [[03 - Input and Output]] | Parameters, PRINT, SELECT output, RAISERROR |

---

### ⚙️ Programmability
| # | Topic | Description |
|---|-------|-------------|
| 04 | [[04 - User Defined Functions]] | Scalar, inline table-valued, multi-statement TVFs |
| 05 | [[05 - Stored Procedures]] | Creating, altering, parameters, error handling, best practices |
| 06 | [[06 - Triggers]] | DML, DDL, LOGON triggers, INSTEAD OF, AFTER, nested triggers |

---

### 📝 SQL Operations
| # | Topic | Description |
|---|-------|-------------|
| 07 | [[07 - DML Operations]] | INSERT, UPDATE, DELETE, MERGE, OUTPUT clause |
| 08 | [[08 - DDL Operations]] | CREATE, ALTER, DROP for tables, schemas, constraints |
| 12 | [[12 - Transactions]] | COMMIT, ROLLBACK, savepoints, isolation levels, deadlocks |

---

### 🧰 Built-in Functions
| # | Topic | Description |
|---|-------|-------------|
| 09 | [[09 - Date Functions]] | GETDATE, DATEADD, DATEDIFF, FORMAT, date math |
| 10 | [[10 - String Functions]] | CONCAT, SUBSTRING, CHARINDEX, STRING_AGG, TRANSLATE |
| 11 | [[11 - Window Functions]] | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, aggregates |
| 13 | [[13 - Other Important Functions]] | CAST, TRY_CAST, COALESCE, IIF, CASE, JSON, math, system functions |

---

### 🏗️ Database Objects & Performance
| # | Topic | Description |
|---|-------|-------------|
| 18 | [[18 - Views]] | Virtual tables, updatable views, indexed/materialized views, SCHEMABINDING |
| 19 | [[19 - Indexes and Performance]] | Clustered, non-clustered, execution plans, fragmentation, covered indexes |

---

### 🔍 Advanced Querying
| # | Topic | Description |
|---|-------|-------------|
| 14 | [[14 - Set Operations]] | UNION, UNION ALL, INTERSECT, EXCEPT, combining result sets |
| 15 | [[15 - CTEs (Common Table Expressions)]] | Basic CTEs, multiple CTEs, recursive CTEs, hierarchies |
| 16 | [[16 - Subqueries and Correlated Subqueries]] | Non-correlated, correlated, EXISTS, IN, ANY, ALL |
| 17 | [[17 - JOINs]] | INNER, LEFT, RIGHT, FULL, CROSS, SELF, CROSS APPLY |

---

### 🎓 Practice & Exams
| Topic | Description |
|-------|-------------|
| [[Lab Exam - Sample Paper]] | FAST NUCES 3-hour DBMS Lab Exam (Schema, Queries, SPs, Triggers) |
| [[Lab Exam - Solutions]] | Complete solutions for the sample paper |
| [[Lab Exam - Common Errors and Fixes]] | Guide to common SQL mistakes made by students and how to fix them |
| [[Famous SQL Problems and Solutions]] | 25 famous interview/exam SQL problems with multiple solution approaches |

---

## 🔗 Quick Cross-Reference

```
Triggers ←→ DML Operations (triggers fire on DML events)
Triggers ←→ DDL Operations (DDL triggers fire on schema changes)
Transactions ←→ DML Operations (DML within transaction boundaries)
Transactions ←→ Stored Procedures (transaction patterns in SPs)
Stored Procedures ←→ Functions (procedural logic containers)
Variables ←→ All Topics (used everywhere in T-SQL)
Window Functions ←→ Date Functions (common in time-series analysis)
Other Functions ←→ All Topics (CAST, COALESCE, IIF used everywhere)
Set Operations ←→ DML Operations (UNION combines query results)
CTEs ←→ Window Functions (CTEs + ROW_NUMBER for pagination/dedup)
CTEs ←→ Stored Procedures (recursive CTEs for hierarchies)
Subqueries ←→ JOINs (often interchangeable, EXISTS vs JOIN)
Views ←→ DDL Operations (view creation is DDL)
Indexes ←→ Performance (covering indexes avoid lookups)
```

---

## 🏷️ Tags
#sql #mssql #tsql #database #reference

---

> [!tip] How to Use This Vault
> - Start with **Fundamentals** if you're new to T-SQL
> - Jump to **Programmability** for procedural SQL
> - Use **Built-in Functions** as a quick-reference lookup
> - Every note links back here via `[[00 - Index]]`
