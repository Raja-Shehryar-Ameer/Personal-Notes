# 🏗️ DDL Operations (Data Definition Language)

> **Navigation:** [[00 - Index]] → DDL Operations
> **Previous:** [[07 - DML Operations]] | **Next:** [[09 - Date Functions]]

---

## 📌 What is DDL?

DDL statements **define and modify the database structure** (schema). These statements are what [[06 - Triggers#DDL Triggers|DDL Triggers]] respond to.

| Statement | Purpose |
|-----------|---------|
| `CREATE` | Create new objects (tables, views, indexes, etc.) |
| `ALTER` | Modify existing objects |
| `DROP` | Remove objects |
| `TRUNCATE` | Remove all rows from a table (resets identity) |

---

## 🔹 1. CREATE DATABASE

```sql
-- Basic
CREATE DATABASE CompanyDB;
GO

-- With options
CREATE DATABASE CompanyDB
ON PRIMARY (
    NAME = 'CompanyDB_Data',
    FILENAME = 'C:\SQLData\CompanyDB.mdf',
    SIZE = 100MB,
    MAXSIZE = 10GB,
    FILEGROWTH = 50MB
)
LOG ON (
    NAME = 'CompanyDB_Log',
    FILENAME = 'C:\SQLData\CompanyDB.ldf',
    SIZE = 50MB,
    MAXSIZE = 5GB,
    FILEGROWTH = 25MB
);
GO

USE CompanyDB;
GO
```

---

## 🔹 2. CREATE TABLE

### Basic Table
```sql
CREATE TABLE Employees (
    EmployeeID    INT IDENTITY(1,1) PRIMARY KEY,
    FirstName     VARCHAR(50) NOT NULL,
    LastName      VARCHAR(50) NOT NULL,
    Email         VARCHAR(100) UNIQUE NOT NULL,
    Phone         VARCHAR(20),
    Salary        DECIMAL(10,2) DEFAULT 30000,
    DepartmentID  INT,
    ManagerID     INT,
    HireDate      DATE DEFAULT GETDATE(),
    IsActive      BIT DEFAULT 1,
    CreatedAt     DATETIME2 DEFAULT SYSDATETIME(),
    ModifiedAt    DATETIME2
);
```

### All Constraint Types
```sql
CREATE TABLE Orders (
    -- PRIMARY KEY constraint (clustered by default)
    OrderID       INT IDENTITY(1,1),
    
    -- NOT NULL constraint
    OrderDate     DATE NOT NULL DEFAULT GETDATE(),
    
    -- FOREIGN KEY constraint
    CustomerID    INT NOT NULL,
    EmployeeID    INT,
    
    -- CHECK constraint
    TotalAmount   DECIMAL(18,2) CHECK (TotalAmount >= 0),
    Discount      DECIMAL(5,2) DEFAULT 0 CHECK (Discount BETWEEN 0 AND 50),
    
    -- Computed column
    NetAmount     AS (TotalAmount - (TotalAmount * Discount / 100)) PERSISTED,
    
    Status        VARCHAR(20) DEFAULT 'Pending' 
                  CHECK (Status IN ('Pending', 'Processing', 'Shipped', 'Delivered', 'Cancelled')),
    
    -- Named constraints
    CONSTRAINT PK_Orders PRIMARY KEY CLUSTERED (OrderID),
    CONSTRAINT FK_Orders_Customer FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    CONSTRAINT FK_Orders_Employee FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
        ON DELETE SET NULL
        ON UPDATE CASCADE,
    CONSTRAINT UQ_Orders_Date_Customer UNIQUE (OrderDate, CustomerID),
    CONSTRAINT CK_Orders_Amount CHECK (TotalAmount > 0 OR Status = 'Cancelled')
);
```

### Foreign Key Actions

| Action | ON DELETE | ON UPDATE |
|--------|-----------|-----------|
| `NO ACTION` | Error if child rows exist (default) | Error if referenced |
| `CASCADE` | Delete child rows too | Update child FK values |
| `SET NULL` | Set child FK to NULL | Set child FK to NULL |
| `SET DEFAULT` | Set child FK to default | Set child FK to default |

### Composite Primary Key
```sql
CREATE TABLE OrderDetails (
    OrderID    INT NOT NULL,
    ProductID  INT NOT NULL,
    Quantity   INT NOT NULL CHECK (Quantity > 0),
    UnitPrice  DECIMAL(10,2) NOT NULL,
    LineTotal  AS (Quantity * UnitPrice) PERSISTED,
    
    CONSTRAINT PK_OrderDetails PRIMARY KEY (OrderID, ProductID),
    CONSTRAINT FK_OD_Order FOREIGN KEY (OrderID) REFERENCES Orders(OrderID) ON DELETE CASCADE,
    CONSTRAINT FK_OD_Product FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);
```

---

## 🔹 3. ALTER TABLE

### Add Columns
```sql
-- Add single column
ALTER TABLE Employees
ADD MiddleName VARCHAR(50);

-- Add multiple columns
ALTER TABLE Employees
ADD 
    DateOfBirth DATE,
    Gender CHAR(1) CHECK (Gender IN ('M', 'F')),
    Address NVARCHAR(200),
    PostalCode VARCHAR(10);
```

### Drop Columns
```sql
ALTER TABLE Employees
DROP COLUMN MiddleName;

-- Drop column with constraint
ALTER TABLE Employees
DROP CONSTRAINT CK_Gender;  -- Drop constraint first
ALTER TABLE Employees
DROP COLUMN Gender;
```

### Modify Columns
```sql
-- Change data type
ALTER TABLE Employees
ALTER COLUMN Phone VARCHAR(30);

-- Change to NOT NULL
ALTER TABLE Employees
ALTER COLUMN LastName VARCHAR(100) NOT NULL;

-- Change to NULL
ALTER TABLE Employees
ALTER COLUMN Phone VARCHAR(30) NULL;
```

### Add/Drop Constraints
```sql
-- Add PRIMARY KEY
ALTER TABLE Employees
ADD CONSTRAINT PK_Employees PRIMARY KEY (EmployeeID);

-- Add FOREIGN KEY
ALTER TABLE Employees
ADD CONSTRAINT FK_Emp_Dept 
FOREIGN KEY (DepartmentID) REFERENCES Departments(DeptID);

-- Add CHECK constraint
ALTER TABLE Employees
ADD CONSTRAINT CK_Salary CHECK (Salary >= 0);

-- Add DEFAULT constraint
ALTER TABLE Employees
ADD CONSTRAINT DF_IsActive DEFAULT 1 FOR IsActive;

-- Add UNIQUE constraint
ALTER TABLE Employees
ADD CONSTRAINT UQ_Email UNIQUE (Email);

-- Drop constraint
ALTER TABLE Employees
DROP CONSTRAINT CK_Salary;
```

---

## 🔹 4. CREATE INDEX

### Clustered Index
```sql
-- Only ONE per table (usually the PRIMARY KEY)
CREATE CLUSTERED INDEX IX_Employees_EmployeeID
ON Employees(EmployeeID);
```

### Non-Clustered Index
```sql
-- Basic
CREATE NONCLUSTERED INDEX IX_Employees_LastName
ON Employees(LastName);

-- Composite index
CREATE NONCLUSTERED INDEX IX_Employees_Dept_Salary
ON Employees(DepartmentID, Salary DESC);

-- Unique index
CREATE UNIQUE NONCLUSTERED INDEX IX_Employees_Email
ON Employees(Email)
WHERE Email IS NOT NULL;  -- Filtered index

-- Covering index (INCLUDE columns)
CREATE NONCLUSTERED INDEX IX_Employees_DeptCovering
ON Employees(DepartmentID)
INCLUDE (FirstName, LastName, Salary);  -- Avoids key lookup
```

### Filtered Index
```sql
-- Index only active employees (smaller, faster)
CREATE NONCLUSTERED INDEX IX_Employees_Active
ON Employees(LastName, FirstName)
WHERE IsActive = 1;
```

### Drop Index
```sql
DROP INDEX IX_Employees_LastName ON Employees;
DROP INDEX IF EXISTS IX_Employees_LastName ON Employees;
```

---

## 🔹 5. CREATE VIEW

```sql
-- Basic view
CREATE VIEW vw_ActiveEmployees
AS
SELECT 
    e.EmployeeID,
    e.FirstName + ' ' + e.LastName AS FullName,
    e.Email,
    e.Salary,
    d.DeptName,
    d.Location,
    m.FirstName + ' ' + m.LastName AS ManagerName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID
LEFT JOIN Employees m ON e.ManagerID = m.EmployeeID
WHERE e.IsActive = 1;
GO

-- Usage
SELECT * FROM vw_ActiveEmployees WHERE DeptName = 'IT';
```

### View with CHECK OPTION
```sql
CREATE VIEW vw_ITEmployees
AS
SELECT EmployeeID, FirstName, LastName, Salary, DepartmentID
FROM Employees
WHERE DepartmentID = 5
WITH CHECK OPTION;  -- Prevents inserts/updates that violate the WHERE clause
GO

-- This will FAIL (DepartmentID = 3, not 5):
INSERT INTO vw_ITEmployees (FirstName, LastName, Salary, DepartmentID)
VALUES ('Test', 'User', 50000, 3);
```

### Schema-Bound View (Required for Indexed Views)
```sql
CREATE VIEW vw_DeptSalarySummary
WITH SCHEMABINDING  -- Prevents changes to underlying tables
AS
SELECT 
    DepartmentID,
    COUNT_BIG(*) AS EmployeeCount,
    SUM(Salary) AS TotalSalary
FROM dbo.Employees
GROUP BY DepartmentID;
GO

-- Create index on the view (Materialized/Indexed View)
CREATE UNIQUE CLUSTERED INDEX IX_vwDeptSummary
ON vw_DeptSalarySummary(DepartmentID);
```

---

## 🔹 6. CREATE SCHEMA

```sql
CREATE SCHEMA HR AUTHORIZATION dbo;
GO

CREATE TABLE HR.Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50)
);

-- Move an existing table to a new schema
ALTER SCHEMA HR TRANSFER dbo.Employees;
```

---

## 🔹 7. Temporal Tables (SQL Server 2016+)

System-versioned temporal tables automatically track row history — a modern alternative to history [[06 - Triggers|triggers]].

```sql
-- Create temporal table
CREATE TABLE Employees (
    EmployeeID    INT PRIMARY KEY,
    FirstName     VARCHAR(50),
    LastName      VARCHAR(50),
    Salary        DECIMAL(10,2),
    DepartmentID  INT,
    
    -- System-time columns
    ValidFrom     DATETIME2 GENERATED ALWAYS AS ROW START NOT NULL,
    ValidTo       DATETIME2 GENERATED ALWAYS AS ROW END NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.EmployeesHistory));
GO

-- Updates automatically create history records
UPDATE Employees SET Salary = 60000 WHERE EmployeeID = 101;

-- Query history
SELECT * FROM Employees FOR SYSTEM_TIME ALL
WHERE EmployeeID = 101
ORDER BY ValidFrom;

-- Query as of a specific point in time
SELECT * FROM Employees FOR SYSTEM_TIME AS OF '2026-01-15T10:00:00';

-- Query a time range
SELECT * FROM Employees FOR SYSTEM_TIME 
BETWEEN '2026-01-01' AND '2026-06-30'
WHERE EmployeeID = 101;
```

---

## 🔹 8. DROP Statements

```sql
-- Drop with IF EXISTS (SQL Server 2016+)
DROP TABLE IF EXISTS Employees;
DROP VIEW IF EXISTS vw_ActiveEmployees;
DROP INDEX IF EXISTS IX_Employees_LastName ON Employees;
DROP PROCEDURE IF EXISTS usp_GetEmployees;
DROP FUNCTION IF EXISTS dbo.fn_CalculateAge;
DROP TRIGGER IF EXISTS trg_Employees_Audit;
DROP SCHEMA IF EXISTS HR;
DROP DATABASE IF EXISTS TestDB;

-- Pre-2016 pattern
IF OBJECT_ID('Employees', 'U') IS NOT NULL
    DROP TABLE Employees;

IF OBJECT_ID('vw_ActiveEmployees', 'V') IS NOT NULL
    DROP VIEW vw_ActiveEmployees;
```

### Object Type Codes

| Code | Object Type |
|------|-------------|
| `U` | User table |
| `V` | View |
| `P` | Stored procedure |
| `FN` | Scalar function |
| `IF` | Inline table-valued function |
| `TF` | Multi-statement table-valued function |
| `TR` | Trigger |

---

## 🔹 9. RENAME Objects

```sql
-- Rename table
EXEC sp_rename 'OldTableName', 'NewTableName';

-- Rename column
EXEC sp_rename 'Employees.PhoneNumber', 'Phone', 'COLUMN';

-- Rename index
EXEC sp_rename 'Employees.IX_OldName', 'IX_NewName', 'INDEX';
```

> [!warning]
> `sp_rename` does NOT update references in views, procedures, or triggers. Update those manually after renaming.

---

## 🔹 10. Information Schema Queries

```sql
-- List all tables
SELECT TABLE_SCHEMA, TABLE_NAME, TABLE_TYPE
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_SCHEMA, TABLE_NAME;

-- List columns of a table
SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH,
       IS_NULLABLE, COLUMN_DEFAULT
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Employees'
ORDER BY ORDINAL_POSITION;

-- List all constraints
SELECT tc.TABLE_NAME, tc.CONSTRAINT_NAME, tc.CONSTRAINT_TYPE,
       kcu.COLUMN_NAME
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS tc
LEFT JOIN INFORMATION_SCHEMA.KEY_COLUMN_USAGE kcu 
    ON tc.CONSTRAINT_NAME = kcu.CONSTRAINT_NAME
WHERE tc.TABLE_NAME = 'Employees';

-- List all foreign keys
SELECT 
    fk.name AS FK_Name,
    OBJECT_NAME(fk.parent_object_id) AS ChildTable,
    COL_NAME(fkc.parent_object_id, fkc.parent_column_id) AS ChildColumn,
    OBJECT_NAME(fk.referenced_object_id) AS ParentTable,
    COL_NAME(fkc.referenced_object_id, fkc.referenced_column_id) AS ParentColumn
FROM sys.foreign_keys fk
INNER JOIN sys.foreign_key_columns fkc ON fk.object_id = fkc.constraint_object_id;
```

---

## 🏷️ Tags
#sql #ddl #create #alter #drop #tables #indexes #views #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[07 - DML Operations]] | **Next →** [[09 - Date Functions]]
