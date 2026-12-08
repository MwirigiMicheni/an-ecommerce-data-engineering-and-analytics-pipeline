# E-commerce Data Engineering & Analytics Pipeline

## 1. Project Overview

This project implements an end-to-end data engineering workflow on **Databricks**, using the Medallion Architecture to ingest, transform, organize, and prepare e-commerce data for analytical consumption.

The pipeline processes six source datasets covering products, brands, categories, customers, dates, and order transactions. Data moves through three processing layers, Bronze, Silver, and Gold, before reaching a set of analytical tables designed to support sales reporting and business intelligence.

The implementation also incorporates ***Databricks Jobs*** for workflow orchestration and scheduling, alongside a ***sales dashboard*** developed within the Databricks environment.

The project demonstrates the application of *distributed data processing*, *Delta Lake storage*, *data transformation*, *analytical data modelling*, and *workflow orchestration* within a unified data platform.

## 2. Architecture Overview

The solution follows the **Medallion Architecture**, organizing data processing into three progressively refined layers.

**Bronze → Silver → Gold**

Each layer serves a distinct purpose within the broader data pipeline.

<a href="docs/Databricks E-Commerce Data Pipeline.png" target="_blank">
  <img
    width="1536"
    height="915"
    alt="Databricks E-Commerce Data Pipeline"
    src="docs/Databricks E-Commerce Data Pipeline.png"
  />
</a>

### 2.1 Data Sources

The pipeline uses CSV datasets stored in a ***Databricks Volume***:

- brands.csv
- categories.csv
- customers.csv
- date.csv
- products.csv
- order_items_2025_*.csv

The datasets represent the core entities and transactional records of an e-commerce business.

### 2.2 Bronze Layer — Raw Data Ingestion

The Bronze layer serves as the initial landing and persistence layer for source data.

PySpark is used to read the CSV files from the Databricks Volume, applying explicitly defined schemas during ingestion. The resulting DataFrames are enriched with ingestion metadata, including source-file information and processing timestamps, before being persisted as Delta tables.

The layer contains six tables:

- `brands_bronze`
- `category_bronze`
- `customers_bronze`
- `date_bronze`
- `products_bronze`
- `order_items_bronze`

The dimension and fact datasets are ingested through separate notebooks, maintaining a distinction between descriptive business entities and transactional records.

### 2.3 Silver Layer — Data Cleaning and Standardization

The Silver layer processes the Bronze datasets to address inconsistencies, improve data quality, and establish standardized representations for downstream processing.

Transformations are implemented using PySpark DataFrame operations and include:

**Dimension processing**
- Trimming whitespace and removing unwanted characters from brand identifiers and names.
- Standardizing brand and category codes.
- Identifying and removing duplicate category and date records.
- Removing customer records with missing customer identifiers.
- Handling missing customer telephone numbers through placeholder values.
- Converting date strings into date data types.
- Standardizing date attributes, including weekday names, quarters, and week identifiers.
- Correcting inconsistent product measurements, material descriptions, and numerical values.

**Fact processing**
- Removing duplicate order-item records using order identifiers and item sequence numbers.
- Standardizing quantity values and converting them into integer representations.
- Removing currency symbols and percentage characters from numerical fields.
- Standardizing coupon codes and sales channels.
- Converting transaction dates and timestamps into appropriate data types.
- Cleaning tax values and converting financial fields into numerical representations.

The resulting datasets are persisted as Delta tables within the Silver schema.

### 2.4 Gold Layer — Analytical Data Preparation

The Gold layer establishes a fact-and-dimension data model designed to support downstream sales analysis and business intelligence.

Three dimension tables provide descriptive business context:

| Table | Description |
|---|---|
| `products_dim_gold` | Product attributes enriched with corresponding brand and category descriptions. |
| `customers_gold` | Customer attributes enriched with geographical region classifications. |
| `date_gold` | Calendar attributes, including date identifiers, month names, quarters, and weekend indicators. |

The `order_items_gold` fact table consolidates transaction-level information, including customer, product, and date identifiers, sales channels, coupon attributes, quantities, and calculated financial measures.

### Dimension enrichment

- Product records are joined with brand and category information to provide descriptive attributes for analytical reporting.
- Customer records are enriched using a country-and-state-to-region mapping implemented through a PySpark DataFrame.
- The date dimension receives additional calendar attributes, including a numerical date identifier, month name, and weekend indicator.

### Fact table calculations

The transaction-level fact table incorporates several calculated financial measures:

- **Gross amount:** Quantity multiplied by unit price.
- **Discount amount:** Calculated from gross amount and the applicable discount percentage.
- **Net amount:** Gross amount, including tax, less the discount.
- **Net amount in INR:** Converted using configured currency conversion rates.
- **Net amount in USD:** Derived using the configured INR-to-USD conversion rate.

Additional attributes include transaction identifiers, customer and product identifiers, sales channel, coupon information, and transaction dates.

Currency conversion rates are defined within the processing notebook as a static mapping rather than retrieved from a live exchange-rate source.

### Denormalized analytical view

To simplify downstream analysis, a SQL view, `fact_transactions_denorm`, is created by joining `order_items_gold` with `date_gold` and `products_dim_gold`.

The view retains the transaction-level fact attributes and adds descriptive product and calendar information, including SKU, category and brand details, product characteristics, month and day names, quarter, week, weekend indicators, and hour of day extracted from the transaction timestamp.

The `customers_gold` dimension remains available as a separate analytical table but is not currently included in this view.

The resulting denormalized view provides a consolidated, analysis-ready dataset for the Databricks sales dashboard, reducing the need for additional dimension joins when building visualizations and reporting measures.

## 3. Technology Stack

| Technology | Application |
|---|---|
| Databricks | Data engineering and analytics environment |
| Apache Spark | Distributed data processing |
| PySpark | Data ingestion, transformation and enrichment |
| Spark SQL | SQL-based analytical transformations |
| Delta Lake | Storage and management of processed tables |
| Unity Catalog | Data organization and catalog-level management |
| Databricks Volumes | Storage and access to source CSV files |
| Databricks Jobs | Workflow orchestration and scheduled execution |

## 4. Data Organization and Management

The project uses a **Unity Catalog** named `ecommerce`, with three schemas corresponding to the Medallion Architecture:

- `ecommerce.bronze`
- `ecommerce.silver`
- `ecommerce.gold`

The schemas provide a logical separation of raw, standardized, and analytically prepared datasets.

Processed tables are written in Delta format using Spark's table-writing functionality, allowing subsequent notebooks to access the datasets through their fully qualified catalog and schema names.

## 5. Workflow Orchestration

The processing workflow is organized into three Databricks Jobs:

1. **ecommerce_dimensions_processing:** Coordinates the execution of the dimension-related Bronze, Silver, and Gold notebooks.
2. **ecommerce_facts_processing:** Coordinates the execution of the transactional fact-processing notebooks across the three layers.
3. **ecommerce_dimensions_facts_processing:** Coordinates the execution of the two distinct processing jobs.

The jobs incorporate scheduling and trigger configurations to support automated execution of the processing workflow.

This arrangement separates dimension and fact processing while providing a higher-level mechanism for coordinating the two workflows.

<a href="images/jobs/dimensions_facts_processing_tasks.png" target="_blank" rel="noopener noreferrer">
  <img
    width="1536"
    height="915"
    alt="Orchestration Using Jobs"
    src="images/jobs/dimensions_facts_processing_tasks.png"
  />
</a>


## 6. Sales Analytics

A basic sales dashboard was developed within Databricks using the project's processed data.

The dashboard represents the initial analytical application of the Gold-layer datasets, providing a reporting interface for examining sales-related information.
| <a href="images/dashboard/dashboard_I.png" target="_blank" rel="noopener noreferrer"><img width="1366" height="768" alt="dashboard_I" src="images/dashboard/dashboard_I.png" /></a> | <a href="images/dashboard/dashboard_II.png" target="_blank" rel="noopener noreferrer"><img width="1366" height="768" alt="dashboard_II" src="images/dashboard/dashboard_II.png" /></a> |
|:---:|:---:|


## 7. Repository Contents

The repository preserves the Databricks notebooks used to implement the pipeline, alongside supporting documentation and screenshots of the project's outputs.

### Project Structure

| Directory / File | Contents |
|---|---|
| `README.md` | Main project documentation, covering the architecture, implementation, processing logic, and analytical outputs. |
| `docs/` | Architecture diagram and a brief Markdown document explaining the pipeline architecture and workflow. |
| `images/` | Screenshots documenting the Unity Catalog structure, sales dashboard, and Databricks job orchestration. |
| `notebooks/` | Seven Jupyter notebooks containing the pipeline implementation. |

### Notebook Inventory

| Notebook | Responsibility |
|---|---|
| `catalog_setup.ipynb` | Catalog and schema initialization |
| `bronze_dimensions_processing.ipynb` | Dimension data ingestion |
| `bronze_facts_processing.ipynb` | Transactional data ingestion |
| `silver_dimensions_processing.ipynb` | Dimension data cleaning and standardization |
| `silver_facts_processing.ipynb` | Transactional data cleaning and standardization |
| `gold_dimensions_processing.ipynb` | Analytical dimension construction |
| `gold_facts_processing.ipynb` | Analytical fact construction |

### Supporting Visual Documentation

The `images/` directory is organized into three subfolders:

- **`catalog_schemas/`** – Screenshots of the project's Unity Catalog structure, including its catalogs, schemas, and tables.
- **`dashboard/`** – Screenshots of the Databricks `sales_insights_dashboard`, illustrating the analytical output.
- **`jobs/`** – Screenshots documenting the Databricks processing jobs and their orchestration.

## 8. Project Limitations and Potential Extensions

The current implementation establishes the core data engineering workflow and prepares datasets for analytical consumption. Several areas offer opportunities for further development:

- Development of a more comprehensive sales dashboard with expanded business metrics and interactive reporting.
- Implementation of automated data quality checks and validation rules.
- Integration of dynamic foreign exchange rates rather than static conversion mappings.
- Introduction of more extensive pipeline monitoring and failure-handling mechanisms.
- Further development of incremental ingestion and processing strategies.

These represent potential extensions rather than functionality claimed by the current implementation.

## 9. Project Outcome

The project demonstrates the implementation of a structured e-commerce data pipeline on Databricks, integrating source-data ingestion, multi-stage transformation, Delta Lake persistence, analytical data preparation, and workflow orchestration.

The resulting Gold-layer datasets establish a foundation for sales analytics and business intelligence, illustrating how raw transactional and descriptive data can be transformed into structured analytical assets.
