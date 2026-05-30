# Fintech ETL Pipeline — Apache Airflow + AWS

## Overview
Production-style ELT pipeline for financial data ingestion, transformation, and warehousing. Built using the same architectural patterns used in real fintech environments.

## Architecture
- **Orchestration**: Apache Airflow DAGs (batch + near-real-time)
- **Ingestion**: AWS S3 + Lambda event triggers
- **Transformation**: Python (pandas, PySpark)
- **Warehousing**: Amazon Redshift
- **Monitoring**: CloudWatch alerts + data quality checks
- **API layer**: FastAPI serving transformed data to downstream consumers

## Tech Stack
Python · Apache Airflow · AWS (S3, Redshift, Glue, Lambda) · PostgreSQL · Docker · FastAPI

## Key Concepts Demonstrated
- Idempotent pipeline design
- Data quality validation at ingestion
- Schema evolution handling
- Retry logic and dead-letter queues

## Author
Sanyam Labroo — Data Engineer | Fintech | AWS · Airflow · PySpark
