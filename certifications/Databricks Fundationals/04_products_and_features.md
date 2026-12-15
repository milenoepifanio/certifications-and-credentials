# Databricks Fundamentals — Products and Features

## 1. Databricks for All Data Practitioners

The Databricks Data Intelligence Platform provides a unified environment for different data professionals, workloads, and business use cases.

The platform supports:

- Data Engineering (DE).
- Data Analytics (DA).
- Data Warehousing (DW).
- Data Science (DS).
- Machine Learning (ML).
- Generative AI (GenAI).
- Data Orchestration and ETL/ELT.
- Business Intelligence (BI).
- Data Security and Governance.

### Main Products and Components

| Product | Purpose |
|---|---|
| Lakeflow | Data ingestion, transformation, and orchestration |
| Databricks SQL | Data Warehousing and SQL analytics |
| AI/BI | Business Intelligence and AI-powered analytics |
| Mosaic AI | Data Science, Machine Learning, and Generative AI |
| Unity Catalog | Unified data and AI governance |
| Delta Sharing | Open and secure data sharing |
| Databricks Marketplace | Discovery and distribution of data and AI products |
| Databricks Workspace | Unified development and collaboration environment |

## 2. Databricks Lakeflow

Databricks Lakeflow is a unified data engineering solution designed to simplify data ingestion, transformation, and orchestration.

It enables organizations to build reliable and scalable data pipelines for analytical and AI workloads.

### Main Components

| Component | Responsibility |
|---|---|
| Lakeflow Connect | Data ingestion |
| Delta Live Tables (DLT) | Declarative data transformation pipelines |
| Lakeflow Jobs | Workflow automation and orchestration |

Together, these components cover the main stages of the data engineering lifecycle.

Data Sources → Lakeflow Connect → Transformation Pipelines → Analytical Tables → Data Consumption

Lakeflow Jobs orchestrates and monitors the execution of these workloads.

### 2.1. Lakeflow Connect

Lakeflow Connect provides native ingestion connectors that simplify the integration of external data sources with Databricks.

It reduces the need to develop and maintain custom ingestion pipelines.

#### Application Sources

- Salesforce.
- Google Analytics.
- Oracle NetSuite.
- Microsoft Dynamics 365.
- Workday.
- SharePoint.
- Google Ads.
- ServiceNow.
- Meta.

#### Database Sources

- Oracle Database.
- PostgreSQL.
- MySQL.
- Microsoft SQL Server.
- MongoDB.
- IBM Db2.
- Amazon DynamoDB.

#### Main Benefits

- No-code or low-code ingestion.
- Reduced pipeline maintenance.
- Reliable and secure data ingestion.
- High scalability and performance.
- Simplified integration with external systems.
- Support for incremental ingestion and Change Data Capture (CDC), depending on the connector.

### 2.2. Delta Live Tables (DLT)

Delta Live Tables (DLT), subsequently renamed Lakeflow Declarative Pipelines, is a framework for building reliable and maintainable declarative data pipelines.

Instead of explicitly defining every execution step, developers describe the expected transformations and relationships between datasets.

Databricks manages pipeline execution, dependencies, and supported incremental processing.

#### Main Features

- Declarative pipeline development.
- Automatic dependency management.
- Automatic incrementalization where supported.
- Intelligent performance optimizations.
- Data quality validation.
- Support for batch and streaming workloads.
- Simplified pipeline maintenance.

#### Declarative vs. Imperative Pipelines

| Declarative | Imperative |
|---|---|
| Defines the expected result | Defines how to achieve the result |
| Automatically manages dependencies | Requires explicit dependency management |
| Automates supported incremental processing | Requires custom incremental processing logic |
| Reduces operational complexity | Provides greater control over execution details |

#### Medallion Architecture

DLT can be used to implement the Medallion Architecture.

| Layer | Purpose | Common Operations |
|---|---|---|
| Bronze | Raw data ingestion | Capture and preserve source data |
| Silver | Validated and enriched data | Cleaning, filtering, deduplication, joins, and enrichment |
| Gold | Business-ready data | Aggregations, business rules, dimensional modeling, and analytical datasets |

The Medallion Architecture progressively improves data quality and prepares data for business consumption.

Bronze → Clean → Silver → Enrich and Filter → Aggregate → Gold

### 2.3. Lakeflow Jobs

Lakeflow Jobs provides unified and reliable orchestration for data, analytics, and AI workloads.

It enables organizations to automate complex workflows and manage dependencies between tasks.

#### Execution Triggers

| Trigger | Description |
|---|---|
| Scheduled | Executes workflows according to a predefined schedule |
| Continuous | Keeps workloads running continuously through managed execution |
| File Arrival | Triggers execution when new files arrive |
| Table Updates | Triggers execution when monitored tables are updated |

#### Main Capabilities

- Workflow scheduling.
- Task dependency management.
- Conditional execution.
- Control flow management.
- Automated retries.
- Failure handling.
- Monitoring and observability.
- Serverless execution for supported workloads.
- Production workload automation.

#### Supported Workloads

- ETL and ELT pipelines.
- Data Engineering.
- Machine Learning and Artificial Intelligence.
- Business Intelligence and analytics.
- Data transformation and validation.

#### Main Benefits

- Automated data and AI workloads.
- Reliable production pipelines.
- Centralized workflow management.
- Faster identification and resolution of production issues.
- Reduced operational overhead.

## 3. Databricks SQL

Databricks SQL is an AI-powered data warehousing solution built on the Lakehouse architecture.

It enables users to execute SQL queries, analyze large datasets, and build analytical solutions directly on governed data.

### Main Benefits

#### Price and Performance

- High-performance analytical queries.
- Support for highly concurrent workloads.
- Optimized query execution.
- Scalable SQL computing resources.

#### Lower Costs

- Predictive optimizations.
- AI-driven resource optimization.
- Reduced infrastructure management.
- Independent scalability of storage and compute.

#### Quicker Answers

- Natural-language interactions.
- AI-powered analytical capabilities.
- Business context and semantic understanding.
- Faster access to relevant insights.

### 3.1. SQL Warehouses

SQL Warehouses are computing resources designed specifically for SQL workloads.

They provide the computational capacity required to execute analytical queries without requiring users to manage the underlying storage infrastructure.

Serverless SQL Warehouses further simplify infrastructure management by automatically provisioning and optimizing computing resources.

### 3.2. Data Warehousing Capabilities

Databricks SQL provides traditional Data Warehouse capabilities combined with modern Lakehouse functionality.

#### Foundational Functionality

| Category | Features |
|---|---|
| Compute | Serverless SQL Warehouses |
| SQL | ANSI SQL, SQL scripting, session variables, and SQL UDFs |
| Data Ingestion | Native and third-party connectors, CDC, and Auto Loader |
| Data Processing | Streaming tables and materialized views |
| Data Modeling | Views, temporary views, primary keys, and foreign keys |
| Orchestration | Scheduled workflows and third-party integrations |
| Programming | Python UDFs, Python connectors, and Go connectors |
| Integration | SQL REST API and Cloud Fetch |
| Analytics | Dashboards, SQL alerts, and dashboard sharing |
| Advanced Functions | Geospatial functions, H3, arrays, and HyperLogLog |
| Data Types | Structured and semi-structured data, including the VARIANT type |
| Concurrency | Row-level concurrency |

#### Governance and Administration

| Category | Features |
|---|---|
| Security | Access control lists, row-level and column-level security |
| Authentication | OAuth |
| Governance | Attribute-Based Access Control (ABAC) |
| Data Quality | Data quality monitoring |
| Lineage | Table lineage and relationship visualization |
| Federation | Lakehouse Federation and Hive Metastore Federation |
| Cost Management | Billing system tables and usage monitoring |
| Performance | Query profiling, query history, and warehouse monitoring |
| Administration | Permission monitoring and query duration limits |
| Collaboration | Databricks Marketplace |

These capabilities help organizations migrate traditional Data Warehouse workloads to the Lakehouse architecture.

Primary and foreign key constraints should not be assumed to be enforced in the same way as in traditional relational databases.

## 4. Business Intelligence and External Integrations

Databricks integrates with external Business Intelligence platforms, including Microsoft Power BI and Tableau.

These integrations enable organizations to consume governed Lakehouse data without unnecessarily duplicating datasets.

### 4.1. Power BI Integration

Databricks provides integration between Unity Catalog and Microsoft Power BI.

#### Main Capabilities

- Publish Unity Catalog datasets directly from the Databricks interface to Power BI Online.
- Reduce dependency on Power BI Desktop for supported publishing workflows.
- Synchronize entire schemas.
- Synchronize table relationships based on primary and foreign key metadata.
- Connect analytical workloads to Databricks SQL Warehouses.
- Reduce manual data modeling efforts.

### 4.2. Tableau Integration

Databricks enables users to explore Unity Catalog datasets directly through Tableau.

#### Main Capabilities

- Connect Tableau to Databricks SQL Warehouses.
- Explore governed datasets.
- Access datasets directly from Catalog Explorer.
- Create dashboards and analytical visualizations.
- Maintain centralized data governance.

### 4.3. AI/BI

Databricks AI/BI provides native Business Intelligence capabilities enhanced by Artificial Intelligence.

It enables business users to interact with enterprise data through dashboards and natural-language interfaces.

#### Main Capabilities

- Interactive dashboards.
- AI-powered analytics.
- Natural-language queries.
- Business context awareness.
- Self-service analytics.
- Integration with Unity Catalog.

## 5. Mosaic AI

Mosaic AI is the Databricks platform for developing, evaluating, deploying, and governing Artificial Intelligence solutions.

It supports:

- Data Science.
- Classical Machine Learning.
- Deep Learning.
- Generative AI.
- Large Language Models (LLMs).
- AI Agents.
- MLOps and LLMOps.

Mosaic AI enables organizations to build domain-specific AI solutions using their enterprise data and business context.

### 5.1. AI Agent Lifecycle

The Mosaic AI agent platform covers the entire AI development lifecycle.

| Stage | Capabilities |
|---|---|
| Prepare Data | Data ingestion, ML features, and vector indexes |
| Build Agents | Generative AI models, classical ML models, functions, and tools |
| Evaluate Agents | LLM judges, peer labeling, and tracing |
| Deploy Agents | Agent serving, MLOps, LLMOps, and lineage |
| Govern Agents | AI guardrails, credentials, usage tracking, and rate limits |

Governance applies throughout the entire AI lifecycle.

### 5.2. Data Preparation

Data preparation ensures that AI systems have access to relevant, reliable, and contextualized enterprise data.

Main capabilities include:

- Data ingestion.
- Data cleaning and transformation.
- Feature engineering.
- Feature management.
- Vector indexing.
- Preparation of data for Retrieval-Augmented Generation (RAG).

### 5.3. Building AI Agents

AI Agents can combine different models, functions, and tools to interact with enterprise systems and perform complex tasks.

Main capabilities include:

- Generative AI models.
- Classical Machine Learning models.
- Functions and external tools.
- Enterprise data integration.
- Reasoning across multiple business systems.

### 5.4. Evaluating AI Agents

Evaluation helps ensure that AI solutions produce accurate, reliable, and relevant results.

| Technique | Description |
|---|---|
| LLM Judges | Use language models to evaluate AI-generated responses |
| Peer Labeling | Collect human feedback and assessments |
| Tracing | Track execution steps, model interactions, and tool usage |

### 5.5. Deploying AI Agents

Mosaic AI supports the operationalization of AI models and agents in production environments.

Main capabilities include:

- Model and agent serving.
- MLOps and LLMOps.
- Model lifecycle management.
- Data and model lineage.
- Production monitoring.

### 5.6. AI Governance

AI governance ensures that AI systems operate securely and according to organizational policies.

Main capabilities include:

- AI guardrails.
- Credential management.
- Usage tracking.
- Rate limits.
- Evaluation and monitoring.
- Access control.

### 5.7. Main Benefits

- Accurate and domain-specific AI results.
- Integration with enterprise systems.
- Support for different AI models.
- Simplified AI development and deployment.
- Increased trust through evaluation, monitoring, and guardrails.
- Unified governance across the AI lifecycle.

## 6. Open Data Formats

Databricks promotes the adoption of open data formats and technologies to improve interoperability and reduce vendor lock-in.

Organizations can use a common storage foundation for multiple workloads, including:

- Data Warehousing.
- Data Lakes.
- Data Engineering.
- Business Intelligence.
- Data Science.
- Machine Learning.
- Generative AI.
- Streaming.
- Data Governance.

### Main Technologies

| Technology | Type | Purpose |
|---|---|---|
| Apache Parquet | Columnar file format | Efficient analytical data storage |
| Delta Lake | Open table format and storage layer | Reliable data management with ACID transactions and versioning |
| Apache Iceberg | Open table format | Scalable management of large analytical tables |

### Main Benefits

- Reduced vendor lock-in.
- Improved interoperability between platforms.
- Greater control over enterprise data.
- Reduced unnecessary data replication.
- Lower storage and infrastructure costs.
- Integration with different processing engines.
- Flexibility to adopt different technologies.

Open data formats help organizations maintain ownership and control of their data independently of the computing platform.

## 7. Delta Sharing

Delta Sharing is an open protocol for securely sharing data across organizations, platforms, cloud providers, and regions.

It enables data providers to grant recipients access to shared datasets without requiring traditional data replication workflows.

### Architecture

Data Provider → Delta Sharing Server → Delta Sharing Protocol → Data Recipient

### Main Participants

| Participant | Responsibility |
|---|---|
| Data Provider | Owns and manages the shared data |
| Delta Sharing Server | Manages authorized access to shared data |
| Data Recipient | Consumes the shared data using compatible tools |

### Supported Consumption Tools

- Databricks.
- Apache Spark.
- Python.
- Pandas.
- Power BI.
- Java.
- Other compatible platforms and applications.

### Main Benefits

- Open-source data sharing protocol.
- Secure cross-platform collaboration.
- Cross-cloud and cross-region data sharing.
- Reduced need for data replication.
- Reduced vendor lock-in.
- Centralized management of sharing permissions.

Databricks-to-Databricks sharing also supports additional asset types, such as notebooks, AI models, and dashboards, depending on the supported sharing capabilities.

## 8. Databricks Clean Rooms

Databricks Clean Rooms provide a secure environment for collaboration on sensitive data between different organizations.

Participants can perform approved analytical operations without directly exposing their underlying sensitive datasets to each other.

### Main Use Cases

- Cross-organization data analysis.
- Confidential business collaboration.
- Privacy-sensitive analytics.
- Collaborative research.
- Marketing and customer analytics.

### Main Benefits

- Protection of sensitive information.
- Controlled data collaboration.
- Reduced risk of unauthorized data exposure.
- Scalable collaborative analytics.
- Governance and access management.

## 9. Databricks Marketplace

Databricks Marketplace is an open exchange for discovering, distributing, and monetizing data, analytics, and AI products.

It is powered by Delta Sharing.

### Available Data Products

- Datasets.
- Data files.
- Data tables.
- Notebooks.
- Dashboards.
- Machine Learning models.
- Solution Accelerators.

### Main Benefits

- Discover external data products.
- Access analytical and AI resources.
- Distribute and monetize data products.
- Accelerate solution development.
- Reduce integration complexity.
- Promote collaboration between data providers and consumers.

## 10. Databricks Workspace

Databricks Workspace is a centralized environment where data professionals develop, manage, and collaborate on data and AI projects.

It provides access to the main tools and resources of the Databricks Data Intelligence Platform.

### Main Features

| Feature | Description |
|---|---|
| Centralized Access | Access platform tools and resources from a single environment |
| Task Shortcuts | Quickly access frequently used operations |
| Object Management | Organize and manage notebooks, files, and other workspace assets |
| AI-Enhanced Search | Discover relevant data and workspace assets using AI |
| Git Integration | Integrate development workflows with Git repositories |

### Main Benefits

- Improved collaboration between data professionals.
- Centralized development environment.
- Simplified project organization.
- Integration with version control systems.
- Improved productivity.
- Support for collaborative development workflows.

## 11. Catalog Explorer

Catalog Explorer is a graphical interface for discovering, understanding, and managing governed data and AI assets in Databricks.

It provides a visual interface for interacting with Unity Catalog.

### Main Capabilities

#### UI-Driven Access Control

- Manage permissions through a graphical interface.
- Simplify access management.
- Configure secure access to governed data assets.

#### Data Discovery and Understanding

- Browse catalogs, schemas, and tables.
- Explore metadata and documentation.
- Inspect table structures and column definitions.
- Understand available data assets.
- Discover relevant datasets.

#### Data Lineage

- Visualize end-to-end data lineage.
- Track dependencies between tables.
- Understand column-level transformations.
- Identify upstream and downstream dependencies.
- Support impact analysis.

### Unity Catalog vs. Catalog Explorer

| Unity Catalog | Catalog Explorer |
|---|---|
| Unified governance solution | Graphical user interface |
| Manages security and permissions | Provides visual permission management |
| Captures metadata and lineage | Displays metadata and lineage |
| Governs data and AI assets | Enables asset discovery and exploration |
| Governance infrastructure | User interaction layer |

## 12. Accelerating Data and AI Success

Databricks aims to transform fragmented data environments into unified, governed, and intelligent platforms.

| Traditional Challenge | Databricks Transformation | Expected Business Outcome |
|---|---|---|
| Fragmented and expensive data silos | Unified enterprise data | Reduced costs and more investment in data and AI initiatives |
| Complex and disjointed governance | Unified governance for all assets | Reliable data that meets business and regulatory requirements |
| Technical barriers to AI and analytics | AI-driven insights and performance | Scalable data-driven innovation across departments |

The platform combines open technologies, unified governance, scalable computing, and AI capabilities to simplify enterprise data architectures.

## 13. Key Takeaways

- Databricks supports all major data and AI practitioners within a unified platform.
- Lakeflow is responsible for data ingestion, transformation, and orchestration.
- Lakeflow Connect provides native ingestion connectors.
- DLT provides declarative pipelines with automatic incrementalization where supported.
- Lakeflow Jobs provides reliable workflow orchestration.
- Databricks SQL provides AI-powered Data Warehousing capabilities.
- SQL Warehouses provide computing resources for analytical SQL workloads.
- Databricks integrates with Power BI and Tableau.
- AI/BI provides native AI-powered Business Intelligence.
- Mosaic AI supports the entire Machine Learning and Generative AI lifecycle.
- Open data formats improve interoperability and reduce vendor lock-in.
- Delta Sharing enables secure and open data sharing.
- Clean Rooms enable confidential collaboration on sensitive data.
- Databricks Marketplace enables the discovery and distribution of data and AI products.
- Databricks Workspace provides a centralized development and collaboration environment.
- Catalog Explorer provides a graphical interface for interacting with Unity Catalog.
- Unity Catalog provides unified governance across data and AI workloads.