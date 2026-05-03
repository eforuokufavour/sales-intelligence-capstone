# sales-intelligence-capstone
10Alytics Capstone - Sales Intelligence &amp; Strategic Retail Data Migration
# Sales Intelligence Capstone Project
**10Alytics | Data Migration Specialization**

## Project Overview
A nationwide retail company needed a centralized analytics platform 
to understand customer behavior, product performance, and regional 
sales patterns across multiple years.

## Project Components
| File | Description |
|------|-------------|
| ERD.png | Star Schema Entity Relationship Diagram |
| schema.sql | PostgreSQL database schema (DDL) |
| data_cleaning.ipynb | Data cleaning & transformation notebook |
| load_to_db.py | Python script to load data into PostgreSQL |

## Tech Stack
- Python (Pandas)
- PostgreSQL
- SQLAlchemy
- Jupyter Notebook

## Database Schema
Star schema with 4 dimension tables and 1 fact table:
- dim_customer
- dim_product
- dim_date
- dim_payment
- fact_transaction

## Key Analyses
- Average monthly sales per product category
- Cities with revenue above the 95th percentile
- Monthly profit trends
- Top customers by revenue
