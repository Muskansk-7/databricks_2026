# Bike Data Lakehouse (Databricks Medallion Architecture)

An end-to-end **Data Lakehouse** built on **Databricks** following the **Medallion Architecture** (**Bronze → Silver → Gold**) to ingest, clean, transform, and model CRM and ERP bike sales data for analytics.

## Architecture Overview

1. **Bronze Layer (`bike_lakehouse/bronze/`)**  
   Ingests raw CSV datasets from Unity Catalog Volumes (`/Volumes/workspace/bronze/source_systems/source_erp/`) into Delta tables in the `workspace.bronze` schema.
   - `Bronze.ipynb`: Loads `cust_info.csv`, `prd_info.csv`, `sales_details.csv`, `CUST_AZ12.csv`, `LOC_A101.csv`, and `PX_CAT_G1V2.csv`.

2. **Silver Layer (`bike_lakehouse/silver/`)**  
   Cleans, standardizes, deduplicates, and validates raw Bronze tables into business-ready Silver tables.
   - **CRM:** `Silver_crm_cust_info.ipynb`, `Silver_crm_prd_info.ipynb`, `silver_crm_sales_details.ipynb`
   - **ERP:** `silver_erp_cust_az12.ipynb`, `silver_erp_loc_a101.ipynb`, `silver_erp_px_cat_g1v2.ipynb`
   - **Orchestration:** `silver_orchestration.ipynb` (executes all 6 Silver notebooks sequentially using `dbutils.notebook.run`).

3. **Gold Layer (`bike_lakehouse/gold/`)**  
   Joins Silver tables into an analytics-ready star schema (dimensions and fact table).
   - `Gold_dim_Customers.ipynb` — Customer dimension table
   - `gold_dim_products.ipynb` — Product dimension table
   - `gold_fact_sales.ipynb` — Sales fact table
   - **Orchestration:** `gold_orchestration.ipynb` (executes all 3 Gold notebooks sequentially using `dbutils.notebook.run`).

## Pipeline Orchestration

Automated end-to-end execution via a **Databricks Job** (`bike_lakehouse_pipeline`) with task dependencies:

```text
Bronze_layer (Bronze)
   └──► silver_layer (silver_orchestration)
           └──► gold_layer (gold_orchestration)
