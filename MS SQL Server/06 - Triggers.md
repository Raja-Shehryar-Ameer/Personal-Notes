# 🎯 Triggers in MS SQL Server

> **Navigation:** [[00 - Index]] → Triggers
> **Previous:** [[05 - Stored Procedures]] | **Next:** [[07 - DML Operations]]

---

## 📌 What Are Triggers?

A trigger is a **special type of stored procedure** that automatically executes (fires) in response to certain events on a table, view, database, or server. Unlike [[05 - Stored Procedures|stored procedures]], triggers **cannot be called directly** — they run automatically.

### Types of Triggers

| Type | Fires On | Scope | Key Events |
|------|----------|-------|------------|
| **DML Trigger** | Data changes | Table / View | INSERT, UPDATE, DELETE |
| **DDL Trigger** | Schema changes | Database / Server | CREATE, ALTER, DROP |
| **LOGON Trigger** | User logon | Server | LOGON event |

### DML Trigger Sub-Types

| Sub-Type | When It Fires | Can Cancel? | Access to `inserted`/`deleted` |
|----------|--------------|-------------|-------------------------------|
| **AFTER** (FOR) | After the DML statement completes | ✅ Via ROLLBACK | ✅ Yes |
| **INSTEAD OF** | Replaces the DML statement entirely | ✅ (inherently) | ✅ Yes |

---

## 🔹 1. The `inserted` and `deleted` Virtual Tables

These are **magic tables** available inside DML triggers:

| Operation | `inserted` table | `deleted` table |
|-----------|-----------------|-----------------|
| **INSERT** | ✅ Contains new rows | ❌ Empty |
| **DELETE** | ❌ Empty | ✅ Contains removed rows |
| **UPDATE** | ✅ Contains new values | ✅ Contains old values |

```
INSERT:  inserted = new rows     | deleted = (empty)
DELETE:  inserted = (empty)      | deleted = removed rows
UPDATE:  inserted = new values   | deleted = old values
```

> [!important]
> `inserted` and `deleted` are **read-only** virtual tables. They exist only during trigger execution and cannot be modified.

---

## 🔹 2. AFTER INSERT Trigger

Fires after a new row is successfully inserted.

### Basic Example: Audit Log
```sql
-- Setup: Audit table
CREATE TABLE AuditLog (
    AuditID     INT IDENTITY(1,1) PRIMARY KEY,
    TableName   VARCHAR(100),
    Operation   VARCHAR(10),
    RecordID    INT,
    NewData     NVARCHAR(MAX),
    ChangedBy   VARCHAR(100),
    ChangedAt   DATETIME DEFAULT GETDATE()
);
GO

-- Trigger
CREATE TRIGGER trg_Employees_AfterInsert
ON Employees
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    INSERT INTO AuditLog (TableName, Operation, RecordID, NewData, ChangedBy)
    SELECT 
        'Employees',
        'INSERT',
        i.EmployeeID,
        CONCAT('Name: ', i.FirstName, ' ', i.LastName, 
               ' | Salary: ', i.Salary, 
               ' | Dept: ', i.DepartmentID),
        SUSER_SNAME()
    FROM inserted i;
END;
GO

-- Test it
INSERT INTO Employees (FirstName, LastName, Salary, DepartmentID)
VALUES ('Ali', 'Khan', 50000, 5);

-- Check audit log
SELECT * FROM AuditLog;
```

### Welcome Email Trigger (Inserting into Another Table)
```sql
CREATE TRIGGER trg_Employees_SendWelcome
ON Employees
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    INSERT INTO EmailQueue (Recipient, Subject, Body, ScheduledAt)
    SELECT 
        i.Email,
        'Welcome to the Company!',
        CONCAT('Dear ', i.FirstName, ', welcome aboard! Your employee ID is ', i.EmployeeID, '.'),
        GETDATE()
    FROM inserted i
    WHERE i.Email IS NOT NULL;
END;
GO
```

### Auto-Generate Employee Code
```sql
CREATE TRIGGER trg_Employees_GenerateCode
ON Employees
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    UPDATE e
    SET EmployeeCode = CONCAT('EMP-', 
        FORMAT(YEAR(GETDATE()), 'D4'), '-',
        FORMAT(i.EmployeeID, 'D5'))
    FROM Employees e
    INNER JOIN inserted i ON e.EmployeeID = i.EmployeeID
    WHERE e.EmployeeCode IS NULL;
END;
GO

-- After INSERT of EmployeeID 42:
-- EmployeeCode = 'EMP-2026-00042'
```

---

## 🔹 3. AFTER UPDATE Trigger

Fires after a row is updated. Both `inserted` (new values) and `deleted` (old values) are available.

### Track Salary Changes
```sql
CREATE TRIGGER trg_Employees_SalaryAudit
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Only fire if Salary column was actually changed
    IF NOT UPDATE(Salary)
        RETURN;
    
    INSERT INTO SalaryHistory (
        EmployeeID, OldSalary, NewSalary, 
        PercentChange, ChangedBy, ChangedAt
    )
    SELECT 
        i.EmployeeID,
        d.Salary AS OldSalary,
        i.Salary AS NewSalary,
        CASE 
            WHEN d.Salary = 0 THEN 0 
            ELSE ROUND((i.Salary - d.Salary) * 100.0 / d.Salary, 2) 
        END AS PercentChange,
        SUSER_SNAME(),
        GETDATE()
    FROM inserted i
    INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID
    WHERE i.Salary <> d.Salary;  -- Only if salary actually changed
END;
GO
```

### Prevent Excessive Salary Increase
```sql
CREATE TRIGGER trg_Employees_LimitRaise
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    IF NOT UPDATE(Salary) RETURN;
    
    -- Check if any employee got more than 50% raise
    IF EXISTS (
        SELECT 1
        FROM inserted i
        INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID
        WHERE d.Salary > 0 
          AND (i.Salary - d.Salary) * 100.0 / d.Salary > 50
    )
    BEGIN
        RAISERROR('Salary increase cannot exceed 50%% in a single update.', 16, 1);
        ROLLBACK TRANSACTION;
        RETURN;
    END
END;
GO

-- Test
UPDATE Employees SET Salary = 200000 WHERE EmployeeID = 101; -- Was 50000
-- Error: Salary increase cannot exceed 50% in a single update.
```

### Track All Column Changes (Generic Audit)
```sql
CREATE TRIGGER trg_Employees_FullAudit
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    INSERT INTO AuditLog (TableName, Operation, RecordID, NewData, ChangedBy)
    SELECT 
        'Employees',
        'UPDATE',
        i.EmployeeID,
        CONCAT(
            CASE WHEN i.FirstName <> d.FirstName 
                 THEN CONCAT('FirstName: ', d.FirstName, ' → ', i.FirstName, ' | ') ELSE '' END,
            CASE WHEN i.LastName <> d.LastName 
                 THEN CONCAT('LastName: ', d.LastName, ' → ', i.LastName, ' | ') ELSE '' END,
            CASE WHEN i.Salary <> d.Salary 
                 THEN CONCAT('Salary: ', d.Salary, ' → ', i.Salary, ' | ') ELSE '' END,
            CASE WHEN ISNULL(i.DepartmentID,0) <> ISNULL(d.DepartmentID,0) 
                 THEN CONCAT('DeptID: ', d.DepartmentID, ' → ', i.DepartmentID, ' | ') ELSE '' END,
            CASE WHEN i.Email <> d.Email 
                 THEN CONCAT('Email: ', d.Email, ' → ', i.Email) ELSE '' END
        ),
        SUSER_SNAME()
    FROM inserted i
    INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID;
END;
GO
```

---

## 🔹 4. AFTER DELETE Trigger

### Soft Delete (Move to Archive)
```sql
CREATE TRIGGER trg_Employees_ArchiveOnDelete
ON Employees
AFTER DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    INSERT INTO EmployeesArchive (
        OriginalEmployeeID, FirstName, LastName, Email,
        Salary, DepartmentID, HireDate, DeletedBy, DeletedAt
    )
    SELECT 
        d.EmployeeID, d.FirstName, d.LastName, d.Email,
        d.Salary, d.DepartmentID, d.HireDate, 
        SUSER_SNAME(), GETDATE()
    FROM deleted d;
    
    PRINT CONCAT(@@ROWCOUNT, ' employee(s) archived.');
END;
GO
```

### Prevent Deletion of Active Managers
```sql
CREATE TRIGGER trg_Employees_PreventManagerDelete
ON Employees
AFTER DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Check if any deleted employee is a manager of active employees
    IF EXISTS (
        SELECT 1
        FROM deleted d
        INNER JOIN Employees e ON e.ManagerID = d.EmployeeID
        WHERE e.IsActive = 1
    )
    BEGIN
        RAISERROR('Cannot delete an employee who is managing active team members. Reassign their reports first.', 16, 1);
        ROLLBACK TRANSACTION;
        RETURN;
    END
END;
GO
```

### Cascade Update Related Records
```sql
CREATE TRIGGER trg_Departments_OnDelete
ON Departments
AFTER DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Set employees in deleted department to "Unassigned" dept (ID = 0)
    UPDATE Employees
    SET DepartmentID = 0,
        ModifiedDate = GETDATE()
    WHERE DepartmentID IN (SELECT DeptID FROM deleted);
    
    -- Log
    INSERT INTO AuditLog (TableName, Operation, RecordID, NewData, ChangedBy)
    SELECT 'Departments', 'DELETE', d.DeptID, 
           CONCAT('Department deleted: ', d.DeptName),
           SUSER_SNAME()
    FROM deleted d;
END;
GO
```

---

## 🔹 5. Multi-Event Triggers (INSERT, UPDATE, DELETE)

A single trigger can handle multiple events.

```sql
CREATE TRIGGER trg_Employees_AllChanges
ON Employees
AFTER INSERT, UPDATE, DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @Action VARCHAR(10);
    
    -- Determine which action occurred
    SET @Action = CASE
        WHEN EXISTS (SELECT 1 FROM inserted) AND EXISTS (SELECT 1 FROM deleted) THEN 'UPDATE'
        WHEN EXISTS (SELECT 1 FROM inserted) THEN 'INSERT'
        WHEN EXISTS (SELECT 1 FROM deleted) THEN 'DELETE'
    END;
    
    -- Log the action
    IF @Action = 'INSERT'
    BEGIN
        INSERT INTO AuditLog (TableName, Operation, RecordID, ChangedBy)
        SELECT 'Employees', 'INSERT', EmployeeID, SUSER_SNAME() FROM inserted;
    END
    ELSE IF @Action = 'UPDATE'
    BEGIN
        INSERT INTO AuditLog (TableName, Operation, RecordID, NewData, ChangedBy)
        SELECT 'Employees', 'UPDATE', i.EmployeeID,
               CONCAT('Old Salary: ', d.Salary, ' → New: ', i.Salary),
               SUSER_SNAME()
        FROM inserted i INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID;
    END
    ELSE IF @Action = 'DELETE'
    BEGIN
        INSERT INTO AuditLog (TableName, Operation, RecordID, ChangedBy)
        SELECT 'Employees', 'DELETE', EmployeeID, SUSER_SNAME() FROM deleted;
    END
    
    PRINT CONCAT(@Action, ' operation logged at ', GETDATE());
END;
GO
```

---

## 🔹 6. INSTEAD OF Triggers

INSTEAD OF triggers **replace** the original operation. The original INSERT/UPDATE/DELETE does **not** happen unless you explicitly do it in the trigger body.

### INSTEAD OF INSERT (Validation + Custom Logic)
```sql
CREATE TRIGGER trg_Employees_InsteadOfInsert
ON Employees
INSTEAD OF INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Validate all rows
    IF EXISTS (SELECT 1 FROM inserted WHERE FirstName IS NULL OR LastName IS NULL)
    BEGIN
        RAISERROR('FirstName and LastName are required.', 16, 1);
        RETURN;
    END
    
    IF EXISTS (SELECT 1 FROM inserted i 
               INNER JOIN Employees e ON i.Email = e.Email)
    BEGIN
        RAISERROR('Duplicate email detected.', 16, 1);
        RETURN;
    END
    
    -- Perform the actual insert with modifications
    INSERT INTO Employees (FirstName, LastName, Email, Salary, DepartmentID, HireDate, IsActive, CreatedBy)
    SELECT 
        UPPER(LEFT(i.FirstName, 1)) + LOWER(SUBSTRING(i.FirstName, 2, LEN(i.FirstName))),
        UPPER(LEFT(i.LastName, 1)) + LOWER(SUBSTRING(i.LastName, 2, LEN(i.LastName))),
        LOWER(i.Email),
        ISNULL(i.Salary, 30000),   -- Default salary
        ISNULL(i.DepartmentID, 1), -- Default department
        ISNULL(i.HireDate, GETDATE()),
        1,                         -- Force active
        SUSER_SNAME()
    FROM inserted i;
    
    PRINT CONCAT(@@ROWCOUNT, ' employee(s) inserted with validation.');
END;
GO
```

### INSTEAD OF INSERT on a View (Enabling View Inserts)
```sql
-- Create a view joining two tables
CREATE VIEW vw_EmployeeDetails
AS
SELECT e.EmployeeID, e.FirstName, e.LastName, e.Salary,
       d.DeptName, d.Location
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID;
GO

-- Views with JOINs are NOT directly insertable, but INSTEAD OF makes it work
CREATE TRIGGER trg_vwEmpDetails_InsteadOfInsert
ON vw_EmployeeDetails
INSTEAD OF INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Insert into Employees table only
    INSERT INTO Employees (FirstName, LastName, Salary, DepartmentID)
    SELECT 
        i.FirstName, i.LastName, i.Salary,
        d.DeptID
    FROM inserted i
    INNER JOIN Departments d ON d.DeptName = i.DeptName;
END;
GO

-- Now this works!
INSERT INTO vw_EmployeeDetails (FirstName, LastName, Salary, DeptName)
VALUES ('Ali', 'Raza', 45000, 'IT');
```

### INSTEAD OF UPDATE (Prevent Certain Column Changes)
```sql
CREATE TRIGGER trg_Employees_InsteadOfUpdate
ON Employees
INSTEAD OF UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Prevent EmployeeID change
    IF UPDATE(EmployeeID)
    BEGIN
        RAISERROR('EmployeeID cannot be modified.', 16, 1);
        RETURN;
    END
    
    -- Prevent HireDate change (immutable field)
    IF UPDATE(HireDate)
    BEGIN
        RAISERROR('HireDate cannot be modified after creation.', 16, 1);
        RETURN;
    END
    
    -- Perform the update, skipping protected columns
    UPDATE e
    SET 
        FirstName = i.FirstName,
        LastName = i.LastName,
        Email = i.Email,
        Salary = i.Salary,
        DepartmentID = i.DepartmentID,
        IsActive = i.IsActive,
        ModifiedDate = GETDATE(),
        ModifiedBy = SUSER_SNAME()
    FROM Employees e
    INNER JOIN inserted i ON e.EmployeeID = i.EmployeeID;
END;
GO
```

### INSTEAD OF DELETE (Soft Delete Pattern)
```sql
CREATE TRIGGER trg_Employees_SoftDelete
ON Employees
INSTEAD OF DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Instead of actually deleting, mark as inactive
    UPDATE e
    SET IsActive = 0,
        DeactivatedDate = GETDATE(),
        DeactivatedBy = SUSER_SNAME()
    FROM Employees e
    INNER JOIN deleted d ON e.EmployeeID = d.EmployeeID;
    
    PRINT CONCAT(@@ROWCOUNT, ' employee(s) soft-deleted (deactivated).');
END;
GO

-- When user runs: DELETE FROM Employees WHERE EmployeeID = 101;
-- The row is NOT deleted — it's marked as IsActive = 0
```

---

## 🔹 7. AFTER vs INSTEAD OF — Comparison

| Feature | AFTER Trigger | INSTEAD OF Trigger |
|---------|---------------|-------------------|
| When it fires | After the DML statement | Replaces the DML statement |
| Original operation | ✅ Happens first | ❌ Does NOT happen |
| Can cancel | ✅ Via ROLLBACK | ✅ By not performing the action |
| On tables | ✅ Yes | ✅ Yes |
| On views | ❌ No | ✅ Yes (primary use case) |
| Multiple per event | ✅ Yes (multiple AFTER triggers) | ❌ Only ONE per event |
| Constraint checking | Before trigger fires | After trigger fires |
| Identity columns | ✅ Populated before trigger | ❌ Not populated (must insert manually) |

---

## 🔹 8. The UPDATE() Function in Triggers

`UPDATE(ColumnName)` returns `TRUE` if the column was included in the SET clause, even if the value didn't change.

```sql
CREATE TRIGGER trg_Employees_TrackChanges
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    IF UPDATE(Email)
        PRINT 'Email was modified';
    
    IF UPDATE(Salary)
        PRINT 'Salary was modified';
    
    IF UPDATE(DepartmentID)
    BEGIN
        PRINT 'Department transfer detected';
        -- Additional transfer logic...
    END
END;
GO
```

### COLUMNS_UPDATED() — Bitmask Version
```sql
CREATE TRIGGER trg_Employees_ColumnsBitmask
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- COLUMNS_UPDATED() returns a bitmask
    -- Column 1 = bit 1 (0x01), Column 2 = bit 2 (0x02), etc.
    
    -- Check if column 3 (e.g., Salary) was updated
    IF (COLUMNS_UPDATED() & CAST(4 AS VARBINARY(1))) > 0  -- 4 = 2^(3-1)
        PRINT 'Column 3 was in the UPDATE SET clause';
    
    -- More readable approach: use UPDATE() instead
END;
GO
```

> [!warning]
> `UPDATE(Column)` only checks if the column was **in the SET clause**, not whether the value actually changed. Always compare `inserted` vs `deleted` values for actual changes:
> ```sql
> -- Column was in SET clause AND value actually changed
> IF UPDATE(Salary) AND EXISTS (
>     SELECT 1 FROM inserted i 
>     INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID 
>     WHERE i.Salary <> d.Salary
> )
> ```

---

## 🔹 9. DDL Triggers (Database-Level)

DDL triggers fire on [[08 - DDL Operations|DDL events]] like `CREATE`, `ALTER`, `DROP`.

### Prevent Table Drops
```sql
CREATE TRIGGER trg_PreventTableDrop
ON DATABASE
FOR DROP_TABLE
AS
BEGIN
    PRINT 'WARNING: Table drops are not allowed in this database!';
    PRINT CONCAT('Attempted by: ', SUSER_SNAME(), ' at ', GETDATE());
    ROLLBACK;
END;
GO

-- Test
DROP TABLE Employees;
-- Error: Table drops are not allowed in this database!
```

### Log All Schema Changes
```sql
CREATE TRIGGER trg_LogSchemaChanges
ON DATABASE
FOR DDL_DATABASE_LEVEL_EVENTS
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @EventData XML = EVENTDATA();
    
    INSERT INTO SchemaChangeLog (
        EventType,
        ObjectName,
        ObjectType,
        SQLCommand,
        LoginName,
        EventDate
    )
    VALUES (
        @EventData.value('(/EVENT_INSTANCE/EventType)[1]', 'VARCHAR(100)'),
        @EventData.value('(/EVENT_INSTANCE/ObjectName)[1]', 'VARCHAR(256)'),
        @EventData.value('(/EVENT_INSTANCE/ObjectType)[1]', 'VARCHAR(100)'),
        @EventData.value('(/EVENT_INSTANCE/TSQLCommand/CommandText)[1]', 'NVARCHAR(MAX)'),
        @EventData.value('(/EVENT_INSTANCE/LoginName)[1]', 'VARCHAR(100)'),
        GETDATE()
    );
END;
GO
```

### EVENTDATA() XML Structure
```xml
<EVENT_INSTANCE>
    <EventType>CREATE_TABLE</EventType>
    <PostTime>2026-06-12T14:30:00.000</PostTime>
    <SPID>55</SPID>
    <ServerName>SQLSERVER01</ServerName>
    <LoginName>sa</LoginName>
    <UserName>dbo</UserName>
    <DatabaseName>CompanyDB</DatabaseName>
    <SchemaName>dbo</SchemaName>
    <ObjectName>TestTable</ObjectName>
    <ObjectType>TABLE</ObjectType>
    <TSQLCommand>
        <CommandText>CREATE TABLE TestTable (ID INT)</CommandText>
    </TSQLCommand>
</EVENT_INSTANCE>
```

### Prevent Index Drops During Business Hours
```sql
CREATE TRIGGER trg_PreventIndexDrop_BusinessHours
ON DATABASE
FOR DROP_INDEX
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @CurrentHour INT = DATEPART(HOUR, GETDATE());
    DECLARE @DayOfWeek INT = DATEPART(WEEKDAY, GETDATE());
    
    -- Block during business hours (Mon-Fri, 9 AM - 6 PM)
    IF @DayOfWeek BETWEEN 2 AND 6  -- Mon=2 to Fri=6
       AND @CurrentHour BETWEEN 9 AND 17
    BEGIN
        DECLARE @EventData XML = EVENTDATA();
        DECLARE @IndexName VARCHAR(256) = @EventData.value('(/EVENT_INSTANCE/ObjectName)[1]', 'VARCHAR(256)');
        
        RAISERROR('Index drops are not allowed during business hours (9 AM - 6 PM). Index: %s', 16, 1, @IndexName);
        ROLLBACK;
    END
END;
GO
```

### Common DDL Events

| Event Group | Individual Events |
|-------------|------------------|
| `DDL_TABLE_EVENTS` | CREATE_TABLE, ALTER_TABLE, DROP_TABLE |
| `DDL_VIEW_EVENTS` | CREATE_VIEW, ALTER_VIEW, DROP_VIEW |
| `DDL_PROCEDURE_EVENTS` | CREATE_PROCEDURE, ALTER_PROCEDURE, DROP_PROCEDURE |
| `DDL_FUNCTION_EVENTS` | CREATE_FUNCTION, ALTER_FUNCTION, DROP_FUNCTION |
| `DDL_TRIGGER_EVENTS` | CREATE_TRIGGER, ALTER_TRIGGER, DROP_TRIGGER |
| `DDL_INDEX_EVENTS` | CREATE_INDEX, ALTER_INDEX, DROP_INDEX |
| `DDL_DATABASE_LEVEL_EVENTS` | All database-level DDL events |

---

## 🔹 10. DDL Triggers (Server-Level)

Server-level triggers fire on server-wide events.

### Audit Database Creation/Deletion
```sql
CREATE TRIGGER trg_ServerAudit_Database
ON ALL SERVER
FOR CREATE_DATABASE, DROP_DATABASE, ALTER_DATABASE
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @EventData XML = EVENTDATA();
    
    INSERT INTO master.dbo.ServerAuditLog (
        EventType, DatabaseName, LoginName, SQLCommand, EventDate
    )
    VALUES (
        @EventData.value('(/EVENT_INSTANCE/EventType)[1]', 'VARCHAR(100)'),
        @EventData.value('(/EVENT_INSTANCE/DatabaseName)[1]', 'VARCHAR(256)'),
        @EventData.value('(/EVENT_INSTANCE/LoginName)[1]', 'VARCHAR(100)'),
        @EventData.value('(/EVENT_INSTANCE/TSQLCommand/CommandText)[1]', 'NVARCHAR(MAX)'),
        GETDATE()
    );
END;
GO
```

### Restrict Login Creation
```sql
CREATE TRIGGER trg_PreventLoginCreation
ON ALL SERVER
FOR CREATE_LOGIN
AS
BEGIN
    DECLARE @LoginName VARCHAR(100) = EVENTDATA().value(
        '(/EVENT_INSTANCE/ObjectName)[1]', 'VARCHAR(100)');
    DECLARE @Caller VARCHAR(100) = EVENTDATA().value(
        '(/EVENT_INSTANCE/LoginName)[1]', 'VARCHAR(100)');
    
    -- Only 'sa' or 'DBA_Admin' can create logins
    IF @Caller NOT IN ('sa', 'DBA_Admin')
    BEGIN
        RAISERROR('Only authorized DBAs can create new logins. Contact DBA team.', 16, 1);
        ROLLBACK;
    END
END;
GO
```

---

## 🔹 11. LOGON Triggers

LOGON triggers fire when a user session is established (after authentication, before session setup).

### Limit Concurrent Sessions Per User
```sql
CREATE TRIGGER trg_LimitUserSessions
ON ALL SERVER
FOR LOGON
AS
BEGIN
    DECLARE @LoginName SYSNAME = ORIGINAL_LOGIN();
    DECLARE @MaxSessions INT = 3;
    
    -- Skip for sysadmins
    IF IS_SRVROLEMEMBER('sysadmin') = 1
        RETURN;
    
    -- Count active sessions for this login
    DECLARE @SessionCount INT;
    SELECT @SessionCount = COUNT(*)
    FROM sys.dm_exec_sessions
    WHERE login_name = @LoginName
      AND is_user_process = 1;
    
    IF @SessionCount >= @MaxSessions
    BEGIN
        RAISERROR('Maximum concurrent sessions (%d) exceeded for login "%s".', 16, 1, @MaxSessions, @LoginName);
        ROLLBACK;  -- Prevents the logon
    END
END;
GO
```

### Block Logins During Maintenance Window
```sql
CREATE TRIGGER trg_MaintenanceWindow
ON ALL SERVER
FOR LOGON
AS
BEGIN
    -- Skip for sysadmins
    IF IS_SRVROLEMEMBER('sysadmin') = 1
        RETURN;
    
    DECLARE @CurrentHour INT = DATEPART(HOUR, GETDATE());
    
    -- Block non-admin logins between 2 AM and 4 AM
    IF @CurrentHour >= 2 AND @CurrentHour < 4
    BEGIN
        RAISERROR('System is under maintenance (2:00 AM - 4:00 AM). Please try later.', 16, 1);
        ROLLBACK;
    END
END;
GO
```

### Audit All Logins
```sql
CREATE TRIGGER trg_AuditLogins
ON ALL SERVER
FOR LOGON
AS
BEGIN
    INSERT INTO master.dbo.LoginAudit (
        LoginName, LoginTime, ClientHost, ApplicationName, SessionID
    )
    VALUES (
        ORIGINAL_LOGIN(),
        GETDATE(),
        HOST_NAME(),
        APP_NAME(),
        @@SPID
    );
END;
GO
```

> [!caution] LOGON Trigger Safety
> A buggy LOGON trigger can **lock everyone out** of the server, including admins!
> 
> **Recovery:** Connect via the Dedicated Administrator Connection (DAC):
> ```
> sqlcmd -S servername -d master -A
> ```
> Then disable/drop the trigger:
> ```sql
> DISABLE TRIGGER trg_LimitUserSessions ON ALL SERVER;
> ```

---

## 🔹 12. Nested and Recursive Triggers

### Nested Triggers
When a trigger modifies a table that has its own trigger, the second trigger fires. This is called **nesting** (up to 32 levels).

```sql
-- Trigger A on Table1 → modifies Table2 → Trigger B on Table2 fires

-- Check/set server option
EXEC sp_configure 'nested triggers';
-- Default is 1 (enabled)

-- Disable nested triggers
EXEC sp_configure 'nested triggers', 0;
RECONFIGURE;
```

### Recursive Triggers
When a trigger modifies **its own table**, the same trigger can fire again.

```sql
-- Enable recursive triggers for a database
ALTER DATABASE CompanyDB SET RECURSIVE_TRIGGERS ON;

-- Example: Auto-update tree hierarchy
CREATE TRIGGER trg_Categories_Recursive
ON Categories
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- When a category's path changes, update all children
    IF UPDATE(FullPath)
    BEGIN
        UPDATE c
        SET FullPath = REPLACE(c.FullPath, d.FullPath, i.FullPath)
        FROM Categories c
        INNER JOIN deleted d ON c.ParentID = d.CategoryID
        INNER JOIN inserted i ON c.ParentID = i.CategoryID
        WHERE c.FullPath LIKE d.FullPath + '%';
        -- This UPDATE fires this trigger again for the children's children
    END
END;
GO
```

> [!warning]
> Recursive triggers can cause **infinite loops**! Always include a termination condition. SQL Server stops at 32 levels and raises an error.

---

## 🔹 13. Trigger Execution Order

When multiple AFTER triggers exist for the same event:

```sql
-- Set first trigger to fire
EXEC sp_settriggerorder 
    @triggername = 'trg_Employees_Audit',
    @order = 'First',
    @stmttype = 'INSERT';

-- Set last trigger to fire
EXEC sp_settriggerorder 
    @triggername = 'trg_Employees_Notify',
    @order = 'Last',
    @stmttype = 'INSERT';

-- Others fire in undefined order between first and last
```

---

## 🔹 14. Managing Triggers

### Enable/Disable Triggers
```sql
-- Disable a specific trigger
DISABLE TRIGGER trg_Employees_AfterInsert ON Employees;

-- Enable it back
ENABLE TRIGGER trg_Employees_AfterInsert ON Employees;

-- Disable ALL triggers on a table
DISABLE TRIGGER ALL ON Employees;

-- Enable ALL triggers on a table
ENABLE TRIGGER ALL ON Employees;

-- Disable a database-level DDL trigger
DISABLE TRIGGER trg_PreventTableDrop ON DATABASE;

-- Disable a server-level trigger
DISABLE TRIGGER trg_LimitUserSessions ON ALL SERVER;
```

### Drop Triggers
```sql
-- Drop a DML trigger
DROP TRIGGER IF EXISTS trg_Employees_AfterInsert;

-- Drop a DDL trigger
DROP TRIGGER IF EXISTS trg_PreventTableDrop ON DATABASE;

-- Drop a server trigger
DROP TRIGGER IF EXISTS trg_LimitUserSessions ON ALL SERVER;
```

### View Trigger Information
```sql
-- List all DML triggers on a table
SELECT 
    t.name AS TriggerName,
    t.type_desc,
    OBJECT_NAME(t.parent_id) AS TableName,
    t.is_disabled,
    t.is_instead_of_trigger,
    m.definition
FROM sys.triggers t
INNER JOIN sys.sql_modules m ON t.object_id = m.object_id
WHERE t.parent_id = OBJECT_ID('Employees');

-- List all DDL triggers
SELECT name, type_desc, is_disabled, create_date
FROM sys.triggers
WHERE parent_class_desc = 'DATABASE';

-- List all server-level triggers
SELECT name, type_desc, is_disabled, create_date
FROM sys.server_triggers;

-- View trigger definition
EXEC sp_helptext 'trg_Employees_AfterInsert';
```

---

## 🔹 15. ALTER Triggers

```sql
ALTER TRIGGER trg_Employees_AfterInsert
ON Employees
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Updated logic
    INSERT INTO AuditLog (TableName, Operation, RecordID, ChangedBy, ChangedAt)
    SELECT 'Employees', 'INSERT', i.EmployeeID, SUSER_SNAME(), GETDATE()
    FROM inserted i;
    
    PRINT 'Trigger updated: now with timestamp.';
END;
GO

-- CREATE OR ALTER (SQL Server 2016 SP1+)
CREATE OR ALTER TRIGGER trg_Employees_AfterInsert
ON Employees
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    -- Latest logic here
END;
GO
```

---

## 🔹 16. Performance Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Keep triggers short and fast | Put complex business logic in triggers |
| Use `SET NOCOUNT ON` | Leave NOCOUNT off |
| Check `UPDATE(Column)` before processing | Process all columns every time |
| Compare `inserted` vs `deleted` for actual changes | Assume values changed just because UPDATE ran |
| Use set-based operations | Use cursors in triggers |
| Test with multi-row operations | Test only with single-row operations |
| Document all triggers thoroughly | Create undocumented "surprise" triggers |
| Consider using temporal tables instead | Use triggers for simple history tracking |

> [!tip] Consider Alternatives
> Before using triggers, consider:
> - **Temporal Tables** (SQL Server 2016+) for automatic history — see [[08 - DDL Operations#Temporal Tables]]
> - **Change Data Capture (CDC)** for tracking changes
> - **Constraints** for validation (faster than triggers)
> - **Computed columns** for derived values

---

## 🔹 17. Complete Example: Full Audit System

```sql
-- 1. Audit table
CREATE TABLE AuditTrail (
    AuditID      BIGINT IDENTITY(1,1) PRIMARY KEY,
    TableName    VARCHAR(100) NOT NULL,
    Operation    CHAR(1) NOT NULL,  -- I/U/D
    PrimaryKeyID INT,
    OldValues    NVARCHAR(MAX),     -- JSON
    NewValues    NVARCHAR(MAX),     -- JSON
    ChangedBy    VARCHAR(100) DEFAULT SUSER_SNAME(),
    ChangedAt    DATETIME2 DEFAULT SYSDATETIME(),
    AppName      VARCHAR(128) DEFAULT APP_NAME(),
    HostName     VARCHAR(128) DEFAULT HOST_NAME()
);
GO

-- 2. Universal audit trigger for Employees table
CREATE OR ALTER TRIGGER trg_Employees_AuditTrail
ON Employees
AFTER INSERT, UPDATE, DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @Action CHAR(1) = CASE
        WHEN EXISTS(SELECT 1 FROM inserted) AND EXISTS(SELECT 1 FROM deleted) THEN 'U'
        WHEN EXISTS(SELECT 1 FROM inserted) THEN 'I'
        ELSE 'D'
    END;
    
    -- INSERT audit
    IF @Action = 'I'
    BEGIN
        INSERT INTO AuditTrail (TableName, Operation, PrimaryKeyID, NewValues)
        SELECT 'Employees', 'I', EmployeeID,
            (SELECT i.* FOR JSON PATH, WITHOUT_ARRAY_WRAPPER)
        FROM inserted i;
    END
    
    -- UPDATE audit
    ELSE IF @Action = 'U'
    BEGIN
        INSERT INTO AuditTrail (TableName, Operation, PrimaryKeyID, OldValues, NewValues)
        SELECT 'Employees', 'U', i.EmployeeID,
            (SELECT d.* FOR JSON PATH, WITHOUT_ARRAY_WRAPPER),
            (SELECT i.* FOR JSON PATH, WITHOUT_ARRAY_WRAPPER)
        FROM inserted i
        INNER JOIN deleted d ON i.EmployeeID = d.EmployeeID;
    END
    
    -- DELETE audit
    ELSE
    BEGIN
        INSERT INTO AuditTrail (TableName, Operation, PrimaryKeyID, OldValues)
        SELECT 'Employees', 'D', EmployeeID,
            (SELECT d.* FOR JSON PATH, WITHOUT_ARRAY_WRAPPER)
        FROM deleted d;
    END
END;
GO
```

---

## 🏷️ Tags
#sql #triggers #dml #ddl #logon #audit #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[05 - Stored Procedures]] | **Next →** [[07 - DML Operations]]
