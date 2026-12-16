# 1.3 - Classic Workspace Configurations

## 1. Classic Workspace Configuration Objects

Classic workspaces are created using three configuration
objects registered at the Databricks account level:

- Credential Configuration (required);
- Storage Configuration (required);
- Network Configuration (optional).

These objects connect the Databricks platform to resources
within the customer's AWS account.

### Credential Configuration

Registers the ARN of a cross-account IAM role that allows
Databricks to provision and manage AWS resources.

Key requirements:

- IAM role created in the customer's AWS account.
- Trust relationship with Databricks' AWS account
  (`414351767826`).
- Databricks account ID used as `sts:ExternalId`.
- Permissions policy appropriate for the selected network model.

The External ID protects against the Confused Deputy problem.

The IAM permissions policy depends on whether the workspace uses:

- Databricks-managed VPC;
- Customer-managed VPC.

### Storage Configuration

Registers the workspace root bucket and optionally an IAM
role for accessing the workspace catalog.

Key components:

- Customer-owned S3 root bucket;
- S3 bucket policy granting Databricks access;
- Optional IAM role (`role_arn`) for the workspace catalog.

The root bucket stores three types of content:

| Content | Description |
|---|---|
| Workspace System Data | Notebook revisions, job results, and logs |
| Workspace Catalog | Default Unity Catalog managed storage |
| Legacy DBFS Root | Legacy filesystem storage in older accounts |

Important considerations:

- Without the optional IAM role, the workspace is created
  without a workspace catalog.
- New accounts are DBFS-less.
- The root bucket should be treated as a permanent
  workspace configuration.

### Network Configuration

An optional configuration that registers customer-managed
network resources.

Required components when using a customer-managed VPC:

- VPC ID;
- At least two private subnets in different Availability
  Zones (AZs);
- Security Group IDs.

There are two network deployment models:

| Model | Description |
|---|---|
| Databricks-managed VPC | Databricks creates and manages the VPC |
| Customer-managed VPC | Customer creates and controls the VPC |

If no network configuration is provided, Databricks creates
and manages the VPC automatically.

The network model must be selected during workspace creation.

## 2. Workspace Creation Methods

There are four methods for creating Classic workspaces.

### CloudFormation Quickstart

Automates workspace infrastructure provisioning through
AWS CloudFormation.

- Available through the Databricks Account Console.
- Creates the IAM role and S3 bucket.
- Registers the required configuration objects.
- Recommended for deploying the first Classic workspace.

### Manual Console

AWS resources are created manually and registered through
the Databricks Account Console.

Main steps:

1. Create the cross-account IAM role.
2. Create the S3 root bucket and bucket policy.
3. Configure the VPC, if required.
4. Register the configuration objects.
5. Create the workspace.

Recommended for understanding the underlying architecture
and configuration dependencies.

### Account API

Provides programmatic workspace configuration and deployment.

Main API endpoints:

- `credentials`;
- `storage-configurations`;
- `networks`;
- `workspaces`.

Can be automated using the Databricks CLI.

Recommended for scripted and repeatable deployments.

### Terraform

Provides Infrastructure as Code (IaC) for managing
Databricks workspace deployments at scale.

Main Terraform resources:

- `databricks_mws_credentials`;
- `databricks_mws_storage_configurations`;
- `databricks_mws_networks`;
- `databricks_mws_workspaces`.

The `mws_` prefix originates from the former E2 architecture
terminology.

Recommended for enterprise environments requiring:

- Infrastructure automation;
- Repeatable deployments;
- Version-controlled configurations;
- Multiple workspace management.

### Creation Methods Comparison

| Method | Main Purpose |
|---|---|
| CloudFormation Quickstart | Fast initial deployment |
| Manual Console | Learning and manual configuration |
| Account API / CLI | Scripted and automated deployments |
| Terraform | Infrastructure as Code and enterprise-scale deployments |

## 3. Immutable and Semi-Immutable Configurations

Some workspace configurations cannot be changed after
deployment, while others can be updated under specific
conditions.

### Region

- Selected during workspace creation.
- Cannot be changed during the workspace lifecycle.

### VPC Deployment Model

The initial network deployment model determines future
network configuration flexibility.

| Network Change | Supported |
|---|---|
| Databricks-managed VPC to Customer-managed VPC | No |
| Customer-managed VPC to another Customer-managed VPC | Yes |

A workspace created with a Databricks-managed VPC cannot
later be converted to a customer-managed VPC.

### Root Bucket

- Defined through the Storage Configuration.
- Cannot be changed through the workspace update API.
- Should be treated as immutable.

### Credential Configuration

- The cross-account IAM role can be updated.
- The permissions policy should be planned according
  to the selected network model.

### Configuration Mutability

| Configuration | Can Be Updated? |
|---|---|
| AWS Region | No |
| Root Bucket | No |
| Managed-to-Customer VPC | No |
| Customer-managed Network Configuration | Yes |
| Credential Configuration | Yes |
| Key Configuration | Yes |
| Private Access Settings | Yes |

## 4. Production Architecture Recommendation

When network requirements are uncertain, prefer a
customer-managed VPC for Classic production workspaces.

Benefits:

- Greater network flexibility;
- Full control over network infrastructure;
- Ability to update the network configuration;
- Support for advanced security requirements;
- Reduced risk of workspace recreation due to future
  networking requirements.

A Databricks-managed VPC simplifies initial deployment
but permanently prevents migration to a customer-managed VPC.

## 5. Key Takeaways

- Classic workspaces require Credential and Storage
  Configurations.
- Network Configuration is optional.
- Configuration objects are registered at the account level.
- The cross-account IAM role trusts Databricks' AWS account
  (`414351767826`).
- The Databricks account ID is used as `sts:ExternalId`.
- External ID protects against the Confused Deputy problem.
- The root bucket stores workspace system data, workspace
  catalog data, and legacy DBFS root data.
- A Storage Configuration without `role_arn` creates a
  workspace without a workspace catalog.
- Customer-managed VPCs require at least two private
  subnets in different Availability Zones.
- Omitting the Network Configuration results in a
  Databricks-managed VPC.
- CloudFormation Quickstart simplifies initial deployment.
- Account API and CLI enable programmatic deployment.
- Terraform is recommended for enterprise-scale automation.
- AWS Region and root bucket should be treated as immutable.
- Databricks-managed VPCs cannot be converted into
  customer-managed VPCs.
- Customer-managed network configurations can be updated.
- Credential configurations can be updated.
- Customer-managed VPCs provide greater long-term
  flexibility for Classic production environments.