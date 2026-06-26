# 📦 Variables in MS SQL Server

> **Navigation:** [[00 - Index]] → Variables
> **Previous:** [[01 - Print Statement]] | **Next:** [[03 - Input and Output]]

---

## 📌 What Are Variables?

Variables in T-SQL are **named memory locations** that store data temporarily during the execution of a batch, script, [[05 - Stored Procedures|stored procedure]], or [[04 - User Defined Functions|function]]. They exist only for the **duration of the batch** in which they are declared.

---

## 🔹 1. Local Variables (`@`)

Local variables are prefixed with a single `@` symbol and are scoped to the **current batch, procedure, or function**.

### Declaration Syntax
```sql
-- Single variable
DECLARE @VariableName DataType;

-- With initialization (SQL Server 2008+)
DECLARE @VariableName DataType = InitialValue;

-- Multiple variables in one statement
DECLARE 
    @FirstName VARCHAR(50) = 'Ahmed',
    @LastName  VARCHAR(50) = 'Khan',
    @Age       INT = 28,
    @Salary    DECIMAL(10,2),
    @IsActive  BIT = 1;
```

### Assigning Values

#### Method 1: Using `SET` (recommended for single assignment)
```sql
DECLARE @City VARCHAR(50);
SET @City = 'Karachi';
PRINT @City;  -- Output: Karachi
```

#### Method 2: Using `SELECT` (can assign multiple variables at once)
```sql
DECLARE @City VARCHAR(50), @Country VARCHAR(50);
SELECT @City = 'Lahore', @Country = 'Pakistan';
PRINT @City + ', ' + @Country;  -- Output: Lahore, Pakistan
```

#### Method 3: Using `SELECT` from a table
```sql
DECLARE @EmpName VARCHAR(100);
DECLARE @EmpSalary DECIMAL(10,2);

SELECT @EmpName = FirstName + ' ' + LastName,
       @EmpSalary = Salary
FROM Employees
WHERE EmployeeID = 101;

PRINT CONCAT('Name: ', @EmpName, ' | Salary: ', @EmpSalary);
```

> [!warning] SET vs SELECT — Critical Difference
> - `SET` raises an **error** if the query returns more than one row.
> - `SELECT` silently assigns the **last row's value** if multiple rows match.
> 
> ```sql
> -- SET: Error if multiple rows
> SET @Name = (SELECT FirstName FROM Employees WHERE DeptID = 5);
> -- ERROR if DeptID = 5 has multiple employees
> 
> -- SELECT: No error, takes last value
> SELECT @Name = FirstName FROM Employees WHERE DeptID = 5;
> -- @Name = value from LAST row processed
> ```

---

## 🔹 2. Default Values and NULL

```sql
-- Variables default to NULL if not initialized
DECLARE @Value INT;
PRINT @Value;  -- Output: (nothing — NULL)

-- Check for NULL
IF @Value IS NULL
    PRINT 'Value is NULL';

-- ISNULL and COALESCE
DECLARE @Input VARCHAR(50) = NULL;
PRINT ISNULL(@Input, 'Default Value');     -- Output: Default Value
PRINT COALESCE(@Input, 'Fallback Value');  -- Output: Fallback Value
```

---

## 🔹 3. All Data Types for Variables

### Numeric Types
```sql
DECLARE @TinyVal    TINYINT       = 255;          -- 0 to 255
DECLARE @SmallVal   SMALLINT      = 32767;        -- -32,768 to 32,767
DECLARE @IntVal     INT           = 2147483647;   -- -2.1B to 2.1B
DECLARE @BigVal     BIGINT        = 9223372036854775807;
DECLARE @DecVal     DECIMAL(18,4) = 12345.6789;   -- Exact precision
DECLARE @NumVal     NUMERIC(10,2) = 99.99;        -- Same as DECIMAL
DECLARE @FloatVal   FLOAT         = 3.14159265;   -- Approximate
DECLARE @RealVal    REAL          = 2.71828;       -- Less precise float
DECLARE @MoneyVal   MONEY         = 75000.5025;    -- 4 decimal places
DECLARE @SmMoney    SMALLMONEY    = 214748.3647;
```

### String Types
```sql
DECLARE @CharVal    CHAR(10)      = 'Fixed     ';  -- Fixed-length, padded
DECLARE @VCVal      VARCHAR(50)   = 'Variable';    -- Variable-length
DECLARE @VCMax      VARCHAR(MAX)  = 'Up to 2GB';   -- Large text
DECLARE @NCharVal   NCHAR(10)     = N'یونیکوڈ';     -- Unicode fixed-length
DECLARE @NVCVal     NVARCHAR(100) = N'Unicode text';
DECLARE @NVCMax     NVARCHAR(MAX) = N'Large Unicode';
```

### Date/Time Types
```sql
DECLARE @DateVal      DATE           = '2026-06-12';
DECLARE @TimeVal      TIME(7)        = '14:30:15.1234567';
DECLARE @DTVal        DATETIME       = '2026-06-12 14:30:00';
DECLARE @DT2Val       DATETIME2(7)   = '2026-06-12 14:30:15.1234567';
DECLARE @SmDT         SMALLDATETIME  = '2026-06-12 14:30';
DECLARE @DTOffset     DATETIMEOFFSET = '2026-06-12 14:30:00 +05:00';
```

### Other Types
```sql
DECLARE @BitVal     BIT              = 1;           -- 0, 1, or NULL
DECLARE @GuidVal    UNIQUEIDENTIFIER = NEWID();      -- GUID
DECLARE @BinVal     VARBINARY(100)   = 0x48656C6C6F; -- Binary
DECLARE @XmlVal     XML              = '<root><item>1</item></root>';
DECLARE @JsonVal    NVARCHAR(MAX)    = '{"name":"Ali"}'; -- JSON (stored as string)
```

---

## 🔹 4. Global Variables (`@@`)

Global variables (also called **system functions**) are prefixed with `@@` and are **read-only**, maintained by SQL Server.

| Variable | Description | Example |
|----------|-------------|---------|
| `@@IDENTITY` | Last identity value inserted in current session | `SELECT @@IDENTITY` |
| `@@ROWCOUNT` | Rows affected by last statement | `IF @@ROWCOUNT = 0 PRINT 'No rows'` |
| `@@ERROR` | Error number of last statement (0 = success) | `IF @@ERROR <> 0 PRINT 'Error!'` |
| `@@TRANCOUNT` | Active transaction count | `SELECT @@TRANCOUNT` |
| `@@SPID` | Current session ID | `SELECT @@SPID` |
| `@@SERVERNAME` | Name of the server | `PRINT @@SERVERNAME` |
| `@@VERSION` | SQL Server version info | `PRINT @@VERSION` |
| `@@FETCH_STATUS` | Status of last cursor FETCH | `WHILE @@FETCH_STATUS = 0` |
| `@@DBTS` | Current database timestamp | `SELECT @@DBTS` |
| `@@LANGUAGE` | Current language name | `SELECT @@LANGUAGE` |
| `@@MAX_CONNECTIONS` | Max simultaneous connections | `SELECT @@MAX_CONNECTIONS` |
| `@@NESTLEVEL` | Current nesting level of execution | `SELECT @@NESTLEVEL` |

### Practical Examples
```sql
-- Check rows affected
UPDATE Employees SET Salary = Salary * 1.10 WHERE DeptID = 5;
PRINT CONCAT('Rows updated: ', @@ROWCOUNT);

-- Get last inserted identity
INSERT INTO Employees (FirstName, LastName) VALUES ('Ali', 'Raza');
DECLARE @NewID INT = SCOPE_IDENTITY(); -- Preferred over @@IDENTITY
PRINT CONCAT('New Employee ID: ', @NewID);
```

> [!tip] SCOPE_IDENTITY() vs @@IDENTITY
> - `@@IDENTITY` returns the last identity from **any scope** (including triggers)
> - `SCOPE_IDENTITY()` returns the last identity from the **current scope only** (safer)
> - `IDENT_CURRENT('TableName')` returns last identity for a specific table across all sessions

---

## 🔹 5. Table Variables

Table variables hold **entire result sets** in memory. They are useful for [[05 - Stored Procedures|stored procedures]] and [[04 - User Defined Functions|functions]].

### Basic Table Variable
```sql
DECLARE @Employees TABLE (
    EmpID     INT PRIMARY KEY,
    EmpName   VARCHAR(100) NOT NULL,
    Salary    DECIMAL(10,2),
    DeptName  VARCHAR(50)
);

-- Insert data
INSERT INTO @Employees VALUES (1, 'Ahmed Ali', 50000, 'IT');
INSERT INTO @Employees VALUES (2, 'Sara Khan', 60000, 'HR');
INSERT INTO @Employees VALUES (3, 'Usman Raza', 55000, 'IT');

-- Query the table variable
SELECT * FROM @Employees WHERE DeptName = 'IT';

-- Use in joins
SELECT e.EmpName, e.Salary
FROM @Employees e
WHERE e.Salary > 52000;
```

### Table Variable with Identity
```sql
DECLARE @Log TABLE (
    LogID     INT IDENTITY(1,1) PRIMARY KEY,
    Message   VARCHAR(200),
    LogTime   DATETIME DEFAULT GETDATE()
);

INSERT INTO @Log (Message) VALUES ('Process started');
INSERT INTO @Log (Message) VALUES ('Data loaded');
INSERT INTO @Log (Message) VALUES ('Process complete');

SELECT * FROM @Log;
```

---

## 🔹 6. Table Variables vs Temporary Tables

| Feature | Table Variable (`@Table`) | Temp Table (`#Table`) |
|---------|---------------------------|----------------------|
| Scope | Current batch only | Current session (or child sessions for `##`) |
| Transaction | NOT affected by ROLLBACK | Affected by ROLLBACK |
| Statistics | No statistics | Has statistics |
| Indexing | PRIMARY KEY, UNIQUE only | All index types |
| Recompilation | No recompile | Can cause recompile |
| tempdb usage | Minimal | Full tempdb usage |
| Best for | Small datasets (<1000 rows) | Large datasets |
| In Functions | ✅ Allowed | ❌ Not allowed |

### Temporary Tables
```sql
-- Local temp table (visible to current session only)
CREATE TABLE #TempEmployees (
    EmpID    INT PRIMARY KEY,
    EmpName  VARCHAR(100),
    Salary   DECIMAL(10,2)
);

INSERT INTO #TempEmployees VALUES (1, 'Ali', 50000);
SELECT * FROM #TempEmployees;
DROP TABLE #TempEmployees;  -- Clean up

-- Global temp table (visible to ALL sessions)
CREATE TABLE ##GlobalTemp (
    ID INT,
    Data VARCHAR(100)
);
-- Exists until all referencing sessions disconnect
```

---

## 🔹 7. Variable Scope Rules

```sql
-- Variables are scoped to their BATCH
DECLARE @BatchVar INT = 100;
PRINT @BatchVar;  -- Works: 100

GO  -- Batch separator

-- PRINT @BatchVar;  -- ❌ ERROR: @BatchVar is not declared
-- Variables do not cross GO boundaries
```

### Scope in IF/ELSE and WHILE
```sql
-- Variables declared OUTSIDE are accessible INSIDE blocks
DECLARE @Outer INT = 10;

IF @Outer > 5
BEGIN
    DECLARE @Inner INT = 20;  -- This is still batch-scoped
    PRINT CONCAT('Outer: ', @Outer, ', Inner: ', @Inner);
END

-- @Inner is accessible here too (same batch)
PRINT @Inner;  -- Works! Output: 20
```

> [!note]
> Unlike most programming languages, T-SQL does NOT have block-level scoping. All variables declared anywhere in a batch are accessible throughout the entire batch after declaration.

---

## 🔹 8. Variable Assignment Patterns

### Pattern 1: Conditional Assignment
```sql
DECLARE @Status VARCHAR(20);
DECLARE @Score INT = 75;

SET @Status = CASE 
    WHEN @Score >= 90 THEN 'Excellent'
    WHEN @Score >= 80 THEN 'Good'
    WHEN @Score >= 70 THEN 'Average'
    ELSE 'Below Average'
END;

PRINT @Status;  -- Output: Average
```

### Pattern 2: Accumulating Values
```sql
DECLARE @NameList VARCHAR(MAX) = '';

SELECT @NameList = @NameList + FirstName + ', '
FROM Employees
WHERE DeptID = 5;

-- Remove trailing comma
SET @NameList = LEFT(@NameList, LEN(@NameList) - 1);
PRINT @NameList;
-- Output: Ahmed, Sara, Ali
```

> [!tip]
> For string aggregation in SQL Server 2017+, prefer `STRING_AGG()` — see [[10 - String Functions#STRING_AGG]].

### Pattern 3: Swap Values
```sql
DECLARE @A INT = 10, @B INT = 20;

-- Swap using a temp variable
DECLARE @Temp INT = @A;
SET @A = @B;
SET @B = @Temp;

PRINT CONCAT('A=', @A, ', B=', @B);  -- A=20, B=10
```

### Pattern 4: Counter in Loops
```sql
DECLARE @i INT = 1;
DECLARE @Sum INT = 0;

WHILE @i <= 100
BEGIN
    SET @Sum += @i;
    SET @i += 1;
END

PRINT CONCAT('Sum of 1-100: ', @Sum);  -- Output: 5050
```

---

## 🔹 9. SQL_VARIANT Data Type

`SQL_VARIANT` can hold values of various data types.

```sql
DECLARE @Dynamic SQL_VARIANT;

SET @Dynamic = 42;
PRINT CAST(@Dynamic AS VARCHAR(50));  -- 42

SET @Dynamic = 'Hello World';
PRINT CAST(@Dynamic AS VARCHAR(50));  -- Hello World

SET @Dynamic = GETDATE();
PRINT CAST(@Dynamic AS VARCHAR(50));  -- 2026-06-12 14:30:00

-- Check the base type
SELECT SQL_VARIANT_PROPERTY(@Dynamic, 'BaseType') AS BaseType;
-- Output: datetime
```

---

## 🔹 10. Using Variables in Dynamic SQL

```sql
DECLARE @TableName SYSNAME = 'Employees';
DECLARE @MinSalary DECIMAL(10,2) = 50000;
DECLARE @SQL NVARCHAR(MAX);

-- UNSAFE: Vulnerable to SQL injection
-- SET @SQL = 'SELECT * FROM ' + @TableName + ' WHERE Salary > ' + CAST(@MinSalary AS VARCHAR);

-- SAFE: Using sp_executesql with parameters
SET @SQL = N'SELECT * FROM ' + QUOTENAME(@TableName) + N' WHERE Salary > @pMinSalary';

EXEC sp_executesql @SQL, 
    N'@pMinSalary DECIMAL(10,2)', 
    @pMinSalary = @MinSalary;
```

> [!caution]
> Always use `sp_executesql` with parameterized queries to prevent **SQL injection**. Never concatenate user input directly into dynamic SQL strings.

---

## 🔹 11. Cursor Variables

Cursor variables are used to iterate row-by-row (use sparingly — set-based operations are preferred).

```sql
DECLARE @EmpName VARCHAR(100);
DECLARE @Salary DECIMAL(10,2);

DECLARE EmpCursor CURSOR FOR
    SELECT FirstName + ' ' + LastName, Salary
    FROM Employees
    WHERE DeptID = 5;

OPEN EmpCursor;
FETCH NEXT FROM EmpCursor INTO @EmpName, @Salary;

WHILE @@FETCH_STATUS = 0
BEGIN
    PRINT CONCAT('Employee: ', @EmpName, ' earns ', @Salary);
    FETCH NEXT FROM EmpCursor INTO @EmpName, @Salary;
END

CLOSE EmpCursor;
DEALLOCATE EmpCursor;
```

---

## 🔹 12. Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Use meaningful variable names (`@EmployeeName`) | Use cryptic names (`@x`, `@tmp`) |
| Initialize variables when declaring | Assume default values |
| Use `SCOPE_IDENTITY()` over `@@IDENTITY` | Risk trigger-inserted identity conflicts |
| Use table variables for small datasets | Use table variables for 10,000+ rows |
| Use `CAST`/`CONVERT` explicitly | Rely on implicit conversion |
| Use `sp_executesql` for dynamic SQL | Concatenate variables into SQL strings |

---

## 🏷️ Tags
#sql #variables #declare #tsql #fundamentals

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[01 - Print Statement]] | **Next →** [[03 - Input and Output]]
