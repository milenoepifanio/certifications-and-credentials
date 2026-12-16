# 1.2 - Serverless and Classic Workspaces

## 1. Serverless Workspaces

Serverless workspaces became Generally Available (GA) in
January 2026 and are now the default deployment choice
for Databricks on AWS.

They require no AWS-side infrastructure configuration.

### AWS Prerequisites

Serverless workspaces do not require:

- Cross-account IAM roles;
- S3 root buckets;
- Customer-managed VPCs;
- Storage configuration;
- Network configuration.

Workspaces can be deployed within minutes through the
Databricks Account Console.

### Compute and Storage

- Compute runs in Databricks' AWS account.
- Storage and compute are managed by Databricks.
- Default storage backs the workspace catalog.
- DBU pricing includes the underlying infrastructure costs.

### Environment Versions

Serverless compute uses Environment Versions instead of
Databricks Runtime (DBR) versions.

- Numbered environment versions;
- Managed client library updates;
- Infrastructure and runtime maintenance handled by Databricks.

### Data Governance

Unity Catalog is automatically enabled during workspace creation.

- Workspace catalog uses default storage.
- External S3 data can be accessed through Unity Catalog.
- Storage Credentials and External Locations provide governed
  access to customer-owned storage.

## 2. Classic Workspaces

Classic workspaces deploy EC2 compute resources within the
customer's AWS account and VPC.

They are recommended when specific infrastructure, networking,
or compute requirements cannot be satisfied by Serverless.

### Network Control

Classic workspaces provide greater control over networking:

- Customer-managed VPCs;
- Traffic inspection through custom firewalls;
- AWS Direct Connect;
- Connectivity to on-premises systems;
- Source IP control;
- Custom network routes and endpoints.

Serverless egress policies address many of these requirements,
but do not provide the same level of control.

### Instance Control

Classic compute is required when workloads depend on:

- Specific EC2 instance families;
- GPU types unavailable in Serverless;
- Local NVMe storage for caching;
- Custom container images;
- Databricks Container Services (DCS);
- Reserved-capacity commitments.

### Feature and Region Limitations

Some features become available in Classic before Serverless.

Serverless capabilities may also vary across AWS regions.

Classic should be considered when a required feature is
unavailable in the selected Serverless region.

## 3. Default Storage Constraints

An important limitation of default storage is that Classic
Compute cannot access it.

For environments combining Classic and Serverless Compute:

- Store shared data in customer-owned S3 buckets.
- Configure Unity Catalog Storage Credentials.
- Configure Unity Catalog External Locations.
- Provide governed access to both compute models.

Customer-owned S3 storage is recommended for data that must
be shared between Classic and Serverless Compute.

## 4. Workspace Selection

Serverless should be the default choice unless specific
requirements justify Classic.

### Choose Classic when:

- Compute must run inside the customer's VPC.
- Full network control is required.
- On-premises connectivity requires custom network routes.
- Specific EC2 instance types are required.
- Custom container images are required.
- Required features are unavailable in Serverless.
- Regional limitations prevent Serverless adoption.

### Choose Serverless when:

- No specific infrastructure requirements exist.
- Fast workspace deployment is required.
- Reduced operational complexity is preferred.
- Managed compute and storage are sufficient.
- Required features are available in the selected region.

## 5. Feature-Region Matrix

Serverless features are released progressively across AWS regions.

Before committing to an architecture, verify:

1. Is Serverless supported in the selected AWS region?
2. Are all required features available in that region?
3. Are the required compliance standards supported?
4. Is the pricing model appropriate for the workload?

Examples of region-dependent capabilities:

- Serverless GPU;
- Private connectivity;
- Compliance standards;
- Preview features.

The feature-region matrix should be reviewed whenever
planning new workloads or expanding into new regions.

## 6. Serverless vs. Classic Comparison

| Feature | Serverless Workspace | Classic Workspace |
|---|---|---|
| AWS prerequisites | None | IAM role, S3 root bucket, optional VPC |
| Deployment | Simplified | Requires AWS configuration |
| Compute location | Databricks AWS account | Customer VPC |
| Workspace storage | Databricks-managed default storage | Customer S3 root bucket |
| Runtime versioning | Environment Versions | Databricks Runtime (DBR) |
| Network control | Egress policies and NCC private endpoints | Full VPC control |
| Instance control | Managed by Databricks | Customer-defined |
| Custom containers | Not supported | Supported |
| Default storage access | Supported | Not supported by Classic Compute |
| Cost model | DBUs including infrastructure | DBUs + EC2/EBS |
| Operational complexity | Lower | Higher |

A Classic workspace can also support Serverless Compute,
allowing both compute models to coexist.

## 7. Key Takeaways

- Serverless workspaces reached GA in January 2026.
- Serverless is now the default workspace deployment choice.
- Serverless workspaces require no AWS-side configuration.
- Unity Catalog is automatically enabled in Serverless workspaces.
- Default storage is managed by Databricks.
- Serverless uses Environment Versions instead of Databricks Runtime.
- Classic Compute runs within the customer's AWS account.
- Classic provides greater network and instance control.
- Classic supports custom container images.
- Classic Compute cannot access default storage.
- Shared data should reside in customer-owned S3 buckets.
- Unity Catalog External Locations enable governed access
  to shared storage.
- Serverless DBUs include infrastructure costs.
- Classic costs include DBUs, EC2, and EBS.
- Always check the feature-region matrix before committing
  to an architecture.
- Serverless is the default; Classic is a deliberate
  architectural choice.