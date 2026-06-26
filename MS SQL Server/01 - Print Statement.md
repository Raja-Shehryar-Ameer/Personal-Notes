# 🖨️ Print Statement

> **Navigation:** [[00 - Index]] → Print Statement
> **Next:** [[02 - Variables]]

---

## 📌 What is PRINT?

The `PRINT` statement in MS SQL Server is used to **send a user-defined message** (string) to the **Messages tab** in SQL Server Management Studio (SSMS). It is primarily used for:

- **Debugging** stored procedures and scripts
- **Logging** progress of long-running operations
- **Displaying** variable values during development
- **Tracing** execution flow through conditional logic

---

## 🔹 1. Basic PRINT Syntax

```sql
PRINT 'Hello, SQL Server!';
```

**Output (Messages tab):**
```
Hello, SQL Server!
```

> [!note]
> `PRINT` output appears in the **Messages** tab, NOT in the Results tab. It does not return a result set.

---

## 🔹 2. Printing String Literals

```sql
-- Simple string
PRINT 'Welcome to MS SQL Server';

-- String with single quote (escape with double single quotes)
PRINT 'It''s a beautiful day';

-- Empty string
PRINT '';

-- Unicode string
PRINT N'مرحبا بالعالم';   -- Unicode requires N prefix
```

---

## 🔹 3. Printing Variables

You can print the value of any [[02 - Variables|variable]] using `PRINT`.

```sql
-- Declare and print a variable
DECLARE @Name VARCHAR(50) = 'Ahmed';
PRINT @Name;

-- Output: Ahmed
```

```sql
-- Print an integer variable (auto-converts to string)
DECLARE @Age INT = 25;
PRINT @Age;

-- Output: 25
```

```sql
-- Print a date variable
DECLARE @Today DATE = GETDATE();
PRINT @Today;

-- Output: 2026-06-12
```

> [!warning]
> `PRINT` can only output **a single string expression**. If you try to print multiple items, you must concatenate them first.

---

## 🔹 4. Printing Concatenated Strings

### Using `+` Operator
```sql
DECLARE @FirstName VARCHAR(50) = 'Muhammad';
DECLARE @LastName VARCHAR(50) = 'Ali';

PRINT 'Full Name: ' + @FirstName + ' ' + @LastName;
-- Output: Full Name: Muhammad Ali
```

### Type Conversion Required for Non-String Types
```sql
DECLARE @Salary DECIMAL(10,2) = 75000.50;

-- This will ERROR:
-- PRINT 'Salary: ' + @Salary;  ❌

-- Correct approach using CAST:
PRINT 'Salary: ' + CAST(@Salary AS VARCHAR(20));
-- Output: Salary: 75000.50

-- Using CONVERT:
PRINT 'Salary: ' + CONVERT(VARCHAR(20), @Salary);
-- Output: Salary: 75000.50
```

### Concatenating Multiple Data Types
```sql
DECLARE @EmpID INT = 101;
DECLARE @EmpName VARCHAR(50) = 'Sara Khan';
DECLARE @JoinDate DATE = '2024-03-15';

PRINT 'Employee #' + CAST(@EmpID AS VARCHAR(10)) 
    + ' | Name: ' + @EmpName 
    + ' | Joined: ' + CAST(@JoinDate AS VARCHAR(20));

-- Output: Employee #101 | Name: Sara Khan | Joined: 2024-03-15
```

---

## 🔹 5. PRINT vs SELECT for Output

| Feature | `PRINT` | `SELECT` |
|---------|---------|----------|
| Output Location | Messages tab | Results tab |
| Returns Result Set | ❌ No | ✅ Yes |
| Can be consumed by app | ❌ No (unless using `InfoMessage` event) | ✅ Yes |
| Multiple columns | ❌ No | ✅ Yes |
| Max length | 8,000 chars (`VARCHAR`) / 4,000 chars (`NVARCHAR`) | Unlimited |
| Performance | Slightly faster | Slightly slower |
| Use Case | Debugging | Returning data |

```sql
-- SELECT outputs to Results tab
SELECT 'This appears in Results tab' AS Message;

-- PRINT outputs to Messages tab
PRINT 'This appears in Messages tab';
```

---

## 🔹 6. PRINT with CONCAT() Function

`CONCAT()` is safer because it **auto-converts** all arguments to strings and handles `NULL` gracefully. See [[10 - String Functions#CONCAT]] for more.

```sql
DECLARE @ProductName VARCHAR(50) = 'Laptop';
DECLARE @Price DECIMAL(10,2) = 85000.00;
DECLARE @Qty INT = 5;

PRINT CONCAT('Product: ', @ProductName, ' | Price: ', @Price, ' | Qty: ', @Qty);
-- Output: Product: Laptop | Price: 85000.00 | Qty: 5
```

### NULL Handling Difference
```sql
DECLARE @Value VARCHAR(50) = NULL;

-- Using + operator (NULL propagates):
PRINT 'Value is: ' + @Value;
-- Output: (nothing — entire expression becomes NULL)

-- Using CONCAT (NULL treated as empty string):
PRINT CONCAT('Value is: ', @Value);
-- Output: Value is: 
```

---

## 🔹 7. PRINT with FORMATMESSAGE()

`FORMATMESSAGE()` provides **printf-style** formatting with placeholders.

```sql
-- %s = string, %d = integer, %i = integer
DECLARE @Name VARCHAR(50) = 'Ali';
DECLARE @Age INT = 30;

PRINT FORMATMESSAGE('Name: %s, Age: %d', @Name, @Age);
-- Output: Name: Ali, Age: 30
```

### Format Specifiers
| Specifier | Type | Example |
|-----------|------|---------|
| `%s` | String | `FORMATMESSAGE('%s', 'hello')` → `hello` |
| `%d` or `%i` | Integer | `FORMATMESSAGE('%d', 42)` → `42` |
| `%I64d` | Big Integer | `FORMATMESSAGE('%I64d', 9999999999)` |

```sql
-- Padding example
PRINT FORMATMESSAGE('ID: %05d', 42);
-- Output: ID: 00042

-- Multiple placeholders
PRINT FORMATMESSAGE('Server: %s | DB: %s | User: %s', 
    @@SERVERNAME, DB_NAME(), SUSER_SNAME());
```

---

## 🔹 8. PRINT with RAISERROR (Advanced Output)

`RAISERROR` with severity 0-10 acts like `PRINT` but with **more control**. See [[03 - Input and Output#RAISERROR]] for details.

```sql
-- RAISERROR with severity 10 = informational (like PRINT)
RAISERROR('Processing step 1 complete...', 0, 1) WITH NOWAIT;
RAISERROR('Processing step 2 complete...', 0, 1) WITH NOWAIT;
```

### Key Advantage: `WITH NOWAIT`

> [!important]
> `PRINT` buffers output — messages may not appear until the batch completes.  
> `RAISERROR ... WITH NOWAIT` sends output **immediately** to the client.

```sql
-- This won't show messages until WAITFOR completes:
PRINT 'Step 1 starting...';
WAITFOR DELAY '00:00:05';
PRINT 'Step 1 done.';

-- This shows messages in real-time:
RAISERROR('Step 1 starting...', 0, 1) WITH NOWAIT;
WAITFOR DELAY '00:00:05';
RAISERROR('Step 1 done.', 0, 1) WITH NOWAIT;
```

---

## 🔹 9. Printing System Information

```sql
-- Server name
PRINT 'Server: ' + @@SERVERNAME;

-- SQL Server version
PRINT 'Version: ' + @@VERSION;

-- Current database
PRINT 'Database: ' + DB_NAME();

-- Current user
PRINT 'User: ' + SUSER_SNAME();

-- Current date/time
PRINT 'DateTime: ' + CONVERT(VARCHAR(30), GETDATE(), 120);

-- Row count from last statement
SELECT * FROM sys.tables;
PRINT 'Tables found: ' + CAST(@@ROWCOUNT AS VARCHAR(10));

-- Current SPID (Session ID)
PRINT 'Session ID: ' + CAST(@@SPID AS VARCHAR(10));
```

---

## 🔹 10. PRINT Character Limit

```sql
-- VARCHAR: max 8,000 characters
DECLARE @LongText VARCHAR(MAX) = REPLICATE('A', 10000);
PRINT @LongText;
-- Output: Only first 8,000 characters are printed

-- NVARCHAR: max 4,000 characters
DECLARE @LongNText NVARCHAR(MAX) = REPLICATE(N'B', 5000);
PRINT @LongNText;
-- Output: Only first 4,000 characters are printed
```

### Workaround: Print Long Strings
```sql
DECLARE @LongText VARCHAR(MAX) = REPLICATE('X', 20000);
DECLARE @Start INT = 1;

WHILE @Start <= LEN(@LongText)
BEGIN
    PRINT SUBSTRING(@LongText, @Start, 8000);
    SET @Start = @Start + 8000;
END
```

---

## 🔹 11. PRINT in Control Flow (Debugging)

```sql
DECLARE @Score INT = 85;

IF @Score >= 90
    PRINT 'Grade: A';
ELSE IF @Score >= 80
    PRINT 'Grade: B';
ELSE IF @Score >= 70
    PRINT 'Grade: C';
ELSE
    PRINT 'Grade: F';

-- Output: Grade: B
```

### Debugging a Loop
```sql
DECLARE @Counter INT = 1;

WHILE @Counter <= 5
BEGIN
    PRINT CONCAT('Iteration #', @Counter, ' at ', CONVERT(VARCHAR, GETDATE(), 114));
    SET @Counter += 1;
END

-- Output:
-- Iteration #1 at 14:30:05:123
-- Iteration #2 at 14:30:05:124
-- ...
```

### Debugging a Stored Procedure
```sql
CREATE PROCEDURE usp_DebugExample
    @InputValue INT
AS
BEGIN
    PRINT CONCAT('>>> Procedure started with input: ', @InputValue);
    
    IF @InputValue IS NULL
    BEGIN
        PRINT '!!! WARNING: NULL input received';
        RETURN;
    END
    
    PRINT '--- Processing...';
    -- your logic here
    
    PRINT '<<< Procedure completed successfully';
END;
```

---

## 🔹 12. Practical Use Cases

### Use Case 1: Progress Logging in ETL
```sql
RAISERROR('Step 1: Truncating staging table...', 0, 1) WITH NOWAIT;
TRUNCATE TABLE Staging.Orders;

RAISERROR('Step 2: Loading data from source...', 0, 1) WITH NOWAIT;
INSERT INTO Staging.Orders SELECT * FROM Source.Orders;

RAISERROR(CONCAT('Step 3: ', CAST(@@ROWCOUNT AS VARCHAR), ' rows loaded.'), 0, 1) WITH NOWAIT;
```

### Use Case 2: Dynamic SQL Debugging
```sql
DECLARE @SQL NVARCHAR(MAX);
DECLARE @TableName SYSNAME = 'Employees';

SET @SQL = N'SELECT * FROM ' + QUOTENAME(@TableName) + N' WHERE IsActive = 1';

-- Print the SQL before executing to verify
PRINT '--- Generated SQL: ---';
PRINT @SQL;
-- EXEC sp_executesql @SQL;  -- Uncomment when ready
```

---

## 🏷️ Tags
#sql #print #debugging #output #tsql

---

> **Navigation:** [[00 - Index]] | **Next →** [[02 - Variables]]
