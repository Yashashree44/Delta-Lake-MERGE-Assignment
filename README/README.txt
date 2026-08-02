# Delta Lake MERGE Implementation — Week 7 Assignment

## Objective
Perform incremental data processing using Delta Lake by loading customer data into a Delta table, simulating incremental (new/updated) records, applying a MERGE (upsert) operation, and validating the results.

## Dataset
Customer-level data derived from the Superstore dataset (`Sample - Superstore.csv`), aggregated from order-level records to one row per customer (793 unique customers).

## Steps Performed
1. Loaded the Superstore dataset and aggregated it to customer level (`Customer ID`, `Customer Name`, `Segment`, `city`, `state`, `total_sales`, `total_orders`).
2. Simulated a **master dataset** (700 existing customers, with one intentional duplicate and one missing value) and an **incremental dataset** (30 existing customers with updated sales/orders + 93 brand-new customers).
3. Loaded the master data into Spark, handled missing values (`fillna`), and removed duplicates (`dropDuplicates`).
4. Created a managed **Delta table** (`customer_master_delta`) from the cleaned master data.
5. Loaded and cleaned the incremental dataset the same way.
6. Applied a **MERGE** operation using `DeltaTable.merge()`:
   - `whenMatchedUpdate` → updates existing customers' data
   - `whenNotMatchedInsert` → inserts new customers
7. Validated the results — row counts and duplicate checks.
8. Displayed the final merged dataset and a summary of the operation.

## Results
| Metric | Value |
|---|---|
| Master records (before merge) | 700 |
| Incremental records processed | 123 (30 updates + 93 inserts) |
| Final total records (after merge) | 793 |
| Duplicate `customer_id`s in final table | 0 |

The MERGE operation successfully updated existing customer records in place and inserted new customer records, with the final row count and zero-duplicate check confirming correctness.

## Tech Stack
- Databricks (Serverless compute, Free Edition)
- PySpark / Spark SQL
- Delta Lake (`delta.tables.DeltaTable`)
- Unity Catalog Volumes (for file storage, since Serverless compute cannot write to `/FileStore` or `/tmp`)

## Folder Structure
```
delta-lake-assignment/
├── data/
│   ├── customer_master.csv
│   └── customer_incremental.csv
├── notebooks/
│   └── delta_scd_assignment.ipynb
├── screenshots/
│   ├── data_loading/
│   ├── data_cleaning/
│   ├── scd1/
│   ├── scd2/
│   ├── validation/
│   └── final_output/
├── report/
│   └── report.md
└── README.md
```

## Author
Yashashree Jena
