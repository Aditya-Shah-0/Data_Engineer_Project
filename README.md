🏗️ Architecture Overview
The pipeline follows the standard Medallion (Multi-hop) architecture to ensure data quality and lineage:

Ingestion Layer (AWS S3): Raw data is landing in S3 buckets. Once processed, files are moved to an Archive folder to maintain a clean landing zone.

Orchestration (Lakeflow Jobs): Databricks Lakeflow triggers and manages the end-to-end workflow.

Medallion Layers (Child Company):

Bronze: Raw data ingestion with minimal transformation (keeps history).

Silver: Cleaned, filtered, and augmented data ready for specialized analysis.

Gold (Child): Aggregated data specific to the child company's business logic.

Consolidation Layer (Parent Company):

The Child Gold layer is merged into the Parent Gold Analytics Table, providing a unified view of the entire organization.

Governance (Unity Catalog): Centralized access control, auditing, and data lineage across both Parent and Child schemas.

Serving Layer:

Dashboards: Visual reporting for business stakeholders.

Databricks Genie: Natural language data room for ad-hoc AI-powered querying.

🚀 Technologies Used
Platform: Databricks

Storage: AWS S3 (Data Lake)

Governance: Unity Catalog

Orchestration: Databricks Lakeflow Jobs

Data Processing: Apache Spark (PySpark/SQL)
