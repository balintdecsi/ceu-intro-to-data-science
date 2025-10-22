
# Exam Cheat Sheet - ECBS5294 (Condensed)

---

## SIDE A: Tidy Data, SQL, & Joins

### 1. Tidy Data & Validation

- **Principles:** 1. Each variable is a column. 2. Each observation is a row. 3. Each observational unit is a table.
- **PK Validation:** `SELECT pk, COUNT(*) FROM tbl GROUP BY pk HAVING COUNT(*) > 1;`
- **Null Handling:** Use `IS NULL` / `IS NOT NULL`. `COALESCE(col, default)` replaces nulls. `TRY_CAST` is safer than `CAST`.

---

### 2. SQL Query Craft

**Logical Order:** `FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

**Core Syntax:**
```sql
SELECT col1, AGG_FUNC(col2) AS alias
FROM my_table
WHERE col1 > 100          -- Filters rows
GROUP BY col1
HAVING COUNT(*) > 5     -- Filters groups
ORDER BY alias DESC LIMIT 100;
```

- **Aggregates:** `COUNT(*)`, `COUNT(col)`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.
- **Filtering:** `BETWEEN`, `IN (...)`, `LIKE '%pattern%'`.

---

### 3. Relational Joins

- **`INNER JOIN`**: Returns only matching rows from both tables.
- **`LEFT JOIN`**: Returns ALL rows from the left table; `NULL` for non-matches on the right.

**Syntax & Patterns:**
```sql
-- Basic Join
SELECT o.order_id, c.customer_name
FROM orders o LEFT JOIN customers c ON o.customer_id = c.customer_id;

-- Anti-Join (Find non-matches)
SELECT c.* FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- Fix Duplicate Inflation (from one-to-many joins)
SELECT COUNT(DISTINCT o.order_id) FROM orders o JOIN order_items oi ...;
```

---
---

## SIDE B: Window Functions & JSON Pipelines

### 4. Window Functions

**Core Idea:** Calculate over a group of rows but **keep all original rows**.

**Syntax:** `<FUNC>() OVER (PARTITION BY ... ORDER BY ... [frame_clause])`

**Use Case 1: Ranking / Top N per Group**
- **Functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`
- **Pattern:** Filter on rank using a CTE.
  ```sql
  WITH ranked AS (
      SELECT ..., ROW_NUMBER() OVER(PARTITION BY cat ORDER BY val DESC) as rn
      FROM my_table
  ) SELECT * FROM ranked WHERE rn <= 3;
  ```

**Use Case 2: Period-over-Period (Lag/Lead)**
- **Functions:** `LAG(col, offset)` (previous), `LEAD(col, offset)` (next).
- **Pattern:**
  ```sql
  SELECT LAG(monthly_sales, 1) OVER (ORDER BY month) AS prev_month_sales
  FROM monthly_summary;
  ```

**Use Case 3: Running Totals & Moving Averages**
- **Frame Clause:** `ROWS BETWEEN <start> AND <end>`
  - `UNBOUNDED PRECEDING`, `N PRECEDING`, `CURRENT ROW`, `N FOLLOWING`
- **Pattern (7-day moving average):**
  ```sql
  AVG(sales) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
  ```

---

### 5. JSON to Tidy Tables & Pipelines

**Bronze → Silver → Gold Pattern:**
1.  **Bronze:** Raw, unchanged source data (e.g., JSON file).
2.  **Silver:** Cleaned, validated, normalized tables (fix types, handle nulls).
3.  **Gold:** Aggregated business-level metrics for reporting.

**JSON Normalization (One-to-Many):**
- **Problem:** A product JSON contains a nested array of reviews.
- **Solution:** Create two tables: `products` (one row per product) and `reviews` (one row per review), linked by `product_id` (Foreign Key).

**Python/Pandas Snippet for Normalization:**
```python
products_list, reviews_list = [], []
for product in source_json:
    products_list.append({'id': product['id'], 'title': product['title']})
    for review in product.get('reviews', []):
        reviews_list.append({'product_id': product['id'], ...})

products_df = pd.DataFrame(products_list)
reviews_df = pd.DataFrame(reviews_list)
```
