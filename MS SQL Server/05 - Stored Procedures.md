# ⚙️ Stored Procedures

> **Navigation:** [[00 - Index]] → Stored Procedures
> **Previous:** [[04 - User Defined Functions]] | **Next:** [[06 - Triggers]]

---

## 📌 What Are Stored Procedures?

A stored procedure (SP) is a **precompiled collection of T-SQL statements** stored in the database. They are the primary mechanism for encapsulating business logic in SQL Server.

### Stored Procedures vs Functions

| Feature | Stored Procedure | [[04 - User Defined Functions|Function]] |
|---------|-----------------|----------|
| Can modify data (INSERT/UPDATE/DELETE) | ✅ Yes | ❌ No |
| Can return result sets | ✅ Multiple | ✅ (TVF only) |
| Can use TRY/CATCH | ✅ Yes | ❌ No |
| Can use temp tables | ✅ Yes | ❌ No |
| Can call other SPs | ✅ Yes | ❌ No |
| Can be used in SELECT | ❌ No | ✅ Yes |
| Can be used in WHERE | ❌ No | ✅ Yes (scalar) |
| Return type | INT (status) + result sets + OUTPUT params | Value or Table |
| Execution plan cached | ✅ Yes | ✅ Yes |

---

## 🔹 1. Creating a Basic Stored Procedure

### Minimal Procedure
```sql
CREATE PROCEDURE usp_HelloWorld
AS
BEGIN
    PRINT 'Hello, World!';
END;
GO

-- Execute
EXEC usp_HelloWorld;
-- or
EXECUTE usp_HelloWorld;
-- or (if first statement in batch)
usp_HelloWorld;
```

> [!note] Naming Convention
> - `usp_` = User Stored Procedure (recommended prefix)
> - Avoid `sp_` prefix — SQL Server searches `master` database first for `sp_` procedures, causing a performance hit.

### With SET NOCOUNT ON
```sql
CREATE PROCEDURE usp_GetAllEmployees
AS
BEGIN
    SET NOCOUNT ON;  -- Suppresses "X rows affected" messages
    
    SELECT EmployeeID, FirstName, LastName, Salary, DepartmentID
    FROM Employees
    WHERE IsActive = 1
    ORDER BY LastName, FirstName;
END;
GO
```

---

## 🔹 2. Input Parameters

```sql
CREATE PROCEDURE usp_GetEmployeeByID
    @EmployeeID INT                    -- Required parameter
AS
BEGIN
    SET NOCOUNT ON;
    
    SELECT EmployeeID, FirstName, LastName, Email, Salary, HireDate
    FROM Employees
    WHERE EmployeeID = @EmployeeID;
END;
GO

-- Execute
EXEC usp_GetEmployeeByID @EmployeeID = 101;
EXEC usp_GetEmployeeByID 101;  -- Positional
```

### Multiple Parameters with Defaults
```sql
CREATE PROCEDURE usp_SearchEmployees
    @DeptID       INT = NULL,            -- Optional
    @MinSalary    DECIMAL(10,2) = 0,     -- Optional with default
    @MaxSalary    DECIMAL(10,2) = 999999999, -- Optional with default
    @NameSearch   VARCHAR(100) = NULL,   -- Optional
    @IsActive     BIT = 1,               -- Default: active only
    @SortBy       VARCHAR(50) = 'LastName',
    @SortOrder    VARCHAR(4) = 'ASC',
    @PageNumber   INT = 1,
    @PageSize     INT = 25
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @Offset INT = (@PageNumber - 1) * @PageSize;
    
    SELECT 
        EmployeeID,
        FirstName + ' ' + LastName AS FullName,
        Email,
        Salary,
        DepartmentID,
        HireDate,
        COUNT(*) OVER() AS TotalRecords  -- Total for pagination
    FROM Employees
    WHERE (@DeptID IS NULL OR DepartmentID = @DeptID)
      AND Salary BETWEEN @MinSalary AND @MaxSalary
      AND (@NameSearch IS NULL OR 
           FirstName + ' ' + LastName LIKE '%' + @NameSearch + '%')
      AND IsActive = @IsActive
    ORDER BY 
        CASE WHEN @SortBy = 'LastName' AND @SortOrder = 'ASC' THEN LastName END ASC,
        CASE WHEN @SortBy = 'LastName' AND @SortOrder = 'DESC' THEN LastName END DESC,
        CASE WHEN @SortBy = 'Salary' AND @SortOrder = 'ASC' THEN Salary END ASC,
        CASE WHEN @SortBy = 'Salary' AND @SortOrder = 'DESC' THEN Salary END DESC,
        CASE WHEN @SortBy = 'HireDate' AND @SortOrder = 'ASC' THEN HireDate END ASC,
        CASE WHEN @SortBy = 'HireDate' AND @SortOrder = 'DESC' THEN HireDate END DESC
    OFFSET @Offset ROWS
    FETCH NEXT @PageSize ROWS ONLY;
END;
GO

-- Usage examples
EXEC usp_SearchEmployees;                                    -- All active, page 1
EXEC usp_SearchEmployees @DeptID = 5;                        -- IT department
EXEC usp_SearchEmployees @NameSearch = 'Khan', @PageSize = 10;
EXEC usp_SearchEmployees @MinSalary = 50000, @SortBy = 'Salary', @SortOrder = 'DESC';
```

---

## 🔹 3. Output Parameters

See also [[03 - Input and Output#Output Parameters]].

```sql
CREATE PROCEDURE usp_InsertEmployee
    @FirstName   VARCHAR(50),
    @LastName    VARCHAR(50),
    @Email       VARCHAR(100),
    @Salary      DECIMAL(10,2),
    @DeptID      INT,
    @NewEmpID    INT OUTPUT,              -- Returns new ID
    @StatusMsg   VARCHAR(200) OUTPUT      -- Returns status message
AS
BEGIN
    SET NOCOUNT ON;
    
    BEGIN TRY
        -- Validation
        IF EXISTS (SELECT 1 FROM Employees WHERE Email = @Email)
        BEGIN
            SET @NewEmpID = -1;
            SET @StatusMsg = 'Error: Email already exists.';
            RETURN -1;
        END
        
        -- Insert
        INSERT INTO Employees (FirstName, LastName, Email, Salary, DepartmentID, HireDate, IsActive)
        VALUES (@FirstName, @LastName, @Email, @Salary, @DeptID, GETDATE(), 1);
        
        SET @NewEmpID = SCOPE_IDENTITY();
        SET @StatusMsg = CONCAT('Employee created successfully with ID: ', @NewEmpID);
        RETURN 0;
        
    END TRY
    BEGIN CATCH
        SET @NewEmpID = -1;
        SET @StatusMsg = CONCAT('Error: ', ERROR_MESSAGE());
        RETURN -1;
    END CATCH
END;
GO

-- Calling with OUTPUT parameters
DECLARE @ID INT, @Msg VARCHAR(200), @ReturnCode INT;

EXEC @ReturnCode = usp_InsertEmployee
    @FirstName = 'Ali',
    @LastName = 'Ahmed',
    @Email = 'ali.ahmed@company.com',
    @Salary = 55000,
    @DeptID = 5,
    @NewEmpID = @ID OUTPUT,
    @StatusMsg = @Msg OUTPUT;

PRINT CONCAT('Return Code: ', @ReturnCode);
PRINT @Msg;
PRINT CONCAT('New Employee ID: ', @ID);
```

---

## 🔹 4. Error Handling in Stored Procedures

### Complete TRY/CATCH Pattern
```sql
CREATE PROCEDURE usp_TransferEmployee
    @EmployeeID INT,
    @NewDeptID  INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;  -- Auto-rollback on error
    
    BEGIN TRY
        BEGIN TRANSACTION;
        
        -- Validate employee exists
        IF NOT EXISTS (SELECT 1 FROM Employees WHERE EmployeeID = @EmployeeID)
            THROW 50001, 'Employee not found.', 1;
        
        -- Validate department exists
        IF NOT EXISTS (SELECT 1 FROM Departments WHERE DeptID = @NewDeptID)
            THROW 50002, 'Department not found.', 1;
        
        -- Get current department for audit
        DECLARE @OldDeptID INT;
        SELECT @OldDeptID = DepartmentID 
        FROM Employees 
        WHERE EmployeeID = @EmployeeID;
        
        -- Perform transfer
        UPDATE Employees 
        SET DepartmentID = @NewDeptID,
            ModifiedDate = GETDATE()
        WHERE EmployeeID = @EmployeeID;
        
        -- Audit trail
        INSERT INTO TransferHistory (EmployeeID, OldDeptID, NewDeptID, TransferDate)
        VALUES (@EmployeeID, @OldDeptID, @NewDeptID, GETDATE());
        
        COMMIT TRANSACTION;
        
        PRINT CONCAT('Employee ', @EmployeeID, ' transferred from dept ', 
                     @OldDeptID, ' to dept ', @NewDeptID);
        
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;
        
        -- Log error
        INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorProcedure, ErrorLine, ErrorDate)
        VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), ERROR_PROCEDURE(), ERROR_LINE(), GETDATE());
        
        -- Re-throw
        THROW;
    END CATCH
END;
GO
```

---

## 🔹 5. Dynamic SQL in Stored Procedures

### Safe Dynamic SQL with sp_executesql
```sql
CREATE PROCEDURE usp_DynamicSearch
    @TableName   SYSNAME,
    @ColumnName  SYSNAME,
    @SearchValue NVARCHAR(200)
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Validate table exists
    IF OBJECT_ID(@TableName) IS NULL
        THROW 50001, 'Table does not exist.', 1;
    
    -- Validate column exists
    IF NOT EXISTS (
        SELECT 1 FROM INFORMATION_SCHEMA.COLUMNS 
        WHERE TABLE_NAME = @TableName AND COLUMN_NAME = @ColumnName
    )
        THROW 50002, 'Column does not exist.', 1;
    
    -- Build and execute safe dynamic SQL
    DECLARE @SQL NVARCHAR(MAX);
    SET @SQL = N'SELECT * FROM ' + QUOTENAME(@TableName) 
             + N' WHERE ' + QUOTENAME(@ColumnName) + N' = @pValue';
    
    EXEC sp_executesql @SQL, N'@pValue NVARCHAR(200)', @pValue = @SearchValue;
END;
GO

EXEC usp_DynamicSearch 'Employees', 'LastName', 'Khan';
```

---

## 🔹 6. Temp Tables and Table Variables in SPs

```sql
CREATE PROCEDURE usp_GenerateReport
    @Year INT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Temp table for intermediate processing
    CREATE TABLE #MonthlySales (
        MonthNum    INT,
        MonthName   VARCHAR(20),
        TotalSales  DECIMAL(18,2),
        OrderCount  INT
    );
    
    -- Populate
    INSERT INTO #MonthlySales
    SELECT 
        MONTH(OrderDate),
        DATENAME(MONTH, OrderDate),
        SUM(TotalAmount),
        COUNT(*)
    FROM Orders
    WHERE YEAR(OrderDate) = @Year
    GROUP BY MONTH(OrderDate), DATENAME(MONTH, OrderDate);
    
    -- Result set 1: Monthly breakdown
    SELECT * FROM #MonthlySales ORDER BY MonthNum;
    
    -- Result set 2: Summary
    SELECT 
        @Year AS ReportYear,
        SUM(TotalSales) AS AnnualTotal,
        AVG(TotalSales) AS MonthlyAverage,
        MAX(TotalSales) AS BestMonth,
        MIN(TotalSales) AS WorstMonth,
        SUM(OrderCount) AS TotalOrders
    FROM #MonthlySales;
    
    -- Temp table auto-drops when SP ends, but explicit cleanup is good practice
    DROP TABLE #MonthlySales;
END;
GO
```

---

## 🔹 7. Nested Stored Procedures

```sql
CREATE PROCEDURE usp_ProcessOrder
    @CustomerID INT,
    @ProductID  INT,
    @Quantity   INT
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @OrderID INT;
    DECLARE @ReturnCode INT;
    
    -- Step 1: Validate customer (calls another SP)
    EXEC @ReturnCode = usp_ValidateCustomer @CustomerID;
    IF @ReturnCode <> 0
    BEGIN
        PRINT 'Customer validation failed.';
        RETURN -1;
    END
    
    -- Step 2: Check inventory (calls another SP)
    DECLARE @InStock BIT;
    EXEC usp_CheckInventory @ProductID, @Quantity, @InStock OUTPUT;
    IF @InStock = 0
    BEGIN
        PRINT 'Insufficient inventory.';
        RETURN -2;
    END
    
    -- Step 3: Create order
    EXEC usp_CreateOrder @CustomerID, @ProductID, @Quantity, @OrderID OUTPUT;
    
    -- Step 4: Send notification
    EXEC usp_SendOrderNotification @OrderID;
    
    PRINT CONCAT('Order processed successfully. OrderID: ', @OrderID);
    RETURN 0;
END;
GO
```

> [!note]
> SQL Server supports up to **32 levels** of stored procedure nesting. Check the current level with `@@NESTLEVEL`.

---

## 🔹 8. Stored Procedure with Transactions

```sql
CREATE PROCEDURE usp_BulkUpdateSalary
    @DeptID        INT,
    @PercentIncrease DECIMAL(5,2),
    @MaxBudget     DECIMAL(18,2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    
    DECLARE @TotalIncrease DECIMAL(18,2);
    DECLARE @AffectedRows INT;
    
    BEGIN TRY
        BEGIN TRANSACTION;
        
        -- Calculate total increase
        SELECT @TotalIncrease = SUM(Salary * @PercentIncrease / 100)
        FROM Employees
        WHERE DepartmentID = @DeptID AND IsActive = 1;
        
        -- Check budget
        IF @TotalIncrease > @MaxBudget
        BEGIN
            ROLLBACK TRANSACTION;
            THROW 50010, 'Salary increase exceeds budget limit.', 1;
        END
        
        -- Apply increase with audit
        UPDATE Employees
        SET Salary = Salary * (1 + @PercentIncrease / 100),
            ModifiedDate = GETDATE(),
            ModifiedBy = SUSER_SNAME()
        WHERE DepartmentID = @DeptID AND IsActive = 1;
        
        SET @AffectedRows = @@ROWCOUNT;
        
        -- Log the batch update
        INSERT INTO SalaryAudit (DeptID, PercentChange, TotalAmount, EmployeesAffected, UpdatedBy, UpdatedAt)
        VALUES (@DeptID, @PercentIncrease, @TotalIncrease, @AffectedRows, SUSER_SNAME(), GETDATE());
        
        COMMIT TRANSACTION;
        
        PRINT FORMATMESSAGE('Updated %d employees. Total increase: %s', 
                           @AffectedRows, CAST(@TotalIncrease AS VARCHAR));
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
GO
```

---

## 🔹 9. ALTER, DROP, and Metadata

### Modify an Existing Procedure
```sql
-- ALTER preserves permissions
ALTER PROCEDURE usp_HelloWorld
AS
BEGIN
    PRINT 'Hello from updated procedure!';
    PRINT CONCAT('Executed by: ', SUSER_SNAME(), ' at ', GETDATE());
END;
GO

-- CREATE OR ALTER (SQL Server 2016 SP1+) — best practice
CREATE OR ALTER PROCEDURE usp_HelloWorld
AS
BEGIN
    PRINT 'Hello from CREATE OR ALTER!';
END;
GO
```

### Drop a Procedure
```sql
DROP PROCEDURE IF EXISTS usp_HelloWorld;

-- Pre-2016 syntax
IF OBJECT_ID('usp_HelloWorld', 'P') IS NOT NULL
    DROP PROCEDURE usp_HelloWorld;
```

### View Procedure Information
```sql
-- View definition
EXEC sp_helptext 'usp_SearchEmployees';

-- Or from system view
SELECT definition FROM sys.sql_modules 
WHERE object_id = OBJECT_ID('usp_SearchEmployees');

-- List all procedures
SELECT 
    SCHEMA_NAME(schema_id) AS SchemaName,
    name AS ProcedureName,
    create_date,
    modify_date
FROM sys.procedures
ORDER BY modify_date DESC;

-- View parameters
SELECT 
    p.name AS ParameterName,
    TYPE_NAME(p.user_type_id) AS DataType,
    p.max_length,
    p.is_output,
    p.has_default_value,
    p.default_value
FROM sys.parameters p
WHERE p.object_id = OBJECT_ID('usp_SearchEmployees')
ORDER BY p.parameter_id;
```

---

## 🔹 10. Stored Procedure Options

### WITH ENCRYPTION
```sql
CREATE PROCEDURE usp_SecretLogic
WITH ENCRYPTION  -- Hides the procedure definition
AS
BEGIN
    SELECT 'This is secret logic';
END;
GO

-- sp_helptext will return: "The text for object 'usp_SecretLogic' is encrypted."
```

### WITH RECOMPILE
```sql
-- Recompile every time it's executed (useful for parameter sniffing issues)
CREATE PROCEDURE usp_VolatileQuery
    @FilterValue INT
WITH RECOMPILE
AS
BEGIN
    SELECT * FROM LargeTable WHERE ColumnX = @FilterValue;
END;
GO

-- Or recompile for a single execution
EXEC usp_VolatileQuery @FilterValue = 42 WITH RECOMPILE;
```

### WITH EXECUTE AS
```sql
-- Execute under a different security context
CREATE PROCEDURE usp_AdminOperation
WITH EXECUTE AS 'dbo'  -- Runs as dbo regardless of caller
AS
BEGIN
    SELECT * FROM sys.server_principals;
END;
GO
```

---

## 🔹 11. System Stored Procedures (Commonly Used)

| Procedure | Purpose |
|-----------|---------|
| `sp_help 'TableName'` | Shows table structure, indexes, constraints |
| `sp_helptext 'ObjectName'` | Shows object definition (SP, function, view) |
| `sp_depends 'ObjectName'` | Shows object dependencies |
| `sp_columns 'TableName'` | Lists columns in a table |
| `sp_tables` | Lists all tables in the database |
| `sp_who` / `sp_who2` | Shows active connections |
| `sp_lock` | Shows current locks |
| `sp_rename 'OldName', 'NewName'` | Renames an object |
| `sp_executesql @SQL` | Executes parameterized dynamic SQL |
| `sp_configure` | Shows/changes server configuration |
| `sp_addmessage` | Adds custom error messages |

```sql
-- Examples
EXEC sp_help 'Employees';
EXEC sp_helptext 'usp_SearchEmployees';
EXEC sp_rename 'usp_OldName', 'usp_NewName';
EXEC sp_who2;
```

---

## 🔹 12. Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Use `SET NOCOUNT ON` | Leave it off (causes extra network traffic) |
| Use `SET XACT_ABORT ON` with transactions | Rely on manual rollback alone |
| Use meaningful names (`usp_GetOrdersByDate`) | Use `sp_` prefix or vague names |
| Use `CREATE OR ALTER` | Use `IF EXISTS DROP; CREATE` |
| Use `sp_executesql` for dynamic SQL | Concatenate strings with `EXEC()` |
| Validate inputs at the start | Trust caller input blindly |
| Use `TRY/CATCH` for error handling | Ignore errors |
| Use `SCOPE_IDENTITY()` | Use `@@IDENTITY` |
| Comment complex logic | Leave uncommented procedures |
| Use schema prefix (`dbo.usp_`) | Rely on default schema resolution |

---

## 🏷️ Tags
#sql #storedprocedures #procedures #tsql #programmability

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[04 - User Defined Functions]] | **Next →** [[06 - Triggers]]
