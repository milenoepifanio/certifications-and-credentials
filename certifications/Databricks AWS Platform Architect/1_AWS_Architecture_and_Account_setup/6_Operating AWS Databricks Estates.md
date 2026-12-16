# 1.6 - Operating AWS Databricks Estates

## 1. Workspace Topology Strategy

As Databricks environments grow, organizations must design
a scalable, secure, and governed multi-workspace architecture.

The recommended AWS architecture consists of:

- One Databricks workspace per SDLC environment;
- One AWS account per environment;
- One shared Unity Catalog metastore per region;
- Catalog bindings for environment-level data isolation.

### Example Architecture

    Databricks Account
        |
        Regional Metastore (us-east-1)
        |
        |-- Development
        |   AWS Account: alpine-dev
        |   Workspace: dev
        |   Compute: Serverless
        |
        |-- Staging
        |   AWS Account: alpine-staging
        |   Workspace: staging
        |   Compute: Classic
        |   Network: Customer-managed VPC
        |
        |-- Production
            AWS Account: alpine-prod
            Workspace: prod
            Compute: Classic
            Network: Customer-managed VPC
            Security: PrivateLink and CMK

This architecture allows each environment to have different
infrastructure, security, and governance requirements.

## 2. Environment and Account Isolation

### Workspace Isolation

Separating workspaces by SDLC environment provides:

- Blast-radius isolation;
- Independent security configurations;
- Separate IAM boundaries;
- Environment-specific cost visibility;
- Independent AWS service quotas;
- Reduced risk of development changes affecting production.

### AWS Account Isolation

Using separate AWS accounts strengthens infrastructure
and security isolation through:

- AWS Service Control Policies (SCPs);
- Independent billing;
- Separate service quotas;
- Environment-specific IAM roles;
- Independent network configurations.

Each cross-account IAM role only accesses resources
within its corresponding environment.

### Workspace Quotas

Databricks defines a default workspace limit per account.

- Workspace limits can be increased through a support ticket.
- Verify account quotas before designing large estates.
- Avoid unnecessary workspace proliferation.
- Prefer catalog-level isolation for different teams
  sharing the same environment.

## 3. Shared Governance with Unity Catalog

Workspaces within the same AWS region can share
a regional Unity Catalog metastore.

This provides:

- Centralized data governance;
- Consistent access control;
- Shared metadata management;
- Centralized auditing;
- Governed data discovery.

### Catalog Bindings

Catalog bindings restrict catalog availability
to specific workspaces.

Example:

| Catalog | Bound Workspace |
|---|---|
| `dev_sales` | Development |
| `staging_sales` | Staging |
| `prod_sales` | Production |

Production catalogs should be bound to authorized
production workspaces.

### Isolation Strategy

| Isolation Requirement | Recommended Boundary |
|---|---|
| SDLC environment | Workspace |
| Cloud infrastructure | AWS account |
| Business domain | Catalog |
| Team | Catalog |
| Regional governance | Metastore |

Workspace isolation should primarily follow environment
and infrastructure requirements rather than team boundaries.

## 4. Well-Architected Lakehouse Framework

The Databricks Well-Architected Lakehouse Framework extends
AWS Well-Architected principles to data platforms.

It provides six pillars for reviewing and improving
Databricks estates.

### Operational Excellence

Focuses on automation, observability, and operational efficiency.

Recommended practices:

- Infrastructure as Code using Terraform;
- Automated deployments using Asset Bundles;
- CI/CD pipelines;
- Monitoring through system tables;
- Standardized deployment processes.

### Security and Governance

Focuses on protecting data, infrastructure, and identities.

Recommended practices:

- Unity Catalog across all workspaces;
- Least-privilege IAM permissions;
- Network security controls;
- Catalog bindings;
- Centralized governance and auditing.

### Reliability

Focuses on workload availability and recovery.

Recommended practices:

- Multi-AZ subnet configurations;
- Job retries;
- Disaster Recovery strategies;
- Failover procedures;
- Recovery testing.

### Cost Optimization

Focuses on reducing total platform costs.

Recommended practices:

- Fleet instance types;
- AWS Graviton;
- Spot Instances;
- Cost allocation tags;
- Databricks and AWS budgets;
- Appropriate compute selection.

### Performance Efficiency

Focuses on workload performance and resource utilization.

Recommended practices:

- Right-sizing compute resources;
- Photon execution engine;
- Serverless Compute where appropriate;
- Workload-specific compute configurations.

### Interoperability and Usability

Focuses on accessibility, integration, and user experience.

Recommended practices:

- Open data formats;
- Delta Sharing;
- Consistent workspace experience;
- Integration with external data platforms.

### Framework Summary

| Pillar | Main Focus |
|---|---|
| Operational Excellence | Automation and observability |
| Security and Governance | Access control and data protection |
| Reliability | Availability and recovery |
| Cost Optimization | Efficient resource spending |
| Performance Efficiency | Workload performance |
| Interoperability and Usability | Integration and accessibility |

The framework should be used as a recurring architecture
review checklist rather than a one-time assessment.

## 5. Disaster Recovery (DR)

Disaster Recovery ensures that workloads and data can
be recovered following a major infrastructure failure
or regional outage.

### Recovery Metrics

| Metric | Meaning |
|---|---|
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |

- RPO defines the maximum acceptable amount of data loss,
  measured in time.
- RTO defines the maximum acceptable time required
  to restore operations.

Databricks provides two main Disaster Recovery approaches:

- DIY Active-Passive;
- Managed Disaster Recovery.

## 6. DIY Active-Passive Disaster Recovery

An active-passive architecture uses a primary workspace
and a secondary workspace in another AWS region.

### Architecture

    Primary AWS Region
        |
        Active Workspace
        |
        Data, Metadata and Code Replication
        |
        Secondary AWS Region
        |
        Passive Workspace

The secondary workspace becomes active when the
primary environment is unavailable.

### Replication Strategy

Different resources require different replication mechanisms.

| Resource | Replication Mechanism |
|---|---|
| Delta Tables | Scheduled Deep Clone |
| Non-Delta Raw Files | S3 Cross-Region Replication (CRR) |
| Raw Files with Bounded RPO | S3 Replication Time Control (RTC) |
| Unity Catalog Metadata | Terraform or SDK using system tables |
| Jobs and Pipelines | Asset Bundles with DR target |
| Application Code | Git |

### Delta Table Replication

Deep Clone creates an independent copy of a Delta table.

- Schedule Deep Clone operations regularly.
- Replicate tables to the secondary region.
- The replication schedule determines the target RPO.

### S3 Cross-Region Replication (CRR)

Replicates S3 objects between AWS regions.

Recommended for:

- Raw files;
- Non-Delta datasets;
- Object-level replication.

S3 Replication Time Control (RTC) provides a bounded
replication time for supported objects.

### Workspace Root Bucket Warning

Do not rely on S3 CRR for Disaster Recovery of the
workspace root bucket.

S3 CRR:

- Replicates individual objects;
- Does not recreate Databricks workspace resources;
- Does not register objects in the secondary metastore;
- Does not provide complete workspace recovery.

Data, metadata, code, and workspace configurations
must be replicated using appropriate mechanisms.

### Customer Responsibilities

In a DIY Disaster Recovery architecture, the customer
is responsible for:

- Replication configuration;
- Failover runbooks;
- Recovery testing;
- RPO and RTO validation;
- Configuration drift management;
- Maintaining the secondary environment.

## 7. Managed Disaster Recovery

Managed Disaster Recovery is a Databricks-managed
replication and failover solution.

According to the course material, it was in Public Preview
as of mid-2026.

### Main Characteristics

- Part of the Mission Critical add-on;
- Enabled per workspace;
- Configured through the Account Console Add-ons tab;
- Databricks manages replication and failover;
- Compute is billed at the Mission Critical rate;
- Enhanced Security and Compliance features are included.

### Requirements

Both participating workspaces require:

- Enterprise pricing tier;
- Mission Critical add-on;
- Serverless Compute;
- Access approval through the Databricks account team.

Managed Disaster Recovery access is gated and must
be requested.

### Disaster Recovery Comparison

| Feature | DIY Active-Passive | Managed DR |
|---|---|---|
| Replication | Customer-managed | Databricks-managed |
| Failover | Customer-managed | Databricks-managed |
| Operational complexity | Higher | Lower |
| Recovery testing | Customer responsibility | Managed service capabilities |
| Enterprise tier | Not inherently required | Required |
| Mission Critical add-on | Not required | Required |
| Serverless Compute | Not inherently required | Required |
| Availability | Customer-implemented | Public Preview as of mid-2026 |

## 8. Scoped Personal Access Tokens (PATs)

Scoped Personal Access Tokens improve authentication
security by restricting token permissions.

### Main Characteristics

- Generally Available (GA) since April 2026;
- Announced for Compliance Security Profile workspaces;
- Restrict access to specific APIs;
- Reduce risks associated with broad token permissions;
- Support least-privilege authentication.

### Auto-Scoping

The auto-scoping feature is in Preview and identifies
the APIs used by an existing long-lived token.

It allows token permissions to be narrowed according
to actual usage.

### Recommended Practices

- Audit existing long-lived PATs.
- Identify tokens with excessive permissions.
- Restrict tokens to required API scopes.
- Apply least-privilege principles.
- Review authentication configurations regularly.

## 9. Workspace Entitlement Changes

Databricks introduced changes to workspace entitlement
management in 2026.

### Important Dates

- June 15, 2026: rollout began.
- September 14, 2026: enforcement across all workspaces.

### Previous Model

Workspace entitlements could be inherited through
the default `users` group.

### Current Model

- Workspace entitlements are granted explicitly
  when a principal is added.
- The default `users` group no longer carries entitlements.
- Existing entitlements were migrated to a workspace-local
  clone group.

### Recommended Actions

- Review group-based entitlement assignments.
- Validate permissions in development first.
- Audit workspace-local groups.
- Review user and service principal access.
- Update infrastructure automation where necessary.

## 10. Estate Architecture Best Practices

- Separate workspaces by SDLC environment.
- Use independent AWS accounts for each environment.
- Share a regional Unity Catalog metastore.
- Use catalog bindings to isolate production data.
- Prefer catalog-level isolation for business domains
  and teams.
- Avoid unnecessary workspace proliferation.
- Automate infrastructure using Terraform.
- Automate workload deployments using Asset Bundles.
- Monitor operations through system tables.
- Review the Well-Architected Lakehouse Framework regularly.
- Define and test Disaster Recovery objectives.
- Replicate data, metadata, code, and configurations
  independently.
- Audit long-lived authentication tokens.
- Review workspace entitlements and group permissions.

## 11. Key Takeaways

- One workspace per SDLC environment is the recommended
  AWS estate topology.
- Each environment should have its own AWS account.
- Workspaces in the same region share a regional metastore.
- Catalog bindings restrict catalog access to specific
  workspaces.
- Prefer catalog-level isolation over workspace proliferation.
- The Well-Architected Lakehouse Framework contains six pillars.
- DIY Disaster Recovery uses an active-passive architecture
  across AWS regions.
- Delta tables should be replicated using scheduled Deep Clone.
- Non-Delta raw files can be replicated using S3 CRR.
- S3 RTC provides a bounded replication time.
- Unity Catalog metadata can be replicated using Terraform
  or the SDK.
- Jobs and pipelines can be deployed using Asset Bundles.
- Application code should be replicated through Git.
- Never rely on workspace root bucket CRR for complete
  Disaster Recovery.
- Managed DR was in Public Preview as of mid-2026.
- Managed DR requires Enterprise, Mission Critical,
  and Serverless Compute in both workspaces.
- Scoped PATs reached GA in April 2026.
- Workspace entitlements are now granted explicitly.
- The default `users` group no longer carries entitlements.
- Regular architecture, security, and governance reviews
  are essential for operating Databricks estates.

## 12. Important Terminology

| Acronym | Meaning |
|---|---|
| SDLC | Software Development Life Cycle |
| UC | Unity Catalog |
| SCP | Service Control Policy |
| IAM | Identity and Access Management |
| CMK | Customer-Managed Key |
| DR | Disaster Recovery |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| CRR | Cross-Region Replication |
| RTC | Replication Time Control |
| PAT | Personal Access Token |
| GA | General Availability |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration and Continuous Delivery |