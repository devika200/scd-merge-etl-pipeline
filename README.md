# SCD Type 1 via SQL MERGE + Staging

Third of three small ETL projects built to learn SCD strategies hands-on.
Same overwrite behaviour as `scd1-etl-pipeline` (no history kept, latest
version wins) — but instead of a Python loop checking rows one at a time,
this one pushes the whole thing down into a single SQL `MERGE` statement.

I built this after `scd2-etl-pipeline`'s staging rewrite — once "load
everything into a staging table, then do one set-based SQL statement" clicked
for SCD2, it made sense to try the same idea for SCD1, but taken one step
further using Postgres's `MERGE` (new in Postgres 15) instead of writing the
update/insert logic by hand.

## How it works

1. Load and clean the CSV (`preprocessing.py`)
2. Compute a SHA-256 hash per row over every business column
   (`generate_record_hash`) — this is the key difference from the row-by-row
   scripts: instead of comparing 15 fields one at a time, MERGE just checks
   "does the hash match"
3. Bulk-load the dataframe into a temporary staging table using
   `execute_values`, so it's one query for the whole batch, not one per row
4. Run a single `MERGE` statement:
   - matched, hash differs → `UPDATE` (overwrite)
   - not matched → `INSERT`
   - matched, hash same → nothing happens (this is what makes it "skip"
     unchanged rows — MERGE only fires the branch that applies)
5. QA checks, then truncate the staging table so it's clean for the next run

## Table

```sql
CREATE TABLE bank_transactions_merge (
    transaction_id            VARCHAR(50) PRIMARY KEY,
    record_hash               VARCHAR(64),
    account_id                VARCHAR(50),
    transaction_amount        DECIMAL(15,2),
    transaction_date          TIMESTAMP,
    transaction_type          VARCHAR(50),
    location                  VARCHAR(100),
    device_id                 VARCHAR(50),
    ip_address                VARCHAR(50),
    merchant_id               VARCHAR(50),
    channel                   VARCHAR(50),
    customer_age              INTEGER,
    customer_occupation       VARCHAR(100),
    transaction_duration      INTEGER,
    login_attempts            INTEGER,
    account_balance           DECIMAL(15,2),
    previous_transaction_date TIMESTAMP
);
```

Needs **Postgres 15+** — `MERGE` isn't available before that.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env
```

Drop a `bank_transactions_data_2.csv` in the project root — same columns
`preprocessing.py` expects (`TransactionID`, `AccountID`,
`TransactionAmount`, `TransactionDate`, and so on).

## Run

```bash
python etl_pipeline.py
```

## Why hash instead of comparing columns

The row-by-row scripts in the other two repos compare values pulled from
Postgres against values from pandas directly, which gets messy — a
`Decimal` vs a `float`, or a date formatted slightly differently, can look
like a "change" when nothing actually changed. Hashing both sides down to a
single SHA-256 string sidesteps that: as long as the hash is computed the
same way every time, the comparison is exact.

## The other two

- [`scd1-etl-pipeline`](../scd1-etl-pipeline) — same overwrite semantics,
  done the "naive" way, row by row
- [`scd2-etl-pipeline`](../scd2-etl-pipeline) — keeps history instead of
  overwriting, also has a staging-based version showing the same
  round-trip problem this repo was built to avoid
