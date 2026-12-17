# Retail Analytics Data Warehouse | Snowflake

## Project Overview
An end-to-end analytics engineering project demonstrating
the development of a cloud-based retail data warehouse
using Snowflake and SQL.

The project transforms 541,909 retail transaction records
into structured, analytics-ready datasets through data
ingestion, transformation, validation, and dimensional
modeling.

## Business Objective
Develop a centralized and reliable data warehouse that
supports business intelligence and retail analytics,
including:

- Sales and revenue analysis
- Customer purchasing behavior
- Product performance
- Geographic sales trends
- Time-based sales analysis

## Technology Stack
- Snowflake
- Snowsight
- SQL
- GitHub
- ELT
- Dimensional Modeling

## Data Warehouse Architecture

```mermaid
flowchart TD
    A[Retail Transaction CSV] --> B[Snowflake Internal Stage]
    B --> C[RAW Layer]
    C --> D[STAGING Layer]
    D --> E[ANALYTICS Layer]
    E --> F[Fact and Dimension Tables]
    F --> G[Business Intelligence and Reporting]
```

### RAW Layer
- Preserves original source data
- Uses internal stages and file formats
- Loads records using COPY INTO
- Validates ingestion through row counts and load history

### STAGING Layer
- Standardizes data types and formats
- Handles missing values
- Cleans customer and product attributes
- Prepares data for dimensional modeling

### ANALYTICS Layer
- Implements dimensional modeling
- Organizes transactional measures into a sales fact table
- Creates customer, product, country, and date dimensions
- Supports downstream business intelligence reporting

## Dimensional Data Model

```mermaid
flowchart TD
    A[DIM_CUSTOMER] --- E[FACT_SALES]
    B[DIM_PRODUCT] --- E
    C[DIM_COUNTRY] --- E
    D[DIM_DATE] --- E
```

## Data Quality and Validation
- Source-to-target row count validation
- Null value identification
- Data type validation
- Duplicate record identification
- Data ingestion error handling

## Technical Skills Demonstrated
- Cloud data warehousing
- SQL development
- Data ingestion and ELT
- Layered data architecture
- Dimensional modeling and star schemas
- Fact and dimension tables
- Surrogate keys
- SQL window functions
- Data quality and validation
- Technical documentation

## Dataset
Online Retail Dataset

Source: UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/352/online+retail

## Snowflake Implementation

The following screenshots demonstrate the implementation
and execution of the retail analytics data warehouse
within Snowflake.

### 1. Data Warehouse Architecture

The database is organized into RAW, STAGING, and
ANALYTICS schemas, separating data ingestion,
transformation, and business-ready data models.

![Database Architecture](screenshots/database_structure.png)

### 2. Raw Data Ingestion

Retail transaction records were ingested into Snowflake
using an internal stage, file format, and COPY INTO.

![Raw Data](screenshots/raw_data.png)

### 3. Data Ingestion Validation

Row count validation was performed to confirm the
successful ingestion of 541,909 source records.

![Row Count Validation](screenshots/row_count.png)

### 4. Data Cleaning and Transformation

The staging layer applies SQL transformations to
standardize, cleanse, and prepare transactional data
for downstream analytics.

![Staging Data](screenshots/staging_data.png)

### 5. Dimensional Data Model

The analytics layer implements a star schema consisting
of customer, product, country, and date dimensions
connected to a central sales fact table.

![Dimensional Model](screenshots/dimensional_model.png)

### 6. Business Analytics

SQL aggregations and joins demonstrate how the data
warehouse supports business questions related to
sales, revenue, and retail performance.

![Analytics Results](screenshots/business_analytics.png)


## Future Enhancements
- Power BI integration
- Incremental data loading
- Automated data quality testing
- Role-based access controls
- Pipeline orchestration
- dbt integration

## Author
Khanh Dang

Personal Analytics Engineering Project | December 2026
