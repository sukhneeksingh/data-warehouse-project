# Data Warehouse Project

A SQL Server data warehouse project that demonstrates an end-to-end batch ETL pipeline using a medallion architecture: raw ingestion into **Bronze**, cleaned and standardized data in **Silver**, and analytics-ready dimensions and facts in **Gold**.

The project includes SQL Server scripts for database setup, table creation, data loading, transformations, star-schema views, and data-quality checks.

## Architecture

The warehouse ingests CRM and ERP CSV files, processes them through three data layers, and exposes business-ready views for reporting and ad-hoc SQL analysis.

![Data Warehouse Architecture](docs/DataArchitecture.drawio.png)

## Data Model

The Gold layer follows a star schema:

- `gold.dim_customers`: customer attributes, location, marital status, gender, and birthdate
- `gold.dim_products`: product attributes, category, subcategory, maintenance, and cost
- `gold.fact_sales`: sales transactions linked to customer and product dimensions

Data dictionary: [Gold Layer Data Catalog](docs/data_catalog.md)

## Repository Structure

```text
data-warehouse-project/
├── datasets/                 # Source CSV files
├── docs/
│   ├── DataArchitecture.drawio.png
│   └── data_catalog.md
├── scripts/
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── proc_load_bronze.sql
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   ├── gold/
│   │   └── ddl_gold.sql
│   └── init-database.sql
└── tests/
    ├── quality_checks_silver.sql
    └── quality_checks_gold.sql
```

## Prerequisites

- Microsoft SQL Server
- SQL Server Management Studio (SSMS) or Azure Data Studio
- SQL Server permissions to create and drop the `DataWarehouse` database
- Access to the source CSV files

## Setup

### 1. Prepare the source data

Place the CRM and ERP CSV files in a folder accessible to SQL Server. The Bronze load procedure currently expects this structure:

```text
C:\sql\dwh_project\01_datasets\
├── source_crm\
│   ├── cust_info.csv
│   ├── prd_info.csv
│   └── sales_details.csv
└── source_erp\
    ├── cust_az12.csv
    ├── loc_a101.csv
    └── px_cat_g1v2.csv
```

The source paths are configured in `scripts/bronze/proc_load_bronze.sql`. Update the `FROM` paths if your files are stored elsewhere.

### 2. Initialize the database

Run `scripts/init-database.sql` first. This script creates the `DataWarehouse` database and its `bronze`, `silver`, and `gold` schemas.

> **Warning:** This script drops and recreates `DataWarehouse` if it exists. All data in the existing database will be deleted.

### 3. Create and load the Bronze layer

Run the following scripts, in order:

1. `scripts/bronze/ddl_bronze.sql`
2. `scripts/bronze/proc_load_bronze.sql`

Then load the Bronze tables:

```sql
EXEC bronze.load_bronze;
```

### 4. Create and load the Silver layer

Run the following scripts, in order:

1. `scripts/silver/ddl_silver.sql`
2. `scripts/silver/proc_load_silver.sql`

Then run the transformations:

```sql
EXEC silver.load_silver;
```

### 5. Create the Gold layer

Run:

```text
scripts/gold/ddl_gold.sql
```

This creates:

- `gold.dim_customers`
- `gold.dim_products`
- `gold.fact_sales`

## Running Data Quality Checks

Run the Silver checks after loading the Silver layer:

```text
tests/quality_checks_silver.sql
```

Run the Gold checks after creating the Gold views:

```text
tests/quality_checks_gold.sql
```

The checks validate primary-key uniqueness, unwanted whitespace, standardized values, date validity, sales calculations, surrogate-key uniqueness, and fact-to-dimension relationships.

## Example Queries

### Query sales facts

```sql
SELECT *
FROM gold.fact_sales;
```

### Combine sales with customer details

```sql
SELECT
    f.order_number,
    f.order_date,
    c.first_name,
    c.last_name,
    c.country,
    p.product_name,
    f.sales_amount,
    f.quantity
FROM gold.fact_sales f
JOIN gold.dim_customers c
    ON f.customer_key = c.customer_key
JOIN gold.dim_products p
    ON f.product_key = p.product_key;
```

## ETL Behavior

| Layer | Input | Processing | Output |
|---|---|---|---|
| Bronze | CRM and ERP CSV files | Batch load with `BULK INSERT`; tables are truncated before loading | Raw, minimally transformed tables |
| Silver | Bronze tables | Data cleansing, trimming, standardization, deduplication, derived dates, and value corrections | Cleansed and standardized tables |
| Gold | Silver tables | Integration and star-schema modeling | Business-ready dimension views and fact view |
