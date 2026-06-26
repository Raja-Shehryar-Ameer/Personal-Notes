# ✏️ DML Operations (Data Manipulation Language)

> **Navigation:** [[00 - Index]] → DML Operations
> **Previous:** [[06 - Triggers]] | **Next:** [[08 - DDL Operations]]

---

## 📌 What is DML?

DML statements **modify data** within tables. These are the statements that [[06 - Triggers|DML Triggers]] respond to.

| Statement | Purpose |
|-----------|---------|
| `INSERT` | Add new rows |
| `UPDATE` | Modify existing rows |
| `DELETE` | Remove rows |
| `MERGE` | Insert, update, or delete in one statement |
| `SELECT` | Read data (technically DQL, but often grouped with DML) |

---

## 🔹 1. INSERT

### Single Row Insert
```sql
-- Named columns (recommended)
INSERT INTO Employees (FirstName, LastName, Email, Salary, DepartmentID, HireDate)
VALUES ('Ahmed', 'Khan', 'ahmed.khan@company.com', 55000, 5, '2026-06-12');

-- All columns (must match table column order — fragile!)
INSERT INTO Employees
VALUES (DEFAULT, 'Sara', 'Ali', 'sara.ali@company.com', 60000, 3, '2026-06-12', 1, NULL);
```

### Multi-Row Insert
```sql
INSERT INTO Employees (FirstName, LastName, Salary, DepartmentID)
VALUES 
    ('Ali', 'Raza', 45000, 5),
    ('Fatima', 'Noor', 52000, 3),
    ('Usman', 'Shah', 48000, 5),
    ('Ayesha', 'Malik', 56000, 2);
```

### INSERT...SELECT (Copy from Another Table)
```sql
-- Copy active employees to archive
INSERT INTO EmployeesArchive (EmployeeID, FirstName, LastName, Salary)
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
WHERE IsActive = 0;
```

### INSERT with DEFAULT VALUES
```sql
-- Insert a row with all default/identity values
INSERT INTO LogTable DEFAULT VALUES;
```

### SELECT INTO (Create New Table from Query)
```sql
-- Creates a NEW table with the query results
SELECT EmployeeID, FirstName, LastName, Salary
INTO #TempHighEarners   -- New temp table
FROM Employees
WHERE Salary > 100000;

-- Create permanent table
SELECT * INTO Employees_Backup_20260612
FROM Employees;
```

### INSERT with OUTPUT (Capture Inserted Rows)
```sql
-- See [[03 - Input and Output#OUTPUT Clause]]
DECLARE @NewIDs TABLE (ID INT, Name VARCHAR(100));

INSERT INTO Employees (FirstName, LastName, Salary, DepartmentID)
OUTPUT inserted.EmployeeID, inserted.FirstName + ' ' + inserted.LastName
INTO @NewIDs
VALUES ('Kamran', 'Hussain', 50000, 5);

SELECT * FROM @NewIDs;
```

### INSERT with IDENTITY_INSERT
```sql
-- Explicitly set identity column values
SET IDENTITY_INSERT Employees ON;

INSERT INTO Employees (EmployeeID, FirstName, LastName, Salary, DepartmentID)
VALUES (999, 'System', 'Admin', 0, 1);

SET IDENTITY_INSERT Employees OFF;
```

---

## 🔹 2. UPDATE

### Basic Update
```sql
UPDATE Employees
SET Salary = 60000
WHERE EmployeeID = 101;
```

### Update Multiple Columns
```sql
UPDATE Employees
SET Salary = 65000,
    DepartmentID = 3,
    ModifiedDate = GETDATE(),
    ModifiedBy = SUSER_SNAME()
WHERE EmployeeID = 101;
```

### Update with Calculation
```sql
-- 10% salary increase for IT department
UPDATE Employees
SET Salary = Salary * 1.10
WHERE DepartmentID = 5;

-- Using CASE for conditional updates
UPDATE Employees
SET Salary = CASE
    WHEN Salary < 30000 THEN Salary * 1.20   -- 20% for lowest
    WHEN Salary < 60000 THEN Salary * 1.10   -- 10% for mid
    ELSE Salary * 1.05                        -- 5% for highest
END
WHERE IsActive = 1;
```

### Update with JOIN
```sql
-- Update employees based on department info
UPDATE e
SET e.Location = d.Location,
    e.DeptName = d.DeptName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID
WHERE d.Location = 'Lahore';
```

### Update with Subquery
```sql
-- Set salary to department average where below average
UPDATE Employees
SET Salary = (
    SELECT AVG(Salary) 
    FROM Employees e2 
    WHERE e2.DepartmentID = Employees.DepartmentID
)
WHERE Salary < (
    SELECT AVG(Salary) 
    FROM Employees e2 
    WHERE e2.DepartmentID = Employees.DepartmentID
);
```

### Update with OUTPUT (Track Changes)
```sql
DECLARE @Changes TABLE (
    EmpID INT, OldSalary DECIMAL(10,2), NewSalary DECIMAL(10,2)
);

UPDATE Employees
SET Salary = Salary * 1.10
OUTPUT deleted.EmployeeID, deleted.Salary, inserted.Salary
INTO @Changes
WHERE DepartmentID = 5;

SELECT * FROM @Changes;
```

### Update TOP N Rows
```sql
-- Update only the first 100 matching rows
UPDATE TOP (100) Employees
SET IsProcessed = 1
WHERE IsProcessed = 0;
```

---

## 🔹 3. DELETE

### Basic Delete
```sql
DELETE FROM Employees
WHERE EmployeeID = 101;
```

### Delete with JOIN
```sql
-- Delete employees in closed departments
DELETE e
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID
WHERE d.IsClosed = 1;
```

### Delete with Subquery
```sql
-- Delete employees with no orders
DELETE FROM Employees
WHERE EmployeeID NOT IN (
    SELECT DISTINCT SalesPersonID 
    FROM Orders 
    WHERE SalesPersonID IS NOT NULL
);
```

### Delete with OUTPUT (Archive Before Delete)
```sql
DELETE FROM Employees
OUTPUT deleted.* INTO EmployeesArchive
WHERE IsActive = 0 
  AND LastLoginDate < DATEADD(YEAR, -2, GETDATE());
```

### Delete TOP N
```sql
-- Delete oldest 1000 log entries
DELETE TOP (1000) FROM SystemLog
WHERE LogDate < DATEADD(MONTH, -6, GETDATE());
```

### TRUNCATE vs DELETE

| Feature | `DELETE` | `TRUNCATE` |
|---------|----------|------------|
| WHERE clause | ✅ Yes | ❌ No (removes ALL rows) |
| Fires triggers | ✅ Yes | ❌ No |
| Can be rolled back | ✅ Yes | ✅ Yes (if in transaction) |
| Identity reset | ❌ No | ✅ Yes (reseeds) |
| Logging | Row-by-row (slow) | Page-level (fast) |
| Speed | Slower | Much faster |
| Permission needed | DELETE | ALTER TABLE |

```sql
-- DELETE all rows (slow, logged per row, fires triggers)
DELETE FROM LogTable;

-- TRUNCATE all rows (fast, minimal logging, no triggers)
TRUNCATE TABLE LogTable;
```

---

## 🔹 4. MERGE (UPSERT)

`MERGE` combines INSERT, UPDATE, and DELETE into a single atomic statement.

### Basic MERGE
```sql
MERGE INTO Employees AS Target
USING StagingEmployees AS Source
ON Target.EmployeeID = Source.EmployeeID

-- Update existing records
WHEN MATCHED THEN
    UPDATE SET 
        Target.FirstName = Source.FirstName,
        Target.LastName = Source.LastName,
        Target.Salary = Source.Salary,
        Target.ModifiedDate = GETDATE()

-- Insert new records
WHEN NOT MATCHED BY TARGET THEN
    INSERT (FirstName, LastName, Salary, DepartmentID, HireDate)
    VALUES (Source.FirstName, Source.LastName, Source.Salary, Source.DepartmentID, GETDATE())

-- Delete records that exist in target but not in source
WHEN NOT MATCHED BY SOURCE THEN
    DELETE

-- OUTPUT clause to see what happened
OUTPUT 
    $action AS MergeAction,
    COALESCE(inserted.EmployeeID, deleted.EmployeeID) AS EmployeeID,
    inserted.FirstName AS NewFirstName,
    deleted.FirstName AS OldFirstName;
```

### Conditional MERGE
```sql
MERGE INTO Products AS t
USING StagingProducts AS s
ON t.ProductID = s.ProductID

WHEN MATCHED AND t.Price <> s.Price THEN  -- Only update if price changed
    UPDATE SET t.Price = s.Price, t.ModifiedDate = GETDATE()

WHEN MATCHED AND s.IsDiscontinued = 1 THEN  -- Remove discontinued
    DELETE

WHEN NOT MATCHED BY TARGET AND s.IsDiscontinued = 0 THEN  -- Add new active products
    INSERT (ProductName, Price, CategoryID)
    VALUES (s.ProductName, s.Price, s.CategoryID);
```

> [!warning]
> Always terminate MERGE with a semicolon (`;`). It's required (unlike most T-SQL statements).

---

## 🔹 5. Transactions with DML

```sql
BEGIN TRANSACTION;

BEGIN TRY
    -- Transfer $500 from Account A to Account B
    UPDATE Accounts SET Balance = Balance - 500 WHERE AccountID = 1;
    UPDATE Accounts SET Balance = Balance + 500 WHERE AccountID = 2;
    
    -- Verify no negative balance
    IF EXISTS (SELECT 1 FROM Accounts WHERE AccountID = 1 AND Balance < 0)
    BEGIN
        ROLLBACK TRANSACTION;
        THROW 50001, 'Insufficient funds.', 1;
    END
    
    COMMIT TRANSACTION;
    PRINT 'Transfer successful.';
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

### Save Points
```sql
BEGIN TRANSACTION;

INSERT INTO Orders (CustomerID, OrderDate) VALUES (1, GETDATE());

SAVE TRANSACTION SavePoint1;

INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (@@IDENTITY, 101, 5);
-- Oops, wrong product
ROLLBACK TRANSACTION SavePoint1;  -- Only rolls back to save point

INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (@@IDENTITY, 102, 5);

COMMIT TRANSACTION;
```

---

## 🏷️ Tags
#sql #dml #insert #update #delete #merge #transactions #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[06 - Triggers]] | **Next →** [[08 - DDL Operations]]
