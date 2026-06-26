# 🔧 User Defined Functions (UDFs)

> **Navigation:** [[00 - Index]] → User Defined Functions
> **Previous:** [[03 - Input and Output]] | **Next:** [[05 - Stored Procedures]]

---

## 📌 What Are User Defined Functions?

UDFs are reusable T-SQL routines that accept parameters, perform calculations, and **return a value or table**. Unlike [[05 - Stored Procedures|stored procedures]], functions:

- ✅ Can be used in `SELECT`, `WHERE`, `JOIN` clauses
- ✅ Must return a value
- ❌ Cannot modify database state (no INSERT/UPDATE/DELETE on permanent tables)
- ❌ Cannot use TRY/CATCH
- ❌ Cannot call stored procedures (with limited exceptions)
- ❌ Cannot use non-deterministic functions in some contexts

---

## 🔹 Types of Functions

| Type | Returns | Used In | Performance |
|------|---------|---------|-------------|
| **Scalar Function** | Single value | SELECT, WHERE, SET | Can be slow (row-by-row) |
| **Inline Table-Valued Function (iTVF)** | Single SELECT as table | FROM, JOIN, CROSS APPLY | ✅ Best performance |
| **Multi-Statement Table-Valued Function (MSTVF)** | @Table variable | FROM, JOIN | Slower than iTVF |

---

## 🔹 1. Scalar Functions

A scalar function returns a **single value** (INT, VARCHAR, DATE, etc.).

### Basic Scalar Function
```sql
CREATE FUNCTION dbo.fn_AddNumbers(@A INT, @B INT)
RETURNS INT
AS
BEGIN
    RETURN @A + @B;
END;
GO

-- Usage
SELECT dbo.fn_AddNumbers(10, 20) AS Result;    -- 30
PRINT dbo.fn_AddNumbers(5, 3);                 -- 8

DECLARE @Sum INT = dbo.fn_AddNumbers(100, 200);
PRINT @Sum;                                     -- 300
```

> [!important]
> Scalar functions **must** be called with the schema prefix (e.g., `dbo.fn_AddNumbers`). Without it, SQL Server looks for a system function.

### Practical Scalar Functions

#### Calculate Age from Date of Birth
```sql
CREATE FUNCTION dbo.fn_CalculateAge(@DOB DATE)
RETURNS INT
AS
BEGIN
    DECLARE @Age INT;
    SET @Age = DATEDIFF(YEAR, @DOB, GETDATE())
        - CASE 
            WHEN DATEADD(YEAR, DATEDIFF(YEAR, @DOB, GETDATE()), @DOB) > GETDATE()
            THEN 1 
            ELSE 0 
          END;
    RETURN @Age;
END;
GO

-- Usage in SELECT
SELECT FirstName, DOB, dbo.fn_CalculateAge(DOB) AS Age
FROM Employees;
```

#### Format Pakistani CNIC Number
```sql
CREATE FUNCTION dbo.fn_FormatCNIC(@CNIC VARCHAR(13))
RETURNS VARCHAR(15)
AS
BEGIN
    IF LEN(@CNIC) <> 13
        RETURN NULL;
    
    RETURN SUBSTRING(@CNIC, 1, 5) + '-' 
         + SUBSTRING(@CNIC, 6, 7) + '-' 
         + SUBSTRING(@CNIC, 13, 1);
END;
GO

-- Usage
SELECT dbo.fn_FormatCNIC('3520212345671') AS FormattedCNIC;
-- Output: 35202-1234567-1
```

#### Calculate Tax with Brackets
```sql
CREATE FUNCTION dbo.fn_CalculateIncomeTax(@AnnualIncome DECIMAL(18,2))
RETURNS DECIMAL(18,2)
AS
BEGIN
    DECLARE @Tax DECIMAL(18,2) = 0;
    
    SET @Tax = CASE
        WHEN @AnnualIncome <= 600000 THEN 0
        WHEN @AnnualIncome <= 1200000 THEN (@AnnualIncome - 600000) * 0.025
        WHEN @AnnualIncome <= 2400000 THEN 15000 + (@AnnualIncome - 1200000) * 0.125
        WHEN @AnnualIncome <= 3600000 THEN 165000 + (@AnnualIncome - 2400000) * 0.225
        WHEN @AnnualIncome <= 6000000 THEN 435000 + (@AnnualIncome - 3600000) * 0.275
        ELSE 1095000 + (@AnnualIncome - 6000000) * 0.35
    END;
    
    RETURN @Tax;
END;
GO

SELECT Salary * 12 AS AnnualSalary,
       dbo.fn_CalculateIncomeTax(Salary * 12) AS AnnualTax
FROM Employees;
```

#### Email Validation
```sql
CREATE FUNCTION dbo.fn_IsValidEmail(@Email VARCHAR(255))
RETURNS BIT
AS
BEGIN
    IF @Email IS NULL RETURN 0;
    IF @Email NOT LIKE '%_@_%.__%' RETURN 0;      -- basic pattern
    IF @Email LIKE '%[^a-zA-Z0-9.@_-]%' RETURN 0; -- invalid chars
    IF @Email LIKE '%..%' RETURN 0;                 -- double dots
    IF @Email LIKE '.%' OR @Email LIKE '%.' RETURN 0; -- starts/ends with dot
    RETURN 1;
END;
GO

-- Usage in WHERE clause
SELECT Email FROM Employees
WHERE dbo.fn_IsValidEmail(Email) = 0;  -- Find invalid emails
```

### Using Scalar Functions in Different Contexts
```sql
-- In SELECT
SELECT dbo.fn_CalculateAge(DOB) AS Age FROM Employees;

-- In WHERE
SELECT * FROM Employees WHERE dbo.fn_CalculateAge(DOB) >= 30;

-- In CHECK constraint
ALTER TABLE Employees
ADD CONSTRAINT CK_ValidEmail CHECK (dbo.fn_IsValidEmail(Email) = 1);

-- In computed column
ALTER TABLE Employees
ADD FullName AS (dbo.fn_FormatFullName(FirstName, MiddleName, LastName));

-- In DEFAULT constraint
ALTER TABLE Orders
ADD CONSTRAINT DF_OrderDate DEFAULT (dbo.fn_GetBusinessDay(GETDATE())) FOR OrderDate;
```

> [!warning] Performance Warning
> Scalar UDFs in SQL Server (prior to 2019) execute **row-by-row** — they prevent parallelism and can be extremely slow on large datasets. 
> 
> **SQL Server 2019+** introduces **Scalar UDF Inlining** which converts eligible scalar UDFs into inline operations. Check eligibility:
> ```sql
> SELECT OBJECT_NAME(object_id) AS FunctionName, is_inlineable 
> FROM sys.sql_modules 
> WHERE definition IS NOT NULL;
> ```

---

## 🔹 2. Inline Table-Valued Functions (iTVF)

An iTVF returns a **table** from a single `SELECT` statement. It's the **most performant** function type because the optimizer can inline it.

### Basic iTVF
```sql
CREATE FUNCTION dbo.fn_GetEmployeesByDept(@DeptID INT)
RETURNS TABLE
AS
RETURN
(
    SELECT e.EmployeeID, 
           e.FirstName + ' ' + e.LastName AS FullName,
           e.Salary,
           e.HireDate,
           d.DeptName
    FROM Employees e
    INNER JOIN Departments d ON e.DepartmentID = d.DeptID
    WHERE e.DepartmentID = @DeptID
      AND e.IsActive = 1
);
GO

-- Usage: just like a table/view
SELECT * FROM dbo.fn_GetEmployeesByDept(5);

-- In JOINs
SELECT d.DeptName, f.FullName, f.Salary
FROM Departments d
CROSS APPLY dbo.fn_GetEmployeesByDept(d.DeptID) f
WHERE f.Salary > 50000;

-- In subqueries
SELECT * FROM dbo.fn_GetEmployeesByDept(5)
WHERE Salary = (SELECT MAX(Salary) FROM dbo.fn_GetEmployeesByDept(5));
```

### Practical iTVF Examples

#### Parameterized Date Range Report
```sql
CREATE FUNCTION dbo.fn_SalesReport(@StartDate DATE, @EndDate DATE)
RETURNS TABLE
AS
RETURN
(
    SELECT 
        o.OrderID,
        c.CustomerName,
        o.OrderDate,
        SUM(od.Quantity * od.UnitPrice) AS TotalAmount,
        COUNT(od.ProductID) AS ItemCount
    FROM Orders o
    INNER JOIN Customers c ON o.CustomerID = c.CustomerID
    INNER JOIN OrderDetails od ON o.OrderID = od.OrderID
    WHERE o.OrderDate BETWEEN @StartDate AND @EndDate
    GROUP BY o.OrderID, c.CustomerName, o.OrderDate
);
GO

-- Usage
SELECT * FROM dbo.fn_SalesReport('2026-01-01', '2026-06-30')
ORDER BY TotalAmount DESC;
```

#### Search Function with Multiple Filters
```sql
CREATE FUNCTION dbo.fn_SearchProducts(
    @Keyword    VARCHAR(100) = NULL,
    @CategoryID INT = NULL,
    @MinPrice   DECIMAL(10,2) = NULL,
    @MaxPrice   DECIMAL(10,2) = NULL
)
RETURNS TABLE
AS
RETURN
(
    SELECT ProductID, ProductName, CategoryID, Price, StockQty
    FROM Products
    WHERE (@Keyword IS NULL OR ProductName LIKE '%' + @Keyword + '%')
      AND (@CategoryID IS NULL OR CategoryID = @CategoryID)
      AND (@MinPrice IS NULL OR Price >= @MinPrice)
      AND (@MaxPrice IS NULL OR Price <= @MaxPrice)
);
GO

-- Flexible searching
SELECT * FROM dbo.fn_SearchProducts('Laptop', NULL, 50000, 150000);
SELECT * FROM dbo.fn_SearchProducts(NULL, 3, NULL, NULL);  -- All in category 3
```

#### Split String Function (Pre-SQL 2016)
```sql
CREATE FUNCTION dbo.fn_SplitString(@String VARCHAR(MAX), @Delimiter CHAR(1))
RETURNS TABLE
AS
RETURN
(
    WITH CTE AS (
        SELECT 
            1 AS Position,
            1 AS StartPos,
            CHARINDEX(@Delimiter, @String) AS EndPos
        UNION ALL
        SELECT 
            Position + 1,
            EndPos + 1,
            CHARINDEX(@Delimiter, @String, EndPos + 1)
        FROM CTE
        WHERE EndPos > 0
    )
    SELECT 
        Position AS ItemIndex,
        LTRIM(RTRIM(
            SUBSTRING(@String, StartPos, 
                CASE WHEN EndPos = 0 THEN LEN(@String) + 1 ELSE EndPos END - StartPos)
        )) AS Item
    FROM CTE
);
GO

-- Usage
SELECT * FROM dbo.fn_SplitString('Apple,Banana,Cherry,Date', ',');
-- ItemIndex | Item
-- 1         | Apple
-- 2         | Banana
-- 3         | Cherry
-- 4         | Date
```

> [!tip]
> In SQL Server 2016+, use the built-in `STRING_SPLIT()` instead. See [[10 - String Functions#STRING_SPLIT]].

---

## 🔹 3. Multi-Statement Table-Valued Functions (MSTVF)

An MSTVF declares a return table variable, populates it with multiple statements, then returns it.

```sql
CREATE FUNCTION dbo.fn_GetEmployeeHierarchy(@ManagerID INT)
RETURNS @Hierarchy TABLE (
    EmployeeID  INT,
    FullName    VARCHAR(100),
    ManagerID   INT,
    Level       INT
)
AS
BEGIN
    -- Recursive CTE to build hierarchy
    ;WITH EmpCTE AS (
        -- Anchor: the manager
        SELECT EmployeeID, 
               FirstName + ' ' + LastName AS FullName, 
               ManagerID, 
               0 AS Level
        FROM Employees
        WHERE EmployeeID = @ManagerID
        
        UNION ALL
        
        -- Recursive: subordinates
        SELECT e.EmployeeID, 
               e.FirstName + ' ' + e.LastName, 
               e.ManagerID, 
               c.Level + 1
        FROM Employees e
        INNER JOIN EmpCTE c ON e.ManagerID = c.EmployeeID
    )
    INSERT INTO @Hierarchy
    SELECT * FROM EmpCTE
    OPTION (MAXRECURSION 100);
    
    RETURN;
END;
GO

-- Usage
SELECT * FROM dbo.fn_GetEmployeeHierarchy(1)
ORDER BY Level, FullName;
```

### Monthly Attendance Summary
```sql
CREATE FUNCTION dbo.fn_MonthlyAttendance(@Year INT, @Month INT)
RETURNS @Report TABLE (
    EmployeeID    INT,
    EmployeeName  VARCHAR(100),
    DaysPresent   INT,
    DaysAbsent    INT,
    DaysLeave     INT,
    AttendancePct DECIMAL(5,2)
)
AS
BEGIN
    DECLARE @DaysInMonth INT = DAY(EOMONTH(DATEFROMPARTS(@Year, @Month, 1)));
    DECLARE @WorkingDays INT;
    
    -- Calculate working days (excluding weekends)
    ;WITH Dates AS (
        SELECT DATEFROMPARTS(@Year, @Month, 1) AS dt
        UNION ALL
        SELECT DATEADD(DAY, 1, dt) FROM Dates
        WHERE dt < EOMONTH(DATEFROMPARTS(@Year, @Month, 1))
    )
    SELECT @WorkingDays = COUNT(*)
    FROM Dates
    WHERE DATEPART(WEEKDAY, dt) NOT IN (1, 7); -- Exclude Sun/Sat
    
    INSERT INTO @Report
    SELECT 
        e.EmployeeID,
        e.FirstName + ' ' + e.LastName,
        COUNT(CASE WHEN a.Status = 'P' THEN 1 END),
        COUNT(CASE WHEN a.Status = 'A' THEN 1 END),
        COUNT(CASE WHEN a.Status = 'L' THEN 1 END),
        CAST(COUNT(CASE WHEN a.Status = 'P' THEN 1 END) * 100.0 / @WorkingDays AS DECIMAL(5,2))
    FROM Employees e
    LEFT JOIN Attendance a ON e.EmployeeID = a.EmployeeID
        AND YEAR(a.AttendanceDate) = @Year
        AND MONTH(a.AttendanceDate) = @Month
    GROUP BY e.EmployeeID, e.FirstName, e.LastName;
    
    RETURN;
END;
GO
```

---

## 🔹 4. Deterministic vs Non-Deterministic Functions

| Deterministic | Non-Deterministic |
|--------------|-------------------|
| Same input → Same output always | Same input → Different output possible |
| Can be used in indexed views | Cannot be used in indexed views |
| Can be used in computed columns with indexes | Cannot be indexed |
| `ABS()`, `UPPER()`, `LEN()` | `GETDATE()`, `NEWID()`, `RAND()` |

```sql
-- Check if a function is deterministic
SELECT OBJECTPROPERTY(OBJECT_ID('dbo.fn_AddNumbers'), 'IsDeterministic') AS IsDeterministic;
-- Returns 1 if deterministic, 0 if not
```

### Making Functions Schema-Bound (Required for Indexing)
```sql
CREATE FUNCTION dbo.fn_GetFullName(@FirstName VARCHAR(50), @LastName VARCHAR(50))
RETURNS VARCHAR(101)
WITH SCHEMABINDING  -- Prevents dropping/modifying underlying objects
AS
BEGIN
    RETURN @FirstName + ' ' + @LastName;
END;
GO

-- Now can be used in a persisted computed column
ALTER TABLE Employees
ADD FullName AS dbo.fn_GetFullName(FirstName, LastName) PERSISTED;
```

---

## 🔹 5. ALTER and DROP Functions

```sql
-- Modify an existing function
ALTER FUNCTION dbo.fn_AddNumbers(@A INT, @B INT)
RETURNS BIGINT  -- Changed return type
AS
BEGIN
    RETURN CAST(@A AS BIGINT) + CAST(@B AS BIGINT);
END;
GO

-- Drop a function
DROP FUNCTION IF EXISTS dbo.fn_AddNumbers;

-- Check if function exists before creating
IF OBJECT_ID('dbo.fn_AddNumbers', 'FN') IS NOT NULL
    DROP FUNCTION dbo.fn_AddNumbers;
GO

-- CREATE OR ALTER (SQL Server 2016 SP1+)
CREATE OR ALTER FUNCTION dbo.fn_AddNumbers(@A INT, @B INT)
RETURNS INT
AS
BEGIN
    RETURN @A + @B;
END;
GO
```

---

## 🔹 6. System Catalog Views for Functions

```sql
-- List all user-defined functions
SELECT 
    SCHEMA_NAME(schema_id) AS SchemaName,
    name AS FunctionName,
    type_desc AS FunctionType,
    create_date,
    modify_date
FROM sys.objects
WHERE type IN ('FN', 'IF', 'TF')  -- FN=Scalar, IF=Inline TVF, TF=Multi-statement TVF
ORDER BY type_desc, name;

-- View function definition
SELECT definition 
FROM sys.sql_modules 
WHERE object_id = OBJECT_ID('dbo.fn_AddNumbers');

-- Or use
EXEC sp_helptext 'dbo.fn_AddNumbers';
```

---

## 🔹 7. Function Type Comparison Summary

| Feature | Scalar | Inline TVF | Multi-Statement TVF |
|---------|--------|------------|-------------------|
| Returns | Single value | Table (1 SELECT) | Table (@variable) |
| Performance | ❌ Slowest | ✅ Best | ⚠️ Medium |
| Optimizer inlines it | Only in 2019+ | ✅ Always | ❌ Never |
| Use in WHERE | ✅ Yes | ❌ No (use CROSS APPLY) | ❌ No |
| Use in JOIN | ❌ No | ✅ Yes | ✅ Yes |
| Multiple statements | ✅ Yes | ❌ No | ✅ Yes |
| Can have side effects | ❌ No | ❌ No | ❌ No |
| Schema binding | ✅ Optional | ✅ Optional | ✅ Optional |

> [!tip] Best Practice
> **Always prefer Inline Table-Valued Functions** over other types when possible. They are the only type that the query optimizer can truly inline and optimize.

---

## 🏷️ Tags
#sql #functions #udf #scalar #tvf #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[03 - Input and Output]] | **Next →** [[05 - Stored Procedures]]
