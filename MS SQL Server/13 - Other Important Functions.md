# 🧰 Other Important Functions in MS SQL Server

> **Navigation:** [[00 - Index]] → Other Important Functions
> **Related:** [[09 - Date Functions]] | [[10 - String Functions]] | [[04 - User Defined Functions]]

---

## 📌 Overview

This note covers essential built-in functions not fully covered in the dedicated [[09 - Date Functions|Date]], [[10 - String Functions|String]], or [[11 - Window Functions|Window Function]] notes. These are the functions you'll use **daily** in real-world T-SQL.

---

## 🔹 1. Type Conversion Functions

### CAST
Standard SQL conversion function.

```sql
-- CAST(expression AS data_type)
SELECT 
    CAST(42 AS VARCHAR(10))           AS IntToStr,       -- '42'
    CAST('123' AS INT)                AS StrToInt,       -- 123
    CAST(3.14159 AS DECIMAL(5,2))     AS ToDecimal,      -- 3.14
    CAST('2026-06-12' AS DATE)        AS ToDate,         -- 2026-06-12
    CAST(1 AS BIT)                    AS ToBit,          -- 1
    CAST(GETDATE() AS DATE)           AS DateOnly,       -- 2026-06-12 (strips time)
    CAST(GETDATE() AS TIME)           AS TimeOnly,       -- 14:30:45.1234567
    CAST('12.5' AS FLOAT)             AS ToFloat,        -- 12.5
    CAST(65 AS CHAR(1))               AS ToChar;         -- does NOT give 'A' (not like CHAR())

-- CAST in calculations
SELECT 
    CAST(SUM(Salary) AS DECIMAL(18,2)) AS TotalSalary,
    CAST(AVG(Salary * 1.0) AS DECIMAL(10,2)) AS AvgSalary  -- *1.0 prevents integer division
FROM Employees;
```

### CONVERT
SQL Server-specific, supports **style codes** for formatted output.

```sql
-- CONVERT(data_type, expression [, style])
SELECT 
    CONVERT(VARCHAR(10), 42)                    AS IntToStr,     -- '42'
    CONVERT(INT, '123')                         AS StrToInt,     -- 123
    CONVERT(VARCHAR(20), GETDATE(), 103)        AS DateDDMMYYYY, -- 12/06/2026
    CONVERT(VARCHAR(20), GETDATE(), 120)        AS DateISO,      -- 2026-06-12 14:30:45
    CONVERT(VARCHAR(20), GETDATE(), 108)        AS TimeOnly,     -- 14:30:45
    CONVERT(VARBINARY(8), 'Hello')              AS ToBinary,     -- 0x48656C6C6F
    CONVERT(VARCHAR(10), 0x48656C6C6F)          AS FromBinary;   -- Hello

-- Money formatting
SELECT 
    CONVERT(VARCHAR(20), CAST(1234567.89 AS MONEY), 1) AS MoneyFormatted;
    -- 1,234,567.89
```

> See [[09 - Date Functions#CONVERT with Style Codes]] for all date style codes.

### CAST vs CONVERT

| Feature | CAST | CONVERT |
|---------|------|---------|
| SQL Standard | ✅ ANSI SQL | ❌ SQL Server only |
| Portability | ✅ Works everywhere | ❌ SQL Server specific |
| Style codes | ❌ No | ✅ Yes (formatting) |
| Syntax | `CAST(x AS type)` | `CONVERT(type, x [, style])` |
| Recommendation | Use for basic conversion | Use when formatting needed |

### TRY_CAST and TRY_CONVERT (Safe Conversion)

Returns `NULL` instead of throwing an error on invalid conversion.

```sql
-- TRY_CAST: returns NULL on failure
SELECT 
    TRY_CAST('123' AS INT)            AS Valid1,     -- 123
    TRY_CAST('abc' AS INT)            AS Invalid1,   -- NULL (no error!)
    TRY_CAST('2026-06-12' AS DATE)    AS Valid2,     -- 2026-06-12
    TRY_CAST('not-a-date' AS DATE)    AS Invalid2,   -- NULL
    TRY_CAST('99999999999' AS INT)    AS Overflow;   -- NULL (overflow)

-- TRY_CONVERT: same but with style codes
SELECT 
    TRY_CONVERT(DATE, '12/06/2026', 103)    AS ValidDate,    -- 2026-06-12
    TRY_CONVERT(DATE, '31/13/2026', 103)    AS InvalidDate;  -- NULL
```

### Practical: Clean Data Import
```sql
-- Import from staging table with messy data
INSERT INTO Employees (FirstName, Age, Salary, HireDate)
SELECT 
    FirstName,
    TRY_CAST(AgeText AS INT),                    -- NULL if non-numeric
    ISNULL(TRY_CAST(SalaryText AS DECIMAL(10,2)), 0),  -- 0 if invalid
    ISNULL(TRY_CONVERT(DATE, HireDateText, 103), GETDATE())  -- Today if invalid
FROM StagingEmployees
WHERE TRY_CAST(AgeText AS INT) IS NOT NULL;  -- Skip rows with invalid age
```

### PARSE and TRY_PARSE (Culture-Aware)
```sql
-- PARSE: culture-aware conversion (slower than CAST/CONVERT)
SELECT 
    PARSE('12 June 2026' AS DATE USING 'en-US')           AS Date1,
    PARSE('12. Juni 2026' AS DATE USING 'de-DE')           AS Date2,
    PARSE('$1,234.56' AS MONEY USING 'en-US')              AS Money1,
    PARSE('1.234,56 €' AS MONEY USING 'de-DE')             AS Money2;

-- TRY_PARSE: returns NULL on failure
SELECT 
    TRY_PARSE('not a date' AS DATE USING 'en-US') AS SafeDate;  -- NULL
```

> [!warning]
> `PARSE` and `TRY_PARSE` use .NET CLR and are **10-100x slower** than CAST/CONVERT. Use only when culture-specific parsing is required.

---

## 🔹 2. NULL Handling Functions

### ISNULL
Replaces NULL with a specified value. **SQL Server specific.**

```sql
SELECT 
    ISNULL(NULL, 'Default')           AS Result1,    -- Default
    ISNULL('Hello', 'Default')        AS Result2,    -- Hello
    ISNULL(NULL, 0)                   AS Result3;    -- 0

-- Practical
SELECT 
    FirstName,
    ISNULL(MiddleName, '') AS MiddleName,
    ISNULL(Phone, 'Not provided') AS Phone,
    ISNULL(Salary, 0) AS Salary
FROM Employees;
```

### COALESCE
Returns the **first non-NULL** value from a list. **ANSI SQL standard.**

```sql
SELECT 
    COALESCE(NULL, NULL, 'Third')          AS Result1,  -- Third
    COALESCE(NULL, 'Second', 'Third')      AS Result2,  -- Second
    COALESCE('First', 'Second', 'Third')   AS Result3;  -- First

-- Practical: fallback chain
SELECT 
    COALESCE(MobilePhone, HomePhone, OfficePhone, 'No phone') AS ContactNumber,
    COALESCE(NickName, FirstName) AS DisplayName,
    COALESCE(PreferredEmail, WorkEmail, PersonalEmail) AS BestEmail
FROM Employees;
```

### ISNULL vs COALESCE

| Feature | ISNULL | COALESCE |
|---------|--------|----------|
| SQL Standard | ❌ SQL Server only | ✅ ANSI SQL |
| Arguments | Exactly 2 | 2 or more |
| Return type | Type of first argument | Highest precedence type |
| Evaluated | Once | Each argument evaluated |
| Performance | Slightly faster | Slightly slower |

```sql
-- Type difference
SELECT ISNULL(NULL, 1.0);    -- Returns FLOAT (type of replacement)
SELECT COALESCE(NULL, 1.0);  -- Returns NUMERIC (highest precedence)

-- COALESCE can have many fallbacks
SELECT COALESCE(Col1, Col2, Col3, Col4, Col5, 'default');
```

### NULLIF
Returns NULL if two expressions are equal; otherwise returns the first expression.

```sql
SELECT 
    NULLIF(10, 10)    AS Result1,  -- NULL (they're equal)
    NULLIF(10, 20)    AS Result2,  -- 10 (they're different)
    NULLIF('', '')    AS Result3;  -- NULL

-- Practical: prevent division by zero
DECLARE @Divisor INT = 0;
SELECT 100.0 / NULLIF(@Divisor, 0) AS SafeDivision;  -- NULL instead of error!

-- Replace empty string with NULL
SELECT NULLIF(LTRIM(RTRIM(Address)), '') AS CleanAddress
FROM Employees;
-- Empty/whitespace-only addresses become NULL
```

### IIF (Inline IF — SQL Server 2012+)
```sql
-- IIF(condition, true_value, false_value)
SELECT 
    FirstName,
    Salary,
    IIF(Salary >= 80000, 'Senior', 'Junior') AS Level,
    IIF(IsActive = 1, 'Active', 'Inactive') AS Status,
    IIF(Gender = 'M', 'Male', IIF(Gender = 'F', 'Female', 'Unknown')) AS Gender
FROM Employees;
```

### CHOOSE (SQL Server 2012+)
```sql
-- CHOOSE(index, val1, val2, val3, ...)
-- Returns the value at the specified 1-based index
SELECT 
    CHOOSE(3, 'Apple', 'Banana', 'Cherry', 'Date')  AS Fruit,  -- Cherry
    CHOOSE(MONTH(GETDATE()), 
        'Jan','Feb','Mar','Apr','May','Jun',
        'Jul','Aug','Sep','Oct','Nov','Dec') AS MonthAbbr,  -- Jun
    CHOOSE(DATEPART(WEEKDAY, GETDATE()),
        'Sun','Mon','Tue','Wed','Thu','Fri','Sat') AS DayAbbr;
```

---

## 🔹 3. Mathematical Functions

```sql
SELECT 
    -- Rounding
    ROUND(3.14159, 2)          AS Rounded,       -- 3.14
    ROUND(3.145, 2)            AS RoundedUp,     -- 3.15 (banker's rounding)
    ROUND(3.14159, 2, 1)       AS Truncated,     -- 3.14 (3rd arg=1 truncates)
    CEILING(3.2)               AS CeilingVal,    -- 4 (rounds UP to integer)
    FLOOR(3.8)                 AS FloorVal,      -- 3 (rounds DOWN to integer)
    
    -- Absolute / Sign
    ABS(-42)                   AS AbsVal,        -- 42
    ABS(42)                    AS AbsVal2,       -- 42
    SIGN(-42)                  AS SignNeg,       -- -1
    SIGN(0)                    AS SignZero,      -- 0
    SIGN(42)                   AS SignPos,       -- 1
    
    -- Power / Roots
    POWER(2, 10)               AS PowerVal,      -- 1024
    SQRT(144)                  AS SqrtVal,       -- 12
    SQUARE(7)                  AS SquareVal,     -- 49
    EXP(1)                     AS Euler,         -- 2.71828...
    LOG(100)                   AS NatLog,        -- 4.60517... (natural log)
    LOG10(100)                 AS Log10Val,      -- 2
    LOG(8, 2)                  AS Log2Val,       -- 3 (log base 2 of 8)
    
    -- Random
    RAND()                     AS RandomFloat,   -- 0.0 to 1.0
    CAST(RAND() * 100 AS INT)  AS Random0to100,
    ABS(CHECKSUM(NEWID())) % 100 AS RandomPerRow; -- Better for per-row random
```

### Practical Math Examples
```sql
-- Round salary to nearest thousand
SELECT Salary, ROUND(Salary, -3) AS RoundedSalary FROM Employees;
-- 47500 → 48000, 52300 → 52000

-- Calculate percentage with proper rounding
SELECT 
    DepartmentID,
    COUNT(*) AS EmpCount,
    CAST(ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 1) AS DECIMAL(5,1)) AS Percentage
FROM Employees
GROUP BY DepartmentID;

-- Generate random sample (10% of table)
SELECT * FROM Employees
WHERE ABS(CHECKSUM(NEWID())) % 10 = 0;  -- ~10% random sample
```

---

## 🔹 4. CASE Expression

The most versatile conditional expression in T-SQL.

### Simple CASE
```sql
SELECT 
    FirstName,
    DepartmentID,
    CASE DepartmentID
        WHEN 1 THEN 'HR'
        WHEN 2 THEN 'Finance'
        WHEN 3 THEN 'Marketing'
        WHEN 5 THEN 'IT'
        ELSE 'Other'
    END AS DeptName
FROM Employees;
```

### Searched CASE (More Flexible)
```sql
SELECT 
    FirstName,
    Salary,
    CASE 
        WHEN Salary >= 100000 THEN 'Executive'
        WHEN Salary >= 75000  THEN 'Senior'
        WHEN Salary >= 50000  THEN 'Mid-Level'
        WHEN Salary >= 30000  THEN 'Junior'
        ELSE 'Entry-Level'
    END AS SalaryBand,
    
    CASE 
        WHEN DATEDIFF(YEAR, HireDate, GETDATE()) >= 10 THEN 'Veteran'
        WHEN DATEDIFF(YEAR, HireDate, GETDATE()) >= 5  THEN 'Experienced'
        WHEN DATEDIFF(YEAR, HireDate, GETDATE()) >= 1  THEN 'Regular'
        ELSE 'New Hire'
    END AS Tenure
FROM Employees;
```

### CASE in ORDER BY
```sql
-- Custom sort order
SELECT * FROM Employees
ORDER BY 
    CASE Status
        WHEN 'Active' THEN 1
        WHEN 'On Leave' THEN 2
        WHEN 'Suspended' THEN 3
        WHEN 'Terminated' THEN 4
    END;
```

### CASE in Aggregation (Pivot-Style)
```sql
SELECT 
    DepartmentID,
    COUNT(*) AS TotalEmployees,
    SUM(CASE WHEN Gender = 'M' THEN 1 ELSE 0 END) AS Males,
    SUM(CASE WHEN Gender = 'F' THEN 1 ELSE 0 END) AS Females,
    SUM(CASE WHEN IsActive = 1 THEN 1 ELSE 0 END) AS Active,
    SUM(CASE WHEN IsActive = 0 THEN 1 ELSE 0 END) AS Inactive,
    AVG(CASE WHEN IsActive = 1 THEN Salary END) AS AvgActiveSalary
FROM Employees
GROUP BY DepartmentID;
```

### CASE with UPDATE
```sql
UPDATE Employees
SET SalaryBand = CASE 
    WHEN Salary >= 100000 THEN 'A'
    WHEN Salary >= 50000  THEN 'B'
    ELSE 'C'
END;
```

---

## 🔹 5. Aggregate Functions

```sql
SELECT 
    COUNT(*)                  AS TotalRows,        -- All rows (including NULLs)
    COUNT(ManagerID)          AS WithManager,       -- Non-NULL values only
    COUNT(DISTINCT DeptID)    AS UniqueDepts,       -- Distinct non-NULL values
    SUM(Salary)               AS TotalSalary,
    AVG(Salary)               AS AvgSalary,        -- Ignores NULLs
    AVG(CAST(Salary AS FLOAT)) AS AvgFloat,        -- Prevent integer truncation
    MIN(Salary)               AS MinSalary,
    MAX(Salary)               AS MaxSalary,
    MIN(HireDate)             AS EarliestHire,
    MAX(HireDate)             AS LatestHire,
    STDEV(Salary)             AS StdDevSalary,     -- Standard deviation
    VAR(Salary)               AS VarianceSalary,   -- Variance
    STRING_AGG(FirstName, ', ') AS NameList         -- Concatenate (SQL 2017+)
FROM Employees
WHERE IsActive = 1;
```

### GROUPING SETS, ROLLUP, CUBE
```sql
-- ROLLUP: hierarchical subtotals
SELECT 
    COALESCE(DeptName, '*** GRAND TOTAL ***') AS Department,
    COALESCE(City, '** Dept Total **') AS City,
    COUNT(*) AS EmpCount,
    SUM(Salary) AS TotalSalary
FROM Employees e
JOIN Departments d ON e.DepartmentID = d.DeptID
GROUP BY ROLLUP(DeptName, City);

-- CUBE: all possible combinations
SELECT 
    DeptName, City, 
    COUNT(*) AS EmpCount
FROM Employees e
JOIN Departments d ON e.DepartmentID = d.DeptID
GROUP BY CUBE(DeptName, City);

-- GROUPING SETS: specific combinations
SELECT 
    DeptName, City, YEAR(HireDate) AS HireYear,
    COUNT(*) AS EmpCount
FROM Employees e
JOIN Departments d ON e.DepartmentID = d.DeptID
GROUP BY GROUPING SETS (
    (DeptName, City),        -- By dept and city
    (DeptName),              -- By dept only
    (YEAR(HireDate)),        -- By year only
    ()                       -- Grand total
);
```

---

## 🔹 6. Logical and Comparison Functions

### GREATEST and LEAST (SQL Server 2022+)
```sql
SELECT 
    GREATEST(10, 20, 30, 5)    AS MaxVal,   -- 30
    LEAST(10, 20, 30, 5)       AS MinVal,   -- 5
    GREATEST(Salary, 50000)    AS AtLeast50K,
    LEAST(Salary, 100000)      AS CappedAt100K
FROM Employees;

-- Pre-2022 alternative using CASE
SELECT 
    CASE WHEN Col1 > Col2 THEN Col1 ELSE Col2 END AS GreaterVal;
```

### Comparison Operators
```sql
SELECT 
    -- IN: match any in list
    * FROM Employees WHERE DepartmentID IN (1, 3, 5),
    
    -- BETWEEN: inclusive range
    * FROM Employees WHERE Salary BETWEEN 40000 AND 80000,
    
    -- LIKE: pattern matching
    * FROM Employees WHERE LastName LIKE 'K%',     -- Starts with K
    * FROM Employees WHERE Email LIKE '%@gmail.%', -- Gmail addresses
    * FROM Employees WHERE Phone LIKE '03[0-9][0-9]%', -- Pakistani mobile
    
    -- EXISTS: subquery check
    * FROM Departments d 
    WHERE EXISTS (SELECT 1 FROM Employees e WHERE e.DepartmentID = d.DeptID),
    
    -- ALL / ANY / SOME
    * FROM Employees WHERE Salary > ALL (SELECT Salary FROM Employees WHERE DeptID = 3),
    * FROM Employees WHERE Salary > ANY (SELECT Salary FROM Employees WHERE DeptID = 3);
```

---

## 🔹 7. System and Metadata Functions

### Identity and Scope
```sql
SELECT 
    @@IDENTITY           AS LastIdentity,        -- Last identity (any scope)
    SCOPE_IDENTITY()     AS ScopeIdentity,       -- Last identity (current scope) ✅
    IDENT_CURRENT('Employees') AS TableIdentity;  -- Last identity for specific table
```

### Session and Connection
```sql
SELECT 
    @@SPID               AS SessionID,
    @@SERVERNAME          AS ServerName,
    @@SERVICENAME         AS ServiceName,       -- MSSQLSERVER (default instance)
    DB_NAME()            AS CurrentDatabase,
    SCHEMA_NAME()        AS CurrentSchema,
    SUSER_SNAME()        AS LoginName,          -- SQL login name
    USER_NAME()          AS DatabaseUser,       -- Database user name
    ORIGINAL_LOGIN()     AS OriginalLogin,      -- Login before EXECUTE AS
    HOST_NAME()          AS ClientHostName,
    APP_NAME()           AS ApplicationName,
    CONNECTIONPROPERTY('net_transport') AS Protocol,  -- TCP, Named Pipe, etc.
    CONNECTIONPROPERTY('client_net_address') AS ClientIP;
```

### Object Metadata
```sql
-- Check if object exists
SELECT OBJECT_ID('Employees', 'U')        AS TableID;      -- NULL if not exists
SELECT OBJECT_ID('usp_GetEmployees', 'P') AS ProcID;
SELECT OBJECT_NAME(OBJECT_ID('Employees')) AS ObjName;

-- Get object type
SELECT OBJECTPROPERTY(OBJECT_ID('Employees'), 'IsTable') AS IsTable;       -- 1
SELECT OBJECTPROPERTY(OBJECT_ID('Employees'), 'TableHasIdentity') AS HasIdentity;

-- Column info
SELECT 
    COL_NAME(OBJECT_ID('Employees'), 1) AS FirstColumn,
    COL_LENGTH('Employees', 'FirstName') AS ColLength,
    COLUMNPROPERTY(OBJECT_ID('Employees'), 'EmployeeID', 'IsIdentity') AS IsIdentity;

-- Type info
SELECT TYPE_NAME(56) AS TypeName;  -- int
SELECT TYPE_ID('varchar') AS TypeID;  -- 167
```

### Database Info
```sql
SELECT 
    DB_ID()              AS CurrentDBID,
    DB_NAME()            AS CurrentDBName,
    DB_ID('master')      AS MasterDBID,
    DB_NAME(1)           AS DBName1,
    DATABASEPROPERTYEX(DB_NAME(), 'Collation') AS Collation,
    DATABASEPROPERTYEX(DB_NAME(), 'Recovery') AS RecoveryModel,
    DATABASEPROPERTYEX(DB_NAME(), 'Status') AS DBStatus,
    SERVERPROPERTY('Edition') AS Edition,
    SERVERPROPERTY('ProductVersion') AS Version,
    SERVERPROPERTY('ProductLevel') AS ServicePack,
    SERVERPROPERTY('EngineEdition') AS EngineEdition;
```

---

## 🔹 8. JSON Functions (SQL Server 2016+)

```sql
-- Create JSON
DECLARE @json NVARCHAR(MAX) = (
    SELECT EmployeeID, FirstName, LastName, Salary
    FROM Employees
    WHERE DepartmentID = 5
    FOR JSON PATH, ROOT('employees')
);
PRINT @json;
-- {"employees":[{"EmployeeID":1,"FirstName":"Ali","LastName":"Khan","Salary":50000.00},...]}

-- Read JSON values
DECLARE @data NVARCHAR(MAX) = '{"name":"Ali","age":30,"city":"Lahore"}';

SELECT 
    JSON_VALUE(@data, '$.name') AS Name,          -- Ali
    JSON_VALUE(@data, '$.age') AS Age,             -- 30
    JSON_QUERY(@data, '$') AS FullObject,           -- entire JSON object
    ISJSON(@data) AS IsValid;                       -- 1

-- Parse JSON array into rows
DECLARE @arr NVARCHAR(MAX) = '[{"id":1,"name":"Ali"},{"id":2,"name":"Sara"}]';

SELECT * FROM OPENJSON(@arr)
WITH (
    id   INT '$.id',
    name VARCHAR(50) '$.name'
);

-- Modify JSON
SELECT 
    JSON_MODIFY(@data, '$.age', 31) AS Updated,                    -- age → 31
    JSON_MODIFY(@data, '$.email', 'ali@test.com') AS WithEmail;    -- adds email
```

---

## 🔹 9. XML Functions

```sql
-- Create XML
DECLARE @xml XML = (
    SELECT EmployeeID AS [@id], FirstName, LastName, Salary
    FROM Employees
    WHERE DepartmentID = 5
    FOR XML PATH('employee'), ROOT('employees')
);

-- Read XML values
DECLARE @data XML = '<employee id="1"><name>Ali</name><salary>50000</salary></employee>';

SELECT 
    @data.value('(/employee/@id)[1]', 'INT') AS EmpID,
    @data.value('(/employee/name)[1]', 'VARCHAR(50)') AS Name,
    @data.value('(/employee/salary)[1]', 'DECIMAL(10,2)') AS Salary,
    @data.exist('(/employee/name)') AS HasName;  -- 1

-- Query XML with XQuery
SELECT @data.query('/employee/name') AS NameNode;
-- <name>Ali</name>
```

---

## 🔹 10. Date Shorthand Functions

Some quick date functions not fully covered in [[09 - Date Functions]]:

```sql
-- YEAR, MONTH, DAY — shorthand for DATEPART
SELECT 
    YEAR(GETDATE())    AS CurrentYear,     -- 2026
    MONTH(GETDATE())   AS CurrentMonth,    -- 6
    DAY(GETDATE())     AS CurrentDay;      -- 12

-- DATEPART with WEEKDAY
SELECT 
    DATEPART(WEEKDAY, GETDATE())   AS WeekdayNum,    -- 6 (depends on SET DATEFIRST)
    DATENAME(WEEKDAY, GETDATE())   AS WeekdayName;   -- Friday

-- SET DATEFIRST controls which day is "1"
SET DATEFIRST 1;  -- Monday = 1 (ISO standard)
SELECT DATEPART(WEEKDAY, '2026-06-12');  -- 5 (Friday)

SET DATEFIRST 7;  -- Sunday = 1 (US standard / default)
SELECT DATEPART(WEEKDAY, '2026-06-12');  -- 6 (Friday)
```

### Quick Date Recipes
```sql
-- Is today a weekend?
SELECT IIF(DATEPART(WEEKDAY, GETDATE()) IN (1, 7), 'Weekend', 'Weekday') AS DayType;

-- Days until end of month
SELECT DATEDIFF(DAY, GETDATE(), EOMONTH(GETDATE())) AS DaysRemaining;

-- Is leap year?
SELECT IIF(DAY(EOMONTH(DATEFROMPARTS(YEAR(GETDATE()), 2, 1))) = 29, 'Leap Year', 'Not Leap Year');

-- Quarter name
SELECT CONCAT('Q', DATEPART(QUARTER, GETDATE()), ' ', YEAR(GETDATE())) AS Quarter;
-- Q2 2026

-- Next business day (skip weekends)
DECLARE @Date DATE = '2026-06-12';  -- Friday
SELECT DATEADD(DAY, 
    CASE DATEPART(WEEKDAY, @Date)
        WHEN 6 THEN 3  -- Friday → Monday
        WHEN 7 THEN 2  -- Saturday → Monday
        ELSE 1          -- Weekday → next day
    END, @Date) AS NextBusinessDay;
```

---

## 🔹 11. Ranking and Sequence Functions

### NEWID and NEWSEQUENTIALID
```sql
-- NEWID: random GUID
SELECT NEWID() AS RandomGUID;
-- 3F2504E0-4F89-41D3-9A0C-0305E82C3301

-- Random ordering
SELECT * FROM Employees ORDER BY NEWID();  -- Random shuffle

-- NEWSEQUENTIALID: sequential GUID (only in DEFAULT constraint)
CREATE TABLE Sessions (
    SessionID UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID() PRIMARY KEY,
    UserName VARCHAR(50)
);
```

### IDENTITY and SEQUENCE

```sql
-- IDENTITY: auto-increment on table
CREATE TABLE Orders (
    OrderID INT IDENTITY(1,1) PRIMARY KEY,  -- Start at 1, increment by 1
    OrderDate DATE
);

-- Check current identity value
SELECT IDENT_CURRENT('Orders') AS CurrentIdentity;

-- Reseed identity
DBCC CHECKIDENT('Orders', RESEED, 1000);
-- Next insert will be 1001

-- SEQUENCE object (more flexible, can be shared across tables)
CREATE SEQUENCE dbo.InvoiceNumberSeq
    AS INT
    START WITH 10001
    INCREMENT BY 1
    MINVALUE 10001
    MAXVALUE 99999
    CYCLE;  -- Restart at MINVALUE when MAX is reached

-- Use the sequence
SELECT NEXT VALUE FOR dbo.InvoiceNumberSeq AS NextInvoiceNum;  -- 10001
SELECT NEXT VALUE FOR dbo.InvoiceNumberSeq AS NextInvoiceNum;  -- 10002

-- Use in INSERT
INSERT INTO Invoices (InvoiceNo, Amount)
VALUES (NEXT VALUE FOR dbo.InvoiceNumberSeq, 5000);

-- Use as DEFAULT
ALTER TABLE Invoices
ADD CONSTRAINT DF_InvoiceNo DEFAULT (NEXT VALUE FOR dbo.InvoiceNumberSeq) FOR InvoiceNo;
```

---

## 🔹 12. Error Information Functions

Used inside `CATCH` blocks. See [[03 - Input and Output#TRY...CATCH Error Handling]].

```sql
BEGIN TRY
    SELECT 1/0;  -- Division by zero
END TRY
BEGIN CATCH
    SELECT 
        ERROR_NUMBER()    AS ErrorNumber,     -- 8134
        ERROR_MESSAGE()   AS ErrorMessage,    -- Divide by zero error encountered.
        ERROR_SEVERITY()  AS ErrorSeverity,   -- 16
        ERROR_STATE()     AS ErrorState,      -- 1
        ERROR_LINE()      AS ErrorLine,       -- 2
        ERROR_PROCEDURE() AS ErrorProcedure;  -- NULL (ad hoc) or procedure name
END CATCH;
```

---

## 🔹 13. Security Functions

```sql
SELECT 
    SUSER_SNAME()                AS LoginName,
    SUSER_ID()                   AS LoginID,
    USER_NAME()                  AS DBUserName,
    USER_ID()                    AS DBUserID,
    IS_MEMBER('db_owner')        AS IsDBOwner,         -- 1 or 0
    IS_SRVROLEMEMBER('sysadmin') AS IsSysAdmin,        -- 1 or 0
    IS_ROLEMEMBER('db_datareader') AS IsDataReader,     -- 1 or 0
    HAS_PERMS_BY_NAME('Employees', 'OBJECT', 'SELECT') AS CanSelect,
    HAS_PERMS_BY_NAME('Employees', 'OBJECT', 'INSERT') AS CanInsert,
    ORIGINAL_LOGIN()             AS OriginalLogin,
    SYSTEM_USER                  AS SystemUser,
    SESSION_USER                 AS SessionUser,
    CURRENT_USER                 AS CurrentUser;
```

---

## 🔹 14. Useful System Stored Procedures & DMVs

### Common DMVs (Dynamic Management Views)
```sql
-- Currently running queries
SELECT 
    r.session_id, r.status, r.command, r.cpu_time, r.total_elapsed_time,
    t.text AS QueryText
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id > 50;  -- Skip system sessions

-- Top queries by CPU
SELECT TOP 10
    qs.total_worker_time / qs.execution_count AS AvgCPU,
    qs.execution_count,
    SUBSTRING(qt.text, qs.statement_start_offset/2 + 1, 
        (CASE WHEN qs.statement_end_offset = -1 THEN LEN(CONVERT(NVARCHAR(MAX), qt.text))
              ELSE qs.statement_end_offset/2 END - qs.statement_start_offset/2) + 1) AS QueryText
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
ORDER BY AvgCPU DESC;

-- Table sizes
SELECT 
    t.name AS TableName,
    p.rows AS RowCount,
    SUM(a.total_pages) * 8 / 1024 AS TotalSpaceMB,
    SUM(a.used_pages) * 8 / 1024 AS UsedSpaceMB
FROM sys.tables t
INNER JOIN sys.indexes i ON t.object_id = i.object_id
INNER JOIN sys.partitions p ON i.object_id = p.object_id AND i.index_id = p.index_id
INNER JOIN sys.allocation_units a ON p.partition_id = a.container_id
WHERE i.index_id <= 1
GROUP BY t.name, p.rows
ORDER BY SUM(a.total_pages) DESC;

-- Index usage
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    i.name AS IndexName,
    s.user_seeks, s.user_scans, s.user_lookups, s.user_updates,
    s.last_user_seek, s.last_user_scan
FROM sys.dm_db_index_usage_stats s
INNER JOIN sys.indexes i ON s.object_id = i.object_id AND s.index_id = i.index_id
WHERE s.database_id = DB_ID()
ORDER BY s.user_seeks + s.user_scans DESC;
```

---

## 🔹 15. Quick Reference — Function Categories

| Category | Functions |
|----------|-----------|
| **Conversion** | `CAST`, `CONVERT`, `TRY_CAST`, `TRY_CONVERT`, `PARSE`, `TRY_PARSE` |
| **NULL Handling** | `ISNULL`, `COALESCE`, `NULLIF`, `IIF`, `CHOOSE` |
| **Math** | `ROUND`, `CEILING`, `FLOOR`, `ABS`, `SIGN`, `POWER`, `SQRT`, `RAND`, `LOG` |
| **Aggregate** | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `STDEV`, `VAR`, `STRING_AGG` |
| **System** | `@@IDENTITY`, `SCOPE_IDENTITY()`, `@@ROWCOUNT`, `@@ERROR`, `NEWID()` |
| **Security** | `SUSER_SNAME()`, `USER_NAME()`, `IS_MEMBER()`, `HAS_PERMS_BY_NAME()` |
| **Metadata** | `OBJECT_ID()`, `OBJECT_NAME()`, `DB_NAME()`, `COL_NAME()`, `TYPE_NAME()` |
| **JSON** | `JSON_VALUE`, `JSON_QUERY`, `JSON_MODIFY`, `ISJSON`, `OPENJSON` |
| **XML** | `.value()`, `.query()`, `.exist()`, `.modify()`, `FOR XML` |
| **Error** | `ERROR_NUMBER()`, `ERROR_MESSAGE()`, `ERROR_SEVERITY()`, `ERROR_LINE()` |

---

## 🏷️ Tags
#sql #functions #cast #convert #coalesce #isnull #math #json #xml #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[09 - Date Functions]] | [[10 - String Functions]] | [[04 - User Defined Functions]]
