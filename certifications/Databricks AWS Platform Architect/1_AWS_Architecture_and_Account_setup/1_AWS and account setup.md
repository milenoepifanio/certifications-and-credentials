# 1.1 - Architecture and Account Setup

## 1. Databricks Architecture on AWS

Databricks on AWS uses a split-responsibility architecture,
divided into the Control Plane and the Compute Plane.

### Control Plane

Always runs in Databricks' own AWS account, within the
workspace region.

Responsible for:

- Web application;
- REST APIs;
- Cluster management;
- Notebooks;
- Job scheduling;
- Unity Catalog.

Users communicate with the Control Plane through HTTPS (443).

### Compute Plane

Responsible for executing workloads and processing data.
There are two compute models:

| Feature | Classic Compute | Serverless Compute |
|---|---|---|
| AWS Account | Customer | Databricks |
| Infrastructure | EC2 in customer's VPC | Databricks-managed |
| Management | Cross-account IAM Role | Databricks |
| EC2 Configuration | Required | Not required |
| Costs | DBUs + AWS infrastructure | DBUs including infrastructure |

### Data Storage

- Data can remain in the customer's S3 buckets in both models.
- Data access is managed through Unity Catalog using:
  - Storage Credentials;
  - External Locations.
- Classic and Serverless Compute can coexist within the
  same workspace.

## 2. Account Setup and Billing

There are four ways to start using Databricks on AWS.

### Express Setup

- Fastest way to get started.
- Email-only registration.
- No AWS account required.
- Provisions a Serverless workspace.
- Trial credits valid for 14 days.
- Can be converted into a paid account.

### AWS Marketplace

- Pay-as-you-go (PAYG) pricing model.
- Billing through the AWS invoice.
- Spending can count toward AWS Enterprise Discount
  Program (EDP) commitments.
- Uses the same DBU consumption meter.

### Direct Contract

- Contract negotiated directly with Databricks.
- Committed-use spending agreement.
- Discounted DBU rates.
- Common in enterprise environments.
- Direct billing from Databricks.

### Free Edition

- Free of charge.
- Designed for learning and experimentation.
- Serverless compute only.
- Limited computing capacity.
- Not intended for production workloads.

### Signup and Billing Comparison

| Model | Billing | Main Purpose |
|---|---|---|
| Express Setup | Databricks after trial | Quick start |
| AWS Marketplace | AWS invoice | Pay-as-you-go |
| Direct Contract | Databricks invoice | Enterprise workloads |
| Free Edition | Free | Learning |

## 3. AWS Regions

Databricks is available in most commercial AWS regions:

- Americas;
- Europe;
- Asia Pacific;
- AWS GovCloud (us-gov-west-1).

AWS GovCloud provides two environments:

- Databricks on AWS GovCloud;
- AWS GovCloud DoD.

Region selection should consider:

- Latency;
- Feature availability;
- Security requirements;
- Compliance requirements.

Not all features are available in every AWS region.

## 4. Pricing Tiers

### Premium

The default tier for new Databricks accounts.

Main features:

- Unity Catalog;
- Role-Based Access Control (RBAC);
- Audit Logs;
- Serverless Compute;
- Databricks SQL.

### Enterprise

Designed for enterprise environments with advanced security
and compliance requirements.

Additional features:

- AWS PrivateLink;
- Customer-Managed Keys (CMK);
- Compliance Security Profile;
- Enhanced Security Monitoring.

### Standard (Retired)

- Discontinued on AWS.
- Remaining Standard workspaces were automatically upgraded
  to Premium on October 1, 2025.

The pricing tier is an account-level commercial attribute.

## 5. E2 Architecture (Retired Terminology)

E2 was the name used for the second generation of the
Databricks architecture on AWS.

Main characteristics:

- Multi-workspace accounts;
- Customer-managed VPCs;
- Secure Cluster Connectivity (SCC).

All currently supported accounts use this architecture.

Although the E2 terminology has been retired, it may still
appear in:

- Older documentation;
- Technical articles;
- Terraform resources (`databricks_mws_*`).

E2 should be understood as a synonym for the current
Databricks platform architecture.

## 6. Key Takeaways

- The Control Plane always runs in Databricks' AWS account.
- Classic Compute runs in the customer's AWS account.
- Serverless Compute runs in Databricks' AWS account.
- Data can remain in the customer's S3 buckets in both models.
- Classic Compute uses a cross-account IAM role.
- Unity Catalog manages storage access credentials.
- Classic and Serverless Compute can coexist within a workspace.
- Serverless DBUs include the underlying infrastructure costs.
- AWS Marketplace consolidates billing into the AWS invoice.
- Express Setup does not require an AWS account.
- Free Edition is intended for learning, not production.
- Premium is the default pricing tier.
- PrivateLink, CMK, and advanced compliance features require
  the Enterprise tier.
- Feature availability varies by AWS region.
- The Standard tier has been retired.
- E2 is the former name of the current platform architecture.