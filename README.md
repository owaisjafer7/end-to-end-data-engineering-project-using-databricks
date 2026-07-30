# End-to-end-data-engineering-project-using-databricks

An end-to-end data engineering pipeline built on Databricks, simulating a real-world FMCG (Fast-Moving Consumer Goods) scenario: a large retail company acquires a smaller one, and both companies' data must be consolidated into a single, unified lakehouse.

📖 Overview

Two companies — Atlon (the acquirer) and SportsBar (the acquired) — each bring their own data systems, schemas, and inconsistencies. This project builds a pipeline that ingests, cleans, reconciles, and merges both datasets into a single lakehouse, then surfaces the results through dashboards and natural-language querying for business stakeholders.

🏛️ Architecture

The pipeline follows the Medallion Architecture pattern:

Raw Data (S3)
     │
     ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   BRONZE    │  ───▶│   SILVER    │ ───▶ │    GOLD     │
│  Raw Ingest │      │ Cleaned &   │      │ Business-   │
│             │      │ Conformed   │      │ Ready Tables│
└─────────────┘      └─────────────┘      └─────────────┘
                                                   │
                                                   ▼
                                    ┌───────────────────────────┐
                                    │  BI Dashboard + Genie     │
                                    │  (Stakeholder Reporting)  │
                                    └───────────────────────────┘
                                    
Bronze — Raw data ingested as-is from Amazon S3
Silver — Cleaned, deduplicated, and schema-conformed data across both source systems
Gold — Business-ready, denormalized tables optimized for analytics and reporting
⚙️ Tech Stack
Layer	Tools
Storage	Amazon S3
Processing	Apache Spark (via Databricks)
Language	Python, SQL
Orchestration	Databricks Workflows
Analytics / BI	Databricks Dashboards, Databricks Genie (natural language querying)
Platform	Databricks Free Edition
✨ Key Features
Dimension processing — conforms dimension tables from two disparate source systems into a unified model
Historical + incremental fact loads — supports both full historical backfills and ongoing incremental updates
Pipeline orchestration — automated, scheduled end-to-end data flow
Denormalized gold table — purpose-built for fast, flexible analytics
Natural language querying — business users can ask questions of the data directly via Databricks Genie
BI dashboard — stakeholder-facing visual reporting on consolidated business metrics
🔄 Pipeline Stages
Data Import & Catalog Setup — configure Databricks catalog and unity structure
AWS S3 Setup — provision storage and connect to Databricks
Dimension Processing — clean and conform dimension tables from both companies
Fact Processing (Historical) — full backfill of historical transactional data
Fact Processing (Incremental) — ongoing incremental data loads
Orchestration — automate and schedule the pipeline
Denormalization & Genie — build analytics-ready tables with NL query support
Dashboarding — visualize consolidated KPIs for stakeholders
🗂️ Data Model

Built around a classic star schema, with conformed dimensions (product, store, time, etc.) feeding into consolidated fact tables that unify transactional data from both Atlon and SportsBar.

🎯 Business Outcome

Enables the merged company to answer questions that were previously impossible — such as trends spanning both legacy businesses — by unifying previously siloed data into one queryable, governed lakehouse.

Built on Databricks Free Edition as a hands-on deep dive into lakehouse architecture and real-world ETL design in the retail/FMCG space.
