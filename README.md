# Warehouse Sales ETL Project

## Project Overview
This project demonstrates an end-to-end ETL workflow on warehouse sales data.
Data was cleaned, transformed, and loaded into SQL Server.

## Steps Performed
- Handled missing values:
  - `SUPPLIER` → "UNKNOWN"
  - `ITEM TYPE` → "MISC"
  - `RETAIL SALES` → 0.0
- Transformed date column → extracted year, month, formatted as `dd-mm-yyyy`.
- Added calculated column `TOTAL_REVENUE`.
- Loaded cleaned data into SQL Server.
- Verified data in SQL Server.

## Tech Stack
- Python (Pandas, SQLAlchemy, PyODBC)
- SQL Server
- Jupyter Notebook

## Learning Outcomes
- ETL pipeline creation
- Data cleaning & transformation
- SQL Server integration
