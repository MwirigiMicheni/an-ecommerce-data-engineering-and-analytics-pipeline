# Architecture and Workflow

## Architecture Overview

The project implements an e-commerce data engineering and analytics pipeline on **Databricks**, following the Medallion Architecture. Source CSV datasets are stored in a ***Databricks-managed Unity Catalog Volume*** and processed through three layers: **Bronze**, **Silver**, and **Gold**. **Delta Lake** provides the storage format for the resulting tables, while **Unity Catalog** organizes and manages the data under the `ecommerce` catalog.

- **Bronze:** Ingests the source datasets, applies predefined schemas, captures ingestion metadata, and stores the raw data as Delta tables.
- **Silver:** Refines the Bronze data through cleaning, deduplication, standardization, and data-type conversions.
- **Gold:** Produces four analytical tables: `products_dim_gold`, `customers_gold`, `date_gold`, and `order_items_gold`. These provide the dimensional and transactional data required for reporting.

A Gold-layer SQL view, `ecommerce.gold.fact_transactions_denorm`, joins the transaction fact table with the product and date dimensions. It enriches transaction records with product attributes and calendar information, providing a denormalized dataset for the Databricks sales dashboard. The customer dimension is maintained separately and is not currently included in this view.

## Processing Workflow

The pipeline separates dimension processing from fact processing, with each handled by its own Databricks Job.

1. **Source data availability:** Dimension datasets (brands, categories, customers, dates, and products) are relatively static. Transaction data arrives as daily CSV files in the `order_items/landing` directory of the Unity Catalog Volume.
2. **Bronze processing:** The dimension and fact notebooks ingest their respective source datasets and create Bronze Delta tables.
3. **Silver processing:** The corresponding notebooks clean, standardize, and transform the ingested data.
4. **Gold processing:** Dimension notebooks prepare the analytical dimension tables, while the fact notebook calculates transaction measures and produces the Gold fact table.
5. **Analytical view:** The `fact_transactions_denorm` view combines transaction, product, and date information for dashboard consumption.

A separate orchestration job coordinates the dimension and fact processing jobs. It is scheduled to run daily at **00:00 (GMT+3)**, representing a recurring pipeline that can process newly landed transaction files as part of the daily operating cycle.

Together, the architecture and scheduled workflow provide a structured path from raw e-commerce data to curated analytical datasets and dashboard reporting.
