# CallPulse — Call-Center Ingestion, Delta Cleaning & SQL Quality Pipeline

An end-to-end mini data engineering project built using **Databricks**, **Unity Catalog**, **Auto Loader (`cloudFiles`)**, **PySpark**, **Delta Lake**, and **SQL**.

**CallPulse** demonstrates how to ingest call-center CSV files incrementally into a Bronze Delta table, clean and deduplicate records into a Silver Delta table, handle schema changes and missing values, and validate data quality with SQL—all inside a dedicated namespace so it stays completely isolated from other projects.

* **Project:** CallPulse
* **Repository:** `callpulse-delta-etl`
* **Duration:** 3 days (~6–9 hours)

---

## 1. Project Objectives

* Ingest call-center CSV files incrementally using Databricks Auto Loader (`cloudFiles`).
* Persist raw ingested records and metadata in a Bronze Delta table (`callpulse_bronze_calls`).
* Track processed files reliably using Auto Loader checkpoints (`callpulse_ckp_vol`).
* Deduplicate records and standardize data types using PySpark.
* Capture schema mismatches via `_rescued_data` and handle null/incomplete records explicitly.
* Produce a clean Silver Delta table (`callpulse_silver_calls`).
* Run SQL data quality checks and metric queries across the dataset.
* Keep all resources isolated under a dedicated Unity Catalog schema (`workspace.callpulse`).

---

## 2. Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Databricks** | Lakehouse compute, notebooks, and stream/batch execution |
| **Unity Catalog** | Governance, namespace isolation, managed volumes, and tables |
| **Auto Loader (`cloudFiles`)** | Incremental CSV discovery, schema inference/evolution, and checkpointing |
| **PySpark** | Data type casting, string normalization, deduplication, and quality flags |
| **Delta Lake** | ACID storage, table history, and Bronze/Silver layers |
| **SQL** | Row-count audits, duplicate/null checks, and call-center metric queries |

---

## 3. Project Isolation & Namespace Design

To prevent naming collisions or confusion across multiple projects, all **CallPulse** resources live under the `callpulse` schema in the `workspace` catalog:

* **Catalog:** `workspace`
* **Schema:** `callpulse`
* **Raw Volume:** `workspace.callpulse.callpulse_raw_vol`
* **Checkpoint Volume:** `workspace.callpulse.callpulse_ckp_vol`
* **Bronze Table:** `workspace.callpulse.callpulse_bronze_calls`
* **Silver Table:** `workspace.callpulse.callpulse_silver_calls`

### Volume Paths

```text
/Volumes/workspace/callpulse/callpulse_raw_vol/calls_incoming/
/Volumes/workspace/callpulse/callpulse_ckp_vol/bronze_calls/
/Volumes/workspace/callpulse/callpulse_ckp_vol/bronze_calls_schema/






[Call-Center CSV Files]
          │
          ▼
/Volumes/workspace/callpulse/callpulse_raw_vol/calls_incoming/
          │
          ▼  Auto Loader (cloudFiles, availableNow=True, checkpointing, _rescued_data)
workspace.callpulse.callpulse_bronze_calls
          │
          ▼  PySpark (Type Casting, Trim/Normalize, Deduplication, Null/Quality Flags)
workspace.callpulse.callpulse_silver_calls
          │
          ▼
[SQL Data Quality Checks & Call Metrics]
