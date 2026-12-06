# callpulse-delta-etl

# CallPulse — Call-Center Ingestion, Delta Cleaning & SQL Quality Pipeline

An end-to-end mini data engineering project built in **Databricks** with **Unity Catalog**, **Auto Loader (`cloudFiles`)**, **Delta Lake** (Bronze & Silver layers), and **SQL** data-quality validation. Designed as a focused 3-day build (~6–9 hours) with strict namespace isolation so multiple data engineering projects never collide.

## Project Isolation & Namespace Design

To keep **CallPulse** completely separate from other projects and avoid naming collisions:

* **Catalog:** `workspace`
* **Schema:** `callpulse`
* **Raw Volume:** `workspace.default` / `workspace.callpulse` -> `callpulse_raw_vol` (landing folder: `calls_incoming/`)
* **Checkpoint Volume:** `callpulse_ckp_vol` (Auto Loader checkpoints & inferred schemas)
* **Delta Tables:**
  * Bronze: `workspace.callpulse.callpulse_bronze_calls`
  * Silver: `workspace.callpulse.callpulse_silver_calls`

## Architecture & Medallion Flow

```text
[CSV Batch Files]
      │
      ▼
/Volumes/workspace/callpulse/callpulse_raw_vol/calls_incoming/
      │
      ▼  Auto Loader (cloudFiles, availableNow=True, checkpointing, _rescued_data)
workspace.callpulse.callpulse_bronze_calls
      │
      ▼  PySpark Deduplication (row_number), Type Casting, Null Flagging
workspace.callpulse.callpulse_silver_calls
      │
      ▼  SQL Audits & Aggregations
[Data Quality & Call Metrics]
