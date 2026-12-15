# Databricks Fundamentals — Databricks Architecture

## 1. Unified Architecture

The Databricks Data Intelligence Platform provides a unified architecture that supports the entire data lifecycle, from data ingestion to analytics and AI applications.

The platform integrates different stages of data processing into a single environment:

Data Sources → Ingest → Transform → Query → Visualize → Serve → External Applications

| Stage | Description |
|---|---|
| Data Sources | Data originating from databases, APIs, files, applications, and streaming systems |
| Ingest | Collect and load data into the platform |
| Transform | Clean, validate, enrich, and process data |
| Query | Access and analyze data using SQL and other programming languages |
| Visualize | Create dashboards, reports, and business insights |
| Serve | Make data, analytical results, and AI models available for consumption |
| External Applications | Integrate data and AI capabilities with external systems |

This unified approach reduces architectural complexity, data duplication, and the need for multiple independent platforms.

## 2. Where Your Data Lives

Databricks supports the three major cloud providers, allowing organizations to store their data in scalable cloud object storage services.

| Cloud Provider | Storage Service |
|---|---|
| Amazon Web Services (AWS) | Amazon S3 |
| Microsoft Azure | Azure Data Lake Storage (ADLS) |
| Google Cloud Platform (GCP) | Google Cloud Storage (GCS) |

Databricks separates storage from compute, allowing organizations to scale processing resources independently of their storage infrastructure.

### Main Benefits

- Independent scalability of storage and compute.
- Reduced infrastructure costs.
- Integration with cloud-native services.
- Flexibility to support different workloads.
- Durable and scalable data storage.
- Support for open data formats.

## 3. The Well-Architected Lakehouse

The Well-Architected Lakehouse is an architectural framework designed to help organizations build secure, reliable, efficient, and scalable data and AI solutions.

It extends the architectural principles established by major cloud providers:

- AWS Well-Architected Framework.
- Microsoft Azure Well-Architected Framework.
- Google Cloud Architecture Framework.

### Lakehouse-Specific Pillars

| Pillar | Description |
|---|---|
| Data Governance | Ensure data security, quality, discoverability, and regulatory compliance |
| Interoperability and Usability | Promote open standards, integration, accessibility, and collaboration |

### Common Architectural Pillars

| Pillar | Description |
|---|---|
| Operational Excellence | Automate, monitor, and continuously improve operations |
| Security, Privacy, and Compliance | Protect data and ensure compliance with security and privacy requirements |
| Reliability | Ensure availability, resilience, and recovery from failures |
| Performance Efficiency | Optimize computing resources and workload execution |
| Cost Optimization | Control infrastructure costs and maximize resource utilization |

## 4. Databricks Lakehouse Components

The Lakehouse architecture integrates multiple services and technologies within a unified platform.

### Workload Components

| Component | Purpose |
|---|---|
| Lakeflow | Data ingestion, transformation, orchestration, and streaming |
| Databricks SQL | Data Warehousing, SQL analytics, and analytical queries |
| Mosaic AI | Artificial Intelligence, Machine Learning, and Generative AI |
| AI/BI | Business Intelligence, dashboards, and AI-powered analytics |

### Governance Layer

Unity Catalog provides centralized governance for data and AI assets across the platform.

It enables consistent security, access control, auditing, lineage, and data discovery.

### Open Storage Technologies

| Technology | Description |
|---|---|
| Delta Lake | Open-source table format that provides ACID transactions, reliability, and data versioning |
| Apache Iceberg | Open table format designed for large-scale analytical datasets |
| Apache Parquet | Open columnar file format optimized for analytical workloads |

The adoption of open technologies promotes interoperability and reduces dependency on proprietary formats.

## 5. Serverless Compute

Serverless Compute provides fully managed and automatically optimized computing resources for Databricks workloads.

Databricks manages the underlying computing infrastructure, allowing users to focus on data processing, analytics, and AI rather than infrastructure administration.

Serverless Compute supports workloads such as:

- Databricks SQL.
- Lakeflow.
- AI/BI.
- Mosaic AI.

### Simple and Fast

- Minimal infrastructure configuration.
- Fast startup times.
- Accessible to different types of data practitioners.
- Reduced operational complexity.

### Efficient

- Fully managed infrastructure.
- Versionless computing environment, with infrastructure updates managed by Databricks.
- Consumption-based pricing.
- Strong cost governance capabilities.
- Automatically optimized computing resources.

### Reliable

- Secure by default.
- Stable computing infrastructure.
- Intelligent failover mechanisms.
- Reduced infrastructure management responsibilities.

### Storage and Compute Separation

Serverless Compute operates independently of the storage layer.

This separation allows organizations to allocate computing resources according to workload requirements without duplicating their underlying data.

## 6. Data Security and Governance

Data Governance is the collection of policies, processes, standards, and technologies used to ensure that data is secure, reliable, accessible, and properly managed throughout its lifecycle.

### Key Elements of Data Security and Governance

| Element | Description |
|---|---|
| Data Cataloging | Organize and document available data assets |
| Data Classification | Categorize data according to its characteristics, sensitivity, and business relevance |
| Auditing Data Entitlements and Access | Monitor permissions and access to data assets |
| Data Discovery | Enable users to find and understand relevant data |
| Data Sharing and Collaboration | Enable secure data exchange between users and organizations |
| Data Lineage | Track data origins, transformations, and dependencies |
| Data Security | Protect data against unauthorized access and misuse |
| Data Quality | Ensure data accuracy, consistency, completeness, and reliability |

Effective governance helps organizations establish trust in their data while maintaining security and regulatory compliance.

## 7. Unity Catalog

Unity Catalog is the unified governance solution for data and AI assets within the Databricks Data Intelligence Platform.

Its objective is to provide:

- Unified governance for all data and AI assets.
- Unified governance capabilities for different use cases.
- Centralized security and access management.
- Consistent governance across different workloads.

### Governed Assets

Unity Catalog provides governance and visibility for different types of assets, including:

- Tables.
- AI and Machine Learning models.
- Files.
- Notebooks.
- Dashboards.

Governance capabilities vary according to the asset type.

### Unity Catalog Capabilities

| Category | Capabilities |
|---|---|
| Security | Access control and auditing |
| Collaboration | Data discovery and secure open data sharing |
| Quality | Data lineage and quality monitoring |
| Insights | Cost controls and business semantics |

### Key Features

#### Define Once, Secure Everywhere

Define access permissions and governance policies centrally and apply them consistently across supported data and AI workloads.

#### Standards-Compliant Security Model

Provides a standardized security model for managing identities, permissions, and access to governed assets.

#### Built-in Auditing and Lineage

- Track user activities and data access.
- Monitor changes to data assets.
- Understand data origins and transformations.
- Identify dependencies between data assets.
- Support impact analysis and regulatory compliance.

#### Data and Asset Discovery

- Search and discover available data and AI assets.
- Access metadata and documentation.
- Understand relationships between assets.
- Improve data accessibility and reuse.

#### System Tables Access

System tables provide operational and administrative information about the Databricks environment.

They can support:

- Usage monitoring.
- Cost analysis.
- Audit log analysis.
- Workload monitoring.
- Operational observability.

### Unity Catalog Namespace

Unity Catalog organizes data objects using a three-level namespace:

catalog.schema.object

| Level | Description |
|---|---|
| Catalog | Top-level container used to organize data assets |
| Schema | Logical grouping of related objects within a catalog |
| Object | Individual asset, such as a table, view, function, or volume |

Example:

production.sales.customers

This hierarchical structure simplifies data organization, access management, and governance.

## 8. Regulation and Compliance

Databricks supports various security standards, regulatory frameworks, and compliance programs to help organizations meet enterprise and industry-specific requirements.

| Standard or Framework | Purpose |
|---|---|
| SOC 2 Type II | Evaluation of organizational controls related to security and other trust service criteria |
| ISO 27001 | Information security management systems |
| ISO 27017 | Information security controls for cloud services |
| ISO 27018 | Protection of personally identifiable information in public clouds |
| FedRAMP High | Security requirements for high-impact US federal cloud systems |
| HITRUST | Risk management and information security assurance |
| HIPAA | Protection of sensitive healthcare information in the United States |
| PCI DSS | Protection of payment card information |
| GDPR | Personal data protection and privacy in the European Union |
| CCPA | Consumer data protection and privacy in California |

Databricks provides capabilities designed to support GDPR and CCPA compliance.

However, compliance is a shared responsibility between Databricks, cloud providers, and customers.

The availability and scope of specific certifications and compliance programs may vary depending on the cloud provider, region, deployment, and service configuration.

## 9. Key Takeaways

- Databricks provides a unified architecture covering the entire data lifecycle.
- The platform supports AWS, Microsoft Azure, and Google Cloud Platform.
- Storage and compute are separated to improve scalability and cost efficiency.
- The Well-Architected Lakehouse extends cloud architecture principles with data governance and interoperability.
- Lakeflow supports data engineering and orchestration workloads.
- Databricks SQL supports Data Warehousing and SQL analytics.
- Mosaic AI supports Machine Learning and Artificial Intelligence workloads.
- AI/BI supports dashboards and business analytics.
- Serverless Compute simplifies infrastructure management through automatically optimized computing resources.
- Unity Catalog provides centralized governance for data and AI assets.
- Delta Lake and Apache Iceberg are open table formats, while Apache Parquet is a columnar file format.
- Data governance encompasses security, quality, cataloging, classification, auditing, lineage, discovery, and collaboration.
- Databricks supports multiple security and regulatory compliance frameworks.