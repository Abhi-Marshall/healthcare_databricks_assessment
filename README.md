# Databricks Healthcare Lakehouse Pipeline

## Project Overview
This project implements a HIPAA-aware end-to-end data pipeline on Databricks using the Medallion Architecture (Bronze, Silver, Gold). It processes patient visits, demographics, billing, and real-time lab admissions, transforming raw data into analytically rich clinical and financial KPIs while enforcing strict data governance and security.

## Tech Stack
* **Platform:** Databricks Data Intelligence Platform
* **Languages:** PySpark, Spark SQL
* **Storage:** Delta Lake
* **Streaming:** Spark Structured Streaming, Databricks Auto Loader
* **Governance:** Unity Catalog
* **Orchestration:** Databricks Workflows

## Pipeline Architecture (Medallion)

* **🥉 Bronze Layer (Raw Ingestion):** * Ingests multi-file CSV data (batch and streaming via Auto Loader) with schema inference.
  * Enforces data quality using Delta table constraints (`CHECK`, `NOT NULL`).
* **🥈 Silver Layer (Cleansed & Enriched):** * Cleanses and casts data types, calculates financial liabilities, and categorizes patient visits.
  * Implements **Slowly Changing Dimensions (SCD Type 2)** using `MERGE INTO` to track historical changes in patient demographics.
  * Optimized using `ZORDER` indexing and Change Data Feed (CDF).
* **🥇 Gold Layer (Aggregated KPIs):** * Generates business-level views for clinical summaries (recovery rates, average stay) and monthly financial revenue.
  * Powers Databricks SQL Dashboards and automated alerts.

## Security & Governance (HIPAA Alignment)
Given the highly sensitive nature of medical data, this project relies heavily on **Unity Catalog** to enforce strict access controls:
* **Dynamic Data Masking:** PII columns (Name, DOB, Phone Number) are masked and return `NULL` for users without explicit authorized roles (`phi_access`).
* **Row-Level Security (RLS):** Doctor-level filters ensure physicians can only query and view patient records associated with their specific `doctor_id`.

## Orchestration & Monitoring
The entire ETL process is automated using **Databricks Workflows**. The DAG is scheduled to run nightly on an auto-terminating Job Cluster, featuring task dependencies, a 3-attempt retry policy on raw ingestion, and automated email alerts for pipeline failures.
