# 🔤 String Functions in MS SQL Server

> **Navigation:** [[00 - Index]] → String Functions
> **Previous:** [[09 - Date Functions]] | **Next:** [[11 - Window Functions]]

---

## 📌 String Data Types

| Type | Max Length | Storage | Unicode |
|------|-----------|---------|---------|
| `CHAR(n)` | 8,000 | Fixed (padded with spaces) | ❌ |
| `VARCHAR(n)` | 8,000 | Variable | ❌ |
| `VARCHAR(MAX)` | 2 GB | Variable | ❌ |
| `NCHAR(n)` | 4,000 | Fixed (padded) | ✅ |
| `NVARCHAR(n)` | 4,000 | Variable | ✅ |
| `NVARCHAR(MAX)` | 2 GB | Variable | ✅ |

---

## 🔹 1. LEN and DATALENGTH

```sql
SELECT 
    LEN('Hello')              AS Len1,         -- 5
    LEN('Hello   ')           AS Len2,         -- 5 (trailing spaces ignored!)
    LEN('   Hello')           AS Len3,         -- 8 (leading spaces counted)
    DATALENGTH('Hello')       AS DataLen1,     -- 5 bytes (VARCHAR)
    DATALENGTH(N'Hello')      AS DataLen2,     -- 10 bytes (NVARCHAR = 2 bytes/char)
    DATALENGTH('Hello   ')    AS DataLen3;     -- 8 bytes (trailing spaces included!)
```

> [!note]
> `LEN()` excludes trailing spaces. `DATALENGTH()` includes them and returns byte count (not character count for Unicode).

---

## 🔹 2. LEFT, RIGHT, SUBSTRING

```sql
DECLARE @Text VARCHAR(50) = 'Hello World SQL';

SELECT 
    LEFT(@Text, 5)               AS LeftResult,    -- Hello
    RIGHT(@Text, 3)              AS RightResult,   -- SQL
    SUBSTRING(@Text, 7, 5)       AS SubResult,     -- World
    SUBSTRING(@Text, 7, 100)     AS SubSafe;       -- World SQL (no error if len exceeds)
```

### Practical Examples
```sql
-- Extract first name from "LastName, FirstName"
DECLARE @FullName VARCHAR(100) = 'Khan, Ahmed Ali';

SELECT 
    LEFT(@FullName, CHARINDEX(',', @FullName) - 1) AS LastName,     -- Khan
    LTRIM(SUBSTRING(@FullName, CHARINDEX(',', @FullName) + 1, 100)) AS FirstName; -- Ahmed Ali

-- Extract file extension
DECLARE @FileName VARCHAR(100) = 'report_2026.final.pdf';
SELECT RIGHT(@FileName, LEN(@FileName) - LEN(@FileName) + CHARINDEX('.', REVERSE(@FileName)) - 1) AS Extension;
-- pdf
```

---

## 🔹 3. CHARINDEX and PATINDEX

### CHARINDEX — Find Exact String Position
```sql
DECLARE @Text VARCHAR(100) = 'Hello World Hello SQL';

SELECT 
    CHARINDEX('World', @Text)      AS Pos1,        -- 7
    CHARINDEX('Hello', @Text)      AS FirstHello,   -- 1
    CHARINDEX('Hello', @Text, 2)   AS SecondHello,  -- 13 (start search from pos 2)
    CHARINDEX('xyz', @Text)        AS NotFound,     -- 0
    CHARINDEX('hello', @Text)      AS CaseSensitive;-- 1 (case-insensitive by default!)
```

### PATINDEX — Find Pattern Position (Supports Wildcards)
```sql
SELECT 
    PATINDEX('%World%', 'Hello World')     AS Pos1,    -- 7
    PATINDEX('%[0-9]%', 'Order#12345')     AS FirstDigit,  -- 7
    PATINDEX('%[A-Z][0-9]%', 'ItemA5xyz')  AS Pattern;     -- 5

-- Find first non-alphabetic character
SELECT PATINDEX('%[^a-zA-Z]%', 'Hello World!');  -- 6 (the space)
```

---

## 🔹 4. REPLACE and STUFF

### REPLACE — Replace All Occurrences
```sql
SELECT 
    REPLACE('Hello World', 'World', 'SQL')        AS R1,  -- Hello SQL
    REPLACE('aaa-bbb-ccc', '-', '/')               AS R2,  -- aaa/bbb/ccc
    REPLACE('Hello World Hello', 'Hello', 'Hi')    AS R3;  -- Hi World Hi

-- Remove specific characters
SELECT REPLACE(REPLACE(REPLACE('(555) 123-4567', '(', ''), ')', ''), '-', '') AS CleanPhone;
-- 555 1234567
```

### STUFF — Replace at Specific Position
```sql
-- STUFF(string, start, length_to_delete, replacement)
SELECT 
    STUFF('Hello World', 7, 5, 'SQL')    AS S1,  -- Hello SQL
    STUFF('1234567890', 4, 0, '-')        AS S2,  -- 123-4567890 (insert without delete)
    STUFF('ABCDEFG', 3, 2, 'XY')          AS S3;  -- ABXYEFG

-- Format phone number
DECLARE @Phone VARCHAR(10) = '0321456789';
SELECT STUFF(STUFF(@Phone, 5, 0, '-'), 9, 0, '-') AS Formatted;
-- 0321-456-789
```

---

## 🔹 5. UPPER, LOWER, and Case Manipulation

```sql
SELECT 
    UPPER('hello world')     AS Upper1,     -- HELLO WORLD
    LOWER('HELLO WORLD')     AS Lower1,     -- hello world
    UPPER(LEFT('hello', 1)) + LOWER(SUBSTRING('hello', 2, 100)) AS ProperCase;
    -- Hello
```

### Title Case Function
```sql
-- Convert 'AHMED ALI KHAN' → 'Ahmed Ali Khan'
CREATE FUNCTION dbo.fn_TitleCase(@Input VARCHAR(MAX))
RETURNS VARCHAR(MAX)
AS
BEGIN
    DECLARE @Output VARCHAR(MAX) = LOWER(@Input);
    DECLARE @i INT = 1;
    
    -- Capitalize first character
    SET @Output = UPPER(LEFT(@Output, 1)) + SUBSTRING(@Output, 2, LEN(@Output));
    
    -- Capitalize after each space
    WHILE CHARINDEX(' ', @Output, @i + 1) > 0
    BEGIN
        SET @i = CHARINDEX(' ', @Output, @i + 1);
        SET @Output = LEFT(@Output, @i) 
                    + UPPER(SUBSTRING(@Output, @i + 1, 1)) 
                    + SUBSTRING(@Output, @i + 2, LEN(@Output));
    END
    
    RETURN @Output;
END;
GO

SELECT dbo.fn_TitleCase('AHMED ALI KHAN');  -- Ahmed Ali Khan
```

---

## 🔹 6. LTRIM, RTRIM, and TRIM

```sql
SELECT 
    LTRIM('   Hello   ')         AS LTrimmed,     -- 'Hello   '
    RTRIM('   Hello   ')         AS RTrimmed,     -- '   Hello'
    LTRIM(RTRIM('   Hello   '))  AS BothTrimmed,  -- 'Hello'
    TRIM('   Hello   ')          AS Trimmed;      -- 'Hello' (SQL Server 2017+)
```

### TRIM with Characters (SQL Server 2017+)
```sql
SELECT 
    TRIM('x' FROM 'xxxHelloxxxx')        AS T1,  -- Hello
    TRIM('., ' FROM '...Hello, World..') AS T2,  -- Hello, World
    TRIM(LEADING '0' FROM '000123')      AS T3;  -- 123 (SQL Server 2022+)
```

---

## 🔹 7. CONCAT and CONCAT_WS

### CONCAT — Safe Concatenation (NULL-safe)
```sql
-- CONCAT auto-converts types and treats NULL as empty string
SELECT 
    CONCAT('Hello', ' ', 'World')           AS C1,  -- Hello World
    CONCAT('ID: ', 101, ' Name: ', 'Ali')   AS C2,  -- ID: 101 Name: Ali
    CONCAT('Value: ', NULL, ' end')          AS C3;  -- Value:  end (NULL → '')

-- Compare with + operator
SELECT 'Hello' + NULL + 'World';   -- NULL (entire expression is NULL!)
SELECT CONCAT('Hello', NULL, 'World');  -- HelloWorld
```

### CONCAT_WS — Concatenate with Separator (SQL Server 2017+)
```sql
-- WS = "With Separator"
SELECT 
    CONCAT_WS(', ', 'Ali', 'Khan', 'Lahore')     AS Address,    -- Ali, Khan, Lahore
    CONCAT_WS('-', '2026', '06', '12')             AS DateStr,    -- 2026-06-12
    CONCAT_WS(', ', 'Ali', NULL, 'Lahore')         AS WithNull;   -- Ali, Lahore (NULL skipped!)
```

### Building Full Addresses
```sql
SELECT 
    CONCAT_WS(', ',
        NULLIF(Address1, ''),
        NULLIF(Address2, ''),
        City,
        State,
        PostalCode,
        Country
    ) AS FullAddress
FROM Customers;
-- Skips any NULL or empty address lines
```

---

## 🔹 8. STRING_AGG (SQL Server 2017+)

Aggregates string values with a separator (like `GROUP_CONCAT` in MySQL).

```sql
-- Basic
SELECT STRING_AGG(FirstName, ', ') AS EmployeeList
FROM Employees
WHERE DepartmentID = 5;
-- Output: Ahmed, Sara, Ali, Usman

-- With ORDER BY (using WITHIN GROUP)
SELECT STRING_AGG(FirstName, ', ') WITHIN GROUP (ORDER BY FirstName) AS SortedList
FROM Employees
WHERE DepartmentID = 5;
-- Output: Ahmed, Ali, Sara, Usman

-- Grouped aggregation
SELECT 
    d.DeptName,
    STRING_AGG(e.FirstName, ', ') WITHIN GROUP (ORDER BY e.FirstName) AS Employees,
    COUNT(*) AS EmpCount
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DeptID
GROUP BY d.DeptName;
```

### Build CSV of Column Names
```sql
SELECT STRING_AGG(COLUMN_NAME, ', ') WITHIN GROUP (ORDER BY ORDINAL_POSITION)
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Employees';
-- Output: EmployeeID, FirstName, LastName, Email, Salary, DepartmentID, ...
```

---

## 🔹 9. STRING_SPLIT (SQL Server 2016+)

Splits a delimited string into rows.

```sql
-- Basic split
SELECT value FROM STRING_SPLIT('Apple,Banana,Cherry,Date', ',');
-- value
-- -------
-- Apple
-- Banana
-- Cherry
-- Date

-- With ordinal position (SQL Server 2022+)
SELECT value, ordinal FROM STRING_SPLIT('Apple,Banana,Cherry', ',', 1);
-- value   | ordinal
-- Apple   | 1
-- Banana  | 2
-- Cherry  | 3
```

### Practical: Filter by Comma-Separated IDs
```sql
CREATE PROCEDURE usp_GetEmployeesByIDs
    @IDList VARCHAR(MAX)  -- e.g., '101,102,105,110'
AS
BEGIN
    SELECT e.*
    FROM Employees e
    INNER JOIN STRING_SPLIT(@IDList, ',') s ON e.EmployeeID = CAST(s.value AS INT);
END;
GO

EXEC usp_GetEmployeesByIDs '101,102,105,110';
```

> [!note]
> For pre-2016 SQL Server, use a custom split function. See [[04 - User Defined Functions#Split String Function]].

---

## 🔹 10. REVERSE, REPLICATE, SPACE

```sql
SELECT 
    REVERSE('Hello')               AS Reversed,      -- olleH
    REPLICATE('Ab', 5)             AS Replicated,    -- AbAbAbAbAb
    REPLICATE('0', 5)              AS Zeros,         -- 00000
    SPACE(10)                      AS TenSpaces,     -- '          '
    'Hello' + SPACE(5) + 'World'   AS Spaced;        -- Hello     World
```

### Pad a Number with Leading Zeros
```sql
DECLARE @Num INT = 42;

-- Method 1: REPLICATE
SELECT REPLICATE('0', 5 - LEN(CAST(@Num AS VARCHAR))) + CAST(@Num AS VARCHAR) AS Padded;
-- 00042

-- Method 2: RIGHT (simpler)
SELECT RIGHT('00000' + CAST(@Num AS VARCHAR), 5) AS Padded;
-- 00042

-- Method 3: FORMAT (SQL Server 2012+)
SELECT FORMAT(@Num, 'D5') AS Padded;
-- 00042
```

### Check for Palindrome
```sql
DECLARE @Word VARCHAR(100) = 'madam';
SELECT CASE WHEN @Word = REVERSE(@Word) THEN 'Palindrome' ELSE 'Not Palindrome' END;
-- Palindrome
```

---

## 🔹 11. TRANSLATE (SQL Server 2017+)

Replaces characters one-to-one (like `tr` in Unix).

```sql
-- Replace multiple characters in one call
SELECT 
    TRANSLATE('Hello [World] (2026)', '[]()','    ') AS Cleaned,
    -- Hello  World   2026 
    
    TRANSLATE('2026/06/12', '/', '-') AS DateFormatted,
    -- 2026-06-12
    
    TRANSLATE('abc', 'abc', '123') AS Mapped;
    -- 123 (a→1, b→2, c→3)
```

### Compared with REPLACE
```sql
-- REPLACE: one pattern at a time
SELECT REPLACE(REPLACE(REPLACE('(555) 123-4567', '(', ''), ')', ''), '-', '');
-- 555 1234567

-- TRANSLATE: all at once (cleaner for single-character replacements)
SELECT TRANSLATE('(555) 123-4567', '()-', '   ');
-- 555  123 4567
```

---

## 🔹 12. ASCII, CHAR, UNICODE, NCHAR

```sql
SELECT 
    ASCII('A')      AS AsciiA,       -- 65
    ASCII('a')      AS Asciia,       -- 97
    ASCII('0')      AS Ascii0,       -- 48
    CHAR(65)        AS CharA,        -- A
    CHAR(10)        AS NewLine,      -- (newline character)
    CHAR(13)        AS CarReturn,    -- (carriage return)
    CHAR(9)         AS Tab,          -- (tab character)
    UNICODE(N'🌍')  AS EmojiCode,   -- 127757
    NCHAR(9786)     AS Smiley;       -- ☺
```

### Remove Non-Printable Characters
```sql
DECLARE @DirtyText VARCHAR(200) = 'Hello' + CHAR(13) + CHAR(10) + 'World' + CHAR(9) + '!';

SELECT REPLACE(REPLACE(REPLACE(@DirtyText, CHAR(13), ''), CHAR(10), ' '), CHAR(9), ' ') AS Clean;
-- Hello World !
```

---

## 🔹 13. FORMAT for Strings and Numbers

```sql
-- Number formatting
SELECT 
    FORMAT(1234567.89, 'N2')        AS Number1,      -- 1,234,567.89
    FORMAT(1234567.89, 'C', 'en-US') AS Currency,    -- $1,234,567.89
    FORMAT(0.1567, 'P1')            AS Percentage,   -- 15.7%
    FORMAT(255, 'X')                AS Hex,           -- FF
    FORMAT(42, 'D5')                AS Padded;        -- 00042

-- Date formatting — see [[09 - Date Functions#FORMAT]]
```

---

## 🔹 14. QUOTENAME and STRING_ESCAPE

### QUOTENAME — Safe Object Names
```sql
SELECT 
    QUOTENAME('Employees')           AS Q1,  -- [Employees]
    QUOTENAME('My Table')            AS Q2,  -- [My Table]
    QUOTENAME('Table''s Name')       AS Q3,  -- [Table's Name]
    QUOTENAME('Employees', '"')      AS Q4;  -- "Employees"

-- Use in dynamic SQL to prevent SQL injection
DECLARE @Table SYSNAME = 'Employees';
DECLARE @SQL NVARCHAR(MAX) = N'SELECT * FROM ' + QUOTENAME(@Table);
EXEC sp_executesql @SQL;
```

### STRING_ESCAPE (SQL Server 2016+)
```sql
-- Escape for JSON
SELECT STRING_ESCAPE('Hello "World" \n Tab	End', 'json') AS Escaped;
-- Hello \"World\" \\n Tab\tEnd
```

---

## 🔹 15. SOUNDEX and DIFFERENCE

Phonetic matching for fuzzy search.

```sql
SELECT 
    SOUNDEX('Smith')       AS S1,  -- S530
    SOUNDEX('Smyth')       AS S2,  -- S530 (same!)
    SOUNDEX('Ahmed')       AS S3,  -- A530
    DIFFERENCE('Smith', 'Smyth')  AS Similarity1,  -- 4 (0-4, 4=most similar)
    DIFFERENCE('Smith', 'Jones')  AS Similarity2;  -- 0 (completely different)

-- Fuzzy search
SELECT * FROM Employees
WHERE SOUNDEX(LastName) = SOUNDEX('Kan')  -- Finds Khan, Kan, Caan
   OR DIFFERENCE(LastName, 'Kan') >= 3;
```

---

## 🔹 16. Quick Reference Table

| Function | Purpose | Example |
|----------|---------|---------|
| `LEN()` | Character count (no trailing spaces) | `LEN('Hello')` → 5 |
| `DATALENGTH()` | Byte count (includes trailing spaces) | `DATALENGTH(N'Hi')` → 4 |
| `LEFT()` | Left n characters | `LEFT('Hello', 3)` → Hel |
| `RIGHT()` | Right n characters | `RIGHT('Hello', 3)` → llo |
| `SUBSTRING()` | Extract from position | `SUBSTRING('Hello', 2, 3)` → ell |
| `CHARINDEX()` | Find string position | `CHARINDEX('ll', 'Hello')` → 3 |
| `PATINDEX()` | Find pattern position | `PATINDEX('%[0-9]%', 'A1')` → 2 |
| `REPLACE()` | Replace all occurrences | `REPLACE('aab', 'a', 'x')` → xxb |
| `STUFF()` | Replace at position | `STUFF('ABC', 2, 1, 'XY')` → AXYC |
| `UPPER()` | To uppercase | `UPPER('hi')` → HI |
| `LOWER()` | To lowercase | `LOWER('HI')` → hi |
| `LTRIM/RTRIM/TRIM` | Remove spaces | `TRIM('  hi  ')` → hi |
| `CONCAT()` | NULL-safe concatenation | `CONCAT('a', NULL, 'b')` → ab |
| `CONCAT_WS()` | Concat with separator | `CONCAT_WS('-','a','b')` → a-b |
| `STRING_AGG()` | Aggregate into string | Group rows into CSV |
| `STRING_SPLIT()` | Split string into rows | Split CSV into table |
| `REVERSE()` | Reverse string | `REVERSE('abc')` → cba |
| `REPLICATE()` | Repeat string | `REPLICATE('x', 3)` → xxx |
| `TRANSLATE()` | Character-by-character replace | `TRANSLATE('abc','ac','13')` → 1b3 |
| `FORMAT()` | Locale-aware formatting | `FORMAT(1234, 'N0')` → 1,234 |

---

## 🏷️ Tags
#sql #strings #functions #concat #replace #substring #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[09 - Date Functions]] | **Next →** [[11 - Window Functions]]
