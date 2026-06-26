# 📅 Date Functions in MS SQL Server

> **Navigation:** [[00 - Index]] → Date Functions
> **Previous:** [[08 - DDL Operations]] | **Next:** [[10 - String Functions]]

---

## 📌 Date/Time Data Types

| Type | Format | Range | Precision | Storage |
|------|--------|-------|-----------|---------|
| `DATE` | YYYY-MM-DD | 0001-01-01 to 9999-12-31 | 1 day | 3 bytes |
| `TIME` | HH:MM:SS.nnnnnnn | 00:00:00 to 23:59:59.9999999 | 100 ns | 3-5 bytes |
| `DATETIME` | YYYY-MM-DD HH:MM:SS.mmm | 1753-01-01 to 9999-12-31 | 3.33 ms | 8 bytes |
| `DATETIME2` | YYYY-MM-DD HH:MM:SS.nnnnnnn | 0001-01-01 to 9999-12-31 | 100 ns | 6-8 bytes |
| `SMALLDATETIME` | YYYY-MM-DD HH:MM | 1900-01-01 to 2079-06-06 | 1 minute | 4 bytes |
| `DATETIMEOFFSET` | YYYY-MM-DD HH:MM:SS.nnn +TZ | 0001-01-01 to 9999-12-31 | 100 ns | 8-10 bytes |

> [!tip]
> Always use `DATETIME2` instead of `DATETIME` for new development. It has better precision, larger range, and uses less storage.

---

## 🔹 1. Getting Current Date/Time

```sql
SELECT 
    GETDATE()           AS [GETDATE],            -- 2026-06-12 14:30:25.123
    GETUTCDATE()        AS [GETUTCDATE],         -- 2026-06-12 09:30:25.123 (UTC)
    SYSDATETIME()       AS [SYSDATETIME],        -- 2026-06-12 14:30:25.1234567
    SYSUTCDATETIME()    AS [SYSUTCDATETIME],     -- 2026-06-12 09:30:25.1234567 (UTC)
    SYSDATETIMEOFFSET() AS [SYSDATETIMEOFFSET],  -- 2026-06-12 14:30:25.1234567 +05:00
    CURRENT_TIMESTAMP   AS [CURRENT_TIMESTAMP];  -- Same as GETDATE() (ANSI SQL)
```

| Function | Return Type | Precision | Use Case |
|----------|-------------|-----------|----------|
| `GETDATE()` | datetime | 3.33 ms | General purpose |
| `SYSDATETIME()` | datetime2(7) | 100 ns | High precision |
| `GETUTCDATE()` | datetime | 3.33 ms | UTC time |
| `SYSUTCDATETIME()` | datetime2(7) | 100 ns | UTC high precision |
| `SYSDATETIMEOFFSET()` | datetimeoffset(7) | 100 ns | Time zone aware |
| `CURRENT_TIMESTAMP` | datetime | 3.33 ms | ANSI SQL standard |

---

## 🔹 2. DATEPART — Extract Date Components

```sql
DECLARE @dt DATETIME2 = '2026-06-12 14:30:45.1234567';

SELECT 
    DATEPART(YEAR, @dt)        AS [Year],        -- 2026
    DATEPART(MONTH, @dt)       AS [Month],       -- 6
    DATEPART(DAY, @dt)         AS [Day],         -- 12
    DATEPART(HOUR, @dt)        AS [Hour],        -- 14
    DATEPART(MINUTE, @dt)      AS [Minute],      -- 30
    DATEPART(SECOND, @dt)      AS [Second],      -- 45
    DATEPART(MILLISECOND, @dt) AS [Millisecond], -- 123
    DATEPART(QUARTER, @dt)     AS [Quarter],     -- 2
    DATEPART(DAYOFYEAR, @dt)   AS [DayOfYear],   -- 163
    DATEPART(WEEKDAY, @dt)     AS [Weekday],     -- 6 (Friday, depends on SET DATEFIRST)
    DATEPART(WEEK, @dt)        AS [Week],        -- 24
    DATEPART(ISO_WEEK, @dt)    AS [ISO_Week];    -- 24
```

### Shorthand Functions
```sql
-- These are shortcuts for DATEPART
SELECT 
    YEAR(@dt)    AS [Year],   -- Same as DATEPART(YEAR, @dt)
    MONTH(@dt)   AS [Month],  -- Same as DATEPART(MONTH, @dt)
    DAY(@dt)     AS [Day];    -- Same as DATEPART(DAY, @dt)
```

---

## 🔹 3. DATENAME — Extract as String

```sql
DECLARE @dt DATE = '2026-06-12';

SELECT 
    DATENAME(MONTH, @dt)   AS MonthName,    -- June
    DATENAME(WEEKDAY, @dt) AS DayName,      -- Friday
    DATENAME(YEAR, @dt)    AS YearStr;      -- 2026
```

### Get Day and Month Names
```sql
-- Day of week name
SELECT DATENAME(WEEKDAY, GETDATE());  -- Friday

-- Month name
SELECT DATENAME(MONTH, GETDATE());    -- June

-- Full formatted string
SELECT CONCAT(
    DATENAME(WEEKDAY, GETDATE()), ', ',
    DATENAME(MONTH, GETDATE()), ' ',
    DAY(GETDATE()), ', ',
    YEAR(GETDATE())
) AS FullDate;
-- Output: Friday, June 12, 2026
```

---

## 🔹 4. DATEADD — Add/Subtract Date Parts

```sql
DECLARE @dt DATE = '2026-06-12';

SELECT 
    DATEADD(DAY, 7, @dt)     AS [+7 Days],     -- 2026-06-19
    DATEADD(DAY, -7, @dt)    AS [-7 Days],     -- 2026-06-05
    DATEADD(MONTH, 3, @dt)   AS [+3 Months],   -- 2026-09-12
    DATEADD(MONTH, -1, @dt)  AS [-1 Month],    -- 2026-05-12
    DATEADD(YEAR, 1, @dt)    AS [+1 Year],     -- 2027-06-12
    DATEADD(HOUR, 5, @dt)    AS [+5 Hours],    -- 2026-06-12 05:00
    DATEADD(MINUTE, 90, @dt) AS [+90 Minutes], -- 2026-06-12 01:30
    DATEADD(QUARTER, 1, @dt) AS [+1 Quarter];  -- 2026-09-12
```

### Practical Use Cases
```sql
-- Orders from last 30 days
SELECT * FROM Orders
WHERE OrderDate >= DATEADD(DAY, -30, GETDATE());

-- Employees hired in the last 6 months
SELECT * FROM Employees
WHERE HireDate >= DATEADD(MONTH, -6, GETDATE());

-- Set expiry date to 1 year from now
UPDATE Subscriptions
SET ExpiryDate = DATEADD(YEAR, 1, GETDATE())
WHERE SubscriptionID = 100;
```

---

## 🔹 5. DATEDIFF and DATEDIFF_BIG

```sql
DECLARE @Start DATE = '2024-01-15';
DECLARE @End DATE = '2026-06-12';

SELECT 
    DATEDIFF(DAY, @Start, @End)     AS DaysBetween,    -- 879
    DATEDIFF(MONTH, @Start, @End)   AS MonthsBetween,  -- 29
    DATEDIFF(YEAR, @Start, @End)    AS YearsBetween,   -- 2
    DATEDIFF(WEEK, @Start, @End)    AS WeeksBetween,   -- 125
    DATEDIFF(QUARTER, @Start, @End) AS QuartersBetween,-- 9
    DATEDIFF(HOUR, @Start, @End)    AS HoursBetween;   -- 21096
```

### DATEDIFF_BIG (for large intervals)
```sql
-- DATEDIFF overflows for large nanosecond/millisecond diffs
-- Use DATEDIFF_BIG instead
SELECT DATEDIFF_BIG(MILLISECOND, '2000-01-01', '2026-06-12') AS MillisecondsDiff;
-- Returns: 835,401,600,000 (too large for INT)
```

### Calculate Employee Tenure
```sql
SELECT 
    FirstName + ' ' + LastName AS Employee,
    HireDate,
    DATEDIFF(YEAR, HireDate, GETDATE()) AS YearsWorked,
    DATEDIFF(MONTH, HireDate, GETDATE()) % 12 AS ExtraMonths,
    DATEDIFF(DAY, HireDate, GETDATE()) AS TotalDays
FROM Employees
WHERE IsActive = 1
ORDER BY HireDate;
```

---

## 🔹 6. DATEFROMPARTS / DATETIMEFROMPARTS

Build dates from individual components.

```sql
SELECT 
    DATEFROMPARTS(2026, 6, 12)                            AS DateVal,
    -- 2026-06-12
    
    TIMEFROMPARTS(14, 30, 45, 123, 3)                      AS TimeVal,
    -- 14:30:45.123
    
    DATETIMEFROMPARTS(2026, 6, 12, 14, 30, 45, 123)        AS DateTimeVal,
    -- 2026-06-12 14:30:45.123
    
    DATETIME2FROMPARTS(2026, 6, 12, 14, 30, 45, 1234567, 7) AS DateTime2Val,
    -- 2026-06-12 14:30:45.1234567
    
    DATETIMEOFFSETFROMPARTS(2026, 6, 12, 14, 30, 45, 0, 5, 0, 7) AS DTOffsetVal;
    -- 2026-06-12 14:30:45.0000000 +05:00
```

### Generate Specific Dates
```sql
-- First day of current month
SELECT DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1);

-- Last day of current month
SELECT EOMONTH(GETDATE());

-- First day of current year
SELECT DATEFROMPARTS(YEAR(GETDATE()), 1, 1);

-- Last day of current year
SELECT DATEFROMPARTS(YEAR(GETDATE()), 12, 31);
```

---

## 🔹 7. EOMONTH — End of Month

```sql
DECLARE @dt DATE = '2026-06-12';

SELECT 
    EOMONTH(@dt)     AS EndOfCurrentMonth,  -- 2026-06-30
    EOMONTH(@dt, 1)  AS EndOfNextMonth,     -- 2026-07-31
    EOMONTH(@dt, -1) AS EndOfPrevMonth,     -- 2026-05-31
    EOMONTH(@dt, 6)  AS EndOfMonth6Later;   -- 2026-12-31

-- Days remaining in the month
SELECT DATEDIFF(DAY, GETDATE(), EOMONTH(GETDATE())) AS DaysRemaining;
```

---

## 🔹 8. FORMAT — Custom Date Formatting

```sql
DECLARE @dt DATETIME2 = '2026-06-12 14:30:45';

SELECT 
    FORMAT(@dt, 'dd/MM/yyyy')          AS [DD/MM/YYYY],      -- 12/06/2026
    FORMAT(@dt, 'MM-dd-yyyy')          AS [MM-DD-YYYY],      -- 06-12-2026
    FORMAT(@dt, 'yyyy-MM-dd')          AS [ISO],             -- 2026-06-12
    FORMAT(@dt, 'dd MMMM yyyy')        AS [Full],            -- 12 June 2026
    FORMAT(@dt, 'ddd, MMM dd, yyyy')   AS [Short],           -- Fri, Jun 12, 2026
    FORMAT(@dt, 'dddd, MMMM dd, yyyy') AS [Long],            -- Friday, June 12, 2026
    FORMAT(@dt, 'hh:mm:ss tt')         AS [12Hour],          -- 02:30:45 PM
    FORMAT(@dt, 'HH:mm:ss')           AS [24Hour],           -- 14:30:45
    FORMAT(@dt, 'yyyy-MM-dd HH:mm:ss') AS [Full DateTime];   -- 2026-06-12 14:30:45
```

### Custom Format Specifiers

| Specifier | Description | Example |
|-----------|-------------|---------|
| `d` | Day (no padding) | 5 |
| `dd` | Day (zero-padded) | 05 |
| `ddd` | Day abbreviation | Fri |
| `dddd` | Full day name | Friday |
| `M` | Month (no padding) | 6 |
| `MM` | Month (zero-padded) | 06 |
| `MMM` | Month abbreviation | Jun |
| `MMMM` | Full month name | June |
| `yy` | 2-digit year | 26 |
| `yyyy` | 4-digit year | 2026 |
| `h` | 12-hour (no pad) | 2 |
| `hh` | 12-hour (padded) | 02 |
| `H` | 24-hour (no pad) | 14 |
| `HH` | 24-hour (padded) | 14 |
| `mm` | Minutes | 30 |
| `ss` | Seconds | 45 |
| `tt` | AM/PM | PM |

> [!warning] Performance
> `FORMAT()` is significantly slower than `CONVERT()` with style codes. Avoid in large result sets. Use `CONVERT()` or `CAST()` for bulk operations.

---

## 🔹 9. CONVERT with Style Codes

Faster alternative to FORMAT for common patterns.

```sql
DECLARE @dt DATETIME = GETDATE();

SELECT 
    CONVERT(VARCHAR, @dt, 101) AS [MM/DD/YYYY],       -- 06/12/2026
    CONVERT(VARCHAR, @dt, 103) AS [DD/MM/YYYY],       -- 12/06/2026
    CONVERT(VARCHAR, @dt, 104) AS [DD.MM.YYYY],       -- 12.06.2026
    CONVERT(VARCHAR, @dt, 105) AS [DD-MM-YYYY],       -- 12-06-2026
    CONVERT(VARCHAR, @dt, 108) AS [HH:MM:SS],         -- 14:30:45
    CONVERT(VARCHAR, @dt, 112) AS [YYYYMMDD],         -- 20260612
    CONVERT(VARCHAR, @dt, 120) AS [YYYY-MM-DD HH:MM], -- 2026-06-12 14:30:45
    CONVERT(VARCHAR, @dt, 126) AS [ISO 8601];         -- 2026-06-12T14:30:45.123
```

### Most Used Style Codes

| Code | Format | Example |
|------|--------|---------|
| 101 | MM/DD/YYYY | 06/12/2026 |
| 103 | DD/MM/YYYY | 12/06/2026 |
| 104 | DD.MM.YYYY | 12.06.2026 |
| 105 | DD-MM-YYYY | 12-06-2026 |
| 108 | HH:MI:SS | 14:30:45 |
| 112 | YYYYMMDD | 20260612 |
| 120 | YYYY-MM-DD HH:MI:SS | 2026-06-12 14:30:45 |
| 126 | ISO 8601 | 2026-06-12T14:30:45.123 |

---

## 🔹 10. ISDATE — Validate Date Strings

```sql
SELECT 
    ISDATE('2026-06-12')    AS Valid1,     -- 1 (valid)
    ISDATE('2026-13-12')    AS Invalid1,   -- 0 (month 13)
    ISDATE('2026-02-30')    AS Invalid2,   -- 0 (Feb 30)
    ISDATE('not-a-date')    AS Invalid3,   -- 0
    ISDATE(NULL)            AS NullDate;   -- 0
```

### TRY_CONVERT / TRY_CAST (Safer)
```sql
-- Returns NULL instead of error for invalid dates
SELECT 
    TRY_CONVERT(DATE, '2026-06-12') AS ValidDate,    -- 2026-06-12
    TRY_CONVERT(DATE, '2026-13-12') AS InvalidDate,  -- NULL
    TRY_CAST('not-a-date' AS DATE)  AS BadDate;      -- NULL
```

---

## 🔹 11. Date Calculation Recipes

### First/Last Day Calculations
```sql
DECLARE @Today DATE = GETDATE();

SELECT 
    -- Current month
    DATEFROMPARTS(YEAR(@Today), MONTH(@Today), 1)    AS FirstDayOfMonth,
    EOMONTH(@Today)                                   AS LastDayOfMonth,
    
    -- Previous month
    DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(@Today), MONTH(@Today), 1)) AS FirstDayPrevMonth,
    EOMONTH(@Today, -1)                               AS LastDayPrevMonth,
    
    -- Current year
    DATEFROMPARTS(YEAR(@Today), 1, 1)                 AS FirstDayOfYear,
    DATEFROMPARTS(YEAR(@Today), 12, 31)               AS LastDayOfYear,
    
    -- Current quarter
    DATEFROMPARTS(YEAR(@Today), (DATEPART(QUARTER, @Today) - 1) * 3 + 1, 1) AS FirstDayOfQuarter,
    EOMONTH(DATEFROMPARTS(YEAR(@Today), DATEPART(QUARTER, @Today) * 3, 1)) AS LastDayOfQuarter,
    
    -- Current week (Monday start)
    DATEADD(DAY, 2 - DATEPART(WEEKDAY, @Today), @Today) AS Monday,
    DATEADD(DAY, 8 - DATEPART(WEEKDAY, @Today), @Today) AS Sunday;
```

### Calculate Working Days Between Dates
```sql
CREATE FUNCTION dbo.fn_WorkingDays(@StartDate DATE, @EndDate DATE)
RETURNS INT
AS
BEGIN
    DECLARE @WorkDays INT = 0;
    DECLARE @Current DATE = @StartDate;
    
    WHILE @Current <= @EndDate
    BEGIN
        IF DATEPART(WEEKDAY, @Current) NOT IN (1, 7) -- Not Sat/Sun
            SET @WorkDays += 1;
        SET @Current = DATEADD(DAY, 1, @Current);
    END
    
    RETURN @WorkDays;
END;
GO

-- Faster set-based approach
CREATE FUNCTION dbo.fn_WorkingDaysFast(@StartDate DATE, @EndDate DATE)
RETURNS INT
AS
BEGIN
    DECLARE @Days INT = DATEDIFF(DAY, @StartDate, @EndDate) + 1;
    DECLARE @Weeks INT = @Days / 7;
    DECLARE @Remainder INT = @Days % 7;
    DECLARE @StartDay INT = DATEPART(WEEKDAY, @StartDate);
    
    DECLARE @WorkDays INT = @Weeks * 5;
    
    -- Handle remaining days
    DECLARE @i INT = 0;
    WHILE @i < @Remainder
    BEGIN
        IF ((@StartDay + @i - 1) % 7) + 1 NOT IN (1, 7)
            SET @WorkDays += 1;
        SET @i += 1;
    END
    
    RETURN @WorkDays;
END;
GO
```

### Generate a Date Series (Calendar Table)
```sql
;WITH DateSeries AS (
    SELECT CAST('2026-01-01' AS DATE) AS dt
    UNION ALL
    SELECT DATEADD(DAY, 1, dt) FROM DateSeries WHERE dt < '2026-12-31'
)
SELECT 
    dt AS CalendarDate,
    YEAR(dt) AS [Year],
    MONTH(dt) AS [Month],
    DAY(dt) AS [Day],
    DATENAME(WEEKDAY, dt) AS DayName,
    DATEPART(QUARTER, dt) AS Quarter,
    DATEPART(WEEK, dt) AS WeekNum,
    CASE WHEN DATEPART(WEEKDAY, dt) IN (1, 7) THEN 0 ELSE 1 END AS IsWorkDay,
    EOMONTH(dt) AS MonthEnd,
    CASE WHEN dt = EOMONTH(dt) THEN 1 ELSE 0 END AS IsMonthEnd
FROM DateSeries
OPTION (MAXRECURSION 366);
```

### Age Calculation (Exact)
```sql
-- See also [[04 - User Defined Functions#Calculate Age]]
DECLARE @DOB DATE = '1995-03-22';
DECLARE @Today DATE = GETDATE();

SELECT 
    DATEDIFF(YEAR, @DOB, @Today) 
    - CASE WHEN DATEADD(YEAR, DATEDIFF(YEAR, @DOB, @Today), @DOB) > @Today 
           THEN 1 ELSE 0 END AS ExactAge;
-- Output: 31
```

---

## 🔹 12. AT TIME ZONE (SQL Server 2016+)

```sql
-- Convert to specific time zone
SELECT 
    SYSDATETIMEOFFSET() AT TIME ZONE 'Pakistan Standard Time' AS PakistanTime,
    SYSDATETIMEOFFSET() AT TIME ZONE 'UTC' AS UTCTime,
    SYSDATETIMEOFFSET() AT TIME ZONE 'Eastern Standard Time' AS EasternTime,
    SYSDATETIMEOFFSET() AT TIME ZONE 'Arabian Standard Time' AS DubaiTime;

-- Convert between time zones
DECLARE @utc DATETIME2 = SYSUTCDATETIME();

SELECT 
    @utc AS UTC_Time,
    @utc AT TIME ZONE 'UTC' AT TIME ZONE 'Pakistan Standard Time' AS Pakistan_Time;

-- List all available time zones
SELECT name, current_utc_offset, is_currently_dst
FROM sys.time_zone_info
ORDER BY current_utc_offset;
```

---

## 🔹 13. Quick Reference Table

| Function | Purpose | Example |
|----------|---------|---------|
| `GETDATE()` | Current datetime | `2026-06-12 14:30:00` |
| `SYSDATETIME()` | Current datetime2 (precise) | `2026-06-12 14:30:00.1234567` |
| `DATEADD()` | Add interval to date | `DATEADD(DAY, 7, @dt)` |
| `DATEDIFF()` | Difference between dates | `DATEDIFF(DAY, @start, @end)` |
| `DATEPART()` | Extract part as INT | `DATEPART(MONTH, @dt)` → 6 |
| `DATENAME()` | Extract part as STRING | `DATENAME(MONTH, @dt)` → June |
| `YEAR/MONTH/DAY()` | Shorthand extract | `YEAR(@dt)` → 2026 |
| `EOMONTH()` | Last day of month | `EOMONTH(@dt)` → 2026-06-30 |
| `DATEFROMPARTS()` | Build date from parts | `DATEFROMPARTS(2026,6,12)` |
| `FORMAT()` | Custom string format | `FORMAT(@dt, 'dd/MM/yyyy')` |
| `CONVERT()` | Convert with style | `CONVERT(VARCHAR, @dt, 103)` |
| `ISDATE()` | Validate date string | `ISDATE('2026-06-12')` → 1 |
| `TRY_CONVERT()` | Safe date conversion | Returns NULL on failure |

---

## 🏷️ Tags
#sql #dates #datetime #functions #dateadd #datediff #format #tsql

---

> **Navigation:** [[00 - Index]] | **← Previous:** [[08 - DDL Operations]] | **Next →** [[10 - String Functions]]
