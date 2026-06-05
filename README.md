# ⚾ MLB Player Salary Analysis: MySQL Data Management

> Querying and analyzing MLB player salary trends across multiple years using MySQL, with a focus on team-switching patterns and salary growth among Right-Handed Pitchers.

---

## 📌 Project Overview

This project uses a real-world MySQL database (`H_Baseball`) sourced from USA Today to analyze professional baseball player salaries from **2009 to 2024**. The core challenge was handling significant **data inconsistencies across years** — including name formatting changes, position abbreviations, and mixed data formats — while writing precise SQL queries to surface meaningful insights.

---

## 🗄️ Database Structure

| Source | Years Available | Notes |
|---|---|---|
| MySQL Database | 2009, 2011, 2018, 2022, 2023, 2024 | Includes Primary Key ID |
| Excel File | 2011 only | No Primary Key |

**Known Data Inconsistencies (handled in queries):**
- Pre-2018: player names stored as `First_name Last_name`
- From 2018: names switched to `Last_name, First_name`
- 2022–2023: position abbreviations used (e.g., `RHP`, `LHP`)
- 2024: mix of abbreviations and position numbers in the same dataset

---

## 🔍 Key Query — RHP Team Switchers: Salary Growth Analysis

Identifies Right-Handed Pitchers (RHP) who **stayed on the same team from 2022 to 2023**, then **switched teams in 2024** — tracking their salary trajectory and percentage growth.

```sql
USE H_Baseball;

SELECT 
    t1.name AS Player_Name,
    t1.position AS Position,
    t1.team AS Team_22_23,
    t1.salary AS Salary_2022,
    t1_next.salary AS Salary_2023,
    (t1_next.salary - t1.salary) AS Continued_Salary_Growth,
    t2.team AS Team_24,
    t2.salary AS Salary_2024,
    (t2.salary - t1_next.salary) AS Switched_Salary_Growth,
    CASE 
        WHEN t1_next.salary > 0 THEN
            ((t2.salary - t1_next.salary) / t1_next.salary) * 100
        ELSE 
            NULL
    END AS Percentage_Growth

FROM (SELECT name, team, position, salary, year
    FROM players 
    WHERE position = 'RHP' AND year = 2022) AS t1

JOIN (SELECT name, team, salary, year
    FROM players 
    WHERE position = 'RHP' AND year = 2023) AS t1_next
    ON t1.name = t1_next.name AND t1.team = t1_next.team

JOIN (SELECT name, team, salary, year
    FROM players 
    WHERE position = 'RHP' AND year = 2024) AS t2
    ON t1.name = t2.name AND t1.team <> t2.team  

ORDER BY Switched_Salary_Growth ASC;
```

### What this query does:
- **Subquery 1 (`t1`)** — pulls all RHP players in 2022
- **Subquery 2 (`t1_next`)** — pulls RHP players in 2023, joined on same name + same team (confirms they stayed)
- **Subquery 3 (`t2`)** — pulls RHP players in 2024 where team is *different* (confirms they switched)
- **Calculates** both absolute salary growth and percentage growth after switching teams
- **Orders** results ascending by post-switch salary growth to surface lowest earners first

---

## 🛠️ Tools & Technologies

- **MySQL** — database querying and management
- **SQL** — joins, subqueries, CASE statements, aggregate functions
- **Excel** — supplementary 2011 data reference
- **DataCamp** — Intermediate SQL (reference course)

---

## 📚 Data Source

- USA Today MLB Salary Database (via `H_Baseball` schema)
- Years: 2009, 2011, 2018, 2022, 2023, 2024

---

## 📎 Resources

- 🎥 [Video Walkthrough](https://youtu.be/oLIef9v0V3o?si=_O0Rhfv7ZRq2spIX)
- 📘 [DataCamp — Intermediate SQL](https://app.datacamp.com/learn/courses/intermediate-sql)
