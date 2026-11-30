# Corporate Tax Notice Analysis SQL Project

## Project Overview

**Project Title**: Corporate Tax Notice Analysis (Response Deadlines, Penalties & Resolution)
**Level**: Beginner to Intermediate
**Database**: `SQL_Tax_Notices` (SQLite)
**Dataset**: Synthetic tax notices (3,000 notices, January 2023 to June 2025). No real company or taxpayer information is used.

This project demonstrates SQL skills used by tax analysts to clean, explore, and analyze the notices a corporate tax department receives from the IRS, state revenue departments, and local authorities. It looks at what is open, what is overdue, how much money is at stake, and how well the team is responding. The project covers database setup, data cleaning (expected vs. unexpected nulls, inconsistent casing), exploratory data analysis (EDA), and business-driven SQL queries.

## Business Problem

A corporate tax department receives notices from tax authorities, and every notice has a response deadline. Late responses can add penalties and interest, and unresolved notices tie up resources. Leadership needs to know:

- How many notices are open, overdue, or resolved, and how much money is at stake?
- Which notice types and tax authorities drive the most volume and dollars?
- Are late responses costing the company more in penalties?
- How successful is the team at getting penalties and interest abated?
- How long does resolution take, and how does workload compare across analysts?

## Objectives

1. **Set up a notices database**: Create and populate a table with the notice data.
2. **Data Cleaning**: Separate expected nulls (notices still in progress) from true data problems, fill nulls from related records where possible, delete records that cannot be fixed, and standardize inconsistent text.
3. **Exploratory Data Analysis (EDA)**: Understand notice counts, entities, date range, and open vs. resolved status.
4. **Business Analysis**: Use SQL to answer questions about deadlines, penalties, abatement, aging, and workload.

## Dataset

| Column | Description |
|---|---|
| notice_id | Unique ID for each notice (primary key) |
| notice_date | Date the notice was received |
| response_due_date | Deadline to respond |
| response_date | Date the response was sent (empty if not yet responded) |
| resolution_date | Date the notice was resolved (empty if not resolved) |
| entity_id | Identifier of the company entity that received the notice |
| entity_name | Name of the entity |
| tax_authority | IRS, State DOR, or Local Authority |
| jurisdiction | Federal or the state of the authority |
| notice_type | Balance Due, Underreporting, Penalty Assessment, Information Request, Audit Notice, Missing Return, or Payment Misapplied |
| tax_type | Income, Payroll, Excise, Sales & Use, Franchise, or Property |
| tax_year | Tax year the notice relates to |
| amount_assessed | Tax amount assessed by the authority |
| penalty_amount | Penalty assessed |
| interest_amount | Interest assessed |
| amount_abated | Amount reduced or removed after resolution (empty if not resolved) |
| assigned_analyst | Analyst handling the notice |
| priority | High, Medium, or Low |
| status | Open, Responded, Escalated, or Resolved |
| outcome | Result of a resolved notice (empty if not resolved) |

## Project Structure

### 1. Database Setup

```sql
CREATE DATABASE SQL_Tax_Notices;

CREATE TABLE Notices (
    notice_id         INT PRIMARY KEY,
    notice_date       DATE,
    response_due_date DATE,
    response_date     DATE,
    resolution_date   DATE,
    entity_id         INT,
    entity_name       TEXT,
    tax_authority     TEXT,
    jurisdiction      TEXT,
    notice_type       TEXT,
    tax_type          TEXT,
    tax_year          INT,
    amount_assessed   FLOAT,
    penalty_amount    FLOAT,
    interest_amount   FLOAT,
    amount_abated     FLOAT,
    assigned_analyst  TEXT,
    priority          TEXT,
    status            TEXT,
    outcome           TEXT
);
```

After importing the CSV, the record count was confirmed:

```sql
SELECT COUNT(*) FROM Notices;
```

**Result**: 3,000 rows, as expected.

### 2. Data Cleaning

**Step 1: Identify null values**

```sql
SELECT * FROM Notices
WHERE notice_id IS NULL
   OR notice_date IS NULL
   OR response_due_date IS NULL
   OR response_date IS NULL
   OR resolution_date IS NULL
   OR entity_id IS NULL
   OR entity_name IS NULL
   OR tax_authority IS NULL
   OR jurisdiction IS NULL
   OR notice_type IS NULL
   OR tax_type IS NULL
   OR tax_year IS NULL
   OR amount_assessed IS NULL
   OR penalty_amount IS NULL
   OR interest_amount IS NULL
   OR amount_abated IS NULL
   OR assigned_analyst IS NULL
   OR priority IS NULL
   OR status IS NULL
   OR outcome IS NULL;
```

**Result**: 613 rows contained at least one null.

**Step 2: Separate expected nulls from true nulls**

Some nulls are expected because of where a notice is in its life cycle:

- **Expected nulls:** `response_date` (no response yet), and `resolution_date`, `amount_abated`, and `outcome` (notice not yet resolved).
- **True nulls (data problems):** `entity_name`, `tax_year`, and `assigned_analyst`.

Null counts for the columns that should always be filled:

```sql
SELECT 'notice_id' AS Column_name, COUNT(*) AS Null_Values FROM Notices WHERE notice_id IS NULL
UNION ALL
SELECT 'notice_date', COUNT(*) FROM Notices WHERE notice_date IS NULL
UNION ALL
SELECT 'response_due_date', COUNT(*) FROM Notices WHERE response_due_date IS NULL
UNION ALL
SELECT 'entity_id', COUNT(*) FROM Notices WHERE entity_id IS NULL
UNION ALL
SELECT 'entity_name', COUNT(*) FROM Notices WHERE entity_name IS NULL
UNION ALL
SELECT 'tax_authority', COUNT(*) FROM Notices WHERE tax_authority IS NULL
UNION ALL
SELECT 'jurisdiction', COUNT(*) FROM Notices WHERE jurisdiction IS NULL
UNION ALL
SELECT 'notice_type', COUNT(*) FROM Notices WHERE notice_type IS NULL
UNION ALL
SELECT 'tax_year', COUNT(*) FROM Notices WHERE tax_year IS NULL
UNION ALL
SELECT 'assigned_analyst', COUNT(*) FROM Notices WHERE assigned_analyst IS NULL
UNION ALL
SELECT 'priority', COUNT(*) FROM Notices WHERE priority IS NULL
UNION ALL
SELECT 'status', COUNT(*) FROM Notices WHERE status IS NULL;
```

| Column_name | Null_Values |
|---|---|
| entity_name | 8 |
| tax_year | 8 |
| assigned_analyst | 8 |
| *(all other columns)* | 0 |

**Step 3: Fill nulls from related records**

Each `entity_id` always belongs to the same entity, so a missing `entity_name` can be filled from another notice for the same entity. The 8 missing names belonged to 7 distinct entities.

```sql
-- Find the entities with a missing name
SELECT DISTINCT entity_id, entity_name FROM Notices WHERE entity_name IS NULL;

-- Look up the name from the entity's other notices
SELECT DISTINCT entity_id, entity_name
FROM Notices
WHERE entity_id IN (3010, 3011, 3013, 3014, 3018, 3021, 3023)
  AND entity_name IS NOT NULL;

-- Fill the nulls (repeated for each entity)
UPDATE Notices SET entity_name = 'Trey Corp.'
WHERE entity_id = 3013 AND entity_name IS NULL;
```

| entity_id | entity_name |
|---|---|
| 3010 | Margie Group Inc. |
| 3011 | Alpine Holdings LLC |
| 3013 | Trey Corp. |
| 3014 | Woodgrove Partners LP |
| 3018 | Fourth Coffee Corp. |
| 3021 | Graphic Design Holdings LLC |
| 3023 | Consolidated Corp. |

**Result**: 8 rows updated.

**Step 4: Delete records that cannot be fixed**

`tax_year` and `assigned_analyst` cannot be determined from other records, so those rows were removed.

```sql
DELETE FROM Notices
WHERE assigned_analyst IS NULL
   OR tax_year IS NULL;
```

**Result**: 16 rows removed, leaving **2,984 records**.

**Step 5: Check for inconsistent casing**

Each text column was grouped to look for the same value written in different cases:

```sql
SELECT entity_name FROM Notices GROUP BY entity_name;
SELECT tax_authority FROM Notices GROUP BY tax_authority;
SELECT jurisdiction FROM Notices GROUP BY jurisdiction;
SELECT tax_type FROM Notices GROUP BY tax_type;
SELECT assigned_analyst FROM Notices GROUP BY assigned_analyst;
SELECT status FROM Notices GROUP BY status;
```

Two columns had problems:

- `tax_authority`: `STATE DOR` and `local authority` appeared alongside `State DOR` and `Local Authority`.
- `status`: some values were lowercase (`resolved`, `escalated`, `open`, `responded`).

```sql
UPDATE Notices SET tax_authority = 'Local Authority' WHERE tax_authority = 'local authority';
UPDATE Notices SET tax_authority = 'State DOR' WHERE tax_authority = 'STATE DOR';

UPDATE Notices SET status = 'Resolved'  WHERE status = 'resolved';
UPDATE Notices SET status = 'Escalated' WHERE status = 'escalated';
UPDATE Notices SET status = 'Open'      WHERE status = 'open';
UPDATE Notices SET status = 'Responded' WHERE status = 'responded';
```

### 3. Data Exploration

1. **Total notices**: **2,984** records.

```sql
SELECT COUNT(*) FROM Notices;
```

2. **Total entities**: **25** distinct entities.

```sql
SELECT COUNT(DISTINCT entity_name) FROM Notices;
```

3. **Date range**: **2023-01-01** to **2025-06-30**.

```sql
SELECT MIN(notice_date) FROM Notices;
SELECT MAX(notice_date) FROM Notices;
```

4. **Open vs. resolved notices**

```sql
SELECT
    COUNT(CASE WHEN status = 'Resolved' THEN 1 END) AS Resolved,
    COUNT(CASE WHEN status = 'Open' THEN 1 END) AS Open
FROM Notices;
```

| Resolved | Open |
|---|---|
| 2,400 | 212 |

### 4. Data Analysis & Findings

**Assumptions used throughout:**
- **As-of date:** June 30, 2025, the last date in the data. Open notices are aged as of this date.
- **Late response:** a response is late only if a response date exists and is after the due date. Open notices have no response yet, so they are excluded from response metrics.
- **Total due:** `amount_assessed + penalty_amount + interest_amount`.

1. **What share of notices are Open, Responded, Escalated, and Resolved?**

```sql
SELECT status,
       COUNT(*) AS notices,
       printf('%.2f%%', 100.0 * COUNT(*) / SUM(COUNT(*)) OVER ()) AS Share
FROM Notices
GROUP BY status;
```

| status | notices | Share |
|---|---|---|
| Escalated | 156 | 5.23% |
| Open | 212 | 7.10% |
| Resolved | 2,400 | 80.43% |
| Responded | 216 | 7.24% |

2. **Which notice types are most common, and what is the total assessed per type?**

```sql
SELECT notice_type,
       COUNT(*) AS Notice_count,
       printf('$%,.2f', SUM(amount_assessed)) AS Total_Assessed
FROM Notices
GROUP BY notice_type
ORDER BY COUNT(*) DESC;
```

| notice_type | Notice_count | Total_Assessed |
|---|---|---|
| Balance Due | 840 | $8,315,778.29 |
| Penalty Assessment | 566 | $1,659,157.80 |
| Missing Return | 521 | $3,130,334.60 |
| Information Request | 456 | $0.00 |
| Audit Notice | 246 | $9,518,910.92 |
| Payment Misapplied | 178 | $1,515,136.77 |
| Underreporting | 177 | $3,116,181.39 |

3. **What are the total assessed, penalty, and abated amounts by tax authority?**

```sql
SELECT tax_authority,
       printf('$%,.2f', SUM(amount_assessed)) AS Total_Assessed,
       printf('$%,.2f', SUM(penalty_amount)) AS Total_Penalty,
       printf('$%,.2f', SUM(amount_abated)) AS Total_Abated
FROM Notices
GROUP BY tax_authority;
```

| tax_authority | Total_Assessed | Total_Penalty | Total_Abated |
|---|---|---|---|
| IRS | $12,769,980.73 | $1,017,978.29 | $2,352,369.73 |
| Local Authority | $3,491,468.34 | $300,001.41 | $827,563.40 |
| State DOR | $10,994,050.70 | $865,658.00 | $2,760,484.47 |

4. **What is the average number of days to respond?**

```sql
SELECT ROUND(AVG(JULIANDAY(response_date) - JULIANDAY(notice_date))) AS Response_Time
FROM Notices
WHERE response_date IS NOT NULL;
```

**Result**: 24 days on average.

5. **What share of responses were late?**

```sql
-- Overall
SELECT
    COUNT(*) AS responses,
    COUNT(*) FILTER (WHERE response_date > response_due_date) AS late_responses,
    printf('%.2f%%', 100.0 * COUNT(*) FILTER (WHERE response_date > response_due_date) / COUNT(*)) AS late_rate
FROM Notices
WHERE response_date IS NOT NULL;

-- By tax authority
SELECT tax_authority,
       COUNT(*) AS responses,
       COUNT(*) FILTER (WHERE response_date > response_due_date) AS late_responses,
       printf('%.2f%%', 100.0 * COUNT(*) FILTER (WHERE response_date > response_due_date) / COUNT(*)) AS late_rate
FROM Notices
WHERE response_date IS NOT NULL
GROUP BY tax_authority;
```

**Overall result**: 546 of 2,772 responses were late (**19.70%**).
**By tax authority**: IRS (**19.91%**), Local Authority (**19.69%**),  State DOR (**19.50%**)

6. **Do late responses carry higher penalties?**

```sql
SELECT
    CASE WHEN response_date > response_due_date THEN 'Late' ELSE 'On Time' END AS Response,
    printf('$%,.2f', AVG(penalty_amount)) AS Avg_Penalty,
    printf('$%,.2f', AVG(interest_amount)) AS Avg_Interest
FROM Notices
WHERE response_date IS NOT NULL
GROUP BY 1
ORDER BY AVG(penalty_amount) DESC;
```

**Result**: Late responses costed 3 times as much as on time responses with an average of **$1,551.28** in penalties and interest almost 5 times as high at an average of **$345.51**.

7. **Who are the top 10 entities by total amount assessed?**

```sql
SELECT entity_name, printf('$%,.2f', SUM(amount_assessed)) AS Total_Assessed
FROM Notices
GROUP BY entity_name
ORDER BY SUM(amount_assessed) DESC
LIMIT 10;
```

| entity_name | Total_Assessed |
|---|---|
| Fourth Coffee Corp. | $3,463,521.86 |
| Southridge Group Inc. | $2,016,760.68 |
| Alpine Holdings LLC | $1,770,474.91 |
| Humongous Holdings LLC | $1,750,835.28 |
| Coho Inc. | $1,697,346.53 |
| Adatum Holdings LLC | $1,574,006.87 |
| Bellows Group Inc. | $1,573,005.27 |
| Proseware Inc. | $1,529,006.27 |
| Margie Group Inc. | $1,180,822.52 |
| Trey Corp. | $1,148,300.39 |

8. **What is the abatement rate by notice type?** (abated amount divided by total due)

```sql
SELECT notice_type,
       printf('%.2f%%', 100.0 * SUM(amount_abated) /
              (SUM(amount_assessed) + SUM(penalty_amount) + SUM(interest_amount))) AS Abatement_Rate
FROM Notices
GROUP BY notice_type
ORDER BY 100.0 * SUM(amount_abated) /
         (SUM(amount_assessed) + SUM(penalty_amount) + SUM(interest_amount)) DESC;
```

| notice_type | Abatement_Rate |
|---|---|
| Payment Misapplied | 53.08% |
| Penalty Assessment | 37.78% |
| Underreporting | 24.45% |
| Missing Return | 24.39% |
| Balance Due | 15.23% |
| Audit Notice | 12.16% |
| Information Request | N/A (no dollars assessed) |

9. **How are open notices aging as of 2025-06-30?**

```sql
SELECT
    CASE
        WHEN response_due_date < '2025-06-30' THEN 'Overdue'
        WHEN response_due_date BETWEEN '2025-06-30' AND '2025-07-15' THEN 'Due within 15 days'
        WHEN response_due_date BETWEEN '2025-07-16' AND '2025-07-31' THEN 'Due in 16 to 31 days'
        ELSE 'Due in 32+ days'
    END AS Aging,
    COUNT(*) AS Open_Notices
FROM Notices
WHERE status = 'Open'
GROUP BY 1;
```

| Aging | Open_Nootices |
|---|---|
| Due in 16 to 31 days | 24 |
| Due in 32+ days | 27 |
| Due within 15 days | 26 |
| Overdue | 135 |

10. **What is each analyst's workload and average days to resolution?**

```sql
SELECT assigned_analyst,
       COUNT(*) AS Notices,
       ROUND(AVG(JULIANDAY(resolution_date) - JULIANDAY(notice_date))) AS Resolution_Days
FROM Notices
GROUP BY assigned_analyst;
```

| assigned_analyst | Notices | Resolution_Days |
|---|---|---|
| A. Patel | 304 | 74 |
| D. Alvarez | 307 | 71 |
| J. Hayes | 305 | 71 |
| K. Nguyen | 286 | 70 |
| L. Chen | 332 | 77 |
| M. Johnson | 258 | 74 |
| P. Wallace | 291 | 78 |
| R. Foster | 263 | 66 |
| S. Brooks | 311 | 70 |
| T. Rivera | 327 | 75 |

11. **What is the monthly notice volume with month-over-month change?** (window function)

```sql
WITH Monthly AS (
    SELECT strftime('%Y', notice_date) AS Year,
           strftime('%m', notice_date) AS Month,
           COUNT(*) AS "Monthly Notice"
    FROM Notices
    GROUP BY 1, 2
)
SELECT Year,
       Month,
       "Monthly Notice",
       LAG("Monthly Notice") OVER (ORDER BY Year, Month) AS Prev_Notice,
       "Monthly Notice" - LAG("Monthly Notice") OVER (ORDER BY Year, Month) AS Change
FROM Monthly
ORDER BY Year, Month;
```
| Year | Month | Monthly Notice | Prev_Notice | Change |
|---|---|---|---|---|
| 2023 | 01 | 91 |---|---|	
| 2023 | 02 | 89 | 91 | -2 |
| 2023 | 03	| 120 | 89 | 31 |
| 2023 | 04	| 116 | 120	| -4 |
| 2023 | 05 | 111 | 116 | -5 |
| 2023 | 06 | 101 |	111	| -10 |
| 2023 | 07	| 118 | 101	| 17 |
| 2023 | 08	| 113 | 118 | -5 |
| 2023 | 09 | 100 |	113 | -13 |
| 2023 | 10	| 91 | 100 | -9 |
| 2023 | 11	| 97 | 91 | 6 |
| 2023 | 12 | 95 | 97 |	-2 |
| 2024 | 01 | 95 | 95 |	0 |
| 2024 | 02 | 81 | 95 | -14 |
| 2024 | 03 | 100 | 81 | 19 |
| 2024 | 04 | 93 | 100 | -7 |
| 2024 | 05	| 111 | 93 | 18 |
| 2024 | 06 | 85 | 111 | -26 |
| 2024 | 07 | 110 | 8 | 25 |
| 2024 | 08 | 83 | 110 | -27 |
| 2024 | 09 | 103 |	83 | 20 |
| 2024 | 10	| 98 | 103 | -5 |
| 2024 | 11	| 97 | 98 |	-1 |
| 2024 | 12	| 117 |	97 | 20 |
| 2025 | 01 | 97 | 117 | -20 |
| 2025 | 02	| 81 | 97 | -16 |
| 2025 | 03 | 116 | 81 | 35 |
| 2025 | 04 | 100 | 116	| -16 |
| 2025 | 05	| 92 | 100 | -8 |
| 2025 | 06 | 83 | 92 | -9 |

12. **Within each tax authority, what are the top 3 largest notices?** (window function)

```sql
SELECT *
FROM (
    SELECT tax_authority,
           notice_id,
           entity_name,
           notice_type,
           amount_assessed,
           RANK() OVER (PARTITION BY tax_authority ORDER BY amount_assessed DESC) AS Size_Rank
    FROM Notices
)
WHERE Size_Rank <= 3
ORDER BY tax_authority, Size_Rank;
```

| tax_authority | notice_id | entity_name | notice_type | amount_assessed |	Size_Rank | 
|---|---|---|---|---|---|
| IRS |	2652 | Fourth Coffee Corp. | Audit Notice | 320147.03 | 1 |
| IRS |	1566 | Alpine Holdings LLC | Audit Notice | 275169.56 | 2 |
| IRS |	1875 | Southridge Group Inc. | Audit Notice	| 182379.63	| 3 |
| Local Authority |	416	| Datum Partners LP	| Balance Due |	59331.33 | 1 |
| Local Authority | 1857 | Northwind Holdings LLC | Balance Due	| 49828.59 | 2 |
| Local Authority | 2648 | Graphic Design Holdings LLC | Balance Due | 49527.79 | 3 |
| State DOR | 1208 | Fourth Coffee Corp. | Audit Notice | 260356.97	| 1 |
| State DOR	| 1712 | Proseware Inc. | Audit Notice | 171077.33 | 2 |
| State DOR	| 1990 | Adatum Holdings LLC | Audit Notice | 144970.26 | 3 |

13. **How long does it take to resolve notices, by analyst, authority, tax type, and jurisdiction?**

```sql
SELECT assigned_analyst, ROUND(AVG(JULIANDAY(resolution_date) - JULIANDAY(notice_date))) AS Avg_RES_Days
FROM Notices GROUP BY assigned_analyst ORDER BY Avg_RES_Days;

SELECT tax_authority, ROUND(AVG(JULIANDAY(resolution_date) - JULIANDAY(notice_date))) AS Avg_RES_Days
FROM Notices GROUP BY tax_authority ORDER BY Avg_RES_Days;

SELECT tax_type, ROUND(AVG(JULIANDAY(resolution_date) - JULIANDAY(notice_date))) AS Avg_RES_Days
FROM Notices GROUP BY tax_type ORDER BY Avg_RES_Days;

SELECT jurisdiction, ROUND(AVG(JULIANDAY(resolution_date) - JULIANDAY(notice_date))) AS Avg_RES_Days
FROM Notices GROUP BY jurisdiction ORDER BY Avg_RES_Days;
```

| assigned_analyst | Avg_RES_Days |
|---|---|
| R. Foster | 66 |
| K. Nguyen | 70 |
| S. Brooks | 70 |
| D. Alvarez | 71 |
| J. Hayes | 71 |
| A. Patel | 74 |
| M. Johnson | 74 |
| T. Rivera | 75 |
| L. Chen | 77 |
| P. Wallace | 78 |

| tax_authority | Avg_RES_Days |
|---|---|
| Local Authority | 72 |
| State DOR | 72 |
| IRS | 74 |

| tax_type | Avg_RES_Days |
|---|---|
| Franchise | 71 |
| Property | 72 |
| Sales & Use | 72 |
| Payroll | 73 |
| Excise | 74 |
| Income | 74 |

| jurisdiction | Avg_RES_Days |
|---|---|
| Pennsylvania | 69 |
| Florida | 70 |
| Illinois | 71 |
| Texas | 71 |
| Georgia | 72 |
| New York | 72 |
| Federal | 74 |
| California | 75 |
| Ohio | 75 |

## Findings

- **Dataset Summary**: After cleaning, the data holds **2,984 notices** across **25 entities** from January 2023 to June 2025, with **$27.26 million** in total tax assessed, **$2.18 million** in penalties, and **$5.94 million** abated.
- **Status**: **80.43%** of notices are resolved, **7.24%** have been responded to and are awaiting the authority, **7.10%** are still open, and **5.23%** have been escalated.
- **Notice Types**: **Balance Due** is the most common notice (**840**, about 28%), followed by Penalty Assessment (566) and Missing Return (521). **Audit Notices** are only 246 notices but carry the largest dollar amount (**$9.52 million**), more than Balance Due (**$8.32 million**). Information Requests are common (456) but carry no assessed dollars.
- **By Tax Authority**: The **IRS** accounts for the largest assessed amount (**$12.77 million**) and penalties (**$1.02 million**), followed by **State DOR** (**$10.99 million**). **State DOR** has the largest abated amount (**$2.76 million**).
- **Responsiveness**: Notices are answered in **24 days** on average. **19.70%** of responses (546 of 2,772) came after the due date.
- **Late Responses and Penalties**: Average penalty for late responses vs. on-time responses: Costed 3 times as much as on time responses with an average of **$1,551.28** in penalties and interest almost 5 times as high at an average of **$345.51**.
- **Entity Concentration**: **Fourth Coffee Corp.** has the most assessed dollars (**$3.46 million**, about 12.7% of the total). The top 10 entities account for **$17.70 million**, or about **65%** of all assessed dollars, though they are 10 of 25 entities.
- **Abatement**: **Payment Misapplied** notices are the most likely to be reduced (**53.08%** of total due), followed by **Penalty Assessment** (**37.78%**). **Audit Notices** (**12.16%**) and **Balance Due** (**15.23%**) are the least likely to be abated.
- **Open Notice Aging**: At least **135 of 212** open notices (about **64%**) were already past their due date as of June 30, 2025. Full aging breakdown: Due in 16 to 31 days was **24**, Due in 32+ days was **27**, Due within 15 days was **26** and already Overdue was **135**. 
- **Analyst Workload and Speed**: Workload ranges from **258 notices** (M. Johnson) to **332** (L. Chen). Average resolution time ranges from **66 days** (R. Foster) to **78 days** (P. Wallace). L. Chen carries the heaviest workload and one of the slower resolution times (**77 days**).
- **Resolution Time by Authority, Tax Type, and Jurisdiction**: Resolution times are close across groups, from **69 days** (Pennsylvania) to **75 days** (California and Ohio), so analyst and notice type matter more than authority or location.
- **Monthly Trend**: Peak month and largest month-over-month change: March with **30 more notices** than previous.

## Reports

- **Notice Summary**: Status mix, notice types, and dollars assessed, penalized, and abated by tax authority.
- **Compliance Summary**: Response time, late responses, penalties, and open notice aging.
- **Team Summary**: Analyst workload, resolution time, and top entities by exposure.

## Recommendations

1. **Clear overdue open notices first.** Most open notices are already past their due date, and late responses carry higher penalties.
2. **Always request penalty abatement review.** Penalty Assessment and Payment Misapplied notices have the highest abatement rates, so these are worth challenging.
3. **Start Audit Notices early.** They carry the largest dollars and have the lowest abatement rate, so strong documentation matters from the start.
4. **Watch the biggest entities.** About 65% of assessed dollars sit with 10 entities, so focus monitoring there, starting with Fourth Coffee Corp.
5. **Rebalance analyst workload.** The heaviest workload and slowest resolution times are not evenly spread across the team, so review assignments and share practices from the fastest analysts.

## Assumptions & Limitations

- The data is **synthetic** and created for portfolio purposes, so findings do not reflect a real tax department.
- **Expected nulls** (`response_date`, `resolution_date`, `amount_abated`, `outcome`) were kept because they belong to notices still in progress. Rows with a missing `tax_year` or `assigned_analyst` were deleted (16 rows), and missing `entity_name` values were filled from other notices for the same entity.
- Response metrics (average days to respond, late rate, late vs. on-time penalties) exclude **Open** notices, since no response has happened yet.
- Open notices are aged as of **June 30, 2025**.
- The **abatement rate** divides abated dollars by total due for all notices, including those not yet resolved, so it likely understates the rate for resolved notices. It is not defined for Information Requests, which have no dollars assessed.
- Resolution time only includes resolved notices, because unresolved notices have no resolution date.
- Dollar amounts are summed across all notices, with no adjustment for notices that were later withdrawn.

## Conclusion

This project walks through the SQL workflow of a corporate tax analyst: database setup, separating expected from true nulls, filling gaps from related records, standardizing text, exploratory analysis, and business-driven queries using aggregation, CASE WHEN, CTEs, and window functions. The results can help a tax department prioritize overdue notices, avoid late-response penalties, target abatement requests, and balance workload across its team.

## How to Use

1. **Clone the Repository**: Clone this project from GitHub.
2. **Set Up the Database**: Create the `Notices` table with the script above and import `tax_notices.csv`.
3. **Run the Queries**: Use the queries in the project's `.sql` file to reproduce the analysis.
4. **Explore and Modify**: Change the as-of date, late-response definition, or aging buckets to answer additional questions.

## Tools Used

- SQL (SQLite)
- GitHub

## Author - Diane Gordon

This project is part of my data analytics portfolio, showcasing SQL skills for corporate tax and compliance analyst roles. Feel free to reach out with questions or feedback.

- **LinkedIn**: https://www.linkedin.com/in/diagordon/ 
- **GitHub**: https://github.com/secretlyblu?tab=repositories 
