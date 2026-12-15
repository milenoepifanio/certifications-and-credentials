# Databricks Fundamentals — Badge Study Guide

This study guide summarizes the essential concepts from the four chapters of the Databricks Fundamentals course, focusing on the knowledge required to prepare for the Fundamentals Badge assessment.

The main objective is to understand the Databricks platform, the Lakehouse architecture, and the purpose of each product and feature.

---

# 1. Databricks Story

## 1.1. History and Mission

- Databricks was founded in 2013 by the creators of Apache Spark and other researchers from UC Berkeley.
- Its mission is to **democratize Data and AI**.
- In 2021, a research paper formalized the Data Lakehouse architecture.
- The Databricks Data Intelligence Platform unifies data, analytics, and artificial intelligence.

## 1.2. Main Business Drivers

The three main reasons organizations adopt Databricks are:

- **Cost Reduction:** Reduce infrastructure and operational costs.
- **AI-Driven Transformation:** Accelerate business transformation through AI.
- **Quality Improvement:** Improve data quality, operational efficiency, and business outcomes.

## 1.3. Challenges of Traditional Data Architectures

- Fragmented data platforms and technologies.
- Data silos.
- Duplicated infrastructure and storage costs.
- Difficulty maintaining a Single Source of Truth.
- Decentralized and inconsistent governance.
- Difficulty deploying AI projects into production.
- Proprietary technologies and vendor lock-in.
- Different platforms requiring different technical skills.

## 1.4. Databricks Value Proposition

Databricks aims to replace fragmented data ecosystems with a unified, open, governed, and intelligent platform.

The main expected benefits are:

- Reduced costs and architectural complexity.
- Unified data governance.
- Improved data quality and reliability.
- Increased collaboration.
- Faster development and deployment of data and AI solutions.

---

# 2. Data Lakehouse and Data Intelligence

## 2.1. Data Warehouse vs. Data Lake vs. Data Lakehouse

| Characteristic | Data Warehouse | Data Lake | Data Lakehouse |
|---|---|---|---|
| Structured data | Yes | Yes | Yes |
| Semi-structured data | Limited | Yes | Yes |
| Unstructured data | Limited | Yes | Yes |
| BI and reporting | Strong | Limited | Strong |
| Machine Learning | Limited | Strong | Strong |
| Streaming | Limited | Strong | Strong |
| Low-cost storage | Limited advantage | Yes | Yes |
| Governance | Strong | More complex | Unified |
| ACID transactions | Yes | Not natively | Yes |
| Flexibility | Limited | High | High |

This comparison considers traditional implementations of these architectures.

## 2.2. Data Warehouse

A centralized repository designed primarily for Business Intelligence, reporting, and analytical workloads.

### Strengths

- High analytical query performance.
- Structured and standardized data.
- Reliable and consistent information.
- Strong support for BI and reporting.

### Downsides

- Limited flexibility for different data types.
- Limited support for Data Science, AI, and streaming in traditional architectures.
- Higher storage and infrastructure costs in some implementations.

## 2.3. Data Lake

A centralized repository capable of storing structured, semi-structured, and unstructured data.

### Strengths

- Low-cost and scalable storage.
- Support for all data types.
- Support for Machine Learning, Generative AI, and streaming.
- Flexible data storage.

### Downsides

- Complex implementation and maintenance.
- Limited BI performance without additional optimization.
- Governance and security challenges.
- Risk of becoming an unreliable Data Swamp.
- A separate Data Warehouse may still be required.

## 2.4. Data Lakehouse

> One platform to unify all your data, analytics, and AI workloads.

The Data Lakehouse combines the advantages of Data Warehouses and Data Lakes.

### Three Core Principles

- Support for Machine Learning, SQL, BI, and streaming workloads.
- A unified security and governance approach for all data assets across clouds.
- An open and reliable data platform capable of handling all data types.

### Main Benefits

- Reduced data duplication.
- Reduced infrastructure costs.
- Unified governance.
- Improved data reliability.
- Open data formats.
- Support for analytical and AI workloads.
- Simplified data architecture.

## 2.5. Data Intelligence

Data Intelligence is the process of using AI systems to learn, understand, and reason about an organization's data.

In Databricks, the Lakehouse provides the architectural foundation for Data Intelligence.

### Sources of Business Context

- Data catalogs.
- Metadata.
- Documentation.
- Dashboards.
- Notebooks.
- Queries.
- Data lineage.
- Data popularity.
- Recently accessed assets.
- Security and access policies.

### Main Capabilities

- Find relevant data and AI assets.
- Generate highly relevant and contextualized responses.
- Understand business semantics.
- Respect existing user permissions.
- Improve accessibility to enterprise data.

## 2.6. Data Lakehouse vs. Data Intelligence

| Concept | Responsibility |
|---|---|
| Data Lakehouse | Provides the architectural foundation for storing, processing, and governing data |
| Data Intelligence | Uses AI to understand enterprise data and business context |

**Key concept:** In Databricks, the Lakehouse is the foundation of Data Intelligence.

---

# 3. Databricks Architecture

## 3.1. Unified Architecture

Databricks provides a unified architecture covering the entire data lifecycle.

Data Sources → Ingest → Transform → Query → Visualize → Serve → External Applications

| Stage | Responsibility |
|---|---|
| Data Sources | Provide raw data |
| Ingest | Collect and load data |
| Transform | Clean, validate, and enrich data |
| Query | Access and analyze data |
| Visualize | Create dashboards and reports |
| Serve | Make data and AI assets available for consumption |
| External Applications | Integrate data and AI capabilities with external systems |

## 3.2. Supported Cloud Providers

| Cloud Provider | Storage Service |
|---|---|
| Amazon Web Services (AWS) | Amazon S3 |
| Microsoft Azure | Azure Data Lake Storage (ADLS) |
| Google Cloud Platform (GCP) | Google Cloud Storage (GCS) |

Databricks separates storage from compute.

### Benefits of Storage and Compute Separation

- Independent scalability.
- Improved cost efficiency.
- Flexible computing resources.
- Reduced data duplication.
- Support for different workloads on the same data.

## 3.3. Well-Architected Lakehouse

The Well-Architected Lakehouse consists of seven architectural pillars.

### Lakehouse-Specific Pillars

| Pillar | Purpose |
|---|---|
| Data Governance | Ensure data quality, security, discoverability, and proper management |
| Interoperability and Usability | Promote open standards, integration, accessibility, and collaboration |

### Common Architectural Pillars

| Pillar | Purpose |
|---|---|
| Operational Excellence | Automate and continuously improve operations |
| Security, Privacy, and Compliance | Protect data and meet regulatory requirements |
| Reliability | Ensure availability and resilience |
| Performance Efficiency | Optimize workload execution and resource utilization |
| Cost Optimization | Control costs and maximize resource efficiency |

**Key concept:** Data Governance and Interoperability and Usability are the two Lakehouse-specific pillars.

## 3.4. Serverless Compute

Serverless Compute provides fully managed and automatically optimized computing resources.

Databricks manages the underlying infrastructure, allowing users to focus on their workloads.

### Main Characteristics

| Characteristic | Benefits |
|---|---|
| Simple and Fast | Minimal configuration and fast startup |
| Efficient | Consumption-based pricing and automatic optimization |
| Reliable | Secure infrastructure and intelligent failover mechanisms |

### Supported Workloads

- Databricks SQL.
- Lakeflow.
- AI/BI.
- Mosaic AI.

**Key concept:** Databricks manages the underlying Serverless Compute infrastructure.

## 3.5. Open Data Formats

| Technology | Type | Purpose |
|---|---|---|
| Apache Parquet | Columnar file format | Efficient analytical data storage |
| Delta Lake | Open table format | ACID transactions, reliability, and versioning |
| Apache Iceberg | Open table format | Scalable management of analytical tables |

### Main Benefits

- Reduced vendor lock-in.
- Improved interoperability.
- Greater control over enterprise data.
- Reduced unnecessary data replication.
- Lower infrastructure and storage costs.

**Key concept:** Parquet is a file format, while Delta Lake and Apache Iceberg are table formats.

## 3.6. Unity Catalog

Unity Catalog is the unified governance solution for data and AI assets in Databricks.

> Define once, secure everywhere.

Governance policies can be defined centrally and consistently applied across supported workloads and governed assets.

### Main Capabilities

| Category | Capabilities |
|---|---|
| Security | Access control and auditing |
| Collaboration | Data discovery and secure data sharing |
| Quality | Data lineage and quality monitoring |
| Insights | Cost controls and business semantics |

### Key Features

- Centralized access control.
- Standards-compliant security model.
- Built-in auditing.
- Table-level and column-level lineage.
- Data and asset discovery.
- Data quality monitoring.
- Secure data sharing.
- System Tables access.
- Cost and usage monitoring.

### Governed Assets

- Tables.
- Views.
- Files.
- AI and ML models.
- Notebooks.
- Dashboards.

Governance capabilities vary depending on the asset type.

### Three-Level Namespace

Unity Catalog organizes data objects using a three-level namespace:

`catalog.schema.object`

Example:

`production.sales.customers`

| Level | Responsibility |
|---|---|
| Catalog | Top-level container |
| Schema | Logical grouping of related objects |
| Object | Individual data asset |

### System Tables

System Tables provide operational and administrative information about the Databricks environment.

They support:

- Billing and cost analysis.
- Usage monitoring.
- Audit log analysis.
- Workload monitoring.
- Operational observability.

## 3.7. Key Elements of Data Governance

- Data cataloging.
- Data classification.
- Auditing data entitlements and access.
- Data discovery.
- Data sharing and collaboration.
- Data lineage.
- Data security.
- Data quality.

## 3.8. Regulation and Compliance

Databricks supports several security standards and regulatory frameworks.

- SOC 2 Type II.
- ISO 27001.
- ISO 27017.
- ISO 27018.
- FedRAMP High.
- HITRUST.
- HIPAA.
- PCI DSS.
- GDPR.
- CCPA.

Compliance is a shared responsibility, and the availability of specific certifications and compliance programs may vary by cloud provider, region, and deployment configuration.

---

# 4. Databricks Products and Features

## 4.1. Main Products

| Product | Primary Responsibility |
|---|---|
| Lakeflow Connect | Data ingestion |
| Delta Live Tables (DLT) | Declarative data transformation pipelines |
| Lakeflow Jobs | Workflow orchestration |
| Databricks SQL | Data Warehousing and SQL analytics |
| AI/BI | Business Intelligence and AI-powered analytics |
| Mosaic AI | Machine Learning and Generative AI |
| Unity Catalog | Unified data and AI governance |
| Delta Sharing | Open and secure data sharing |
| Clean Rooms | Confidential data collaboration |
| Databricks Marketplace | Discovery and distribution of data products |
| Databricks Workspace | Development and collaboration environment |
| Catalog Explorer | Graphical exploration of governed assets |

## 4.2. Databricks Lakeflow

Lakeflow is the unified Data Engineering solution for data ingestion, transformation, and orchestration.

| Component | Responsibility |
|---|---|
| Lakeflow Connect | Ingestion |
| DLT | Transformation |
| Lakeflow Jobs | Orchestration |

### Lakeflow Connect

Provides native ingestion connectors for databases and applications.

Examples:

- Oracle Database.
- PostgreSQL.
- MySQL.
- SQL Server.
- Salesforce.
- SharePoint.
- Google Analytics.
- ServiceNow.

### Main Benefits

- No-code or low-code ingestion.
- Reduced maintenance.
- Reliable data pipelines.
- High scalability and performance.
- Incremental ingestion and CDC, depending on the connector.

**Keywords:** ingestion, native connectors, low maintenance, and scalability.

### Delta Live Tables (DLT)

Delta Live Tables, subsequently renamed Lakeflow Spark Declarative Pipelines, provides a declarative approach to building reliable data pipelines.

Developers define the expected transformations, while Databricks manages dependencies and supported execution optimizations.

### Main Features

- Declarative pipeline development.
- Automatic dependency management.
- Automatic incrementalization where supported.
- Intelligent optimizations.
- Data quality validation.
- Batch and streaming processing.

**Keywords:** declarative pipelines, automatic incrementalization, transformation, and data quality.

### Lakeflow Jobs

Provides reliable orchestration and automation for data, analytics, and AI workloads.

### Execution Triggers

| Trigger | Description |
|---|---|
| Scheduled | Executes workloads according to a schedule |
| Continuous | Keeps workloads running continuously through managed execution |
| File Arrival | Executes workloads when new files arrive |
| Table Updates | Executes workloads when monitored tables are updated |

### Main Features

- Workflow scheduling.
- Task dependencies.
- Conditional execution.
- Control flow.
- Automated retries.
- Failure handling.
- Monitoring and observability.
- Production workload automation.

**Keywords:** orchestration, scheduling, dependencies, automation, and observability.

## 4.3. Medallion Architecture

The Medallion Architecture progressively improves data quality through three layers.

| Layer | Purpose | Common Operations |
|---|---|---|
| Bronze | Raw data | Ingestion and preservation |
| Silver | Cleaned and enriched data | Validation, filtering, deduplication, and enrichment |
| Gold | Business-ready data | Aggregations, business rules, and analytical modeling |

Bronze → Silver → Gold

- **Bronze:** Raw data.
- **Silver:** Cleaned, validated, and enriched data.
- **Gold:** Business-ready and analytical data.

## 4.4. Databricks SQL

Databricks SQL is an AI-powered Data Warehousing solution built on the Lakehouse architecture.

### Main Benefits

- High-performance analytical queries.
- Support for highly concurrent workloads.
- Predictive and automatic optimizations.
- Reduced infrastructure costs.
- Natural-language analytical capabilities.
- Integration with external BI platforms.

### SQL Warehouses

SQL Warehouses are computing resources designed specifically for SQL workloads.

### Main Capabilities

- ANSI SQL.
- Streaming tables.
- Materialized views.
- Views and temporary views.
- SQL scripting.
- SQL and Python UDFs.
- Change Data Capture (CDC).
- Data quality monitoring.
- Query profiling.
- Query history.
- Row-level and column-level security.
- Lakehouse Federation.

### External BI Integrations

Databricks provides integration with:

- Microsoft Power BI.
- Tableau.

These integrations enable users to consume governed Lakehouse data and simplify data model synchronization.

**Keywords:** Data Warehousing, SQL analytics, SQL Warehouses, and query performance.

## 4.5. AI/BI

AI/BI is the native Databricks Business Intelligence solution enhanced by artificial intelligence.

### Main Capabilities

- Interactive dashboards.
- Natural-language queries.
- AI-powered analytics.
- Business context awareness.
- Self-service analytics.
- Integration with Unity Catalog.

**Keywords:** dashboards, Business Intelligence, natural language, and business insights.

## 4.6. Mosaic AI

Mosaic AI is the Databricks platform for developing, evaluating, deploying, and governing AI solutions.

### Supported Workloads

- Data Science.
- Classical Machine Learning.
- Deep Learning.
- Generative AI.
- Large Language Models (LLMs).
- AI Agents.
- MLOps.
- LLMOps.

### AI Agent Lifecycle

| Stage | Main Capabilities |
|---|---|
| Prepare Data | Data ingestion, ML features, and vector indexes |
| Build Agents | GenAI models, classical ML models, functions, and tools |
| Evaluate Agents | LLM judges, human evaluation, and tracing |
| Deploy Agents | Agent serving, MLOps, LLMOps, and lineage |
| Govern Agents | Guardrails, credentials, usage tracking, and rate limits |

Governance applies throughout the entire AI lifecycle.

### Main Benefits

- Accurate and domain-specific AI results.
- Integration with enterprise systems.
- Support for different AI models.
- Simplified AI development and deployment.
- Increased trust through evaluation, monitoring, and guardrails.

**Keywords:** Machine Learning, Generative AI, AI Agents, evaluation, deployment, and governance.

## 4.7. Delta Sharing

Delta Sharing is an open protocol for securely sharing data across organizations, platforms, cloud providers, and regions.

### Main Benefits

- Open and secure data sharing.
- Cross-cloud and cross-region collaboration.
- Reduced need for data replication.
- Reduced vendor lock-in.
- Centralized sharing permissions.
- Support for different consumption tools.

### Supported Consumption Tools

- Databricks.
- Apache Spark.
- Python.
- Pandas.
- Power BI.
- Other compatible platforms.

Databricks-to-Databricks sharing also supports additional assets, such as notebooks, models, and dashboards, depending on the supported capabilities.

**Keywords:** open protocol, secure sharing, cross-platform, and reduced replication.

## 4.8. Databricks Clean Rooms

Clean Rooms provide a secure environment for collaboration on sensitive data.

Organizations can perform approved analytical operations without directly exposing their underlying sensitive datasets to each other.

### Main Benefits

- Confidential collaboration.
- Protection of sensitive information.
- Controlled data access.
- Privacy-sensitive analytics.

**Keywords:** sensitive data, privacy, and confidential collaboration.

## 4.9. Databricks Marketplace

Databricks Marketplace is an open exchange for discovering, distributing, and monetizing data, analytics, and AI products.

### Available Products

- Datasets.
- Data files.
- Data tables.
- Notebooks.
- Dashboards.
- Machine Learning models.
- Solution Accelerators.

**Key concept:** Databricks Marketplace is powered by Delta Sharing.

**Keywords:** discovery, distribution, monetization, and data products.

## 4.10. Databricks Workspace

Databricks Workspace is the centralized environment where data professionals develop, manage, and collaborate on data and AI projects.

### Main Features

- Centralized access.
- Task shortcuts.
- Object management.
- AI-enhanced search.
- Git integration.
- Collaborative development.

**Keywords:** development environment, collaboration, notebooks, and Git integration.

## 4.11. Catalog Explorer

Catalog Explorer is the graphical interface for discovering, understanding, and managing governed data and AI assets.

### Main Features

- UI-driven access control.
- Data and asset discovery.
- Metadata exploration.
- Table-level lineage.
- Column-level lineage.
- Permission management.
- Impact analysis.

### Unity Catalog vs. Catalog Explorer vs. Workspace

| Product | Responsibility |
|---|---|
| Unity Catalog | Unified governance infrastructure |
| Catalog Explorer | Graphical interface for exploring governed assets |
| Workspace | Centralized development and collaboration environment |

**Key concept:** Unity Catalog provides governance, while Catalog Explorer provides a graphical interface for interacting with governed assets.

---

# 5. Study Priorities

The following priorities are based on the four course chapters and do not represent an official assessment topic distribution.

| Topic | Priority |
|---|---|
| Unity Catalog | Essential |
| Lakeflow Connect, DLT, and Jobs | Essential |
| Data Lakehouse | Essential |
| Data Intelligence | Essential |
| Databricks SQL | High |
| Mosaic AI | High |
| Delta Sharing | High |
| Databricks Marketplace | High |
| Clean Rooms | High |
| Serverless Compute | High |
| Open Data Formats | High |
| AI/BI | Medium |
| Workspace | Medium |
| Catalog Explorer | Medium |
| Well-Architected Lakehouse | Medium |
| Databricks History and Mission | Complementary |
| Regulation and Compliance | Complementary |

---

# 6. Scenario-Based Quick Reference

| Scenario | Correct Product or Concept |
|---|---|
| Ingest data from external databases and applications | Lakeflow Connect |
| Build declarative transformation pipelines | DLT / Lakeflow Spark Declarative Pipelines |
| Automatically process supported incremental data | DLT |
| Schedule and orchestrate workflows | Lakeflow Jobs |
| Execute analytical SQL queries | Databricks SQL |
| Provide computing resources for SQL queries | SQL Warehouse |
| Create native dashboards | AI/BI |
| Analyze data using natural language | AI/BI |
| Develop Machine Learning models | Mosaic AI |
| Build and deploy Generative AI agents | Mosaic AI |
| Evaluate AI-generated responses | Mosaic AI |
| Implement centralized data governance | Unity Catalog |
| Define access policies centrally | Unity Catalog |
| Audit data access | Unity Catalog |
| Track data lineage | Unity Catalog |
| Visually explore metadata and lineage | Catalog Explorer |
| Monitor billing and platform usage | System Tables |
| Share data across different platforms | Delta Sharing |
| Collaborate on sensitive data | Clean Rooms |
| Discover and monetize data products | Databricks Marketplace |
| Develop notebooks and collaborate with coworkers | Databricks Workspace |
| Avoid managing compute infrastructure | Serverless Compute |
| Reduce vendor lock-in | Open Data Formats |
| Store data in a columnar file format | Apache Parquet |
| Implement ACID transactions and table versioning | Delta Lake |
| Manage large analytical tables using an open format | Apache Iceberg |
| Combine Data Lake and Data Warehouse capabilities | Data Lakehouse |
| Understand enterprise data and business context using AI | Data Intelligence |
| Store raw data | Bronze Layer |
| Store cleaned and enriched data | Silver Layer |
| Store business-ready analytical data | Gold Layer |

---

# 7. Final Key Takeaways

1. Databricks was founded in 2013.
2. Its mission is to democratize Data and AI.
3. The three main business drivers are cost reduction, AI-driven transformation, and quality improvement.
4. Databricks aims to eliminate fragmented and expensive data silos.
5. The Lakehouse combines the advantages of Data Lakes and Data Warehouses.
6. The Lakehouse is the architectural foundation of Data Intelligence.
7. Data Intelligence uses AI to understand enterprise data and business context.
8. Databricks supports AWS, Azure, and GCP.
9. Storage and compute are separated.
10. Serverless Compute is managed and optimized by Databricks.
11. Data Governance and Interoperability and Usability are the two Lakehouse-specific architectural pillars.
12. Unity Catalog provides unified governance for data and AI assets.
13. Unity Catalog follows the principle of defining policies once and securing assets everywhere.
14. Unity Catalog uses a three-level namespace: catalog.schema.object.
15. Lakeflow Connect is responsible for data ingestion.
16. DLT is responsible for declarative data transformation.
17. Lakeflow Jobs is responsible for orchestration.
18. Databricks SQL provides Data Warehousing and SQL analytics.
19. SQL Warehouses provide computing resources for SQL workloads.
20. AI/BI provides native AI-powered Business Intelligence.
21. Mosaic AI supports the entire Machine Learning and Generative AI lifecycle.
22. Delta Lake and Apache Iceberg are open table formats.
23. Apache Parquet is a columnar file format.
24. Open data formats improve interoperability and reduce vendor lock-in.
25. Delta Sharing enables open and secure data sharing.
26. Clean Rooms enable confidential collaboration on sensitive data.
27. Databricks Marketplace is powered by Delta Sharing.
28. Workspace provides a centralized development and collaboration environment.
29. Catalog Explorer provides a graphical interface for exploring governed assets.
30. The Medallion Architecture progressively improves data quality through Bronze, Silver, and Gold layers.

---

# 8. Assessment Preparation Strategy

The Fundamentals Badge assessment should be approached with a strong understanding of:

- The Databricks value proposition.
- The differences between Data Warehouses, Data Lakes, and Data Lakehouses.
- The relationship between Lakehouse and Data Intelligence.
- Unified governance through Unity Catalog.
- The responsibility of each Lakeflow component.
- The purpose of each Databricks product.
- Open data formats and interoperability.
- Serverless Compute.
- Data sharing and collaboration.

Focus on identifying the appropriate Databricks product or architectural concept for each business scenario.

A recommended preparation target is achieving at least 90% accuracy in practice assessments before attempting the official assessment.

This is a suggested study target, not a verified official passing score.