# sql-data-warehouse-project
Building a modern data warehouse with SQL Server, including ETL process, data modeling, and analytics.

# Enterprise Data Warehouse & Analytics Solution

An end-to-end data warehousing and business intelligence implementation using **Microsoft SQL Server**. This project demonstrates the design, ETL processing, data modeling, and analytical reporting required to transform raw operational data into strategic business insights.

---

## Overview & Requirements

This project bridges the gap between raw, multi-source operational data and actionable business analytics by building a structured Data Warehouse (DWH).

### 1. Data Engineering & Architecture

#### Objective
Architect and deploy a centralized SQL Server data warehouse that ingests, cleanses, and unifies transactional data from disparate source systems to power downstream reporting.

#### Key Specifications
* **Data Ingestion**: Extract and load data from heterogeneous operational systems (e.g., ERP and CRM source datasets provided via CSVs).
* **Data Cleansing & Transformation**: Identify and rectify data quality issues, handle missing values, correct data types, and enforce referential integrity.
* **Unified Data Model**: Model facts and dimensions (Star/Snowflake Schema) optimized for fast analytical query performance.
* **Current-State Focus**: Modeled on the latest operational snapshot to prioritize query efficiency and simplicity.
* **Documentation & Data Dictionary**: Complete schema definition and mapping documentation for technical and business users.

---

### 2. Business Intelligence & Analytics

#### Objective
Develop analytical SQL queries and view layers to surface actionable metrics across core operational pillars.

#### Key Analytics Focus Areas
* **Customer Dynamics**: Segment customer bases, track acquisition metrics, and evaluate lifetime value.
* **Product Performance**: Analyze sales velocity, product category performance, and inventory turnover insights.
* **Revenue & Sales Trends**: Monitor time-series sales growth, seasonal performance, and overall revenue distribution.

These analytical assets equip stakeholders with empirical data to support data-driven strategic decisions.

---

## Tech Stack & Tools

* **Database Engine**: Microsoft SQL Server
* **Language**: T-SQL (Transact-SQL)
* **Data Modeling**: Star Schema / Dimensional Modeling
* **Version Control**: GitHub

---

## 📁 Repository Structure

```text
├── data/                  # Raw CSV source datasets (ERP, CRM)
├── docs/                  # Architecture diagrams and data dictionary
├── scripts/
│   ├── 01_schema/        # Table creation, constraints, and relationships
│   ├── 02_etl/           # Data loading, cleaning, and transformation logic
│   └── 03_analytics/     # Analytical queries and reporting views
└── README.md              # Project documentation

```
#### About Me
Hi! I'm Mickel Christ P. Tolentino, an incoming 4th-year Information Systems student passionate about building reliable data architectures, optimizing ETL pipelines, and designing robust data systems.

Career Goal: Aspiring Data Engineer

Interests: Data Warehousing, SQL Optimization, Pipeline Automation, & Business Intelligence

Connect with me: 
    LinkedIn: https://www.linkedin.com/in/mickel-christ-tolentino-1a1675382/
    GitHub: https://github.com/mickelchristtolentino-git 
