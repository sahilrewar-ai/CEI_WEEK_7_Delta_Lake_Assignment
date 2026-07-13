# Delta Lake Assignment

## Overview

This project demonstrates incremental data processing using **Delta Lake** in **Databricks** with **Apache Spark (PySpark)**. The assignment covers loading data into a Delta table, performing data cleaning, creating incremental data, applying the MERGE operation, validating the results, and displaying the final dataset.

---

## Objective

To perform incremental data processing using Delta Lake by:
- Loading an employee dataset into a Delta table
- Cleaning the dataset
- Creating an incremental dataset
- Applying the MERGE operation
- Validating the final results
- Displaying the updated dataset and summary statistics

---

## Technologies Used

- Databricks
- Apache Spark (PySpark)
- Delta Lake
- Python
- SQL

---

## Project Structure

```
delta_lake_assignment/
│
├── data/
│   ├── employee_master.csv
│   └── incremental_data.csv
│
├── notebooks/
│   └── delta_lake_assignment.ipynb
│
├── screenshots/
│   ├── data_loading/
│   ├── data_cleaning/
│   ├── merge_operation/
│   ├── validation/
│   └── final_output/
│
├── report/
│   └── Assignment_Summary_Incremental_Data_Processing_Delta_Lake.pdf
│
└── README.md
```

---

## Implementation Steps

1. Created an employee dataset with 1000 records.
2. Loaded the dataset into a Delta table (`employee_master`).
3. Performed data cleaning by handling NULL values and removing duplicate records.
4. Created an incremental dataset containing updated and new employee records.
5. Applied the Delta Lake MERGE operation to update existing records and insert new records.
6. Validated the results using row count and duplicate checks.
7. Displayed the final dataset and generated summary statistics.

---

## Key Features

- Delta Lake Managed Table
- Data Cleaning
- Incremental Data Processing
- MERGE (UPSERT) Operation
- Data Validation
- Summary Statistics

---

## Expected Outcome

- Clean employee dataset
- Updated existing employee records
- Inserted new employee records
- No duplicate employee IDs
- Successful incremental data processing using Delta Lake

---

## Author

**Name:** Sahil Rewar 
**Course:** B.Tech (Artificial Intelligence)  
**Subject:** Big Data Analytics / Delta Lake Assignment