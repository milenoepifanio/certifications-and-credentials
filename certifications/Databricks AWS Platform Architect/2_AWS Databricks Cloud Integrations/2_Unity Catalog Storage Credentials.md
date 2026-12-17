# 2.2 - Unity Catalog Storage Credentials

## 1. Unity Catalog Storage Credentials

Unity Catalog (UC) uses storage credentials to access
data stored in AWS S3.

A storage credential represents an IAM role that allows
Unity Catalog to authenticate and access cloud storage
without permanent AWS access keys.

The IAM role must trust:

- The Databricks Unity Catalog master role;
- Its own IAM role ARN (self-assumption).

Storage credentials separate cloud authentication from
user-facing data access permissions.

## 2. Storage Credential Trust Chain

Unity Catalog uses a dedicated Databricks-operated IAM
master role to assume customer storage roles.

### Authentication Flow

    Unity Catalog (Control Plane)
        |
        v
    Databricks UC Master Role
        |
        | AssumeRole + External ID
        v
    Customer UC Storage IAM Role
        |
        | Self-Assumption
        v
    Customer UC Storage IAM Role
        |
        v
    AWS S3 Bucket

### Databricks UC Master Role

The commercial AWS Unity Catalog master role ARN is:

    arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL

This principal is different from the principal used
by the workspace cross-account IAM role.

### IAM Role Comparison

| Feature | Workspace Cross-Account Role | UC Storage Role |
|---|---|---|
| Purpose | Infrastructure management | Data storage access |
| Trusted principal | Databricks AWS account | UC Master Role |
| External ID | Databricks account ID | Value returned during credential creation |
| Self-assumption | Not required | Required |
| Main resources | EC2, VPC, EBS | S3, KMS, SNS, SQS |

## 3. External ID

The External ID must be obtained from the storage
credential creation response.

Unlike the workspace cross-account IAM role, the
External ID is not always the Databricks account ID.

### External ID Generation

| Credential Creator | External ID |
|---|---|
| Account admin who is not a workspace admin | Databricks account ID |
| Other authorized creators | Databricks-generated External ID |

### Best Practices

- Always use the External ID returned by Databricks.
- Never assume the External ID value.
- Use one IAM role per storage credential.
- Avoid maintaining multiple External IDs within
  the same trust policy.

The External ID provides protection against the
Confused Deputy problem.

## 4. Self-Assuming IAM Roles

Unity Catalog storage roles must be able to assume
themselves.

Self-assumption requires two policy components:

- Trust Policy: trusts the role's own ARN.
- Permissions Policy: allows `sts:AssumeRole`
  on the role's own ARN.

### Important Dates

- June 30, 2023: AWS changed IAM role-chaining behavior.
- January 20, 2025: Databricks began blocking
  non-self-assuming storage credentials.

### Trust Policy Requirements

The trust policy must include:

- Databricks Unity Catalog master role;
- Customer storage role's own ARN;
- Correct External ID;
- `sts:AssumeRole` action.

Missing self-assumption configuration causes
storage credential validation failures.

## 5. Storage Credential Bootstrap Sequence

Creating a Unity Catalog storage credential requires
a two-pass IAM configuration process.

The final trust policy cannot reference the role itself
until the IAM role has been created.

### Step 1 - Create the IAM Role

Create an IAM role with:

- Databricks UC master role as trusted principal;
- Placeholder External ID (`0000`);
- Required storage permissions.

### Step 2 - Create the Storage Credential

In Databricks:

- Register the IAM role ARN;
- Create the storage credential;
- Retrieve the actual External ID.

### Step 3 - Update the Trust Policy

Update the AWS IAM role:

- Replace the placeholder External ID;
- Add the role's own ARN as a trusted principal;
- Ensure self-assumption permissions are configured.

### Step 4 - Validate the Storage Credential

Run the Databricks validation process.

Validation performs storage permission probes,
including read, write, and list operations.

### Bootstrap Flow

    Create IAM Role
        |
        v
    Configure Placeholder External ID (0000)
        |
        v
    Create Databricks Storage Credential
        |
        v
    Retrieve Actual External ID
        |
        v
    Update IAM Trust Policy
        |
        v
    Add Self-Assumption
        |
        v
    Validate Storage Credential

### Common Configuration Failures

| Failure | Cause | Resolution |
|---|---|---|
| External ID mismatch | Placeholder External ID remains configured | Use the actual External ID |
| Self-assumption failure | Role does not trust its own ARN | Add the role ARN to the trust policy |
| S3 access denied | Missing S3 permissions | Review IAM and bucket policies |
| KMS access denied | Missing KMS permissions or key authorization | Review IAM and KMS key policies |

## 6. Storage Role Permissions Policy

The storage role permissions policy should follow
the principle of least privilege.

Permissions should be scoped to the required:

- S3 buckets;
- S3 prefixes;
- KMS keys;
- SNS topics;
- SQS queues;
- IAM role ARN.

### S3 Core Permissions

| IAM Action | Purpose |
|---|---|
| `s3:GetObject` | Read objects |
| `s3:PutObject` | Write objects |
| `s3:DeleteObject` | Delete objects |
| `s3:ListBucket` | List bucket contents |
| `s3:GetBucketLocation` | Retrieve bucket region |

Scope bucket-level actions to the bucket ARN and
object-level actions to the required object prefixes.

Example resources:

    arn:aws:s3:::alpine-analytics-lake
    arn:aws:s3:::alpine-analytics-lake/*

Avoid granting unrestricted access to all S3 buckets.

## 7. AWS KMS Permissions

Additional permissions are required when S3 buckets
use Server-Side Encryption with AWS KMS (SSE-KMS).

### Standard KMS Permissions

| IAM Action | Purpose |
|---|---|
| `kms:Decrypt` | Read encrypted data |
| `kms:Encrypt` | Encrypt data |
| `kms:GenerateDataKey*` | Generate data encryption keys |

The Databricks policy template includes all three
permission categories.

For stricter least-privilege configurations, direct
`kms:Encrypt` permission may be omitted because
SSE-KMS writes use `kms:GenerateDataKey`.

### KMS Key Policy

IAM permissions alone may not be sufficient.

The KMS key policy must also authorize the storage role,
either directly or through delegated IAM permissions.

Both authorization layers must be considered:

- IAM role permissions policy;
- KMS key policy.

## 8. Managed File Events

Unity Catalog supports managed file events through
AWS SNS and SQS.

### AWS Services

| Service | Purpose |
|---|---|
| Amazon S3 | Generates object-related events |
| Amazon SNS | Publishes event notifications |
| Amazon SQS | Queues event notifications |

### Supported Use Cases

- Databricks Auto Loader;
- Incremental file ingestion;
- File-arrival job triggers;
- Event-driven data pipelines.

Managed file events reduce the need to configure
notification infrastructure separately for each pipeline.

The storage role requires appropriate SNS and SQS
permissions when managed file events are enabled.

## 9. STS Self-Assumption Permissions

The permissions policy must include:

    sts:AssumeRole

Scoped to the storage role's own ARN.

Example:

    arn:aws:iam::<aws-account-id>:role/<storage-role-name>

Self-assumption consists of two complementary components:

| Policy | Requirement |
|---|---|
| Trust Policy | Trust the role's own ARN |
| Permissions Policy | Allow `sts:AssumeRole` on its own ARN |

Databricks validation checks the trust relationship.

Follow the Databricks policy template to configure
both components correctly.

## 10. External Locations

An External Location is a Unity Catalog securable
object that associates a storage credential with
a specific cloud storage path.

    External Location = Storage Credential + S3 Path

A storage credential alone does not grant users
access to the underlying data.

External Locations provide the user-facing governance
layer for accessing cloud storage.

### Example Architecture

    AWS IAM Storage Role
        |
        v
    Unity Catalog Storage Credential
        |
        v
    Unity Catalog External Location
        |
        v
    s3://alpine-analytics-lake/
        |
        |-- bronze/
        |-- silver/
        |-- gold/

### Common External Location Privileges

| Privilege | Purpose |
|---|---|
| `READ FILES` | Read files from the location |
| `WRITE FILES` | Write files to the location |
| `CREATE EXTERNAL TABLE` | Create external tables |
| `CREATE EXTERNAL VOLUME` | Create external volumes |
| `CREATE MANAGED STORAGE` | Configure managed storage locations |

External Location privileges should be granted according
to user, group, and service principal requirements.

## 11. External Location Overlap Rules

External Locations cannot overlap each other.

An External Location cannot be created inside the
path of another External Location.

### Invalid Configuration

    External Location A:
        s3://alpine-analytics-lake/

    External Location B:
        s3://alpine-analytics-lake/bronze/

The second location overlaps the first location.

### Valid Configuration

    External Location A:
        s3://alpine-analytics-lake/bronze/

    External Location B:
        s3://alpine-analytics-lake/silver/

    External Location C:
        s3://alpine-analytics-lake/gold/

These locations use independent, non-overlapping paths.

### Design Best Practices

- Define External Locations at bucket or top-prefix level.
- Avoid overlapping storage paths.
- Use catalogs, schemas, and volumes to subdivide storage.
- Separate business domains when appropriate.
- Scope IAM permissions to the required storage paths.

## 12. Storage Credential vs. External Location

| Feature | Storage Credential | External Location |
|---|---|---|
| Purpose | Cloud authentication | Governed storage access |
| AWS dependency | IAM role | S3 path and IAM-backed credential |
| Contains IAM role ARN | Yes | References storage credential |
| Defines S3 path | No | Yes |
| Carries path-level user privileges | No | Yes |
| Supports validation | Yes | Yes |
| Primary responsibility | Authentication | Authorization and storage governance |

### Relationship

    IAM Role
        |
        v
    Storage Credential
        |
        v
    External Location
        |
        v
    Catalogs / Schemas / Tables / Volumes

The IAM role defines cloud-level permissions, while
Unity Catalog controls how authorized users and
workloads access the governed storage.

## 13. Validation and Troubleshooting

Both Storage Credentials and External Locations
provide validation functionality through:

- Databricks UI;
- Databricks API.

Validation performs permission probes and identifies
missing operations.

### Troubleshooting Checklist

1. Verify the Databricks UC master role ARN.
2. Verify the External ID returned by Databricks.
3. Verify that the IAM role trusts itself.
4. Verify `sts:AssumeRole` permissions.
5. Verify S3 bucket and object permissions.
6. Verify S3 bucket policies.
7. Verify KMS permissions and key policies.
8. Verify SNS/SQS permissions when using file events.
9. Verify that External Locations do not overlap.
10. Run Databricks validation again.

Validation should be performed after every relevant
trust policy, permissions policy, or bucket policy change.

## 14. Security and Architecture Best Practices

- Use one IAM role per storage credential.
- Use the External ID returned by Databricks.
- Configure self-assuming IAM roles.
- Apply least-privilege IAM permissions.
- Scope S3 permissions to specific buckets and prefixes.
- Configure KMS permissions for SSE-KMS storage.
- Ensure KMS key policies authorize the storage role.
- Enable managed file events when appropriate.
- Use External Locations for governed storage access.
- Avoid overlapping External Locations.
- Grant Unity Catalog privileges to appropriate principals.
- Validate credentials and locations after configuration changes.
- Avoid permanent AWS access keys.
- Keep infrastructure IAM roles separate from storage IAM roles.

## 15. Key Takeaways

- Unity Catalog accesses S3 through IAM-backed storage credentials.
- The UC master role differs from the workspace
  cross-account IAM principal.
- The External ID must come from the credential creation response.
- The External ID is not always the Databricks account ID.
- Storage IAM roles must be self-assuming.
- Non-self-assuming credentials have been blocked
  since January 20, 2025.
- Credential creation requires a two-pass bootstrap process.
- The initial placeholder External ID is `0000`.
- Update the trust policy with the actual External ID
  and the role's own ARN.
- Scope S3 permissions to specific buckets and prefixes.
- SSE-KMS requires appropriate KMS permissions
  and key policy authorization.
- SNS and SQS support managed file events.
- External Locations associate storage credentials with S3 paths.
- External Locations carry user-facing storage privileges.
- External Locations cannot overlap.
- Storage credentials and External Locations support validation.
- Validation is the primary troubleshooting mechanism
  for storage access configuration failures.

## 16. Important Terminology

| Acronym | Meaning |
|---|---|
| UC | Unity Catalog |
| IAM | Identity and Access Management |
| STS | Security Token Service |
| ARN | Amazon Resource Name |
| S3 | Simple Storage Service |
| KMS | Key Management Service |
| SSE-KMS | Server-Side Encryption with AWS KMS |
| SNS | Simple Notification Service |
| SQS | Simple Queue Service |
| API | Application Programming Interface |