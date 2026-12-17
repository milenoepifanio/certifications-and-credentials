# 2.3 - Service Credentials and Instance Profiles

## 1. Service Credentials

A Service Credential is a Unity Catalog securable object
that wraps an AWS IAM role to provide governed access
to non-storage AWS services.

Service Credentials replace the legacy instance profile
model with identity-based access control.

Supported use cases include:

- AWS Secrets Manager;
- AWS Glue;
- Amazon Bedrock;
- Amazon DynamoDB;
- Amazon SQS;
- Other non-storage AWS APIs.

### Main Characteristics

- Generally Available (GA) on AWS since February 2025.
- Full support requires Databricks Runtime 16.2 or later.
- Governed through Unity Catalog.
- Permissions granted per principal.
- Uses temporary AWS credentials.
- Eliminates permanent AWS keys in application code.
- Reduces cluster-wide security risks.
- Supports auditing through system tables.

## 2. Service Credential Architecture

Service Credentials use the same IAM trust mechanics
as Unity Catalog Storage Credentials.

### Authentication Flow

    Notebook / Job
        |
        v
    Unity Catalog
        |
        | Validate ACCESS privilege
        v
    Service Credential
        |
        v
    AWS IAM Role
        |
        | Temporary credentials
        v
    AWS Services
        |
        |-- AWS Secrets Manager
        |-- AWS Glue
        |-- Amazon Bedrock
        |-- Amazon DynamoDB
        |-- Amazon SQS

### IAM Trust Requirements

The IAM role must include:

- Databricks Unity Catalog master role as a trusted principal;
- External ID returned during credential creation;
- Its own IAM role ARN as a trusted principal;
- Self-assumption permissions;
- Service-specific IAM permissions.

The IAM role should follow the principle of least privilege
and be scoped to its intended service purpose.

## 3. Per-Principal Governance

Unlike Instance Profiles, Service Credentials provide
identity-level access control through Unity Catalog.

The `ACCESS` privilege can be granted to:

- Users;
- Groups;
- Service principals.

Unity Catalog validates whether the executing principal
is authorized to use the Service Credential.

### Benefits

- Granular access control;
- Individual accountability;
- Centralized governance;
- Auditable credential usage;
- Reduced credential exposure;
- Smaller security blast radius.

Multiple users can share compute resources without
automatically sharing the same AWS identity.

## 4. Service Credential Consumption

Applications and workloads can reference a Service
Credential by name.

Databricks provides scoped temporary AWS credentials
for authorized workloads.

### Explicit Credential Selection

The recommended approach is to explicitly reference
the Service Credential in application code.

Benefits:

- Clear credential dependencies;
- Improved code portability;
- Easier troubleshooting;
- Explicit security boundaries;
- Reduced dependency on compute configuration.

### Default Service Credential

Classic All-Purpose and Jobs Compute support a default
Service Credential through the environment variable:

    DATABRICKS_DEFAULT_SERVICE_CREDENTIAL_NAME

Code that does not explicitly specify a credential
can use the configured default credential.

### Default Credential Compatibility

| Compute Type | Default Service Credential |
|---|---|
| Classic All-Purpose Compute | Supported |
| Classic Jobs Compute | Supported |
| Serverless Compute | Not supported |
| SQL Warehouses | Not supported |

Using a default credential is not recommended because
it reduces application portability and creates implicit
dependencies on compute configuration.

Prefer explicitly naming the credential in code.

## 5. Instance Profiles (Legacy Model)

An Instance Profile associates an AWS IAM role with
the EC2 instances of a Classic Compute cluster.

### Architecture

    Databricks Classic Cluster
        |
        v
    EC2 Instance Profile
        |
        v
    AWS IAM Role
        |
        v
    AWS Services

The Instance Profile is:

- Registered at the workspace level;
- Attached to individual clusters;
- Associated with the underlying EC2 instances;
- Available through the EC2 credential provider chain.

### Why Instance Profiles Still Exist

Instance Profiles may still be required for:

- Legacy applications developed before Unity Catalog;
- Existing initialization scripts;
- Applications that read EC2 instance metadata;
- Tools that only support the EC2 credential chain.

### Limitations

- Cluster-wide AWS identity;
- All users on the cluster share the same IAM role;
- No Unity Catalog privilege enforcement;
- No per-user credential governance;
- Limited user-level auditability;
- Larger security blast radius;
- Classic Compute only.

Instance Profiles should be treated as documented
legacy exceptions rather than the default access model.

## 6. Service Credentials vs. Instance Profiles

| Feature | Service Credential | Instance Profile |
|---|---|---|
| Governance | Unity Catalog | Cluster-level |
| Identity scope | Per principal | Cluster-wide |
| IAM-based authentication | Yes | Yes |
| Temporary AWS credentials | Yes | Yes |
| Unity Catalog grants | Supported | Not supported |
| Per-user auditing | Supported | Not supported |
| Serverless compatibility | Supported | Not supported |
| Classic Compute compatibility | Supported | Supported |
| Security blast radius | Smaller | Larger |
| Recommended for new workloads | Yes | No |
| Primary use case | Governed AWS service access | Legacy compatibility |

Service Credentials provide a more granular and
governed security model than Instance Profiles.

## 7. Storage Credentials vs. Service Credentials

Both credential types wrap AWS IAM roles and use
the same trust mechanics.

However, they serve different purposes.

| Feature | Storage Credential | Service Credential |
|---|---|---|
| Primary purpose | Cloud storage access | Non-storage AWS API access |
| Main AWS services | S3 and supporting services | Glue, Bedrock, DynamoDB, SQS, etc. |
| Governance | Unity Catalog | Unity Catalog |
| IAM role | Required | Required |
| UC master role | Required | Required |
| External ID | Returned at creation | Returned at creation |
| Self-assumption | Required | Required |
| Consumption | External Locations and Volumes | Application code and SDKs |
| User-facing authorization | Storage and data privileges | `ACCESS` privilege |

### Decision Rule

- Storage Credential: access data stored in S3.
- Service Credential: call non-storage AWS APIs.
- Unity Catalog Secret: retrieve passwords and API keys.
- Instance Profile: support legacy EC2-dependent tools.

## 8. Unity Catalog Secrets

Unity Catalog Secrets provide governed management
of sensitive application credentials.

According to the course material:

- Unity Catalog Secrets reached GA in August 2026.
- Unity Catalog External Secrets entered Beta in September 2026.

### Unity Catalog Secrets

Secrets are organized using the Unity Catalog namespace:

    catalog.schema.secret

Common use cases:

- API keys;
- Database passwords;
- Application credentials;
- Authentication tokens.

### Unity Catalog External Secrets

External Secrets allow sensitive values to remain
in an external secrets management service.

For AWS environments:

    Unity Catalog
        |
        v
    Schema backed by External Secrets
        |
        v
    Service Credential
        |
        v
    AWS Secrets Manager

This approach is appropriate when organizational
requirements mandate that secrets remain in
AWS Secrets Manager.

### Secret Management Comparison

| Solution | Recommended Use |
|---|---|
| Unity Catalog Secrets | Governed application secrets |
| UC External Secrets | Secrets that must remain in AWS Secrets Manager |
| Workspace Secret Scopes | Requirements not yet covered by UC Secrets |
| Instance Profiles | Legacy compatibility only |

## 9. Migration from Instance Profiles

Migrating away from Instance Profiles requires
identifying existing dependencies and replacing
them with governed alternatives.

### Step 1 - Inventory

Identify:

- Registered Instance Profiles;
- Clusters using Instance Profiles;
- IAM roles associated with each profile;
- Workloads accessing S3 paths;
- AWS SDK calls;
- Initialization scripts;
- Secret retrieval mechanisms.

### Step 2 - Classify

Classify each dependency into one of the following categories:

| Category | Example |
|---|---|
| Storage | Reading and writing S3 data |
| Service | Calling Glue, Bedrock, or DynamoDB |
| Secret | Retrieving passwords or API keys |
| Legacy | Reading EC2 instance metadata |

### Step 3 - Replace

Replace each dependency with the appropriate
Unity Catalog mechanism.

| Existing Dependency | Replacement |
|---|---|
| Direct S3 access | Storage Credential + External Location |
| Shared S3 files | Unity Catalog Volume |
| AWS service API calls | Service Credential |
| API keys and passwords | Unity Catalog Secrets |
| AWS Secrets Manager dependencies | UC External Secrets + Service Credential |
| EC2 metadata-dependent tools | Documented Instance Profile exception |

### Step 4 - Remove

After replacing the dependencies:

- Detach the Instance Profile from the cluster.
- Monitor audit logs.
- Identify remaining legacy dependencies.
- Validate workload execution.
- Remove the Instance Profile registration when
  no remaining workloads require it.

### Migration Flow

    Inventory Instance Profiles
        |
        v
    Identify Workload Dependencies
        |
        v
    Classify Dependencies
        |
        |-- Storage
        |       Storage Credential + External Location
        |
        |-- Service
        |       Service Credential
        |
        |-- Secret
        |       Unity Catalog Secrets / External Secrets
        |
        |-- Legacy
                Documented Instance Profile Exception
        |
        v
    Validate Workloads
        |
        v
    Detach Instance Profile
        |
        v
    Monitor Audit Logs
        |
        v
    Remove Registration

## 10. Credential Selection Framework

| Requirement | Recommended Solution |
|---|---|
| Read or write S3 data | Storage Credential + External Location |
| Access non-tabular files | Unity Catalog Volume |
| Call AWS Glue APIs | Service Credential |
| Call Amazon Bedrock APIs | Service Credential |
| Access Amazon DynamoDB | Service Credential |
| Interact with Amazon SQS | Service Credential |
| Retrieve an API key | Unity Catalog Secret |
| Retrieve a database password | Unity Catalog Secret |
| Keep secrets in AWS Secrets Manager | UC External Secrets |
| Support EC2 metadata-dependent tools | Instance Profile |

The credential type should be selected according
to the resource being accessed rather than the
compute infrastructure executing the workload.

## 11. Security and Architecture Best Practices

- Prefer Service Credentials over Instance Profiles.
- Use Storage Credentials for S3 data access.
- Use Service Credentials for non-storage AWS APIs.
- Use Unity Catalog Secrets for sensitive values.
- Apply least-privilege IAM permissions.
- Grant `ACCESS` only to authorized principals.
- Scope IAM roles to specific service purposes.
- Configure self-assuming IAM roles.
- Use the External ID returned during credential creation.
- Explicitly reference Service Credentials in code.
- Avoid default credential configurations when possible.
- Avoid permanent AWS access keys.
- Monitor credential usage through system tables.
- Document remaining Instance Profile exceptions.
- Validate workloads before removing legacy credentials.

## 12. Key Takeaways

- Service Credentials reached GA on AWS in February 2025.
- Full support requires Databricks Runtime 16.2 or later.
- Service Credentials provide governed access to
  non-storage AWS services.
- Unity Catalog grants `ACCESS` per principal.
- Service Credentials use temporary AWS credentials.
- Their IAM trust mechanics are the same as Storage Credentials.
- The IAM role must trust the UC master role and itself.
- The External ID must come from the creation response.
- Instance Profiles provide a cluster-wide AWS identity.
- Instance Profiles lack per-user Unity Catalog governance.
- Instance Profiles are supported only on Classic Compute.
- Explicit credential references improve code portability.
- Default Service Credentials are not supported on
  Serverless Compute or SQL Warehouses.
- Unity Catalog Secrets reached GA in August 2026.
- UC External Secrets entered Beta in September 2026.
- Migration follows four stages:
  Inventory > Classify > Replace > Remove.
- Storage Credentials are for data.
- Service Credentials are for AWS APIs.
- Unity Catalog Secrets are for sensitive values.
- Instance Profiles should remain only as legacy exceptions.

## 13. Important Terminology

| Acronym | Meaning |
|---|---|
| UC | Unity Catalog |
| IAM | Identity and Access Management |
| STS | Security Token Service |
| ARN | Amazon Resource Name |
| DBR | Databricks Runtime |
| EC2 | Elastic Compute Cloud |
| SDK | Software Development Kit |
| API | Application Programming Interface |
| SQS | Simple Queue Service |
| S3 | Simple Storage Service |
| GA | General Availability |