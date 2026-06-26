# 🔄 Input and Output in MS SQL Server

> **Navigation:** [[00 - Index]] → Input and Output
> **Previous:** [[02 - Variables]] | **Next:** [[04 - User Defined Functions]]

---

## 📌 Overview

T-SQL handles input/output through several mechanisms:

| Mechanism | Direction | Used In |
|-----------|-----------|---------|
| **Parameters** | Input & Output | [[05 - Stored Procedures]], [[04 - User Defined Functions]] |
| **PRINT** | Output (Messages) | All T-SQL batches |
| **SELECT** | Output (Result set) | All T-SQL batches |
| **RAISERROR** | Output (Messages) | Error handling, real-time logging |
| **THROW** | Output (Errors) | Error handling (SQL 2012+) |
| **RETURN** | Output (Integer) | Stored procedures |
| **OUTPUT clause** | Output (DML results) | [[07 - DML Operations|INSERT/UPDATE/DELETE/MERGE]] |

---

## 🔹 1. Input Parameters

### Stored Procedure Input Parameters
```sql
CREATE PROCEDURE usp_GetEmployeesByDept
    @DeptID   INT,                           -- Required parameter
    @MinSalary DECIMAL(10,2) = 0,            -- Optional (has default)
    @IsActive  BIT = 1                       -- Optional (has default)
AS
BEGIN
    SELECT EmployeeID, FirstName, LastName, Salary
    FROM Employees
    WHERE DepartmentID = @DeptID
      AND Salary >= @MinSalary
      AND IsActive = @IsActive;
END;
GO

-- Call with all parameters
EXEC usp_GetEmployeesByDept @DeptID = 5, @MinSalary = 50000, @IsActive = 1;

-- Call with defaults (only required parameter)
EXEC usp_GetEmployeesByDept @DeptID = 5;

-- Positional calling
EXEC usp_GetEmployeesByDept 5, 30000, 1;

-- Mixed: positional + named
EXEC usp_GetEmployeesByDept 5, @IsActive = 0;
```

### Function Input Parameters
```sql
-- See [[04 - User Defined Functions]] for full details
CREATE FUNCTION fn_CalculateTax(@Amount DECIMAL(18,2), @Rate DECIMAL(5,2) = 0.17)
RETURNS DECIMAL(18,2)
AS
BEGIN
    RETURN @Amount * @Rate;
END;
GO

-- Usage
SELECT dbo.fn_CalculateTax(100000, 0.15) AS Tax;
-- Output: 15000.00
```

---

## 🔹 2. Output Parameters

Output parameters allow a stored procedure to **return values back** to the caller.

### Basic OUTPUT Parameter
```sql
CREATE PROCEDURE usp_GetEmployeeCount
    @DeptID     INT,
    @EmpCount   INT OUTPUT,           -- OUTPUT parameter
    @AvgSalary  DECIMAL(10,2) OUTPUT  -- OUTPUT parameter
AS
BEGIN
    SELECT @EmpCount = COUNT(*),
           @AvgSalary = AVG(Salary)
    FROM Employees
    WHERE DepartmentID = @DeptID;
END;
GO

-- Calling with OUTPUT parameters
DECLARE @Count INT;
DECLARE @Avg DECIMAL(10,2);

EXEC usp_GetEmployeeCount 
    @DeptID = 5, 
    @EmpCount = @Count OUTPUT,     -- Must specify OUTPUT keyword
    @AvgSalary = @Avg OUTPUT;

PRINT CONCAT('Department 5: ', @Count, ' employees, avg salary: ', @Avg);
```

### OUTPUT with Cursor (Advanced)
```sql
CREATE PROCEDURE usp_GetEmployeeCursor
    @DeptID INT,
    @EmpCursor CURSOR VARYING OUTPUT
AS
BEGIN
    SET @EmpCursor = CURSOR FOR
        SELECT EmployeeID, FirstName, Salary
        FROM Employees
        WHERE DepartmentID = @DeptID;
    
    OPEN @EmpCursor;
END;
GO

-- Usage
DECLARE @Cursor CURSOR;
DECLARE @ID INT, @Name VARCHAR(50), @Salary DECIMAL(10,2);

EXEC usp_GetEmployeeCursor @DeptID = 5, @EmpCursor = @Cursor OUTPUT;

FETCH NEXT FROM @Cursor INTO @ID, @Name, @Salary;
WHILE @@FETCH_STATUS = 0
BEGIN
    PRINT CONCAT(@ID, ': ', @Name, ' - ', @Salary);
    FETCH NEXT FROM @Cursor INTO @ID, @Name, @Salary;
END

CLOSE @Cursor;
DEALLOCATE @Cursor;
```

---

## 🔹 3. RETURN Values

Stored procedures can return an **integer status code** via `RETURN`.

```sql
CREATE PROCEDURE usp_ValidateEmployee
    @EmployeeID INT
AS
BEGIN
    IF @EmployeeID IS NULL
    BEGIN
        PRINT 'Error: EmployeeID cannot be NULL';
        RETURN -1;  -- Error code
    END

    IF NOT EXISTS (SELECT 1 FROM Employees WHERE EmployeeID = @EmployeeID)
    BEGIN
        PRINT 'Error: Employee not found';
        RETURN -2;  -- Not found
    END

    IF EXISTS (SELECT 1 FROM Employees WHERE EmployeeID = @EmployeeID AND IsActive = 0)
    BEGIN
        PRINT 'Warning: Employee is inactive';
        RETURN 1;   -- Warning
    END

    PRINT 'Employee is valid and active';
    RETURN 0;  -- Success
END;
GO

-- Capture the return value
DECLARE @Result INT;
EXEC @Result = usp_ValidateEmployee @EmployeeID = 101;

PRINT CONCAT('Return code: ', @Result);

IF @Result = 0
    PRINT 'Proceeding with operation...';
ELSE
    PRINT 'Operation aborted.';
```

> [!important]
> `RETURN` can only return an **integer** value. For non-integer output, use `OUTPUT` parameters or `SELECT` result sets.

---

## 🔹 4. PRINT Output

See [[01 - Print Statement]] for complete details.

```sql
-- Basic
PRINT 'Processing started...';

-- With variable
DECLARE @Msg VARCHAR(200) = CONCAT('Records processed: ', 150);
PRINT @Msg;

-- Formatted
PRINT FORMATMESSAGE('User %s logged in at %s', SUSER_SNAME(), CONVERT(VARCHAR, GETDATE(), 120));
```

---

## 🔹 5. SELECT as Output

`SELECT` returns result sets that can be consumed by client applications.

```sql
-- Single value output
SELECT 'Operation Complete' AS Status, GETDATE() AS CompletedAt;

-- Multiple result sets from one procedure
CREATE PROCEDURE usp_DashboardData
AS
BEGIN
    -- Result set 1: Summary
    SELECT COUNT(*) AS TotalEmployees,
           AVG(Salary) AS AvgSalary,
           MAX(Salary) AS MaxSalary
    FROM Employees;

    -- Result set 2: Department breakdown
    SELECT d.DeptName, COUNT(e.EmployeeID) AS EmpCount
    FROM Departments d
    LEFT JOIN Employees e ON d.DeptID = e.DepartmentID
    GROUP BY d.DeptName;

    -- Result set 3: Recent hires
    SELECT TOP 5 FirstName, LastName, HireDate
    FROM Employees
    ORDER BY HireDate DESC;
END;
```

### Capturing SELECT Output into Variables
```sql
DECLARE @TotalSalary DECIMAL(18,2);
DECLARE @EmpCount INT;

SELECT @TotalSalary = SUM(Salary),
       @EmpCount = COUNT(*)
FROM Employees;

PRINT CONCAT('Total payroll: ', @TotalSalary, ' for ', @EmpCount, ' employees');
```

### Capturing SELECT Output into a Table
```sql
-- Using INSERT...EXEC
DECLARE @Results TABLE (
    DeptName VARCHAR(50),
    EmpCount INT
);

INSERT INTO @Results
EXEC usp_DashboardData;  -- Captures first result set

SELECT * FROM @Results;
```

---

## 🔹 6. RAISERROR

`RAISERROR` generates error messages and can send them to the client immediately.

### Syntax
```sql
RAISERROR (message_string, severity, state [, argument1, argument2, ...])
    [WITH option1 [, option2, ...]];
```

### Severity Levels

| Severity | Type | Description |
|----------|------|-------------|
| 0-10 | Informational | Treated like `PRINT` (no error) |
| 11-16 | User Error | Application errors (user can fix) |
| 17-19 | Software Error | Resource errors (DBA intervention) |
| 20-25 | Fatal Error | Terminates connection (requires `WITH LOG` + sysadmin) |

### Examples
```sql
-- Informational message (like enhanced PRINT)
RAISERROR('Step 1 complete: %d rows processed', 0, 1, 500);
-- Output: Step 1 complete: 500 rows processed

-- User error
RAISERROR('Invalid EmployeeID: %d', 16, 1, 999);
-- Msg 50000, Level 16, State 1: Invalid EmployeeID: 999

-- With NOWAIT for real-time output
RAISERROR('Loading batch 1 of 10...', 0, 1) WITH NOWAIT;
WAITFOR DELAY '00:00:03';
RAISERROR('Loading batch 2 of 10...', 0, 1) WITH NOWAIT;
```

### Custom Error Messages (sys.messages)
```sql
-- Add a custom message
EXEC sp_addmessage 
    @msgnum = 50001, 
    @severity = 16, 
    @msgtext = N'Employee %s not found in department %d.',
    @lang = 'us_english';

-- Use it
RAISERROR(50001, 16, 1, 'Ahmed', 5);
-- Output: Employee Ahmed not found in department 5.

-- Remove it
EXEC sp_dropmessage @msgnum = 50001;
```

---

## 🔹 7. THROW (SQL Server 2012+)

`THROW` is the modern alternative to `RAISERROR` for error handling.

### THROW vs RAISERROR

| Feature | THROW | RAISERROR |
|---------|-------|-----------|
| Severity | Always 16 | Configurable (0-25) |
| State | Required | Required |
| Error number | Must be ≥ 50000 | Any valid number |
| Terminates batch | ✅ Yes (unless in TRY/CATCH) | Only for severity ≥ 20 |
| String formatting | ❌ No placeholders | ✅ `%s`, `%d`, etc. |
| Recommended | ✅ Modern standard | Legacy (still valid) |

### Examples
```sql
-- Basic THROW
THROW 50001, 'Employee not found.', 1;

-- THROW in validation
CREATE PROCEDURE usp_UpdateSalary
    @EmpID INT,
    @NewSalary DECIMAL(10,2)
AS
BEGIN
    IF @NewSalary < 0
        THROW 50002, 'Salary cannot be negative.', 1;
    
    IF NOT EXISTS (SELECT 1 FROM Employees WHERE EmployeeID = @EmpID)
        THROW 50003, 'Employee does not exist.', 1;
    
    UPDATE Employees SET Salary = @NewSalary WHERE EmployeeID = @EmpID;
    PRINT 'Salary updated successfully.';
END;

-- Re-throw in CATCH block (no parameters = re-throw original error)
BEGIN TRY
    INSERT INTO Employees (EmployeeID, FirstName) VALUES (NULL, 'Test');
END TRY
BEGIN CATCH
    PRINT 'An error occurred:';
    PRINT ERROR_MESSAGE();
    THROW;  -- Re-throws the caught error
END CATCH;
```

---

## 🔹 8. TRY...CATCH Error Handling

```sql
BEGIN TRY
    -- Code that might fail
    DECLARE @Result DECIMAL(10,2);
    SET @Result = 100 / 0;  -- Division by zero
    PRINT 'This line will NOT execute';
END TRY
BEGIN CATCH
    -- Error information functions
    PRINT '=== ERROR DETAILS ===';
    PRINT CONCAT('Error Number  : ', ERROR_NUMBER());
    PRINT CONCAT('Error Message : ', ERROR_MESSAGE());
    PRINT CONCAT('Error Severity: ', ERROR_SEVERITY());
    PRINT CONCAT('Error State   : ', ERROR_STATE());
    PRINT CONCAT('Error Line    : ', ERROR_LINE());
    PRINT CONCAT('Error Proc    : ', ISNULL(ERROR_PROCEDURE(), 'Ad hoc'));
END CATCH;
```

### Complete Error Handling Pattern
```sql
CREATE PROCEDURE usp_TransferFunds
    @FromAccount INT,
    @ToAccount   INT,
    @Amount      DECIMAL(18,2)
AS
BEGIN
    SET NOCOUNT ON;
    
    BEGIN TRY
        BEGIN TRANSACTION;
        
        -- Validate
        IF @Amount <= 0
            THROW 50010, 'Transfer amount must be positive.', 1;
        
        -- Check balance
        DECLARE @Balance DECIMAL(18,2);
        SELECT @Balance = Balance FROM Accounts WHERE AccountID = @FromAccount;
        
        IF @Balance < @Amount
            THROW 50011, 'Insufficient funds.', 1;
        
        -- Perform transfer
        UPDATE Accounts SET Balance = Balance - @Amount WHERE AccountID = @FromAccount;
        UPDATE Accounts SET Balance = Balance + @Amount WHERE AccountID = @ToAccount;
        
        COMMIT TRANSACTION;
        PRINT 'Transfer successful.';
        RETURN 0;  -- Success
        
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;
        
        -- Log the error
        INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorProcedure, ErrorLine, ErrorDate)
        VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), ERROR_PROCEDURE(), ERROR_LINE(), GETDATE());
        
        -- Re-throw
        THROW;
    END CATCH;
END;
```

---

## 🔹 9. OUTPUT Clause (DML Output)

The `OUTPUT` clause captures the rows affected by [[07 - DML Operations|DML statements]].

### INSERT with OUTPUT
```sql
DECLARE @InsertedIDs TABLE (NewID INT, Name VARCHAR(100));

INSERT INTO Employees (FirstName, LastName, Salary)
OUTPUT inserted.EmployeeID, inserted.FirstName + ' ' + inserted.LastName
INTO @InsertedIDs
VALUES ('Ali', 'Khan', 50000),
       ('Sara', 'Ahmed', 60000);

SELECT * FROM @InsertedIDs;
-- NewID | Name
-- 101   | Ali Khan
-- 102   | Sara Ahmed
```

### UPDATE with OUTPUT
```sql
DECLARE @Changes TABLE (
    EmpID   INT,
    OldSalary DECIMAL(10,2),
    NewSalary DECIMAL(10,2)
);

UPDATE Employees
SET Salary = Salary * 1.10
OUTPUT deleted.EmployeeID,    -- old values
       deleted.Salary,        -- old salary
       inserted.Salary        -- new salary
INTO @Changes
WHERE DepartmentID = 5;

SELECT * FROM @Changes;
-- EmpID | OldSalary | NewSalary
-- 101   | 50000.00  | 55000.00
-- 102   | 60000.00  | 66000.00
```

### DELETE with OUTPUT
```sql
DECLARE @Deleted TABLE (EmpID INT, EmpName VARCHAR(100), DeletedAt DATETIME);

DELETE FROM Employees
OUTPUT deleted.EmployeeID, 
       deleted.FirstName + ' ' + deleted.LastName,
       GETDATE()
INTO @Deleted
WHERE IsActive = 0 AND LastLoginDate < DATEADD(YEAR, -2, GETDATE());

PRINT CONCAT('Purged ', @@ROWCOUNT, ' inactive employees');
SELECT * FROM @Deleted;
```

---

## 🔹 10. xp_cmdshell (External I/O — Dangerous!)

> [!caution]
> `xp_cmdshell` executes OS commands from SQL Server. It's a **major security risk** and should be avoided in production.

```sql
-- Enable xp_cmdshell (requires sysadmin)
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1;
RECONFIGURE;

-- Read a file
EXEC xp_cmdshell 'type C:\data\input.txt';

-- List directory
EXEC xp_cmdshell 'dir C:\data\*.csv';

-- Write to a file (using BCP or SQLCMD instead is preferred)
EXEC xp_cmdshell 'echo Hello > C:\data\output.txt';

-- Disable after use
EXEC sp_configure 'xp_cmdshell', 0;
RECONFIGURE;
```

### Safer Alternative: BULK INSERT for File Input
```sql
-- Import CSV data
BULK INSERT Employees
FROM 'C:\data\employees.csv'
WITH (
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n',
    FIRSTROW = 2,           -- Skip header
    CODEPAGE = '65001'      -- UTF-8
);
```

---

## 🔹 11. Summary: Input/Output Quick Reference

```
┌─────────────────────────────────────────────────┐
│              T-SQL Input/Output                  │
├──────────────────┬──────────────────────────────┤
│     INPUT        │         OUTPUT               │
├──────────────────┼──────────────────────────────┤
│ Parameters       │ PRINT (Messages tab)         │
│ User tables      │ SELECT (Result sets)         │
│ BULK INSERT      │ RAISERROR (Messages/Errors)  │
│ OPENROWSET       │ THROW (Errors)               │
│ Linked Servers   │ RETURN (Status code)         │
│ xp_cmdshell      │ OUTPUT clause (DML rows)     │
│                  │ OUTPUT parameters             │
└──────────────────┴──────────────────────────────┘
```

---

## 🏷️ Tags
#sql #io #parameters #output #errorhandling #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[02 - Variables]] | **Next →** [[04 - User Defined Functions]]
