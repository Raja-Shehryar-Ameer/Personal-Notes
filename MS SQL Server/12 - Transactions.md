# 🔒 Transactions in MS SQL Server

> **Navigation:** [[00 - Index]] → Transactions
> **Related:** [[07 - DML Operations]] | [[05 - Stored Procedures]] | [[06 - Triggers]]

---

## 📌 What Are Transactions?

A transaction is a **logical unit of work** — a sequence of one or more SQL statements that are executed as a **single, atomic operation**. Either **all statements succeed** (COMMIT) or **all are undone** (ROLLBACK).

### The ACID Properties

| Property | Meaning | Example |
|----------|---------|---------|
| **A**tomicity | All or nothing — entire transaction succeeds or fails | Transfer $500: both debit AND credit must happen |
| **C**onsistency | Database moves from one valid state to another | Constraints are never violated |
| **I**solation | Concurrent transactions don't interfere | Two users updating same row don't see partial changes |
| **D**urability | Committed changes survive crashes/restarts | Data is written to disk after COMMIT |

---

## 🔹 1. Transaction Control Statements

| Statement | Purpose |
|-----------|---------|
| `BEGIN TRANSACTION` | Start a transaction |
| `COMMIT TRANSACTION` | Save all changes permanently |
| `ROLLBACK TRANSACTION` | Undo all changes |
| `SAVE TRANSACTION` | Create a savepoint for partial rollback |
| `@@TRANCOUNT` | Check nesting level of transactions |
| `SET XACT_ABORT` | Auto-rollback on error |

---

## 🔹 2. Implicit vs Explicit vs Auto-Commit Transactions

### Auto-Commit (Default Mode)
Every individual statement is automatically committed.

```sql
-- Each statement is its own transaction (auto-committed)
INSERT INTO Employees (FirstName, LastName) VALUES ('Ali', 'Khan');
-- ✅ Committed immediately

UPDATE Employees SET Salary = 50000 WHERE EmployeeID = 1;
-- ✅ Committed immediately

-- If the UPDATE fails, the INSERT is NOT rolled back
```

### Explicit Transactions
You manually control when to begin, commit, or rollback.

```sql
BEGIN TRANSACTION;

    INSERT INTO Employees (FirstName, LastName, Salary) VALUES ('Sara', 'Ahmed', 55000);
    UPDATE Departments SET EmpCount = EmpCount + 1 WHERE DeptID = 5;

COMMIT TRANSACTION;
-- Both statements are committed together
```

### Implicit Transactions
Every statement automatically starts a transaction, but you must manually COMMIT.

```sql
SET IMPLICIT_TRANSACTIONS ON;

INSERT INTO Employees (FirstName) VALUES ('Test');
-- Transaction started automatically but NOT committed!

COMMIT;  -- You must explicitly commit

SET IMPLICIT_TRANSACTIONS OFF;  -- Return to auto-commit mode
```

> [!warning]
> `IMPLICIT_TRANSACTIONS ON` is dangerous — forgetting to COMMIT leaves open transactions that block other users. Avoid in production.

---

## 🔹 3. BEGIN TRANSACTION

```sql
-- Full syntax
BEGIN TRANSACTION;
-- or
BEGIN TRAN;
-- or with a name
BEGIN TRANSACTION TransferFunds;
-- or shorthand
BEGIN TRAN TransferFunds;
```

### Named Transactions
```sql
BEGIN TRANSACTION SalaryUpdate;

UPDATE Employees SET Salary = Salary * 1.10 WHERE DepartmentID = 5;

COMMIT TRANSACTION SalaryUpdate;
-- Name in COMMIT is optional but helps readability
```

> [!note]
> Transaction names are for **readability only**. Only the outermost transaction name matters. Nested transaction names are ignored by SQL Server.

---

## 🔹 4. COMMIT TRANSACTION

`COMMIT` makes all changes permanent. After commit, changes **cannot be undone**.

```sql
BEGIN TRANSACTION;

    -- Transfer money between accounts
    UPDATE Accounts SET Balance = Balance - 5000 WHERE AccountID = 101;
    UPDATE Accounts SET Balance = Balance + 5000 WHERE AccountID = 202;
    
    -- Log the transfer
    INSERT INTO TransferLog (FromAccount, ToAccount, Amount, TransferDate)
    VALUES (101, 202, 5000, GETDATE());

COMMIT TRANSACTION;
-- All three statements are now permanent
```

### Checking Before Commit
```sql
BEGIN TRANSACTION;

    UPDATE Employees SET Salary = Salary * 1.50 WHERE DepartmentID = 5;
    
    -- Verify the changes before committing
    SELECT EmployeeID, FirstName, Salary 
    FROM Employees 
    WHERE DepartmentID = 5;
    
    -- If results look good:
    COMMIT TRANSACTION;
    
    -- If something is wrong, you could ROLLBACK instead:
    -- ROLLBACK TRANSACTION;
```

---

## 🔹 5. ROLLBACK TRANSACTION

`ROLLBACK` **undoes all changes** back to the beginning of the transaction.

```sql
BEGIN TRANSACTION;

    DELETE FROM Employees WHERE DepartmentID = 99;
    PRINT CONCAT('Rows deleted: ', @@ROWCOUNT);
    
    -- Oops! Wrong department!
    ROLLBACK TRANSACTION;
    -- All deleted rows are restored

PRINT 'Transaction rolled back. No data was lost.';
```

### Rollback on Error
```sql
BEGIN TRANSACTION;

BEGIN TRY
    -- Step 1
    INSERT INTO Orders (CustomerID, OrderDate) VALUES (1, GETDATE());
    DECLARE @OrderID INT = SCOPE_IDENTITY();
    
    -- Step 2
    INSERT INTO OrderDetails (OrderID, ProductID, Qty, Price)
    VALUES (@OrderID, 101, 5, 999.99);
    
    -- Step 3 (might fail — e.g., insufficient stock)
    UPDATE Products SET Stock = Stock - 5 WHERE ProductID = 101;
    
    IF EXISTS (SELECT 1 FROM Products WHERE ProductID = 101 AND Stock < 0)
    BEGIN
        RAISERROR('Insufficient stock!', 16, 1);
    END
    
    COMMIT TRANSACTION;
    PRINT 'Order placed successfully.';
    
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    PRINT CONCAT('Error: ', ERROR_MESSAGE());
    PRINT 'All changes have been rolled back.';
END CATCH;
```

---

## 🔹 6. SAVE TRANSACTION (Savepoints)

Savepoints allow **partial rollbacks** — undo part of a transaction without undoing everything.

```sql
BEGIN TRANSACTION;

    -- Step 1: Create order (keep this)
    INSERT INTO Orders (CustomerID, OrderDate, Status)
    VALUES (1, GETDATE(), 'New');
    DECLARE @OrderID INT = SCOPE_IDENTITY();
    PRINT CONCAT('Order created: ', @OrderID);

    SAVE TRANSACTION SavePoint_AfterOrder;

    -- Step 2: Add item 1 (keep this)
    INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (@OrderID, 101, 2);
    
    SAVE TRANSACTION SavePoint_AfterItem1;

    -- Step 3: Add item 2 (oops, wrong product!)
    INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (@OrderID, 999, 1);
    
    -- Undo only item 2
    ROLLBACK TRANSACTION SavePoint_AfterItem1;
    PRINT 'Rolled back to after item 1.';
    
    -- Step 3 (retry): Add correct item 2
    INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (@OrderID, 102, 1);

COMMIT TRANSACTION;
-- Order + Item 1 + Item 2 (corrected) are all committed
```

### Savepoints in Loops
```sql
BEGIN TRANSACTION;

DECLARE @i INT = 1;

WHILE @i <= 10
BEGIN
    SAVE TRANSACTION BatchSavePoint;
    
    BEGIN TRY
        -- Process each record
        INSERT INTO ProcessedData (BatchNum, Data, ProcessedAt)
        VALUES (@i, CONCAT('Batch ', @i), GETDATE());
        
        -- Simulate random failure
        IF @i = 5
            THROW 50001, 'Simulated failure in batch 5', 1;
            
        PRINT CONCAT('Batch ', @i, ' succeeded.');
    END TRY
    BEGIN CATCH
        ROLLBACK TRANSACTION BatchSavePoint;
        PRINT CONCAT('Batch ', @i, ' FAILED: ', ERROR_MESSAGE(), ' — skipped.');
        
        -- Log the failure
        INSERT INTO FailedBatches (BatchNum, ErrorMessage, FailedAt)
        VALUES (@i, ERROR_MESSAGE(), GETDATE());
    END CATCH
    
    SET @i += 1;
END

COMMIT TRANSACTION;
-- Batches 1-4 and 6-10 are committed. Batch 5 was rolled back.
```

> [!important]
> - `ROLLBACK TRANSACTION SavePointName` rolls back to the savepoint but keeps the transaction **open**.
> - `ROLLBACK TRANSACTION` (without name) rolls back the **entire** transaction.
> - `COMMIT` after a savepoint rollback commits everything that wasn't rolled back.

---

## 🔹 7. @@TRANCOUNT

Tracks the **nesting level** of transactions.

```sql
PRINT @@TRANCOUNT;    -- 0 (no active transaction)

BEGIN TRANSACTION;
PRINT @@TRANCOUNT;    -- 1

    BEGIN TRANSACTION;
    PRINT @@TRANCOUNT;    -- 2

        BEGIN TRANSACTION;
        PRINT @@TRANCOUNT;    -- 3

        COMMIT TRANSACTION;
        PRINT @@TRANCOUNT;    -- 2 (decremented by 1)

    COMMIT TRANSACTION;
    PRINT @@TRANCOUNT;    -- 1

COMMIT TRANSACTION;
PRINT @@TRANCOUNT;    -- 0 (fully committed)
```

### Nested Transaction Rules

> [!caution]
> SQL Server nested transactions are **not truly independent**:
> - Each `BEGIN TRAN` increments `@@TRANCOUNT` by 1
> - Each `COMMIT` decrements `@@TRANCOUNT` by 1
> - Data is **only committed when `@@TRANCOUNT` reaches 0**
> - A single `ROLLBACK` (without savepoint) rolls back **everything** and sets `@@TRANCOUNT` to 0

```sql
BEGIN TRANSACTION;       -- @@TRANCOUNT = 1
    BEGIN TRANSACTION;   -- @@TRANCOUNT = 2
    COMMIT;              -- @@TRANCOUNT = 1 (NOT actually committed!)
    
    ROLLBACK;            -- @@TRANCOUNT = 0 — EVERYTHING rolled back!
    -- The inner COMMIT is meaningless because the outer ROLLBACK undoes all
```

### Safe Pattern with @@TRANCOUNT
```sql
CREATE PROCEDURE usp_SafeTransaction
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @TranStarted BIT = 0;
    
    -- Only start a transaction if one isn't already active
    IF @@TRANCOUNT = 0
    BEGIN
        BEGIN TRANSACTION;
        SET @TranStarted = 1;
    END
    
    BEGIN TRY
        -- Your logic here
        INSERT INTO LogTable (Message) VALUES ('Processing...');
        
        -- Only commit if WE started the transaction
        IF @TranStarted = 1
            COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        -- Only rollback if WE started the transaction
        IF @TranStarted = 1 AND @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;
        
        THROW;
    END CATCH
END;
GO
```

---

## 🔹 8. SET XACT_ABORT

When `ON`, any runtime error **automatically rolls back** the entire transaction.

```sql
SET XACT_ABORT ON;  -- Recommended for all stored procedures with transactions

BEGIN TRANSACTION;

    INSERT INTO Orders (CustomerID, OrderDate) VALUES (1, GETDATE());
    INSERT INTO OrderDetails (OrderID, ProductID, Qty) VALUES (NULL, 101, 5);  -- FAILS!
    -- With XACT_ABORT ON: automatic ROLLBACK + batch termination
    -- With XACT_ABORT OFF: only this statement fails, transaction stays open (dangerous!)

COMMIT TRANSACTION;  -- Never reached if error occurred with XACT_ABORT ON
```

### XACT_ABORT ON vs OFF

| Scenario | `XACT_ABORT OFF` (default) | `XACT_ABORT ON` |
|----------|---------------------------|-----------------|
| Statement error occurs | Only that statement fails; transaction stays open | Entire transaction rolled back; batch stops |
| Constraint violation | Statement fails; next statement runs | Entire transaction rolled back |
| Deadlock | Transaction rolled back | Transaction rolled back |
| TRY/CATCH behavior | Error caught in CATCH | Error caught in CATCH (but transaction is doomed) |
| Orphaned transactions | ⚠️ Possible (locks held!) | ❌ Not possible |

> [!tip] Best Practice
> **Always use `SET XACT_ABORT ON`** in stored procedures that contain transactions. This prevents orphaned transactions that hold locks indefinitely.

### Doomed Transactions
```sql
SET XACT_ABORT ON;

BEGIN TRANSACTION;

BEGIN TRY
    INSERT INTO Orders VALUES (NULL);  -- Fails
END TRY
BEGIN CATCH
    -- Transaction is "doomed" — cannot commit, can only rollback
    PRINT XACT_STATE();  -- Returns -1 (uncommittable)
    
    IF XACT_STATE() = -1
        ROLLBACK TRANSACTION;
    
    PRINT ERROR_MESSAGE();
END CATCH;
```

---

## 🔹 9. XACT_STATE()

Returns the state of the current transaction.

| Value | Meaning | Can COMMIT? | Can ROLLBACK? |
|-------|---------|-------------|---------------|
| `1` | Active, committable transaction | ✅ Yes | ✅ Yes |
| `0` | No active transaction | N/A | N/A |
| `-1` | Active, uncommittable (doomed) | ❌ No | ✅ Must ROLLBACK |

```sql
BEGIN TRY
    BEGIN TRANSACTION;
    
    -- Some work
    INSERT INTO Employees (FirstName) VALUES ('Test');
    
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() = -1
    BEGIN
        PRINT 'Transaction is doomed — rolling back.';
        ROLLBACK TRANSACTION;
    END
    ELSE IF XACT_STATE() = 1
    BEGIN
        PRINT 'Transaction is still committable — rolling back anyway due to error.';
        ROLLBACK TRANSACTION;
    END
    
    THROW;
END CATCH;
```

---

## 🔹 10. Transaction Isolation Levels

Isolation levels control **how transactions interact with each other** — the tradeoff between data consistency and concurrency (performance).

### Setting Isolation Level
```sql
-- Session level (affects all subsequent queries)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Query level (table hint)
SELECT * FROM Employees WITH (NOLOCK);       -- Same as READ UNCOMMITTED
SELECT * FROM Employees WITH (HOLDLOCK);     -- Same as SERIALIZABLE
SELECT * FROM Employees WITH (READCOMMITTED);
```

### The Five Isolation Levels

#### 1. READ UNCOMMITTED (Lowest Isolation)
```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Can read data that other transactions haven't committed yet (dirty reads)
SELECT * FROM Employees;
-- May see uncommitted changes from other transactions

-- Equivalent to:
SELECT * FROM Employees WITH (NOLOCK);
```

**Concurrency issues allowed:** Dirty reads ✅, Non-repeatable reads ✅, Phantoms ✅

> [!warning]
> Use `READ UNCOMMITTED` / `NOLOCK` only for reporting queries where accuracy isn't critical. Never use for financial or transactional data.

#### 2. READ COMMITTED (Default)
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Only reads committed data. Shared locks released immediately after read.
SELECT * FROM Employees;  -- Only sees committed data
```

**Concurrency issues allowed:** Dirty reads ❌, Non-repeatable reads ✅, Phantoms ✅

#### 3. REPEATABLE READ
```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

BEGIN TRANSACTION;
    SELECT * FROM Employees WHERE DeptID = 5;  -- Locks these rows
    
    WAITFOR DELAY '00:00:10';  -- Simulate delay
    
    -- Re-reading gives SAME results (rows are locked)
    SELECT * FROM Employees WHERE DeptID = 5;
COMMIT;
```

**Concurrency issues allowed:** Dirty reads ❌, Non-repeatable reads ❌, Phantoms ✅

#### 4. SERIALIZABLE (Highest Lock-Based Isolation)
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRANSACTION;
    SELECT * FROM Employees WHERE DeptID = 5;
    -- Locks the RANGE, preventing new rows matching the WHERE clause
    
    WAITFOR DELAY '00:00:10';
    
    -- No new rows can appear (phantoms prevented)
    SELECT * FROM Employees WHERE DeptID = 5;
COMMIT;
```

**Concurrency issues allowed:** Dirty reads ❌, Non-repeatable reads ❌, Phantoms ❌

#### 5. SNAPSHOT (Optimistic — Row Versioning)
```sql
-- Enable for the database first (one-time setup)
ALTER DATABASE CompanyDB SET ALLOW_SNAPSHOT_ISOLATION ON;

SET TRANSACTION ISOLATION LEVEL SNAPSHOT;

BEGIN TRANSACTION;
    -- Reads a consistent snapshot from the start of the transaction
    SELECT * FROM Employees;
    
    WAITFOR DELAY '00:00:10';
    
    -- Still sees the same data, even if other transactions committed changes
    SELECT * FROM Employees;
COMMIT;
```

**Concurrency issues allowed:** Dirty reads ❌, Non-repeatable reads ❌, Phantoms ❌

> [!note]
> SNAPSHOT uses **row versioning in tempdb** instead of locks. Great for read-heavy workloads but uses more tempdb space.

### READ COMMITTED SNAPSHOT ISOLATION (RCSI)
```sql
-- Most modern databases use this as default
ALTER DATABASE CompanyDB SET READ_COMMITTED_SNAPSHOT ON;

-- Now READ COMMITTED uses row versioning instead of locks
-- No code changes needed — it's transparent
-- Readers don't block writers, writers don't block readers
```

### Comparison Table

| Issue | READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE | SNAPSHOT |
|-------|:---:|:---:|:---:|:---:|:---:|
| Dirty Read | ⚠️ Yes | ❌ No | ❌ No | ❌ No | ❌ No |
| Non-Repeatable Read | ⚠️ Yes | ⚠️ Yes | ❌ No | ❌ No | ❌ No |
| Phantom Read | ⚠️ Yes | ⚠️ Yes | ⚠️ Yes | ❌ No | ❌ No |
| Blocking | None | Low | Medium | High | None |
| Deadlock Risk | None | Low | Medium | High | Low |
| tempdb Usage | None | None | None | None | High |

### Concurrency Issues Explained

```
DIRTY READ:
  Transaction A updates a row but hasn't committed.
  Transaction B reads the uncommitted value.
  Transaction A rolls back.
  Transaction B now has data that never existed!

NON-REPEATABLE READ:
  Transaction A reads a row.
  Transaction B updates that row and commits.
  Transaction A reads the same row again — gets different value!

PHANTOM READ:
  Transaction A reads rows WHERE Salary > 50000 (gets 10 rows).
  Transaction B inserts a new row with Salary = 60000 and commits.
  Transaction A re-runs the same query — gets 11 rows!
```

---

## 🔹 11. Locking and Lock Hints

### Lock Types

| Lock | Description | Compatible With |
|------|-------------|-----------------|
| **Shared (S)** | Read lock — multiple readers allowed | Other Shared locks |
| **Exclusive (X)** | Write lock — no other access allowed | Nothing |
| **Update (U)** | Intent to update — prevents deadlocks | Shared locks |
| **Intent (IS/IX/SIX)** | Signals intent at table level | Varies |
| **Schema (Sch-S/Sch-M)** | Schema read/modify locks | Varies |

### Table Hints
```sql
-- No locks (dirty reads)
SELECT * FROM Employees WITH (NOLOCK);

-- Hold shared lock until end of transaction
SELECT * FROM Employees WITH (HOLDLOCK);

-- Force exclusive lock (for reads — unusual)
SELECT * FROM Employees WITH (XLOCK);

-- Row-level locking
SELECT * FROM Employees WITH (ROWLOCK);

-- Table-level locking
SELECT * FROM Employees WITH (TABLOCK);

-- Table-level exclusive lock
SELECT * FROM Employees WITH (TABLOCKX);

-- Update lock (prevents conversion deadlocks)
SELECT * FROM Employees WITH (UPDLOCK) WHERE EmployeeID = 101;

-- Read past locked rows (skip locked)
SELECT * FROM Employees WITH (READPAST) WHERE IsProcessed = 0;
```

### Practical: Read-Then-Update Pattern (Prevent Race Conditions)
```sql
BEGIN TRANSACTION;

    -- Lock the row for update (other sessions wait)
    DECLARE @CurrentStock INT;
    
    SELECT @CurrentStock = Stock 
    FROM Products WITH (UPDLOCK, ROWLOCK)
    WHERE ProductID = 101;
    
    IF @CurrentStock >= 5
    BEGIN
        UPDATE Products SET Stock = Stock - 5 WHERE ProductID = 101;
        INSERT INTO OrderDetails (ProductID, Qty) VALUES (101, 5);
        PRINT 'Order placed.';
    END
    ELSE
    BEGIN
        PRINT 'Insufficient stock.';
    END

COMMIT TRANSACTION;
```

---

## 🔹 12. Deadlocks

A deadlock occurs when two transactions **block each other** in a circular dependency.

```
Transaction A: Locks Row 1, then waits for Row 2
Transaction B: Locks Row 2, then waits for Row 1
→ DEADLOCK! SQL Server kills one transaction (the "victim")
```

### Deadlock Example
```sql
-- Session 1:
BEGIN TRANSACTION;
UPDATE Employees SET Salary = 50000 WHERE EmployeeID = 1;  -- Locks row 1
WAITFOR DELAY '00:00:05';
UPDATE Employees SET Salary = 60000 WHERE EmployeeID = 2;  -- Waits for row 2
COMMIT;

-- Session 2 (simultaneously):
BEGIN TRANSACTION;
UPDATE Employees SET Salary = 70000 WHERE EmployeeID = 2;  -- Locks row 2
WAITFOR DELAY '00:00:05';
UPDATE Employees SET Salary = 80000 WHERE EmployeeID = 1;  -- Waits for row 1
COMMIT;
-- One session will be chosen as the deadlock victim → Error 1205
```

### Handling Deadlocks
```sql
CREATE PROCEDURE usp_DeadlockSafe
    @EmployeeID INT,
    @NewSalary DECIMAL(10,2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    
    DECLARE @RetryCount INT = 0;
    DECLARE @MaxRetries INT = 3;
    
    WHILE @RetryCount < @MaxRetries
    BEGIN
        BEGIN TRY
            BEGIN TRANSACTION;
            
            UPDATE Employees SET Salary = @NewSalary WHERE EmployeeID = @EmployeeID;
            
            COMMIT TRANSACTION;
            PRINT 'Update successful.';
            RETURN 0;  -- Success
        END TRY
        BEGIN CATCH
            IF @@TRANCOUNT > 0
                ROLLBACK TRANSACTION;
            
            -- Error 1205 = Deadlock victim
            IF ERROR_NUMBER() = 1205
            BEGIN
                SET @RetryCount += 1;
                PRINT CONCAT('Deadlock detected. Retry ', @RetryCount, ' of ', @MaxRetries);
                WAITFOR DELAY '00:00:01';  -- Wait before retrying
                CONTINUE;
            END
            
            -- Non-deadlock error — don't retry
            THROW;
        END CATCH
    END
    
    RAISERROR('Failed after %d deadlock retries.', 16, 1, @MaxRetries);
END;
GO
```

### Preventing Deadlocks

| Strategy | Description |
|----------|-------------|
| Access tables in same order | Always lock Table A before Table B |
| Keep transactions short | Less time holding locks |
| Use `NOLOCK` for reads | Where dirty reads are acceptable |
| Use `UPDLOCK` hints | Prevents lock escalation deadlocks |
| Use SNAPSHOT isolation | Row versioning avoids lock conflicts |
| Avoid user interaction in transactions | Never wait for user input during a transaction |

---

## 🔹 13. Distributed Transactions

For transactions spanning **multiple databases or servers**.

```sql
-- Requires MS DTC (Distributed Transaction Coordinator) service
BEGIN DISTRIBUTED TRANSACTION;

    -- Update local database
    UPDATE CompanyDB.dbo.Employees SET Status = 'Transferred' WHERE EmployeeID = 101;
    
    -- Update remote server
    UPDATE [RemoteServer].CompanyDB.dbo.Employees 
    SET Status = 'Received' WHERE EmployeeID = 101;

COMMIT TRANSACTION;
```

---

## 🔹 14. Transaction Log and Recovery

```sql
-- Check transaction log usage
DBCC SQLPERF(LOGSPACE);

-- View active transactions
SELECT 
    s.session_id,
    s.login_name,
    t.name AS TransactionName,
    t.transaction_begin_time,
    DATEDIFF(SECOND, t.transaction_begin_time, GETDATE()) AS DurationSec,
    CASE t.transaction_type
        WHEN 1 THEN 'Read/Write'
        WHEN 2 THEN 'Read-Only'
        WHEN 3 THEN 'System'
        WHEN 4 THEN 'Distributed'
    END AS TransactionType,
    CASE t.transaction_state
        WHEN 0 THEN 'Not initialized'
        WHEN 1 THEN 'Initialized (not started)'
        WHEN 2 THEN 'Active'
        WHEN 3 THEN 'Ended (read-only)'
        WHEN 4 THEN 'Commit started'
        WHEN 5 THEN 'Prepared'
        WHEN 6 THEN 'Committed'
        WHEN 7 THEN 'Rolling back'
        WHEN 8 THEN 'Rolled back'
    END AS TransactionState
FROM sys.dm_tran_active_transactions t
INNER JOIN sys.dm_tran_session_transactions st ON t.transaction_id = st.transaction_id
INNER JOIN sys.dm_exec_sessions s ON st.session_id = s.session_id;

-- Kill a blocking session (use with caution!)
-- KILL 55;
```

---

## 🔹 15. Complete Transaction Template

```sql
CREATE PROCEDURE usp_CompleteTransactionTemplate
    @Param1 INT,
    @Param2 VARCHAR(100)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    
    BEGIN TRY
        BEGIN TRANSACTION;
        
        -- ═══════════════════════════════
        -- 1. Validation
        -- ═══════════════════════════════
        IF @Param1 IS NULL
            THROW 50001, 'Param1 cannot be NULL.', 1;
        
        -- ═══════════════════════════════
        -- 2. Business Logic
        -- ═══════════════════════════════
        
        -- Step A
        INSERT INTO TableA (Col1) VALUES (@Param1);
        
        -- Step B
        UPDATE TableB SET Col2 = @Param2 WHERE Col1 = @Param1;
        
        -- Step C: Conditional
        IF @@ROWCOUNT = 0
            THROW 50002, 'No rows updated in TableB.', 1;
        
        -- ═══════════════════════════════
        -- 3. Audit / Logging
        -- ═══════════════════════════════
        INSERT INTO AuditLog (Action, Details, ActionBy, ActionAt)
        VALUES ('UPDATE', CONCAT('Param1=', @Param1), SUSER_SNAME(), GETDATE());
        
        -- ═══════════════════════════════
        -- 4. Commit
        -- ═══════════════════════════════
        COMMIT TRANSACTION;
        
        PRINT 'Transaction completed successfully.';
        RETURN 0;
        
    END TRY
    BEGIN CATCH
        -- ═══════════════════════════════
        -- 5. Error Handling
        -- ═══════════════════════════════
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

## 🔹 16. Quick Reference

```
┌────────────────────────────────────────────────────────┐
│                 Transaction Lifecycle                    │
├────────────────────────────────────────────────────────┤
│                                                         │
│   BEGIN TRANSACTION                                     │
│        │                                                │
│        ├── SAVE TRANSACTION sp1  (create savepoint)     │
│        │        │                                       │
│        │        ├── ROLLBACK TRAN sp1  (partial undo)   │
│        │        │                                       │
│        ├── Business Logic                               │
│        │                                                │
│        ├── Success? ──→ COMMIT TRANSACTION              │
│        │                                                │
│        └── Failure? ──→ ROLLBACK TRANSACTION            │
│                                                         │
└────────────────────────────────────────────────────────┘
```

---

## 🏷️ Tags
#sql #transactions #commit #rollback #savepoint #isolation #deadlock #acid #tsql

---

> **Navigation:** [[00 - Index]] | **Related:** [[07 - DML Operations]] | [[05 - Stored Procedures]]
