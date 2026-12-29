# SQL Data Warehouse Project

## Project Overview

This project demonstrates the development of an end-to-end
data warehouse using Microsoft SQL Server. The warehouse
integrates data from CRM and ERP source systems into a
centralized, structured, and analytics-ready data model.

The project follows Medallion Architecture, consisting of
Bronze, Silver, and Gold layers. Each layer serves a
specific purpose in transforming raw source data into
reliable information for business intelligence and reporting.

## Business Objective

The objective of this project is to consolidate customer,
product, and sales information from multiple source systems
into a single data warehouse.

The warehouse is designed to support business analysis in
areas such as:

- Customer behavior and purchasing patterns
- Product performance
- Sales trends and revenue
- Customer demographics
- Product category performance

## Data Architecture

The warehouse follows a three-layer Medallion Architecture.

| Layer | Purpose |
|-------|---------|
| Bronze | Ingest and preserve raw source data |
| Silver | Clean, validate, and standardize data |
| Gold | Create business-ready analytical datasets |

Data flows from CSV source files through the Bronze and
Silver layers before being organized into a star schema
within the Gold layer.

## Data Sources

The project uses six CSV datasets from two source systems.

### CRM (Customer Relationship Management)

- Customer information
- Product information
- Sales transactions

### ERP (Enterprise Resource Planning)

- Customer demographic information
- Customer geographic information
- Product category information

## Tools and Technologies

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- Git and GitHub
- Draw.io
- CSV files

## Project Implementation

### Bronze Layer - Data Ingestion

- Created database schemas and staging tables.
- Imported raw CRM and ERP datasets.
- Developed stored procedures for data ingestion.
- Implemented full-load processes.

### Silver Layer - Data Transformation

- Identified and resolved data quality issues.
- Removed duplicate records.
- Handled missing and inconsistent values.
- Standardized data formats and naming conventions.
- Applied business rules and derived columns.
- Prepared data for dimensional modeling.

### Gold Layer - Data Modeling

- Integrated cleaned CRM and ERP data.
- Created customer and product dimension views.
- Created a sales fact view.
- Generated surrogate keys.
- Implemented a star schema for analytical reporting.

## Data Model

The Gold layer consists of three primary views:

| View | Description |
|------|-------------|
| gold.dim_customers | Customer attributes and demographics |
| gold.dim_products | Product details and categories |
| gold.fact_sales | Sales transactions and financial measures |

## Technical Skills Demonstrated

- Data warehouse architecture
- ETL pipeline development
- Relational database design
- Data cleansing and transformation
- Data quality validation
- SQL joins and window functions
- Stored procedures
- Dimensional modeling
- Fact and dimension tables
- Surrogate keys
- Technical documentation
- Version control

## Repository Structure

    datasets/       Source CRM and ERP datasets
    docs/           Architecture and project documentation
    scripts/        Database and ETL scripts
        bronze/     Raw data ingestion
        silver/     Data cleansing and transformation
        gold/       Dimensional data modeling
    tests/          Data quality validation scripts

## Execution Order

1. Run init_database.sql.
2. Create the Bronze tables.
3. Create and execute the Bronze loading procedure.
4. Create the Silver tables.
5. Create and execute the Silver loading procedure.
6. Create the Gold views.
7. Perform data quality validation.

## Project Outcomes

The resulting data warehouse provides a centralized
analytical data model designed to reduce the complexity
of querying multiple source systems.

The project demonstrates how raw operational data can
be transformed into structured information that supports
business intelligence and data-driven decision-making.

## Acknowledgments

This project was developed as a guided learning project
based on the SQL Data Warehouse course by Data With Baraa.

Original project:
https://github.com/DataWithBaraa/sql-data-warehouse-project

## Author

Alyssa Miller

Data Engineering | Data Analytics | Business Intelligence
