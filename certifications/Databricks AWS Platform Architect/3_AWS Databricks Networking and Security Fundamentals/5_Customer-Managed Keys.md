# 3.5 - Customer-Managed Keys

## 1. Customer-Managed Keys Overview

By default, Databricks manages the encryption keys
used to protect workspace data and platform resources.

Customer-Managed Keys (CMKs) allow organizations
to use their own AWS Key Management Service (KMS)
keys for supported Databricks encryption operations.

The encryption keys remain within the customer's
AWS account, while Databricks receives permission
to use them through KMS key policies.

### Main Benefits

- Greater control over encryption keys;
- Customer-controlled key lifecycle;
- Customer-controlled key rotation;
- Ability to revoke encryption key access;
- Improved security governance;
- Support for regulatory compliance;
- Separation of encryption responsibilities;
- Independent auditing of key usage.

Customer-managed encryption is particularly relevant
for regulated and security-sensitive environments.

## 2. Databricks-Managed vs. Customer-Managed Keys

| Feature | Databricks-Managed Keys | Customer-Managed Keys |
|---|---|---|
| Key ownership | Databricks | Customer |
| Key administration | Databricks | Customer |
| Rotation management | Databricks | Customer-controlled |
| Revocation control | Databricks | Customer |
| AWS KMS administration | Not required from customer | Required |
| Operational complexity | Lower | Higher |
| Customer key policy control | No | Yes |
| Compliance flexibility | Standard | Greater |
| Additional KMS costs | Not directly managed by customer | Applicable |

### Core Distinction

    Databricks-Managed Keys
        = Databricks controls the encryption keys

    Customer-Managed Keys
        = Customer controls the encryption keys

CMK provides additional control over encryption,
but also introduces additional operational
responsibilities and risks.

## 3. CMK Prerequisites

According to the course material, workspace-level
Customer-Managed Keys require:

- Databricks Enterprise Tier;
- An AWS KMS key;
- An appropriate KMS key policy;
- A registered Databricks key configuration;
- Association with the target workspace.

### Key Configuration Components

- AWS KMS Key ARN;
- AWS KMS Key Alias;
- Encryption use case;
- Required Databricks permissions.

Key configurations are account-level objects
registered through:

- Databricks Account API;
- Databricks Account Console;
- Supported infrastructure automation tools.

## 4. Two Key Configuration Types

Databricks provides two primary workspace-level
Customer-Managed Key configuration types:

- Managed Services Key;
- Workspace Storage Key.

Each configuration protects a different category
of workspace data.

### Encryption Architecture

    Customer AWS Account
        |
        AWS KMS
        |
        |-- Managed Services Key
        |       |
        |       Databricks Control Plane
        |
        |-- Workspace Storage Key
                |
                Workspace Storage Bucket
                Classic Compute EBS Volumes

The same KMS key may be used for both purposes,
or separate keys may be configured.

## 5. Managed Services Key

The Managed Services Key protects supported
Databricks-managed workspace data.

It primarily covers data associated with the
Databricks control plane.

### Protected Resources

- Notebooks;
- Notebook revisions;
- Workspace secrets;
- SQL queries;
- SQL query history;
- Dashboards;
- Genie assets;
- Git credentials;
- Default storage in Serverless workspaces.

### Architecture

    Customer AWS Account
        |
        AWS KMS Key
        |
        KMS Key Policy
        |
        v
    Databricks Managed Services
        |
        |-- Notebooks
        |-- Secrets
        |-- SQL Queries
        |-- Dashboards
        |-- Genie Assets
        |-- Git Credentials
        |-- Serverless Default Storage

The customer retains ownership of the KMS key,
while Databricks uses the key for supported
encryption and decryption operations.

### Important Distinction

Managed Services encryption does not automatically
cover every S3 bucket, Unity Catalog storage
location, or customer-managed AWS resource.

Those resources may require their own
encryption configurations.

## 6. Workspace Storage Key

The Workspace Storage Key protects supported
workspace storage resources associated with
Classic workspace deployments.

### Protected Resources

- Workspace root S3 bucket;
- Workspace storage bucket;
- Optionally, Classic Compute EBS volumes.

### Architecture

    Customer AWS Account
        |
        AWS KMS Key
        |
        |-- Workspace Root S3 Bucket
        |
        |-- Classic Compute EBS Volumes
                Optional Encryption Configuration

### Workspace Root Bucket

The workspace root bucket may contain supported
workspace-related storage data, depending on
the workspace configuration.

### EBS Volume Encryption

The Workspace Storage Key can optionally be used
to encrypt EBS volumes associated with Classic
Compute resources.

EBS encryption requires additional KMS permissions
and grant-related configuration.

## 7. Managed Services vs. Workspace Storage

| Feature | Managed Services Key | Workspace Storage Key |
|---|---|---|
| Primary scope | Control-plane data | Workspace storage and Classic Compute |
| Notebooks and revisions | Yes | No |
| Workspace secrets | Yes | No |
| SQL queries and history | Yes | No |
| Dashboards and Genie assets | Yes | No |
| Git credentials | Yes | No |
| Serverless default storage | Yes | No |
| Classic workspace root bucket | No | Yes |
| Classic Compute EBS volumes | No | Optional |
| Serverless Compute EBS volumes | Not applicable | Not applicable |
| Key ownership | Customer AWS account | Customer AWS account |

### Core Distinction

    Managed Services Key
        = Databricks-managed workspace data

    Workspace Storage Key
        = Workspace root storage
        + Optional Classic Compute EBS volumes

Understanding the encryption scope of each
configuration is essential for the assessment.

## 8. AWS Key Management Service (KMS)

AWS KMS provides centralized management of
cryptographic keys and encryption operations.

Databricks Customer-Managed Keys integrate with
AWS KMS to protect supported platform resources.

### Main KMS Components

| Component | Purpose |
|---|---|
| KMS Key | Cryptographic key used for encryption operations |
| Key ARN | Unique identifier of the KMS key |
| Key Alias | Human-readable reference to a key |
| Key Policy | Defines authorized key usage and administration |
| KMS Grant | Delegates specific cryptographic permissions |
| Key Rotation | Manages changes to cryptographic key material |

### Example Identifiers

    Key ARN:

    arn:aws:kms:us-east-1:123456789012:key/<key-id>

    Key Alias:

    alias/databricks-production-cmk

These identifiers are illustrative examples.

## 9. Envelope Encryption

AWS KMS commonly supports an encryption model
known as envelope encryption.

Instead of encrypting large datasets directly
with a KMS key, applications use data encryption
keys to encrypt the actual data.

The data encryption keys are themselves protected
by a KMS key.

### Simplified Encryption Flow

    Original Data
        |
        v
    Data Encryption Key
        |
        v
    Encrypted Data

    Data Encryption Key
        |
        v
    AWS KMS Key
        |
        v
    Encrypted Data Encryption Key

### Simplified Decryption Flow

    Encrypted Data Encryption Key
        |
        v
    AWS KMS Authorization
        |
        v
    Decrypted Data Encryption Key
        |
        v
    Original Data

This model allows the customer to control
cryptographic access through the KMS key
without directly managing every individual
data encryption key.

This is a conceptual explanation of envelope
encryption, not a complete description of every
Databricks encryption implementation.

## 10. KMS Key Policies

A KMS key policy determines which principals
can administer or use the encryption key.

Databricks must receive the required permissions
for the selected encryption configuration.

### Authorization Model

    Customer AWS Account
        |
        AWS KMS Key
        |
        KMS Key Policy
        |
        Authorized Databricks Principal
        |
        Encryption / Decryption Operations

The KMS key remains in the customer's AWS account.

Databricks receives permission to use the key
without taking ownership of it.

### Important Rule

Registering a KMS key in Databricks does not
automatically authorize Databricks to use it.

The applicable KMS key policy and authorization
requirements must also be satisfied.

## 11. Managed Services Key Permissions

Managed Services encryption requires appropriate
cryptographic permissions for the Databricks
principal.

According to the course material, the required
permissions include operations such as:

| KMS Action | Purpose |
|---|---|
| `kms:Encrypt` | Encrypt supported data or cryptographic material |
| `kms:Decrypt` | Decrypt protected cryptographic material |
| `kms:GenerateDataKey*` | Generate data encryption keys |
| `kms:DescribeKey` | Retrieve KMS key information |

### Conceptual Authorization Flow

    Databricks Managed Services
        |
        Request KMS Operation
        |
        v
    Customer KMS Key Policy
        |
        |-- Authorized --> Operation permitted
        |
        |-- Unauthorized --> Access denied

### Security Best Practices

- Use the documented Databricks principal.
- Restrict permissions to the required operations.
- Avoid unnecessary administrative permissions.
- Separate key administration from key usage.
- Monitor changes to the KMS key policy.

The exact policy statements must be obtained
from current Databricks documentation.

## 12. Workspace Storage Key Permissions

Workspace Storage encryption requires permissions
appropriate for the storage and compute resources
using the key.

### Main Permission Categories

- S3 storage encryption operations;
- S3 storage decryption operations;
- Data key generation;
- KMS key information retrieval;
- EC2/EBS-related grants when enabled.

### EBS Grant Operations

AWS services may require KMS grants to use
customer-managed encryption keys on behalf
of authorized resources.

Depending on the documented configuration,
relevant operations may include:

- `kms:CreateGrant`;
- `kms:ListGrants`;
- `kms:RevokeGrant`.

The exact grant permissions and policy conditions
depend on the supported Databricks configuration.

### Architecture

    Classic Compute
        |
        v
    Amazon EC2
        |
        v
    Amazon EBS
        |
        KMS Grant
        |
        v
    Customer-Managed KMS Key

KMS grants should be restricted to the applicable
AWS resource and service usage requirements.

## 13. Cross-Account Encryption Model

Databricks may require access to KMS keys located
in the customer's AWS account.

### Architecture

    Databricks AWS Account
        |
        Databricks Principal
        |
        Authorized Cross-Account Request
        |
        v
    Customer AWS Account
        |
        KMS Key Policy
        |
        AWS KMS Key

### Responsibilities

| Responsibility | Owner |
|---|---|
| KMS key ownership | Customer |
| Key lifecycle management | Customer |
| Key policy administration | Customer |
| Key rotation configuration | Customer |
| Authorized encryption operations | Databricks / applicable AWS services |
| Key usage monitoring | Customer |
| Workspace encryption integration | Databricks |

Cross-account authorization does not transfer
ownership of the encryption key.

The customer retains control over key availability
and permitted cryptographic operations.

## 14. Shared vs. Separate Encryption Keys

A single KMS key can serve both Managed Services
and Workspace Storage encryption purposes.

Alternatively, organizations can use separate keys.

### Shared Key Architecture

    AWS KMS Key
        |
        |-- Managed Services Configuration
        |
        |-- Workspace Storage Configuration

### Advantages

- Fewer encryption keys to administer;
- Simpler key lifecycle management;
- Reduced configuration complexity.

### Disadvantages

- Shared revocation boundary;
- Larger potential blast radius;
- Less granular encryption lifecycle control.

### Separate Key Architecture

    AWS KMS Key A
        |
        Managed Services Configuration

    AWS KMS Key B
        |
        Workspace Storage Configuration

### Advantages

- Independent rotation policies;
- Independent revocation controls;
- Better separation of responsibilities;
- Reduced revocation blast radius;
- More granular security governance.

### Comparison

| Feature | Shared Key | Separate Keys |
|---|---|---|
| Number of keys | One | Two or more |
| Administrative complexity | Lower | Higher |
| Independent revocation | No | Yes |
| Independent rotation configuration | No | Yes |
| Potential blast radius | Larger | Smaller |
| Cost | Generally lower | Generally higher |
| Security isolation | Lower | Greater |

Separate keys are particularly useful when
different data categories require independent
security or lifecycle policies.

## 15. Key Revocation

Customer-managed encryption gives organizations
the ability to revoke access to their encryption keys.

This is both a security capability and a
significant operational risk.

### Revocation Mechanisms

- Disabling a KMS key;
- Removing required key policy permissions;
- Revoking applicable KMS grants;
- Scheduling key deletion.

### Potential Impact

    Customer Revokes Key Access
        |
        v
    Databricks Cannot Perform Required KMS Operations
        |
        v
    Protected Data Becomes Inaccessible
        |
        v
    Workspace or Workload Disruption

Depending on the affected encryption scope,
revocation may impact:

- Notebook access;
- Secret retrieval;
- SQL assets;
- Dashboards;
- Workspace storage;
- Serverless default storage;
- Classic Compute provisioning;
- Encrypted EBS volume access.

### Important Consideration

The exact timing and impact of revocation may
depend on caching, existing data keys, running
resources, and service behavior.

Key revocation should not be treated as a
guaranteed instantaneous shutdown mechanism.

## 16. Key Disabling vs. Key Deletion

Disabling a KMS key and deleting a KMS key
have different operational consequences.

| Operation | Description | Recovery |
|---|---|---|
| Disable key | Prevents applicable cryptographic operations | Key can be enabled again |
| Remove policy permissions | Removes authorization for affected principals | Permissions can be restored |
| Revoke grant | Removes delegated authorization | A new grant may be required |
| Schedule deletion | Schedules permanent key deletion | Can be canceled during the waiting period |
| Completed deletion | Permanently removes the KMS key | Not recoverable |

Permanent deletion can make encrypted data
unrecoverable if no alternative recovery
mechanism exists.

### Core Rule

Never delete a production encryption key without
a complete understanding of its dependencies
and data recovery requirements.

## 17. Key Rotation

Key rotation changes the cryptographic key material
used for supported encryption operations.

AWS KMS supports rotation mechanisms for
eligible customer-managed keys.

### Rotation Objectives

- Reduce long-term exposure of key material;
- Meet organizational security requirements;
- Support compliance policies;
- Maintain controlled encryption lifecycles.

### Important Distinction

Automatic rotation of KMS key material is not
the same as replacing the KMS key with another
key ARN in a Databricks configuration.

| Operation | Description |
|---|---|
| KMS key rotation | Changes supported cryptographic key material |
| Databricks key configuration update | Changes the configured encryption key or association |
| Key revocation | Removes access to required encryption operations |
| Key deletion | Permanently removes the encryption key |

Automatic rotation generally preserves the
KMS key identifier and previously required
cryptographic material.

Replacing a configured KMS key requires following
the applicable Databricks update procedure.

## 18. Monitoring KMS Key Changes

KMS key operations should be continuously
monitored in production environments.

The monitoring architecture introduced in
Section 2.5 can be applied to encryption security.

### AWS Monitoring Components

- AWS CloudTrail;
- Amazon EventBridge;
- Amazon CloudWatch;
- Amazon SNS;
- Enterprise SIEM platforms.

### High-Risk KMS Events

| Event | Security Significance |
|---|---|
| `PutKeyPolicy` | Changes key authorization |
| `DisableKey` | Disables cryptographic operations |
| `EnableKey` | Restores key availability |
| `ScheduleKeyDeletion` | Schedules permanent key removal |
| `CancelKeyDeletion` | Cancels scheduled deletion |
| `CreateGrant` | Creates delegated key permissions |
| `RevokeGrant` | Removes delegated permissions |
| `DisableKeyRotation` | Disables automatic rotation where applicable |

### Monitoring Architecture

    AWS KMS Operation
        |
        v
    AWS CloudTrail
        |
        v
    Amazon EventBridge
        |
        |-- Security Alert
        |
        |-- Amazon SNS Notification
        |
        |-- SIEM Integration
        |
        |-- Incident Investigation

### Recommended Alert Conditions

- Production key disabled;
- Unexpected key policy modification;
- Unauthorized grant creation;
- Unexpected grant revocation;
- Production key scheduled for deletion;
- Changes outside approved deployment processes.

CloudTrail provides visibility into KMS operations
independently of Databricks workspace auditing.

## 19. Change-Controlled Key Administration

Encryption key changes should follow formal
change-management procedures.

### Recommended Workflow

    Proposed KMS Change
        |
        v
    Dependency and Impact Analysis
        |
        v
    Security Review
        |
        v
    Administrative Approval
        |
        v
    Infrastructure as Code Update
        |
        v
    Controlled Deployment
        |
        v
    Encryption and Workload Validation
        |
        v
    Audit and Monitoring

### Best Practices

- Restrict key administration permissions.
- Separate key administrators from key users.
- Require approval for destructive operations.
- Maintain documented emergency recovery procedures.
- Monitor manual changes.
- Manage supported configurations through Terraform.
- Reconcile emergency changes into code.
- Regularly review key policies and grants.

These practices complement the automation and
break-glass discipline introduced in Section 2.6.

## 20. CMK for Serverless Workspaces

Serverless workspaces use Databricks-managed
infrastructure and default storage.

According to the course material, Serverless
workspaces require only the Managed Services Key
for their workspace-level CMK configuration.

### Protected Serverless Resources

- Supported control-plane data;
- Notebooks;
- Secrets;
- SQL assets;
- Dashboards;
- Genie assets;
- Git credentials;
- Serverless default storage.

### Architecture

    Customer AWS Account
        |
        AWS KMS Key
        |
        Managed Services Key Configuration
        |
        v
    Databricks Serverless Workspace
        |
        |-- Control-Plane Data
        |
        |-- Default Storage

### Important Distinction

Workspace Storage Key configuration for Classic
Compute EBS volumes does not apply to
Serverless Compute.

The customer does not directly manage the
underlying Serverless Compute EBS infrastructure.

## 21. Classic vs. Serverless CMK

| Feature | Classic Workspace | Serverless Workspace |
|---|---|---|
| Managed Services Key | Supported | Supported |
| Workspace Storage Key | Supported | Not required for default storage |
| Control-plane encryption | Managed Services Key | Managed Services Key |
| Workspace root bucket encryption | Workspace Storage Key | Not applicable to Databricks default storage |
| Default storage encryption | Not the primary storage model | Managed Services Key |
| Classic Compute EBS encryption | Optional | Not applicable |
| Customer-managed UC storage encryption | Separate configuration | Separate configuration |

### Core Distinction

    Classic Workspace CMK
        = Managed Services Key
        + Workspace Storage Key
        + Optional EBS Encryption

    Serverless Workspace CMK
        = Managed Services Key
        + Default Storage Coverage

The Serverless distinction does not eliminate
the need to configure encryption separately
for customer-owned AWS resources.

## 22. Unity Catalog Customer-Managed Encryption

Unity Catalog managed storage can use customer-owned
S3 buckets protected by customer-managed KMS keys.

This encryption configuration is distinct from
workspace-level CMK configuration.

### Storage Architecture

    Unity Catalog
        |
        |-- Metastore Managed Storage
        |
        |-- Catalog Managed Storage
        |
        |-- Schema Managed Storage
        |
        v
    Customer S3 Bucket
        |
        SSE-KMS
        |
        Customer-Managed KMS Key

### Required Authorization Layers

- Unity Catalog privileges;
- Storage Credential permissions;
- AWS IAM permissions;
- S3 bucket policies;
- KMS key policies.

### Relevant KMS Permissions

Depending on the required storage operations:

- `kms:Decrypt`;
- `kms:GenerateDataKey*`;
- Other documented permissions when applicable.

The KMS key policy must authorize the relevant
storage access identity or delegate authorization
appropriately through IAM.

### Important Rule

A workspace Managed Services Key does not
automatically encrypt every Unity Catalog
managed storage location.

Customer-owned storage must have its own
appropriate encryption configuration.

## 23. Lakebase Customer-Managed Keys

Lakebase also provides Customer-Managed Key
capabilities according to the course material.

Lakebase encryption should be considered
separately from:

- Managed Services encryption;
- Workspace Storage encryption;
- Unity Catalog managed storage encryption.

### Encryption Scope Comparison

| Resource | Encryption Configuration |
|---|---|
| Workspace control-plane data | Managed Services Key |
| Serverless default storage | Managed Services Key |
| Classic workspace root bucket | Workspace Storage Key |
| Classic Compute EBS volumes | Optional Workspace Storage Key configuration |
| Customer-owned Unity Catalog storage | S3 SSE-KMS configuration |
| Lakebase | Lakebase-specific CMK configuration |

The course requires awareness of Lakebase CMK
rather than detailed implementation knowledge.

Consult current documentation when configuring
Lakebase encryption.

## 24. CMK Deployment Timing

Customer-Managed Key configurations can be
associated with workspaces during initial
deployment or added later.

### Option 1 - Configure During Workspace Creation

    Create AWS KMS Key
        |
        v
    Configure KMS Key Policy
        |
        v
    Register Databricks Key Configuration
        |
        v
    Create Workspace with CMK
        |
        v
    Validate Encryption

### Advantages

- Encryption configured from the beginning;
- Reduced retrofit complexity;
- Fewer workload interruptions;
- Better alignment with compliance requirements;
- Easier infrastructure automation.

### Option 2 - Add CMK to an Existing Workspace

    Existing Workspace
        |
        v
    Prepare KMS Key and Policies
        |
        v
    Terminate Running Compute
        |
        v
    Associate Key Configuration
        |
        v
    Wait for Configuration Update
        |
        v
    Validate Encryption and Restart Workloads

### Operational Requirements

According to the course material:

- Running compute must be terminated before
  adding a key configuration later.
- Workspace Storage Key updates may take up
  to 24 hours to take effect.

### Production Recommendation

Configure Customer-Managed Keys during initial
workspace deployment whenever encryption
requirements are known in advance.

Retrofitting CMK introduces additional
operational complexity and potential downtime.

## 25. CMK Automation with Terraform

Customer-Managed Key configurations should
be managed through Infrastructure as Code
where supported.

### AWS Terraform Responsibilities

- Create KMS keys;
- Configure key aliases;
- Configure KMS key policies;
- Configure supported key rotation;
- Configure monitoring and alerting.

### Databricks Terraform Responsibilities

- Register key configurations;
- Define encryption use cases;
- Associate key configurations with workspaces;
- Manage workspace deployment settings.

### Example Automation Architecture

    Terraform
        |
        |-- AWS Provider
        |       |
        |       |-- KMS Keys
        |       |-- Key Aliases
        |       |-- Key Policies
        |       |-- EventBridge Rules
        |       |-- Security Alerts
        |
        |-- Databricks Account Provider
                |
                |-- Key Configurations
                |-- Workspace Associations
                |-- Workspace Deployment

### Deployment Dependency

    AWS KMS Key
        |
        v
    KMS Key Policy
        |
        v
    Databricks Key Configuration
        |
        v
    Workspace Deployment

The KMS key and required authorization policies
must be available before Databricks can use
the encryption configuration.

## 26. Recommended Production Architecture

    Customer AWS Account
        |
        AWS KMS
        |
        |-- Managed Services CMK
        |       |
        |       Databricks Control Plane
        |       Serverless Default Storage
        |
        |-- Workspace Storage CMK
        |       |
        |       Classic Workspace Root Bucket
        |       Optional EBS Encryption
        |
        |-- Unity Catalog Storage CMK
        |       |
        |       Customer S3 Data Lake
        |
        |-- Lakebase CMK
                |
                Lakebase Encryption

    Security Monitoring
        |
        |-- AWS CloudTrail
        |
        |-- Amazon EventBridge
        |
        |-- Security Notifications
        |
        |-- SIEM Integration

    Infrastructure Management
        |
        |-- Terraform
        |
        |-- CI/CD
        |
        |-- Change Approval
        |
        |-- Drift Detection

This architecture provides independent encryption
boundaries for different resource categories.

Separate keys are an illustrative production
design choice, not a universal requirement.

## 27. CMK Troubleshooting Framework

| Symptom | Potential Cause | Investigation |
|---|---|---|
| Key configuration validation fails | Incorrect KMS key policy | Review documented Databricks permissions |
| Databricks cannot decrypt managed data | Key disabled or authorization removed | Check key state and policy |
| Notebook or secret access fails | Managed Services Key issue | Review managed-services encryption |
| Workspace storage access fails | Workspace Storage Key issue | Review S3 and KMS authorization |
| Classic Compute provisioning fails | Missing EBS grant permissions | Review EC2/EBS KMS grants |
| Serverless default storage inaccessible | Managed Services Key issue | Review key availability |
| Unity Catalog table access fails | Storage-specific KMS authorization issue | Review Storage Credential and key policy |
| CMK update not immediately effective | Configuration propagation delay | Review update status |
| Unexpected encryption disruption | Manual key policy change | Investigate CloudTrail |
| Key deletion unexpectedly scheduled | Unauthorized administrative operation | Review CloudTrail and security alerts |

### Recommended Investigation Order

1. Identify the affected resource.
2. Identify its encryption configuration type.
3. Verify the associated KMS key ARN.
4. Verify the KMS key state.
5. Review the KMS key policy.
6. Review applicable IAM permissions.
7. Review KMS grants when required.
8. Verify the Databricks key configuration.
9. Review CloudTrail events.
10. Validate encryption and workload recovery.

### Troubleshooting Principle

Identify the encryption boundary before
investigating the KMS key.

    Control-Plane Data
        = Managed Services Key

    Classic Workspace Root Bucket
        = Workspace Storage Key

    Classic Compute EBS
        = Optional Workspace Storage Key Configuration

    Serverless Default Storage
        = Managed Services Key

    Unity Catalog Customer Storage
        = Storage-Specific KMS Configuration

    Lakebase
        = Lakebase-Specific CMK Configuration

## 28. Security and Architecture Best Practices

- Use Customer-Managed Keys when required by
  security or compliance policies.
- Configure CMK during initial workspace deployment.
- Understand the scope of each key configuration.
- Keep encryption keys in the customer AWS account.
- Use documented Databricks KMS policy statements.
- Apply least-privilege key usage permissions.
- Separate key administration from key usage.
- Consider separate keys for independent
  encryption boundaries.
- Configure appropriate key rotation policies.
- Restrict key disabling and deletion permissions.
- Require approval for destructive key operations.
- Monitor KMS policy changes through CloudTrail.
- Configure EventBridge alerts for high-risk events.
- Maintain documented emergency recovery procedures.
- Validate all encryption dependencies before
  modifying key policies.
- Manage supported configurations through Terraform.
- Treat Unity Catalog storage encryption separately.
- Treat Lakebase encryption separately.
- Understand Classic and Serverless CMK differences.
- Account for KMS and supporting infrastructure costs.

## 29. Key Takeaways

- Databricks manages encryption keys by default.
- Customer-Managed Keys provide customer-controlled
  encryption and revocation capabilities.
- Workspace-level CMK requires Enterprise Tier
  according to the course material.
- Two primary key configuration types exist:
  Managed Services and Workspace Storage.
- Managed Services Keys protect supported
  control-plane data.
- Managed Services Keys also protect default
  storage in Serverless workspaces.
- Workspace Storage Keys protect the Classic
  workspace root bucket.
- Workspace Storage Keys can optionally encrypt
  Classic Compute EBS volumes.
- Serverless Compute does not use Classic
  EBS-volume CMK configurations.
- Key configurations reference a KMS key ARN
  and alias.
- The same KMS key can serve both encryption purposes.
- Separate keys provide independent rotation
  and revocation boundaries.
- KMS keys remain in the customer's AWS account.
- KMS key policies authorize Databricks usage.
- Managed Services encryption requires documented
  cryptographic permissions.
- Workspace Storage encryption may require
  additional EC2/EBS grants.
- Key revocation is both a compliance capability
  and an operational hazard.
- Disabling keys or removing required permissions
  can make protected data inaccessible.
- Permanent key deletion can make data unrecoverable.
- KMS policy changes should be change-controlled.
- CloudTrail and EventBridge provide independent
  monitoring of high-risk key operations.
- Unity Catalog storage has separate encryption
  configuration requirements.
- Lakebase has its own CMK capabilities.
- CMK configurations can be added during
  workspace creation or later.
- Adding CMK later requires terminating running
  compute according to the course material.
- Workspace Storage Key updates can take
  up to 24 hours to take effect.
- Prefer configuring CMK from day one in
  regulated environments.

## 30. Important Terminology

| Acronym | Meaning |
|---|---|
| CMK | Customer-Managed Key |
| KMS | Key Management Service |
| ARN | Amazon Resource Name |
| EBS | Elastic Block Store |
| EC2 | Elastic Compute Cloud |
| S3 | Simple Storage Service |
| SSE-KMS | Server-Side Encryption with AWS KMS |
| IAM | Identity and Access Management |
| UC | Unity Catalog |
| API | Application Programming Interface |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration and Continuous Delivery |
| SIEM | Security Information and Event Management |
| SNS | Simple Notification Service |

## 31. Core Concepts to Remember

    Customer-Managed Key
        = Customer-controlled encryption key

    AWS KMS
        = Cryptographic key management

    Managed Services Key
        = Control-plane data
        + Serverless default storage

    Workspace Storage Key
        = Classic workspace root bucket
        + Optional Classic Compute EBS encryption

    Key Configuration
        = KMS Key ARN
        + Key Alias
        + Encryption Use Case

    KMS Key Policy
        = Authorization to use or administer the key

    KMS Grant
        = Delegated cryptographic permissions

    Shared Key
        = Simpler administration
        + Shared revocation boundary

    Separate Keys
        = Independent encryption boundaries
        + Independent lifecycle controls

    Key Rotation
        = Controlled cryptographic key material changes

    Key Revocation
        = Removal of encryption key access

    Key Deletion
        = Permanent removal of the encryption key

    Classic Workspace CMK
        = Managed Services
        + Workspace Storage
        + Optional EBS Encryption

    Serverless Workspace CMK
        = Managed Services
        + Default Storage Coverage

    Unity Catalog CMK
        = Customer Storage
        + Storage-Specific KMS Encryption

    Lakebase CMK
        = Separate Lakebase Encryption Configuration

    KMS Security Monitoring
        = CloudTrail + EventBridge + Alerts

    Workspace Storage Key Update
        = Up to 24 hours according to the course

    Production Encryption Strategy
        = Customer-Managed Keys
        + Least-Privilege Key Policies
        + Controlled Key Lifecycle
        + Infrastructure as Code
        + Continuous Monitoring
        + Emergency Recovery Procedures

## 32. Study Notes

This summary is based on the supplied lecture material.

The envelope encryption explanation, key rotation
comparison, KMS event examples, Terraform architecture,
security recommendations, and troubleshooting framework
were added to reinforce practical understanding.

The most important assessment concepts are:

- Distinguishing Managed Services Keys from
  Workspace Storage Keys;
- Identifying which resources each key protects;
- Understanding customer ownership of KMS keys;
- Understanding cross-account key authorization;
- Recognizing the role of KMS key policies and grants;
- Understanding revocation as both a security
  capability and an operational risk;
- Distinguishing Classic and Serverless encryption;
- Remembering that Serverless default storage is
  covered by the Managed Services Key;
- Recognizing separate Unity Catalog and Lakebase
  encryption configurations;
- Remembering the compute termination requirement
  when adding CMK to an existing workspace;
- Remembering the potential 24-hour Workspace
  Storage Key update period.

Product-specific encryption coverage, exact KMS policy
statements, Terraform compatibility, feature availability,
and configuration update requirements have not been
independently verified.

Always consult current Databricks and AWS documentation
before implementing production encryption configurations.