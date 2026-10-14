Real Estate Data Pipeline: Medallion Architecture

Overview

This project is an end-to-end Data Engineering ETL (Extract, Transform, Load) pipeline built using PySpark. It processes the Ames Housing dataset, transforming raw, messy real estate records into a clean, machine-learning-ready dataset.

The pipeline implements a Medallion Architecture (Bronze, Silver, Gold layers) and features a dynamic execution environment, allowing the exact same codebase to run seamlessly in the Databricks cloud (using Delta Lake) and on a local Windows machine (using Apache Parquet).

Architecture & Tech Stack

Language: Python, SQL

Processing Engine: Apache Spark (PySpark)

Cloud Environment: Databricks, Unity Catalog

Local Environment: VS Code, Hadoop Winutils

Storage Formats: Delta Lake (Cloud), Parquet (On-Prem)

Pipeline Stages

1. Bronze Layer (Raw Data)

Objective: Land the raw data from train.csv into the data lake as quickly as possible.

Process: Reads raw CSV files, infers initial schemas, and writes the data exactly as-is to Delta/Parquet formats. This acts as our historical archive.

2. Silver Layer (Cleansed Data)

Objective: Filter, clean, and standardize the data.

Process:

Standardizes missing values (converting literal "NA" strings to programmatic Nulls).

Calculates data sparsity and drops columns exceeding a 75% missing threshold.

Removes duplicate records.

Enforces strict schema definitions.

3. Gold Layer (Business-Ready Data) [In Progress]

Objective: Feature engineering and final preparation for Data Science/Machine Learning consumption.

Process: Imputation of remaining missing values, categorical encoding, and business-level aggregations.

Dynamic Environment Execution

This project utilizes environment-aware code blocks. By detecting the presence of a native Databricks spark session, the pipeline automatically toggles storage paths and file formats:

Databricks: Routes I/O to Unity Catalog Volumes and utilizes .format("delta").

Local (VS Code): Instantiates a local SparkSession, patches Windows Hadoop dependencies, routes I/O to local directories, and utilizes .format("parquet").