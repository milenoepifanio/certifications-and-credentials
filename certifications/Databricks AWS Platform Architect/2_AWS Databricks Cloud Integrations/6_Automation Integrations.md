# 2.6 - Automation Integrations

## 1. Databricks Automation Architecture

Production Databricks environments should be managed
through code rather than manual console configurations.

Infrastructure as Code (IaC) and declarative automation
provide:

- Reproducible environments;
- Consistent configurations;
- Version control;
- Automated deployments;
- Reduced configuration drift;
- Improved security and governance;
- Easier disaster recovery.

The main Databricks automation mechanisms are:

- Account API and CLI;
- Terraform Account Provider;
- Terraform Workspace Provider;
- Declarative Automation Bundles;
- Workload Identity Federation.

## 2. Account API and CLI

The Databricks Account API provides programmatic
management of account-level resources.

### Account Endpoint

    https://accounts.cloud.databricks.com

### Managed Resources

- Workspaces;
- Cross-account credentials;
- Storage configurations;
- Network configurations;
- Audit log delivery;
- Network Connectivity Configurations (NCCs).

### Databricks CLI

Account-level operations are available through:

    databricks account ...

The Account API and CLI are particularly useful for
automating workspace deployment and account administration.

## 3. Terraform Provider Modes

The Databricks Terraform provider operates in two
main configuration modes:

- Account-level provider;
- Workspace-level provider.

Both modes use the same Terraform provider but
target different API endpoints and resource scopes.

### Account-Level Provider

The Account Provider targets the Databricks account host:

    https://accounts.cloud.databricks.com

It manages account-level infrastructure and workspace
deployment resources.

Common resources include:

- `databricks_mws_workspaces`;
- `databricks_mws_credentials`;
- `databricks_mws_storage_configurations`;
- `databricks_mws_networks`.

The Account Provider can be combined with the AWS
Terraform provider to provision cloud infrastructure
and Databricks resources within the same deployment plan.

### Workspace-Level Provider

The Workspace Provider targets a specific Databricks
workspace URL.

It manages workspace-level infrastructure, governance,
and compute resources.

Common resources include:

- `databricks_storage_credential`;
- `databricks_service_credential`;
- `databricks_external_location`;
- `databricks_catalog`;
- `databricks_schema`;
- `databricks_grants`;
- `databricks_cluster`;
- `databricks_job`.

### Provider Comparison

| Feature | Account Provider | Workspace Provider |
|---|---|---|
| Scope | Databricks account | Individual workspace |
| Endpoint | Account URL | Workspace URL |
| Workspace creation | Supported | Not supported |
| Network configurations | Supported | Not supported |
| Deployment credentials | Supported | Not supported |
| Unity Catalog credentials | Not the primary scope | Supported |
| Catalogs and schemas | Not the primary scope | Supported |
| Grants | Not the primary scope | Supported |
| Clusters and jobs | Not supported | Supported |
| Primary purpose | Platform deployment | Workspace configuration |

## 4. Terraform Integration with AWS

Terraform can manage both AWS infrastructure and
Databricks resources within a coordinated deployment.

### AWS Provider Responsibilities

- IAM roles;
- IAM trust policies;
- IAM permissions policies;
- S3 buckets;
- Bucket policies;
- VPCs;
- Subnets;
- Security groups;
- KMS keys.

### Databricks Account Provider Responsibilities

- Workspace deployment;
- Credential configurations;
- Storage configurations;
- Network configurations;
- Account-level integrations.

### Databricks Workspace Provider Responsibilities

- Storage Credentials;
- Service Credentials;
- External Locations;
- Catalogs and schemas;
- Unity Catalog grants;
- Compute configurations.

### Deployment Architecture

    Terraform
        |
        |-- AWS Provider
        |       IAM Roles
        |       S3 Buckets
        |       VPCs
        |       KMS Keys
        |
        |-- Databricks Account Provider
        |       Workspaces
        |       Credentials
        |       Storage Configurations
        |       Network Configurations
        |
        |-- Databricks Workspace Provider
                Storage Credentials
                Service Credentials
                External Locations
                Catalogs
                Grants

This architecture enables coordinated infrastructure
and governance deployments across AWS and Databricks.

## 5. Declarative Automation Bundles

Declarative Automation Bundles provide a declarative
approach to managing Databricks workload resources.

Bundles use YAML configuration files to define
application and workload deployments.

### Managed Resources

- Lakeflow Jobs;
- Data pipelines;
- Workload-specific compute configurations;
- Deployment targets;
- Application code references.

### Main Benefits

- Version-controlled workload definitions;
- Reproducible deployments;
- Environment-specific configurations;
- CI/CD integration;
- Consistent job and pipeline deployment;
- Simplified workload promotion across environments.

### Environment Targets

Bundles can define different deployment targets:

    Development
        |
        v
    Staging
        |
        v
    Production

Each target can have its own:

- Workspace;
- Variables;
- Compute configuration;
- Permissions;
- Execution settings.

## 6. Terraform vs. Declarative Automation Bundles

Terraform and Bundles have overlapping capabilities,
but they should have clearly defined responsibilities.

### Recommended Division of Responsibilities

| Resource | Recommended Owner |
|---|---|
| AWS IAM roles | Terraform |
| S3 buckets | Terraform |
| VPCs and subnets | Terraform |
| Databricks workspaces | Terraform |
| Storage Credentials | Terraform |
| Service Credentials | Terraform |
| External Locations | Terraform |
| Catalogs and schemas | Terraform |
| Unity Catalog grants | Terraform |
| Platform compute policies | Terraform |
| Lakeflow Jobs | Bundles |
| Data pipelines | Bundles |
| Workload-specific compute | Bundles |
| Application deployments | Bundles |

### Core Rule

    Terraform owns the platform.

    Bundles own the workloads.

    The console remains read-only outside break-glass.

The read-only console is an operational discipline
that should be reinforced through access controls.

Avoid managing the same resource simultaneously
through Terraform and Bundles, as this can create
configuration conflicts and drift.

## 7. Workload Identity Federation

Workload Identity Federation allows external CI/CD
systems to authenticate to Databricks without storing
long-lived Databricks credentials.

It uses OpenID Connect (OIDC) tokens issued by
trusted identity providers.

### Supported CI/CD Examples

- GitHub Actions;
- GitLab CI/CD;
- Other compatible OIDC identity providers.

### Traditional Authentication

    CI/CD Pipeline
        |
        v
    Stored Databricks Secret or Token
        |
        v
    Databricks API

Traditional authentication introduces risks associated
with long-lived credentials:

- Secret leakage;
- Credential theft;
- Manual credential rotation;
- Expired credentials;
- Excessive permissions.

### Federated Authentication

    CI/CD Pipeline
        |
        v
    CI OIDC Issuer
        |
        v
    OIDC Workload Token
        |
        v
    Databricks Federation Policy
        |
        v
    Short-Lived Databricks Access Token
        |
        v
    Terraform Apply / Bundle Deploy

Workload Identity Federation eliminates the need
to store permanent Databricks authentication secrets
inside the CI/CD environment.

## 8. OIDC Authentication Flow

### Step 1 - Request Workload Token

The CI/CD job requests an OIDC token from its
identity provider.

### Step 2 - Receive OIDC Token

The identity provider issues a signed token containing
claims about the workload.

Example identity attributes:

- Repository;
- Branch;
- Deployment environment;
- Issuer;
- Subject.

### Step 3 - Exchange Token

The CI/CD pipeline exchanges the OIDC token with
Databricks.

Databricks evaluates the federation policy associated
with the target Service Principal.

### Step 4 - Receive Temporary Credentials

If the federation policy requirements are satisfied,
Databricks issues a short-lived access token.

### Step 5 - Execute Deployment

The pipeline uses the temporary token to perform
authorized operations, such as:

- `terraform plan`;
- `terraform apply`;
- `databricks bundle deploy`;
- Databricks API operations.

The token exchange does not grant additional
permissions beyond those assigned to the Service Principal.

## 9. Federation Policies

A Federation Policy defines which external workload
identities can authenticate as a Databricks Service Principal.

### Main Configuration Components

| Component | Purpose |
|---|---|
| Issuer | Identifies the trusted OIDC provider |
| Subject | Identifies the authorized workload |
| Audience | Identifies the intended token recipient |
| Service Principal | Defines the Databricks identity |

Repository, branch, and environment restrictions
can be represented through the subject claim.

### Security Best Practices

- Restrict trusted OIDC issuers.
- Restrict authorized repositories.
- Restrict production deployment branches.
- Restrict deployment environments.
- Use dedicated Service Principals.
- Apply least-privilege permissions.
- Avoid unnecessarily broad federation policies.

A production deployment identity should not be
accessible from arbitrary repositories or branches.

## 10. AWS and Databricks Identity Federation

The same CI/CD pipeline can use OIDC federation
to authenticate independently to AWS and Databricks.

### AWS Authentication

    CI/CD Pipeline
        |
        v
    OIDC Token
        |
        v
    AWS STS
        |
        v
    AssumeRoleWithWebIdentity
        |
        v
    Temporary AWS Credentials

### Databricks Authentication

    CI/CD Pipeline
        |
        v
    OIDC Token
        |
        v
    Databricks Federation Policy
        |
        v
    Temporary Databricks Access Token

### Combined Architecture

    CI/CD Pipeline
        |
        |-- AWS OIDC Federation
        |       AWS IAM Role
        |       Temporary AWS Credentials
        |
        |-- Databricks OIDC Federation
                Databricks Service Principal
                Short-Lived Access Token

### Authentication Comparison

| Feature | AWS | Databricks |
|---|---|---|
| Identity protocol | OIDC | OIDC |
| Target identity | IAM Role | Service Principal |
| Trust configuration | IAM Trust Policy | Federation Policy |
| Credentials | Temporary AWS credentials | Short-lived access token |
| Permanent secrets required | No | No |

The result is a CI/CD pipeline that does not require
long-lived authentication credentials for either platform.

## 11. Break-Glass Access

Break-Glass access provides an emergency administrative
path when normal authentication or automation
mechanisms are unavailable.

Potential scenarios include:

- SSO outages;
- CI/CD failures;
- Identity federation misconfigurations;
- Incorrect IAM policies;
- Terraform deployment failures;
- Administrative lockouts.

### Databricks Break-Glass Access

Maintain a human account administrator access path
that does not depend on the availability of:

- SSO;
- CI/CD;
- Workload Identity Federation.

### AWS Break-Glass Access

Maintain a dedicated emergency IAM role with
appropriate administrative recovery permissions.

This includes the Break-Glass exception configured
in restrictive S3 bucket policies.

### Security Requirements

Break-Glass access should be:

- Documented;
- Securely vaulted;
- Protected with appropriate authentication controls;
- Restricted to authorized administrators;
- Audited;
- Alerted on use;
- Regularly tested.

Break-Glass access must not become a routine
administration mechanism.

## 12. Break-Glass Reconciliation

Emergency manual changes can create differences
between deployed infrastructure and version-controlled code.

Every Break-Glass operation must conclude with
reconciliation of the actual environment and
its declared configuration.

### Reconciliation Workflow

    Emergency Incident
        |
        v
    Activate Break-Glass Access
        |
        v
    Perform Required Manual Changes
        |
        v
    Restore Normal Operations
        |
        v
    Review and Document Changes
        |
        v
    Update Infrastructure as Code
        |
        v
    Validate Terraform Plan
        |
        v
    Restore Configuration Consistency

The desired state must be reflected in version-controlled
code after the emergency is resolved.

## 13. Configuration Drift

Configuration Drift occurs when deployed infrastructure
differs from its declared Infrastructure as Code state.

### Common Causes

- Manual console changes;
- Emergency administrative operations;
- Direct API modifications;
- Uncontrolled scripts;
- Changes outside the approved CI/CD pipeline;
- Multiple automation tools managing the same resource.

### Potential Consequences

- Security vulnerabilities;
- Inconsistent environments;
- Unexpected deployment failures;
- Governance violations;
- Increased operational complexity;
- Unpredictable infrastructure behavior.

## 14. Terraform Drift Detection

Scheduled Terraform plans can identify differences
between the declared configuration and deployed resources.

### Recommended Command

    terraform plan -detailed-exitcode

### Exit Codes

| Exit Code | Meaning |
|---|---|
| `0` | No changes detected |
| `1` | Terraform execution error |
| `2` | Changes detected |

A non-empty plan indicates a difference between
the current infrastructure and the desired configuration.

When no approved configuration changes are pending,
this difference may indicate configuration drift.

### Automated Detection Flow

    Scheduled CI/CD Job
        |
        v
    Terraform Plan
        |
        |-- Exit Code 0
        |       No changes
        |
        |-- Exit Code 1
        |       Execution error alert
        |
        |-- Exit Code 2
                Review changes / potential drift alert

Production drift detection should generate alerts
rather than automatically applying potentially
destructive changes.

## 15. Audit-Based Drift Detection

Terraform plans identify configuration differences,
but they do not necessarily explain who caused them.

Databricks audit logs provide additional visibility
into manual administrative changes.

### Primary Audit Source

    system.access.audit

Audit queries can identify:

- Human administrative actions;
- Manual console mutations;
- Workspace configuration changes;
- Credential modifications;
- Network configuration changes;
- Governance permission changes.

### Complementary Detection

| Mechanism | Primary Purpose |
|---|---|
| Terraform Plan | Detect configuration differences |
| Databricks Audit Logs | Identify Databricks-side changes and actors |
| AWS CloudTrail | Identify AWS-side API changes and actors |

Combining these mechanisms provides both configuration
visibility and administrative accountability.

## 16. High-Risk Configuration Drift

Some infrastructure resources change infrequently
but can have significant operational consequences.

Examples include:

- Workspace network configurations;
- Workspace storage configurations;
- Cross-account IAM roles;
- IAM trust policies;
- S3 bucket policies;
- KMS key policies.

Network and storage configurations require particular
attention because some changes may be restricted
or require workspace replacement.

### Recommended Controls

- Monitor relevant configuration change events.
- Restrict manual administrative access.
- Require approval for infrastructure changes.
- Validate Terraform plans before applying changes.
- Maintain documented recovery procedures.
- Review high-risk resources independently.

## 17. Recommended Production Automation Architecture

    Git Repository
        |
        |-- Terraform Configuration
        |
        |-- Declarative Automation Bundles
        |
        |-- Application Code
        |
        v
    CI/CD Pipeline
        |
        |-- AWS OIDC Federation
        |
        |-- Databricks OIDC Federation
        |
        v
    Infrastructure and Workload Deployment
        |
        |-- AWS Infrastructure
        |
        |-- Databricks Account Resources
        |
        |-- Unity Catalog Governance
        |
        |-- Jobs and Pipelines
        |
        v
    Monitoring and Drift Detection
        |
        |-- Scheduled Terraform Plans
        |
        |-- Databricks Audit Logs
        |
        |-- AWS CloudTrail
        |
        v
    Security and Operational Alerts

This architecture combines infrastructure automation,
workload deployment, federated authentication,
governance, and continuous monitoring.

## 18. Security and Automation Best Practices

- Manage production infrastructure through code.
- Use Terraform for platform-level resources.
- Use Bundles for workload-level resources.
- Separate account-mode and workspace-mode providers.
- Combine AWS and Databricks Terraform providers.
- Maintain clear resource ownership boundaries.
- Store infrastructure configurations in Git.
- Use CI/CD for controlled deployments.
- Prefer OIDC federation over long-lived credentials.
- Use dedicated Service Principals for automation.
- Restrict federation policies by workload identity.
- Apply least-privilege permissions.
- Maintain audited Break-Glass access paths.
- Reconcile emergency changes back into code.
- Schedule Terraform plans for drift detection.
- Monitor human administrative changes through audit logs.
- Monitor AWS infrastructure changes through CloudTrail.
- Review high-risk configuration changes independently.

## 19. Key Takeaways

- The Account API and CLI automate account-level resources.
- Terraform Account Provider manages workspace deployment
  and account-level configurations.
- Terraform Workspace Provider manages workspace-level
  governance and compute resources.
- The AWS Terraform provider manages underlying
  cloud infrastructure.
- Declarative Automation Bundles manage jobs and pipelines.
- Terraform should own the platform.
- Bundles should own the workloads.
- Manual console changes should be restricted to emergencies.
- Workload Identity Federation uses OIDC authentication.
- Federation policies define trusted workload identities.
- Databricks issues short-lived access tokens to
  authorized federated workloads.
- AWS and Databricks federation can eliminate long-lived
  CI/CD authentication credentials.
- Break-Glass access must remain independent of normal
  SSO and CI/CD availability.
- Maintain audited emergency access on both platforms.
- Every emergency change must be reconciled into code.
- Scheduled Terraform plans detect configuration differences.
- Audit logs identify manual administrative changes.
- CloudTrail provides independent AWS-side visibility.
- Network and storage configuration drift can have
  significant operational consequences.

## 20. Important Terminology

| Acronym | Meaning |
|---|---|
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration and Continuous Delivery |
| OIDC | OpenID Connect |
| SSO | Single Sign-On |
| IAM | Identity and Access Management |
| STS | Security Token Service |
| API | Application Programming Interface |
| CLI | Command-Line Interface |
| NCC | Network Connectivity Configuration |
| UC | Unity Catalog |
| VPC | Virtual Private Cloud |
| KMS | Key Management Service |
| YAML | YAML Ain't Markup Language |

## 21. Core Concepts to Remember

    Account API
        = Programmatic account administration

    Terraform Account Provider
        = Account-level infrastructure and workspace deployment

    Terraform Workspace Provider
        = Workspace-level governance and configuration

    AWS Terraform Provider
        = Underlying AWS infrastructure

    Declarative Automation Bundles
        = Declarative workload deployment

    Workload Identity Federation
        = Authentication without long-lived secrets

    Federation Policy
        = Trusted external workload identity rules

    Service Principal
        = Databricks automation identity

    Break-Glass
        = Emergency administrative access

    Configuration Drift
        = Difference between deployed and declared infrastructure

    Terraform Plan
        = Configuration difference detection

    Audit Logs
        = Administrative change visibility

    Production Automation
        = Terraform + Bundles + CI/CD + OIDC

    Operational Governance
        = Automation + Drift Detection + Auditing + Break-Glass

## 22. Study Notes

This summary is based on the supplied lecture material.

The Terraform exit codes, detailed resource examples, and production automation architecture were added to reinforce practical understanding.

Product-specific capabilities and resource compatibility have not been independently verified.