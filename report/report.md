# 📊 Delta Lake MERGE Implementation — Project Report

**Week 7 Assignment | Data Engineering Internship — Celebal Technologies**

| | |
|---|---|
| **Author** | Yashashree Jena |
| **Platform** | Databricks (Serverless Compute, Free Edition) |
| **Tech Stack** | PySpark, Delta Lake, Unity Catalog Volumes |
| **Dataset** | Superstore Sales Dataset (derived customer-level view) |

---

## 1. Objective

To implement **incremental data processing** using Delta Lake — simulating a real-world data warehouse scenario where new and updated records arrive periodically and must be merged into an existing dataset without duplication or data loss, using Delta Lake's `MERGE` (upsert) capability.

---

## 2. Why Delta Lake?

Traditional file formats like CSV or Parquet are immutable — updating even a single record requires rewriting the entire file, with no transaction safety. Delta Lake solves this by adding a transaction log on top of Parquet:

| Feature | Plain CSV/Parquet | Delta Lake |
|---|---|---|
| Updates in place | ❌ Requires full rewrite | ✅ `MERGE` / `UPDATE` supported |
| ACID transactions | ❌ | ✅ |
| Schema enforcement | ❌ | ✅ |
| Time travel (version history) | ❌ | ✅ |
| Safe concurrent writes | ❌ | ✅ |

This makes Delta Lake the industry-standard foundation for building reliable **Slowly Changing Dimension (SCD)** pipelines — exactly what this assignment simulates.

---

## 3. Architecture / Data Flow

```
Sample - Superstore.csv  (raw, order-level, 9,994 rows)
            │
            ▼
   Aggregate to customer level (793 unique customers)
            │
            ▼
   ┌────────────────────┬─────────────────────────┐
   ▼                                              ▼
customer_master.csv                    customer_incremental.csv
(700 customers — "existing" data)      (123 records: 30 updates + 93 new)
   │                                              │
   ▼                                              │
Clean (nulls + duplicates)                        │
   │                                              │
   ▼                                              │
Delta Table: customer_master_delta                │
   │                                              │
   └───────────────► MERGE ◄─────────────────────┘
                        │
                        ▼
        Final Delta Table (793 rows, 0 duplicates)
```

---

## 4. Methodology

### Step 1 — Data Preparation
The raw Superstore dataset (order-level) was aggregated to **one row per customer** (`Customer ID`, `Name`, `Segment`, `City`, `State`, `total_sales`, `total_orders`), producing 793 unique customer records.

### Step 2 — Simulating Incremental Load
Since no separate "before/after" snapshot existed, two datasets were engineered to realistically simulate an incremental load:
- **Master (700 records):** the "existing" warehouse data — intentionally seeded with 1 duplicate row and 1 missing value, to exercise the cleaning logic.
- **Incremental (123 records):** a new batch — 30 records are *existing* customers with revised `total_sales`/`total_orders` (→ should **update**), and 93 are *brand-new* customers (→ should **insert**).

### Step 3 — Cleaning
Before loading into Delta format, the master data was cleaned:
- Missing `city` values filled with `'Unknown'`
- Duplicate `customer_id` rows dropped
- Column names normalized (spaces removed, since Delta enforces stricter naming rules than CSV)

### Step 4 — Delta Table Creation
The cleaned data was persisted as a managed Delta table, `customer_master_delta`, using `.write.format("delta")`.

### Step 5 — MERGE (Upsert)
Using `DeltaTable.merge()`, the incremental data was matched against the master table on `customer_id`:
- `whenMatchedUpdate` → refreshed existing customer records
- `whenNotMatchedInsert` → added new customer records

This single, atomic operation replaced what would otherwise require separate UPDATE and INSERT statements.

### Step 6 — Validation
Post-merge, the table was verified for row count and duplicate keys to confirm correctness.

---

## 5. Results

| Metric | Value |
|---|---|
| Master records (before merge) | 700 |
| Incremental records processed | 123 (30 updates + 93 inserts) |
| **Final records (after merge)** | **793** |
| Duplicate `customer_id`s | **0** |

✅ All 700 original customers were preserved (30 with refreshed values), and all 93 new customers were inserted — with zero duplication, confirming the MERGE logic worked exactly as intended.

---

## 6. Key Learnings

- **Atomicity matters:** Delta's transaction log (`_delta_log`) ensures `MERGE` either fully completes or fully rolls back — there's no risk of a half-updated table, even on failure.
- **Clean before you merge:** `MERGE` assumes the target's join key is unique. Deduplicating `customer_master` *before* creating the Delta table was essential — merging into a table with duplicate keys would cause ambiguous matches and errors.
- **Naming constraints:** Delta enforces stricter column-naming rules than plain CSV (no spaces), requiring a rename step (`Customer ID` → `customer_id`) before table creation.
- **Real-world relevance:** This upsert pattern (`MERGE`) is exactly how SCD Type 1 dimension tables are maintained in production data warehouses — e.g., syncing a CRM's daily customer export into a central Delta Lakehouse.

---

## 7. Conclusion

This assignment successfully demonstrates an end-to-end incremental data processing pipeline using Delta Lake on Databricks — from raw data ingestion and cleaning, through Delta table creation, to a validated MERGE operation. The final dataset accurately reflects both updated and newly-inserted records, proving the reliability of Delta Lake's upsert mechanism for real-world data engineering workflows.

---

*Submitted as part of the Data Engineering Internship at Celebal Technologies.*
