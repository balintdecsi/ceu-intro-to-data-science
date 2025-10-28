# GitHub Copilot Instructions for ECBS5294

This is a **data science course repository** teaching SQL, tidy data, JSON/API ingestion, and reproducible pipelines using DuckDB. All materials must be production-ready for teaching.

## Critical Testing Requirement

**MANDATORY: Execute every teaching notebook before committing.**

```bash
# Test notebook runs end-to-end
jupyter nbconvert --execute --to notebook --inplace notebooks/your_notebook.ipynb --ExecutePreprocessor.timeout=300

# Verify outputs (checks for empty results, errors)
python scripts/check_notebook_outputs.py notebooks/your_notebook.ipynb
```

**Why:** Empty query results make students think THEY made mistakes. Every SQL query MUST return meaningful data unless explicitly teaching about empty results.

**Before writing queries:**
```python
# Always verify data constraints first
con.execute("SELECT MAX(price) FROM cafe").df()  # Check actual max price
con.execute("SELECT DISTINCT item FROM cafe").df()  # Check what items exist
```

## Architecture: Teaching Materials Pipeline

```
/data/day{N}/           → Raw datasets (offline, with attribution)
/notebooks/day{N}_*     → Teaching notebooks (execute-tested)
/assignments/hw{N}/     → Homework with starter code
/solutions/             → Encrypted ZIPs only (NEVER commit unencrypted)
/scripts/               → Automation (encryption, validation, slides)
/references/            → Quick reference cards for students
```

### Data Flow: Bronze → Silver → Gold
All teaching examples follow this pattern:
- **Bronze:** Load raw data as-is (preserve original)
- **Silver:** Clean, validate with assertions, correct types
- **Gold:** Join, aggregate, analysis-ready

Example: `notebooks/day3/day3_block_a_pipelines_and_validations.ipynb`

## Critical Workflows

### 1. Notebook Development
```bash
# Develop with outputs locally
jupyter lab notebooks/day1_block_a_tidy.ipynb

# Test end-to-end (MANDATORY before commit)
jupyter nbconvert --execute --to notebook --inplace notebooks/day1_block_a_tidy.ipynb

# Check for empty results (teaching quality)
python scripts/check_notebook_outputs.py notebooks/day1_*.ipynb

# Commit (pre-commit hook auto-clears outputs)
git add notebooks/day1_block_a_tidy.ipynb
git commit -m "Add Day 1 Block A teaching materials"
```

**Pre-commit hook automatically:**
- Clears notebook outputs (students run fresh)
- Validates nbformat 4.5 with cell IDs
- Blocks unencrypted `*_solution.ipynb` files

### 2. Solution Management
```bash
# Encrypt solution BEFORE committing
python scripts/encrypt_solutions_v2.py \
  notebooks/day1_exercise_tidy_solution.ipynb \
  --password "TidyData2024CEU!" \
  --day 1 \
  --block A \
  --description "Day 1 in-class exercise solution"

# This auto-documents password in solutions/PASSWORDS.md (gitignored)
# Only commit the encrypted ZIP
git add solutions/solutions-day1-blockA.zip
git commit -m "Add encrypted Day 1 Block A solutions"
```

**NEVER:**
- Commit `*_solution.ipynb` or `*_solution.py` unencrypted
- Commit `solutions/PASSWORDS.md` (gitignored)
- Use old `encrypt_solutions.py` (use v2 with auto-documentation)

### 3. Building Slides (Optional)
```bash
./scripts/build_slides.sh  # Converts Marp markdown to HTML
open slides/output/day1_kickoff.html
```

## Project-Specific Conventions

### DataFrame Display (CRITICAL)
**Rule: Never `print(dataframe)` - let Jupyter render HTML tables.**

```python
# ✅ CORRECT - Single DataFrame
print("Query results:")
con.execute("SELECT * FROM orders LIMIT 5").df()

# ✅ CORRECT - Multiple DataFrames
from IPython.display import display
print("Table 1:")
display(df1.head())
print("Table 2:")
display(df2.head())

# ❌ WRONG - Renders as ugly plain text
print(df.head())  # DON'T DO THIS
```

### Validation Assertions Pattern
Every silver layer transformation includes assertions:

```python
# Primary key uniqueness
assert df['customer_id'].is_unique, "Duplicate customer IDs!"

# Required fields
assert df['order_date'].notna().all(), "NULL order dates!"

# Data integrity
assert (df['total'] == df['quantity'] * df['price']).all(), "Total != qty * price!"
```

### File Naming Conventions
```
notebooks/day{N}_block_{a|b}_NN_{topic}.ipynb        # Teaching
notebooks/day{N}_exercise_{topic}.ipynb              # In-class exercise
notebooks/day{N}_exercise_{topic}_solution.ipynb     # ENCRYPT before commit
assignments/hw{N}/hw{N}_starter.ipynb                # Homework starter
solutions/solutions-day{N}-block{A|B}.zip            # Encrypted only
```

### DuckDB Query Pattern
```python
import duckdb
con = duckdb.connect(':memory:')  # Or 'database.db' for persistence

# Query CSV/Parquet directly
con.execute("SELECT * FROM 'data/day1/cafe.csv'").df()

# Create table with clean types
con.execute("""
    CREATE TABLE orders AS
    SELECT 
        order_id,
        TRY_CAST(price AS DECIMAL(10,2)) AS price,
        TRY_CAST(order_date AS DATE) AS order_date
    FROM 'data/orders.csv'
""")

# Always render results (not print)
print("Results:")
con.execute("SELECT * FROM orders LIMIT 5").df()
```

### Business Context Framing
This is an MSBA course - always connect technical concepts to business value:

```python
# ❌ Technical only
"A LEFT JOIN returns all rows from the left table"

# ✅ Business context
"A LEFT JOIN ensures you see ALL customers, even those who haven't ordered yet—critical for customer retention analysis"
```

## Quality Checklist

Before ANY commit:
- [ ] Notebook runs: `jupyter nbconvert --execute --to notebook --inplace <file>`
- [ ] No empty results: `python scripts/check_notebook_outputs.py <file>`
- [ ] Relative paths only (no `/Users/...`)
- [ ] DataFrames display as HTML (use `display()` for multiple)
- [ ] Solutions encrypted: `python scripts/list_solutions.py`
- [ ] Business framing included
- [ ] Assertions validate data quality

## Key Files

- **`CLAUDE.md`** - Comprehensive development guide (1700+ lines)
- **`scripts/check_notebook_outputs.py`** - Verify notebooks for empty results
- **`scripts/encrypt_solutions_v2.py`** - Foolproof solution encryption
- **`notebooks/day1/`** - Reference implementation patterns
- **`references/pipeline_patterns_quick_reference.md`** - Bronze/silver/gold layers

## Common Pitfalls

- ❌ Writing queries without checking data constraints → empty results
- ❌ Using `print(dataframe)` → ugly plain text instead of HTML table
- ❌ Committing unencrypted solutions → git hook blocks, use v2 script
- ❌ Absolute paths → breaks reproducibility on other machines
- ❌ Forgetting business context → this is MSBA, not CS
- ❌ Skipping "Restart & Run All" → notebooks must work from clean state

## Platform Specifics

- **LMS:** Moodle (not Canvas)
- **Repository:** github.com/earino/ECBS5294
- **Instructor:** RubiaE@ceu.edu
- **Python:** 3.x with DuckDB, pandas, JupyterLab
- **Dependencies:** See `requirements.txt`

---

For detailed workflows, encryption systems, and pedagogical patterns, see `CLAUDE.md` and `CLAUDE-EXTENDED.md`.
