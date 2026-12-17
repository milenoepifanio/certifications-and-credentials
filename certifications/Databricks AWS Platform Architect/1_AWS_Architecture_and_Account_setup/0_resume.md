# Module 1 - Architecture and Account Setup

## 1.1 - Architecture and Account Setup

### Control Plane vs. Compute Plane

| Component | Location | Responsibility |
|---|---|---|
| Control Plane | Databricks AWS account | UI, APIs, notebooks, orchestration, governance |
| Classic Compute | Customer AWS account | Workload execution using EC2 |
| Serverless Compute | Databricks AWS account | Fully managed workload execution |

- The Control Plane always runs in Databricks' AWS account. Users connect through HTTPS (443).
- Classic Compute uses a cross-account IAM role.
- Classic and Serverless Compute can coexist in a workspace.
- Both can access customer-owned S3 through Unity Catalog.
- Classic costs = DBUs + AWS infrastructure. Serverless DBUs include underlying compute infrastructure.

### Account Setup

| Method | Key Characteristic |
|---|---|
| Express Setup | Email-only, no AWS account required, 14-day trial |
| AWS Marketplace | PAYG, AWS invoice, eligible EDP commitments |
| Direct Contract | Committed spending, discounted DBU rates |
| Free Edition | Free, limited Serverless, learning only |

### Pricing Tiers and Regions

- Premium (default): Unity Catalog, RBAC, Audit Logs, Serverless Compute, Databricks SQL.
- Enterprise: AWS PrivateLink, Customer-Managed Keys (CMK), Compliance Security Profile (CSP), Enhanced Security Monitoring (ESM), subject to applicable add-ons.
- Standard tier retired on October 1, 2025.
- E2 is the retired name of the current AWS architecture; Terraform still uses the `databricks_mws_*` prefix.
- Feature availability varies by region. AWS GovCloud and GovCloud DoD deployments referenced in the course use `us-gov-west-1`.

---

## 1.2 - Serverless and Classic Workspaces

Serverless workspaces reached GA in January 2026 and became the default deployment choice.

| Feature | Serverless | Classic |
|---|---|---|
| AWS prerequisites | None | IAM role, S3 root bucket |
| VPC | Databricks-managed | Customer or Databricks-managed |
| Compute location | Databricks account | Customer account |
| Workspace storage | Default storage | Customer S3 root bucket |
| Runtime | Environment Versions | Databricks Runtime (DBR) |
| Instance selection | Databricks-managed | Customer-defined |
| Custom containers | No | Yes |
| Network control | NCC and network policies | VPC, firewall, routes |
| Compute cost | DBUs including infrastructure | DBUs + AWS infrastructure |
| Operational complexity | Lower | Higher |

### When to Choose Classic

- Full customer-managed VPC control, custom firewall inspection, Direct Connect or custom on-premises connectivity.
- Specific EC2 instance families or GPUs, local NVMe storage, custom containers or reserved-capacity commitments.
- Features unavailable in Serverless.

Otherwise, prefer Serverless. Unity Catalog is automatically enabled in Serverless workspaces.

### Default Storage Limitation

Classic Compute cannot access Databricks default storage. For mixed compute environments, store shared data in customer-owned S3 and configure Unity Catalog Storage Credentials and External Locations. Always check the feature-region matrix before committing to an architecture.

---

## 1.3 - Classic Workspace Configurations

### Account-Level Configuration Objects

| Configuration | Required? | Components |
|---|---|---|
| Credential | Yes | Cross-account IAM role ARN |
| Storage | Yes | S3 root bucket and optional role ARN |
| Network | No | VPC, private subnets, security groups |

### Credential Configuration

- Databricks commercial AWS account: `414351767826`.
- Customer IAM role trusts the Databricks AWS account.
- `sts:ExternalId` = Databricks account ID, protecting against the Confused Deputy problem.
- IAM permissions depend on the VPC deployment model.

### Storage Configuration

The workspace root bucket contains workspace system data, workspace catalog data and legacy DBFS root data. The optional `role_arn` enables workspace catalog access. Without it, a manually configured Classic workspace is created without a workspace catalog.

### Network Configuration

Customer-managed VPC requires a VPC ID, at least two private subnets in different AZs, and security group IDs. If Network Configuration is omitted, Databricks creates and manages the VPC.

### Workspace Creation Methods

| Method | Recommended Use |
|---|---|
| CloudFormation Quickstart | First Classic deployment |
| Manual Console | Understanding configuration dependencies |
| Account API / CLI | Programmatic deployment |
| Terraform | Repeatable enterprise deployments |

Terraform resources:

- `databricks_mws_credentials`
- `databricks_mws_storage_configurations`
- `databricks_mws_networks`
- `databricks_mws_workspaces`

### Configuration Mutability

| Configuration | Can Be Changed? |
|---|---|
| AWS Region | No |
| Workspace root bucket | No |
| Databricks-managed to customer-managed VPC | No |
| Customer-managed network configuration | Yes |
| Credential configuration | Yes |
| Key configuration | Yes |
| Private Access Settings | Yes |

When future networking requirements are uncertain, prefer a customer-managed VPC for Classic production.

---

## 1.4 - Unity Catalog on AWS

Unity Catalog separates centralized data governance from physical data storage.

    Regional Metastore
        └── Catalog
            └── Schema
                ├── Tables
                ├── Views
                └── Volumes

- One metastore per AWS region, shared by regional workspaces.
- Automatically created metastores have no root storage.
- Catalogs are the recommended storage isolation boundary.

### Managed Storage Resolution

Storage location precedence: **Schema > Catalog > Metastore**.

- Prefer metastores without root storage and dedicated managed locations per business-domain catalog.
- Use schema-level overrides only when necessary.
- Without an applicable managed location, managed object creation fails.

### Workspace Catalog Storage

| Workspace Type | Physical Storage |
|---|---|
| Classic | Customer-owned workspace root bucket |
| Serverless | Databricks-managed default storage |

Default storage cannot be accessed by Classic Compute. Customers cannot configure bucket-level controls, and external engine credential vending has limitations. For mixed compute environments, use customer-owned S3 with Storage Credentials and External Locations.

### DBFS Deprecation

DBFS root and mounts are deprecated. New accounts are DBFS-less.

| Legacy Mechanism | Replacement |
|---|---|
| DBFS root files | Workspace Files or UC Volumes |
| DBFS mounts | External Locations |
| Shared files | UC Volumes |
| Library staging | UC Volumes |
| Data staging | UC Volumes |

### Core Storage Concepts

- Metastore = Regional governance.
- Catalog = Business-domain and storage isolation.
- Schema = Logical organization and optional storage override.
- Storage Credential = Cloud storage authentication.
- External Location = Governed cloud storage path.
- Volume = Governed access to non-tabular files.

---

## 1.5 - Compute Economics on AWS

### Cost Model

Classic total cost = DBUs + AWS infrastructure (EC2, EBS, NAT Gateway, S3 requests, data transfer). Serverless DBUs include underlying machine costs. Jobs Compute is cheaper than All-Purpose Compute.

| Tool | Purpose |
|---|---|
| `system.billing.usage` | Databricks DBU consumption |
| Databricks Budgets | Databricks spending |
| AWS Cost Explorer | AWS cost analysis |
| AWS CUR | Detailed AWS billing |
| AWS Budgets | AWS spending |

Monitor both Databricks and AWS costs.

### Fleet Instance Types

Fleet instances dynamically select an appropriate EC2 instance at cluster launch.

| Identifier | Meaning |
|---|---|
| `m` | General-purpose |
| `c` | Compute-optimized |
| `r` | Memory-optimized |
| `g` | Graviton / Arm64 |
| `d` | Local NVMe disk |
| `fleet` | Dynamic instance selection |

Example: `mgd-fleet.xlarge` is a general-purpose Graviton fleet with local NVMe storage.

- Fleet sizes start at `.xlarge`; no `.large` fleet size exists.
- Fleets without `d` require EBS configuration through `aws_attributes.ebs_volume_*`; missing configuration causes launch failure.
- Graviton uses Arm64 and improves price-performance for many Spark workloads. Validate native x86 library compatibility.

### Spot Instances

Recommended configuration: On-Demand driver, Spot workers, On-Demand fallback.

```json
{
  "aws_attributes": {
    "availability": "SPOT_WITH_FALLBACK",
    "first_on_demand": 1
  }
}
```

- Losing the driver terminates the cluster.
- UI keeps the first node On-Demand; API default for `first_on_demand` is `0`.
- Explicitly configure `first_on_demand: 1`.
- For compatible non-interactive workloads, combine Jobs Compute, Fleet, Graviton, Spot workers, On-Demand driver and fallback.
- For interactive or SLA-critical workloads, prefer On-Demand reliability.

### Cost Attribution

Custom compute tags propagate to EC2, EBS and `system.billing.usage.custom_tags`. Example tags: `cost_center`, `project`, `environment`, `team`.

| Deployment | Tags Propagated to AWS |
|---|---|
| Direct cluster | Cluster tags |
| Instance pool | Pool tags |

### AWS Cost Allocation Tags

- Activate in the management/payer account; member accounts receive `AccessDenied`.
- Activation is required once per tag key and may take up to 48 hours.
- According to the course, tags apply to post-activation costs.

| Layer | Tag Enforcement Mechanism |
|---|---|
| Databricks | Compute Policies |
| AWS | IAM conditions: `aws:RequestTag`, `ec2:CreateAction` |
| Reporting | Cost Allocation Tags |

---

## 1.6 - Operating AWS Databricks Estates

### Recommended Workspace Topology

- One workspace per SDLC environment and one AWS account per environment.
- One shared Unity Catalog metastore per region.
- Catalog bindings for environment-level isolation.
- Prefer catalog-level isolation over unnecessary workspace proliferation.
- Bind production catalogs to authorized production workspaces.

| Requirement | Recommended Boundary |
|---|---|
| SDLC environment | Workspace |
| Cloud infrastructure | AWS account |
| Business domain | Catalog |
| Team | Catalog |
| Regional governance | Metastore |

### Well-Architected Lakehouse Framework

| Pillar | Key Practices |
|---|---|
| Operational Excellence | Terraform, Asset Bundles, CI/CD, system tables |
| Security and Governance | UC, IAM, catalog bindings, network security |
| Reliability | Multi-AZ, retries, Disaster Recovery |
| Cost Optimization | Fleet, Graviton, Spot, tags, budgets |
| Performance Efficiency | Right-sizing, Photon, Serverless |
| Interoperability and Usability | Open formats, Delta Sharing, integrations |

### Disaster Recovery Metrics

- RPO: Maximum acceptable data loss measured in time.
- RTO: Maximum acceptable recovery time.

### DIY Active-Passive Disaster Recovery

Primary and secondary workspaces reside in different AWS regions.

| Resource | Replication Mechanism |
|---|---|
| Delta tables | Scheduled Deep Clone |
| Non-Delta raw files | S3 Cross-Region Replication (CRR) |
| Raw files with bounded replication time | S3 RTC |
| Unity Catalog metadata | Terraform / SDK |
| Jobs and pipelines | Asset Bundles with DR target |
| Application code | Git |

Deep Clone frequency determines the target RPO. The customer manages replication, failover, recovery runbooks, and RPO/RTO validation. Never rely on S3 CRR of the workspace root bucket as a complete Disaster Recovery solution.

### Managed Disaster Recovery

According to the course, Managed DR was in Public Preview as of mid-2026.

Requirements for both participating workspaces: Enterprise tier, Mission Critical add-on, Serverless Compute, and account-team approval.

- Databricks manages replication and failover.
- Enabled per workspace through the Account Console.
- Enhanced Security and Compliance features included.
- Compute billed at Mission Critical rates.

### Scoped Personal Access Tokens (PATs)

- GA since April 2026; announced for CSP workspaces.
- Restrict token access to specific APIs and support least-privilege authentication.
- Auto-scoping (Preview) observes API usage and narrows broad token permissions.

### Workspace Entitlement Changes

- June 15, 2026: Rollout began.
- September 14, 2026: Enforcement.
- Entitlements are granted explicitly when a principal is added to a workspace.
- Default `users` group no longer carries entitlements.
- Existing entitlements migrated to a workspace-local clone group.
- Review existing groups, principals and automation.

---

# Module 1 - Exam Cheat Sheet

## Architecture

| Question | Answer |
|---|---|
| Where does the Control Plane run? | Databricks AWS account |
| Where does Classic Compute run? | Customer AWS account |
| Where does Serverless Compute run? | Databricks AWS account |
| Default workspace deployment? | Serverless |
| Default pricing tier? | Premium |
| Tier for PrivateLink and CMK? | Enterprise |
| Can Classic and Serverless coexist? | Yes |
| Can Classic access default storage? | No |
| Shared storage for both compute models? | Customer-owned S3 |

## Classic Configuration

| Question | Answer |
|---|---|
| Required configuration objects? | Credential and Storage |
| Optional configuration object? | Network |
| Commercial Databricks AWS account? | `414351767826` |
| External ID value? | Databricks account ID |
| External ID purpose? | Confused Deputy protection |
| Minimum private subnets? | Two, in different AZs |
| No Network Configuration? | Databricks-managed VPC |
| No storage `role_arn`? | No workspace catalog |
| Can workspace region change? | No |
| Can workspace root bucket change? | No |
| Can managed VPC become customer-managed? | No |

## Unity Catalog

| Question | Answer |
|---|---|
| Metastore scope? | Regional |
| Recommended storage isolation boundary? | Catalog |
| Managed storage precedence? | Schema > Catalog > Metastore |
| Recommended metastore root storage? | None |
| Classic workspace catalog storage? | Workspace root bucket |
| Serverless workspace catalog storage? | Default storage |
| DBFS mounts replacement? | External Locations |
| Shared file storage replacement? | UC Volumes |

## Compute Economics

| Question | Answer |
|---|---|
| Classic cost model? | DBUs + AWS infrastructure |
| Serverless cost model? | DBUs including compute infrastructure |
| Cheaper compute SKU for scheduled jobs? | Jobs Compute |
| Minimum fleet size? | `.xlarge` |
| Fleet without local disk requires? | EBS |
| Graviton architecture? | Arm64 |
| Recommended driver type? | On-Demand |
| Recommended worker type for batch? | Spot with fallback |
| API default `first_on_demand`? | `0` |
| Recommended `first_on_demand`? | `1` |
| Databricks billing table? | `system.billing.usage` |
| Tags propagated when using pools? | Pool tags |
| Who activates Cost Allocation Tags? | AWS management/payer account |
| Maximum tag activation delay in course? | 48 hours |

## Operating Databricks Estates

| Question | Answer |
|---|---|
| Recommended workspace boundary? | SDLC environment |
| Recommended AWS account boundary? | SDLC environment |
| Recommended team isolation? | Catalog |
| Production catalog restriction? | Catalog bindings |
| Well-Architected Framework pillars? | Six |
| Delta table DR mechanism? | Deep Clone |
| Non-Delta file DR mechanism? | S3 CRR |
| Bounded raw file replication time? | S3 RTC |
| UC metadata replication? | Terraform / SDK |
| Job and pipeline replication? | Asset Bundles |
| Code replication? | Git |
| Managed DR requirements? | Enterprise + Mission Critical + Serverless |
| Default users group carries entitlements? | No |

---

# Important Exam Traps

1. Serverless Compute and Serverless workspaces are related but distinct concepts.
2. Classic workspaces can also support Serverless Compute.
3. Serverless default storage cannot be accessed by Classic Compute.
4. Classic requires Credential and Storage Configurations, but Network Configuration is optional.
5. A Databricks-managed VPC cannot be converted into a customer-managed VPC.
6. The workspace region and root bucket are immutable.
7. Schema managed storage overrides catalog storage, which overrides metastore storage.
8. A Storage Configuration without `role_arn` creates no workspace catalog.
9. Fleet instances without local disk require EBS.
10. Graviton uses Arm64, not x86.
11. The API defaults `first_on_demand` to 0, so explicitly configure 1 to protect the driver.
12. Instance pools propagate pool tags to AWS, not cluster tags.
13. AWS member accounts cannot activate Cost Allocation Tags.
14. Classic cost optimization requires monitoring both Databricks and AWS costs.
15. Separate workspaces by environment, not unnecessarily by team.
16. Catalog bindings restrict catalog availability to authorized workspaces.
17. S3 CRR of the workspace root bucket is not a complete Disaster Recovery solution.
18. Managed DR requires Enterprise, Mission Critical, and Serverless in both participating workspaces.
19. RPO measures acceptable data loss. RTO measures acceptable recovery time.
20. The default `users` group no longer provides workspace entitlements.

---

*Study note: Based on the six supplied lessons. Exam traps are study aids, not official exam questions. Dates, limits and feature availability reflect the course material and have not been independently verified.*
