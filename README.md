# Data Warehouse and Analytics Project

This project demonstrates the implementation of a data warehouse designed to convert raw data into structured, analysis-ready information. It focuses on building a reliable data pipeline and enabling business insights using SQL.

The system is built to simulate how data flows in real-world environments, starting from raw ingestion to final reporting.

---

## Data Architecture

The project follows a layered architecture consisting of three stages:

![Data flow](docs/data_flow.png)

### Bronze Layer (Raw Data)
- Stores data in its original format from source systems  
- Data is loaded from CSV files into SQL Server  
- No transformations are applied  

### Silver Layer (Processed Data)
- Data is cleaned and standardized  
- Handles missing values and inconsistencies  
- Ensures data quality before further use  

### Gold Layer (Analytical Data)
- Contains structured datasets for reporting  
- Built using fact and dimension tables  
- Optimized for analytical queries  

---

## Project Overview

The project covers the complete data workflow:

- Designing the data architecture  
- Building ETL pipelines  
- Transforming and structuring data  
- Creating analytical models  
- Generating insights using SQL  

---

## Objective

To build a data warehouse using SQL Server that integrates data from multiple sources and supports efficient analysis.

---

## Key Components

### Data Sources
- ERP and CRM datasets  
- Provided in CSV format  

### Data Processing
- Data cleaning and validation  
- Standardization of formats  

### Data Integration
- Combining multiple datasets into a unified structure  
- Ensuring consistency across sources  

### Scope
- Focus on the latest available data  
- No historical data tracking  

### Documentation
- Includes dataset descriptions and data model references  
- Designed to support both technical and analytical use  

---

## Diagrams

**How the CRM and ERP sources connect**

![Data integration](docs/data_integration.png)

**Gold layer star schema** (column details are in the [data catalog](docs/data_catalog.md))

![Data model](docs/data_model.png)

---

## Repository Structure

```
data-warehouse/
├── datasets/
│   ├── source_crm/          # cust_info, prd_info, sales_details CSVs
│   └── source_erp/          # CUST_AZ12, LOC_A101, PX_CAT_G1V2 CSVs
├── docs/                    # diagrams and the gold layer data catalog
├── scripts/
│   ├── init_database.sql    # creates the DataWarehouse database and schemas
│   ├── bronze/              # bronze tables + load procedure
│   ├── silver/              # silver tables + cleaning/load procedure
│   └── gold/                # gold views (dim_customers, dim_products, fact_sales)
└── tests/                   # data quality checks for silver and gold
```

---

## How to Run

Needs SQL Server (Express or Developer edition is fine) and SSMS or Azure Data Studio.

1. Run `scripts/init_database.sql`. It drops and recreates the `DataWarehouse` database.
2. In `scripts/bronze/proc_load_bronze.sql`, change the `BULK INSERT` file paths (`C:\sql\dwh_project\datasets\...`) to where you cloned the repo.
3. Run the DDL and procedure scripts in order: bronze, silver, gold.
4. Load the data:
   ```sql
   EXEC bronze.load_bronze;
   EXEC silver.load_silver;
   ```
5. Run the scripts in `tests/` to check data quality.

---

## Analytics

The project includes SQL-based analysis for:

- Customer behavior  
- Product performance  
- Sales trends  

---

**Abhinav Jain**  
📧 Email: abhinavjain0413@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/abhinavjain0413/)  
