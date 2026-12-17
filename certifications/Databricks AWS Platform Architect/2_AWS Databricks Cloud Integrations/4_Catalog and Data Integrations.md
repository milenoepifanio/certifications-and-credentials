# 2.4 - Catalog and Data Integrations

## 1. Catalog and Data Integration Architecture

Existing AWS data platforms may contain multiple
metadata and storage management systems.

Common components include:

- AWS Glue Data Catalog;
- Legacy Hive Metastores (HMS);
- External Hive Metastores;
- S3 data lake buckets;
- Custom IAM and bucket policies.

Unity Catalog provides mechanisms to integrate these
existing resources into a centralized governance model
without requiring immediate data migration.

The main integration mechanisms are:

- Hive Metastore Federation;
- AWS Glue Federation;
- S3 bucket access restrictions;
- Delta Sharing;
- Databricks Marketplace.

## 2. Hive Metastore Federation

Metastore Federation allows Unity Catalog to expose
an existing metastore as a Foreign Catalog.

A Foreign Catalog provides access to external metadata
and tables through the Unity Catalog governance model.

### Main Benefits

- Centralized data governance;
- Reduced migration complexity;
- Consistent access control;
- Access to existing tables without immediate migration;
- Gradual adoption of Unity Catalog;
- Reduced disruption to existing workloads.

### Federation Architecture

    Unity Catalog
        |
        |-- Native Catalogs
        |
        |-- Foreign Catalogs
                |
                |-- Internal Hive Metastore
                |-- External Hive Metastore
                |-- AWS Glue Data Catalog

Foreign Catalogs allow existing data assets to be
accessed through Unity Catalog.

## 3. Internal Hive Metastore Federation

The Internal Hive Metastore is the legacy metastore
built into a Databricks workspace.

### Main Characteristics

- Workspace-local legacy metastore;
- Supports read and write operations through federation;
- Existing tables remain in their original storage;
- Provides a bridge for in-place migration;
- Enables Unity Catalog governance over legacy tables.

Read and write operations are supported because
the workspace already owns the underlying metastore.

### Migration Strategy

    Legacy Hive Metastore
        |
        v
    Foreign Catalog
        |
        v
    Unity Catalog Governance
        |
        v
    Gradual Migration to Native UC Tables

Internal HMS federation is particularly useful when
migrating existing Databricks workloads to Unity Catalog.

## 4. External Hive Metastore Federation

External Hive Metastores are independently hosted
metadata management systems.

Supported database backends include:

- MySQL;
- PostgreSQL;
- SQL Server.

Compatibility depends on the supported Hive Metastore
versions and database configurations.

### Main Characteristics

- Externally managed metadata;
- Exposed through a Foreign Catalog;
- Read-only access through federation;
- Governed through Unity Catalog;
- No immediate table migration required.

Unlike Internal Hive Metastore Federation, external
sources are federated as read-only catalogs.

## 5. AWS Glue Data Catalog Federation

AWS Glue Data Catalog provides centralized metadata
management for AWS data platforms.

Unity Catalog can federate Glue metadata through
a Foreign Catalog.

### Authentication Architecture

    Unity Catalog
        |
        v
    Foreign Catalog
        |
        v
    Connection
        |
        v
    Service Credential
        |
        v
    AWS IAM Role
        |
        v
    AWS Glue Data Catalog

### Main Characteristics

- Read-only access through the Foreign Catalog;
- Uses a Service Credential for Glue API authentication;
- Integrates existing AWS metadata with Unity Catalog;
- Avoids immediate migration of existing Glue tables;
- Provides centralized governance.

### Credential Requirements

AWS Glue federation requires:

- Unity Catalog Service Credential;
- IAM role with appropriate Glue API permissions;
- Connection configuration;
- Foreign Catalog configuration;
- Appropriate access to the underlying data storage.

The Service Credential authenticates Glue API calls,
while storage access requires its own authorization.

## 6. Federation Comparison

| Feature | Internal HMS | External HMS | AWS Glue |
|---|---|---|---|
| Foreign Catalog | Yes | Yes | Yes |
| Read access | Yes | Yes | Yes |
| Write access | Yes | No | No |
| Metadata source | Workspace HMS | External HMS | Glue Data Catalog |
| Service Credential for Glue API | Not applicable | Not applicable | Required |
| Immediate data migration | Not required | Not required | Not required |
| Primary use case | In-place migration | External metadata integration | AWS metadata integration |

### Important Rule

- Internal Hive Metastore: read and write.
- External Hive Metastore: read-only.
- AWS Glue Data Catalog: read-only.

## 7. Disabling Legacy Hive Metastore Access

Federation alone does not guarantee complete governance.

If direct access to the legacy Hive Metastore remains
enabled, workloads may bypass Unity Catalog permissions
by directly accessing:

    hive_metastore

### Governance Bypass

    User / Cluster
        |
        |-- Foreign Catalog
        |       |
        |       Unity Catalog Governance
        |
        |-- hive_metastore
                |
                Direct Legacy Access
                Governance Bypass

### Recommended Migration Procedure

1. Configure Hive Metastore Federation.
2. Create the Foreign Catalog.
3. Configure Unity Catalog privileges.
4. Migrate workload references to the Foreign Catalog.
5. Validate workload execution.
6. Disable direct legacy HMS access.
7. Wait for configuration propagation.
8. Restart affected clusters.

Legacy HMS access must be disabled at the workspace level.

The exact workspace administration setting may vary
according to the Databricks workspace version.

## 8. Locking S3 Data Lake Buckets to Unity Catalog

Unity Catalog governance can be bypassed if users
or workloads retain direct access to S3 buckets.

The recommended target architecture restricts direct
lake bucket access to authorized Unity Catalog IAM roles.

### Target Architecture

    Users / Groups / Service Principals
        |
        v
    Unity Catalog
        |
        v
    Storage Credential
        |
        v
    Authorized UC IAM Role
        |
        v
    S3 Data Lake Bucket

### Access Restrictions

Remove unnecessary direct storage access from:

- Individual IAM users;
- Legacy Instance Profiles;
- Unauthorized application roles;
- Other non-governed AWS principals.

Use S3 bucket policies to deny access from unauthorized
principals while allowing approved Unity Catalog roles.

### Benefits

- Prevents direct storage governance bypass;
- Centralizes authorization through Unity Catalog;
- Improves data access auditing;
- Reduces unauthorized data exposure;
- Enforces consistent access control.

## 9. Break-Glass Access

A Break-Glass role is an emergency administrative
identity used when normal access mechanisms fail.

When implementing restrictive S3 bucket policies,
retain an authorized Break-Glass administrator role
as an exception.

### Main Use Cases

- Emergency recovery;
- Incorrect bucket policy remediation;
- Unity Catalog credential failures;
- Disaster Recovery;
- Administrative troubleshooting.

### Important Warning

A deny-all bucket policy without appropriate exceptions
can lock administrators out of the data lake.

Break-Glass access should be:

- Highly restricted;
- Audited;
- Used only during exceptional situations;
- Regularly reviewed and tested.

## 10. SSE-KMS and Key Policies

S3 buckets encrypted using Server-Side Encryption
with AWS KMS require additional authorization.

The Unity Catalog storage IAM role must have the
appropriate KMS permissions.

### Required KMS Operations

| Permission | Purpose |
|---|---|
| `kms:Decrypt` | Read encrypted data |
| `kms:GenerateDataKey*` | Generate data encryption keys |

### Authorization Layers

    Unity Catalog Storage Role
        |
        |-- IAM Permissions Policy
        |
        |-- S3 Bucket Policy
        |
        |-- KMS Key Policy
        |
        v
    SSE-KMS Encrypted S3 Data

IAM permissions alone are not sufficient when the
KMS key policy does not authorize the role or delegate
the required authorization to IAM.

Both IAM and KMS key policies must be considered.

### Common Failure

A storage role may have valid S3 permissions but
still receive an access denied error because the
KMS key policy does not authorize encryption-related
operations.

## 11. Cross-Account S3 Bucket Access

Unity Catalog storage roles and S3 buckets may
reside in different AWS accounts.

### Example Architecture

    AWS Account A
        |
        Unity Catalog Storage IAM Role
        |
        | Cross-Account Access
        v
    AWS Account B
        |
        S3 Data Lake Bucket
        |
        KMS Key (if applicable)

### Configuration Requirements

The IAM role must have:

- Appropriate S3 permissions;
- Access to the required bucket and prefixes;
- KMS permissions when encryption requires them.

The destination S3 bucket policy must:

- Explicitly authorize the Unity Catalog IAM role ARN;
- Permit the required storage operations;
- Preserve applicable security restrictions.

If SSE-KMS is enabled, the KMS key policy must
also authorize the cross-account storage role.

### Authorization Summary

| Resource | Required Configuration |
|---|---|
| IAM Role | Allow required S3 and KMS operations |
| S3 Bucket Policy | Authorize the cross-account IAM role |
| KMS Key Policy | Authorize encryption-related operations |
| Unity Catalog | Configure credentials, locations, and privileges |

Cross-account access requires coordinated authorization
across both AWS accounts.

## 12. Delta Sharing

Delta Sharing is an open protocol for securely sharing
data across organizations and platforms.

It allows Unity Catalog tables to be shared with
external recipients without requiring them to use
the same Databricks environment.

### Main Characteristics

- Open data sharing protocol;
- Cross-platform interoperability;
- Governed through Unity Catalog;
- Supports external data consumers;
- Uses Databricks-brokered temporary access credentials;
- Avoids permanent AWS credentials for recipients.

### Sharing Architecture

    Unity Catalog
        |
        v
    Share
        |
        v
    Databricks-Brokered Access
        |
        v
    External Recipient

### Administrative Responsibilities

- Enable Delta Sharing on the metastore.
- Configure shares.
- Configure recipients.
- Grant appropriate privileges.
- Govern and audit sharing activity.

On AWS, shared data is accessed from S3 through
Databricks-brokered temporary credentials.

Individual S3 bucket policy changes are not required
for each recipient.

## 13. Databricks Marketplace

Databricks Marketplace provides a platform for publishing
and discovering data products.

It uses Delta Sharing as its underlying data
sharing mechanism.

### Main Use Cases

- Publishing governed datasets;
- Distributing data products;
- Sharing data across organizations;
- Discovering external datasets;
- Integrating third-party data products.

### Delta Sharing vs. Marketplace

| Feature | Delta Sharing | Databricks Marketplace |
|---|---|---|
| Primary purpose | Secure data sharing | Data product discovery and distribution |
| Governance | Unity Catalog | Unity Catalog |
| Underlying protocol | Delta Sharing | Delta Sharing |
| External recipients | Supported | Supported |
| Individual bucket policy changes | Not required | Not required |

Delta Sharing provides the technical sharing mechanism,
while Marketplace provides the distribution and
discovery layer.

## 14. Integration Decision Framework

| Requirement | Recommended Solution |
|---|---|
| Govern legacy workspace tables | Internal HMS Federation |
| Query a self-hosted Hive Metastore | External HMS Federation |
| Query AWS Glue Data Catalog tables | Glue Federation |
| Authenticate Glue API calls | Service Credential |
| Govern S3 storage access | Storage Credential + External Location |
| Prevent direct S3 access | Restrictive S3 Bucket Policy |
| Access encrypted S3 data | IAM + KMS Key Policy |
| Access a bucket in another AWS account | Cross-Account IAM and Bucket Policy |
| Maintain emergency administrative access | Break-Glass Role |
| Share data with external recipients | Delta Sharing |
| Publish and discover data products | Databricks Marketplace |

## 15. Security and Architecture Best Practices

- Use Federation to integrate existing metadata systems.
- Prefer Unity Catalog for centralized data governance.
- Use Service Credentials for AWS Glue API access.
- Migrate legacy workloads gradually to governed catalogs.
- Disable direct legacy HMS access after migration.
- Restart clusters after relevant workspace configuration changes.
- Restrict S3 bucket access to authorized UC roles.
- Remove unnecessary legacy Instance Profiles.
- Prevent direct IAM access that bypasses Unity Catalog.
- Maintain a restricted Break-Glass administrator role.
- Validate KMS key policies for encrypted storage.
- Explicitly authorize cross-account storage roles.
- Use Delta Sharing for governed external data distribution.
- Avoid unnecessary recipient-specific S3 bucket policies.

## 16. Key Takeaways

- Federation exposes existing metastores as Foreign Catalogs.
- Foreign Catalogs do not require immediate data migration.
- Internal Hive Metastore Federation supports read and write.
- External Hive Metastore Federation is read-only.
- AWS Glue Federation is read-only.
- Glue Federation uses a Service Credential for API access.
- Direct legacy HMS access can bypass Unity Catalog governance.
- Disable legacy HMS access after migrating workloads.
- Restart clusters after the configuration change propagates.
- S3 data lake buckets should restrict access to authorized
  Unity Catalog storage roles.
- Remove direct user and legacy Instance Profile access.
- Always maintain a restricted Break-Glass role.
- SSE-KMS requires appropriate KMS permissions and
  key policy authorization.
- Cross-account buckets must explicitly authorize the
  Unity Catalog storage role ARN.
- Delta Sharing enables governed cross-platform data sharing.
- Databricks Marketplace uses Delta Sharing as its
  underlying distribution mechanism.
- Individual recipients do not require separate
  S3 bucket policy changes.
- Effective governance requires both Unity Catalog
  authorization and AWS infrastructure restrictions.

## 17. Important Terminology

| Acronym | Meaning |
|---|---|
| UC | Unity Catalog |
| HMS | Hive Metastore |
| IAM | Identity and Access Management |
| ARN | Amazon Resource Name |
| S3 | Simple Storage Service |
| KMS | Key Management Service |
| SSE-KMS | Server-Side Encryption with AWS KMS |
| API | Application Programming Interface |

## 18. Core Concepts to Remember

    Federation = Integrate existing metadata

    Foreign Catalog = Govern federated metadata through UC

    Storage Credential = Authenticate storage access

    Service Credential = Authenticate non-storage AWS APIs

    External Location = Govern cloud storage paths

    Bucket Policy = Prevent direct storage governance bypass

    KMS Key Policy = Authorize encrypted data access

    Break-Glass Role = Emergency administrative access

    Delta Sharing = Governed external data sharing

    Marketplace = Data product discovery and distribution