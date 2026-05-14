# End-to-End SQL Data Warehouse Project
Raw Files -> Bronze -> Silver -> Gold -> Analytics

This project presents a full end-to-end SQL Data Warehouse built in SQL Server, starting from raw source data to analytical insights.
It follows a layered architecture where data moves through structured transformation stages before being used for reporting and analysis.
The goal was to solve the common business problem of "Data Silos" by integrating multiple sources into a Single Source of Truth for advanced reporting and business decision-making.

## Tech Stack & Skills
1 Database: SQL Server (T-SQL)
2 Architecture: Medallion Architecture (Bronze, Silver, Gold)
3 Data Modeling: Dimensional Modeling (Star Schema, Fact and Dimension Tables)
4 ETL/ELT: Automated SQL scripts for extraction, transformation, and loading
5 Advanced SQL: CTEs, Window Functions, Subqueries, Joins, and Data Cleansing
6 DevOps and Documentation: Git, GitHub, Documentation

---

## Data Architecture and Pipeline

![data_architecture](blueprints/diagrams/architecture.png)


I implemented a Separation of Concerns (SoC) approach to ensure scalability and data traceability:

1 Bronze Layer (Raw)
   Role: Landing zone for raw data from multiple sources (CSV/source systems).
   Process: Truncate and insert logic to capture data as-is.
2 Silver Layer (Cleaned)
   Role: Standardized and cleansed data.
   Process: Type conversions, null handling, and formatting. Integrity constraints remove duplicates.
3 Gold Layer (Analytical)
   Role: Business-ready tables optimized for reporting.
   Process: Star schema with fact and dimension views for analytics.



----

## Key Features and Engineering Highlights
1 Star Schema Implementation: Fact and dimension views for analytics.
2 Data Quality Assurance: SQL quality checks for keys, relationships, and completeness.
3 Performance Optimization: Efficient T-SQL patterns and set-based transformations.
4 Documentation: Diagrams and analysis report included in the repo.

----

## Business Impact and Analytics

Beyond just moving data, Advanced SQL is used to uncover insights.

Report: [analysis/report/sales_analysis_report.docx](analysis/report/sales_analysis_report.docx)

| **Analysis**               |   **Focus**                        |
| -------------------        |:----------------------------------:|
|  Yearly Sales Trend        | Revenue growth over time           |
| Running Sales (Cumulative) | Sales acceleration pattern         |
| Product YoY Comparison     | Historical benchmarking            |
| Category Contribution      | Share of total sales               |
| Customer Segmentation      | VIP / Regular / New classification |


-----

## How to Run
1 Open SQL Server Management Studio (SSMS).
2 Execute scripts in order:
   - warehouse/bootstrap/create_database.sql
   - warehouse/staging/define_raw.sql
   - warehouse/staging/load_raw.sql
   - warehouse/refined/define_refined.sql
   - warehouse/refined/load_refined.sql
   - warehouse/mart/define_mart.sql
3 Validate with:
   - warehouse/checks/refined_checks.sql
   - warehouse/checks/mart_checks.sql
  
-----

## Conclusion
This project demonstrates a production-grade workflow that transitions from raw data to a business-ready warehouse using a Medallion architecture and star schema modeling.


