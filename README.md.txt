# BigQuery SQL Analysis (GSP072 Assignment)

This repository contains SQL queries and a Python automation script evaluating the `babynames.names_2014` custom dataset and the `bigquery-public-data.samples.natality` public dataset.

---

## 📊 SQL Query Tasks & Explanations

### 1. Top 10 Popular Female Names
Filters data for female infants and sorts the records descendingly by frequency count.
```sql
SELECT name, count
FROM `babynames.names_2014`
WHERE gender = 'F'
ORDER BY count DESC
LIMIT 10;
```
* **Result:** `https://1drv.ms/i/c/a8a3055b2086caac/IQDMpZH2XfA-SbBSUiooRoJ2AcYnyVUl1pzkm9eVhZMHaAs?e=SVZRtO`

---

### 2. Metrics Grouped by Gender
Aggregates distinct occurrences of names and computes total global metrics using aggregate operations.
```sql
SELECT gender, COUNT(name) AS unique_names_count, SUM(count) AS total_births
FROM `babynames.names_2014`
GROUP BY gender;
```
* **Result:** `https://1drv.ms/i/c/a8a3055b2086caac/IQBkPxEO7jGETJOvHh0K8_OaASYfMDJ0HN4XGYCcqT9HAQ4?e=dxnCQZ`

---

### 3. Unisex Names Identification
Filters groups down to entities containing occurrences from both distinct binary sex labels.
```sql
SELECT name
FROM `babynames.names_2014`
GROUP BY name
HAVING COUNT(DISTINCT gender) = 2
ORDER BY name ASC;
```
* **Result:** `[https://1drv.ms/i/c/a8a3055b2086caac/IQBnsLGChX8WR6psY_fCydIrAWu_9OOHpejOumc8DmaH15Y?e=yC9QXe]`

---

### 4. Average Birth Weight per Year
Tracks global dynamic changes across chronological parameters by evaluating structural weights.
```sql
SELECT year, ROUND(AVG(weight_pounds), 2) AS avg_weight_pounds
FROM `bigquery-public-data.samples.natality`
GROUP BY year
ORDER BY year DESC;
```
* **Result:** `[https://1drv.ms/i/c/a8a3055b2086caac/IQBJ6LlFkTnzTY7bATLfOI-VAcGEHxH_7Fx3KHAOdRgYqmY?e=4CPWbr]`

---

### 5. Top 10 US States by Record Counts
Identifies territorial metrics by removing missing spatial variables from database indexing fields.
```sql
SELECT state, COUNT(*) AS record_count
FROM `bigquery-public-data.samples.natality`
WHERE state IS NOT NULL
GROUP BY state
ORDER BY record_count DESC
LIMIT 10;
```
* **Result:** `[https://1drv.ms/i/c/a8a3055b2086caac/IQBidWDUpkRMRJOsrq8GwPZBAQYnJS_rKo3-i8RSSFg4KlM?e=U9IslL]`

---

### 🔥 Bonus Task: Year-over-Year Top Name Comparison
Combines temporary subqueries (CTEs) vertically to compare peak positions across different chronological files.
```sql
WITH top_2014 AS (
    SELECT name, '2014' AS year FROM `babynames.names_2014` ORDER BY count DESC LIMIT 1
),
top_2015 AS (
    SELECT name, '2015' AS year FROM `babynames.names_2015` ORDER BY count DESC LIMIT 1
)
SELECT * FROM top_2014
UNION ALL
SELECT * FROM top_2015;
```
* **Result:** `[Insert Screenshot or Copy-Pasted Text Output Here]`

---

## 🤖 AI Assistance Statement
* **SQL Optimization:** AI was used to optimize Question 3 using an optimized `HAVING COUNT(DISTINCT gender) = 2` solution over redundant self-joins.
* **Python Client Structuring:** AI assisted in organizing the boilerplate setup for the `google-cloud-bigquery` library.

---

## 🚀 How to Run Python Client Script
Execute within the authenticated cloud console terminal:
```bash
pip install google-cloud-bigquery
python analyze.py
```
