# 2.1 - The Cross-Account IAM Model

## 1. Cross-Account IAM Architecture

Classic Databricks uses a cross-account IAM role to provision
and manage infrastructure within the customer's AWS account.

This model allows Databricks to operate AWS resources without
requiring permanent AWS access keys.

The cross-account IAM role consists of two main components:

- Trust Policy: defines who can assume the role.
- Permissions Policy: defines which AWS actions the role
  is authorized to perform.

## 2. Cross-Account Role Assumption Flow

The Databricks Control Plane uses AWS Security Token Service
(STS) to obtain temporary credentials.

### Authentication and Provisioning Flow

    Databricks Control Plane
        |
        | AssumeRole (Role ARN + External ID)
        v
    AWS Security Token Service (STS)
        |
        | Validate Trust Policy
        v
    Customer Cross-Account IAM Role
        |
        | Return Temporary Credentials
        v
    Databricks Control Plane
        |
        | RunInstances (Vendor=Databricks)
        v
    EC2 Instances in Customer VPC
        |
        v
    Cluster Nodes Ready

### Main Characteristics

- Databricks assumes the IAM role through AWS STS.
- AWS validates the trust policy and External ID.
- Databricks receives temporary AWS credentials.
- AWS resources are provisioned using authorized permissions.
- Role assumption events are recorded in AWS CloudTrail.
- Permanent AWS access keys are not required.

## 3. Trust Policy

The trust policy defines which AWS principal is authorized
to assume the cross-account IAM role.

### Databricks AWS Principal Accounts

| Environment | AWS Account ID |
|---|---|
| Commercial AWS | `414351767826` |
| AWS GovCloud | `044793339203` |
| AWS GovCloud DoD | `170661010020` |

The correct principal must be selected according to the
workspace deployment environment.

### Trust Policy Example

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "AWS": "arn:aws:iam::414351767826:root"
                },
                "Action": "sts:AssumeRole",
                "Condition": {
                    "StringEquals": {
                        "sts:ExternalId": "<databricks-account-id>"
                    }
                }
            }
        ]
    }

The example illustrates the trust policy for commercial
AWS environments.

## 4. External ID and Confused Deputy Protection

The External ID must match the customer's Databricks
account ID.

    sts:ExternalId = Databricks Account ID

The External ID protects against the Confused Deputy problem.

### Confused Deputy Problem

The Confused Deputy problem occurs when a trusted third-party
service is manipulated into accessing another customer's
resources without authorization.

Without External ID validation:

- Another Databricks customer could discover the IAM role ARN.
- That customer could attempt to make Databricks assume the role.
- Databricks could unintentionally access unauthorized resources.

With External ID validation:

- AWS validates the Databricks account ID during role assumption.
- The IAM role is associated with the intended Databricks account.
- Unauthorized cross-account role assumptions are prevented
  when the External ID does not match.

### Security Benefits

- Customer isolation;
- Protection against unauthorized role assumption;
- Temporary credential-based authentication;
- Reduced dependency on permanent credentials;
- Auditable authentication through CloudTrail.

## 5. Permissions Policy Variants

Databricks provides three main cross-account IAM permissions
policy variants.

The appropriate variant depends on the workspace network
configuration and organizational security requirements.

### Databricks-Managed VPC

The broadest permissions policy.

Allows Databricks to create and manage:

- VPCs;
- Subnets;
- Security groups;
- Network resources;
- EC2 instance lifecycle.

These permissions are necessary because Databricks
provisions and manages the network infrastructure.

### Customer-Managed VPC (Default Restrictions)

Provides reduced permissions compared to the
Databricks-managed VPC variant.

Main characteristics:

- No VPC provisioning permissions;
- Uses existing customer-managed network infrastructure;
- Manages the EC2 instance lifecycle;
- Reduces the scope of infrastructure permissions.

### Customer-Managed VPC (Custom Restrictions)

The most restrictive permissions policy variant.

Supports additional restrictions based on:

- Specific VPC ARNs;
- Security groups;
- Resource tags;
- Instance launch conditions.

Example condition:

    ec2:ResourceTag/Vendor

Databricks-managed EC2 resources can be identified
through the following tag:

    Vendor = Databricks

When security-group restrictions are applied, the IAM role
cannot be reused across workspaces.

### Permissions Policy Comparison

| Feature | Managed VPC | Customer VPC (Default) | Customer VPC (Custom) |
|---|---|---|---|
| Permission scope | Broad | Reduced | Most restrictive |
| VPC provisioning | Allowed | Not allowed | Not allowed |
| EC2 lifecycle | Supported | Supported | Supported with restrictions |
| VPC-specific restrictions | Not the primary model | Limited | Supported |
| Tag-based restrictions | Not the primary model | Limited | Supported |
| Security group restrictions | Not the primary model | Limited | Supported |
| Least-privilege potential | Lower | Higher | Highest |

## 6. Tag-Restricted Enforcement

Custom IAM restrictions can enforce organizational
tagging requirements at the AWS API level.

The `aws:RequestTag` condition can require specific
tags during EC2 instance creation.

Relevant AWS actions and conditions:

- `ec2:RunInstances`;
- `aws:RequestTag`;
- `ec2:ResourceTag/Vendor`.

Example required tags:

    Vendor = Databricks
    cost_center = analytics
    environment = production
    project = data-platform

If required tags are missing, AWS denies the instance
launch request.

### Databricks vs. AWS Enforcement

| Layer | Mechanism | Purpose |
|---|---|---|
| Databricks | Compute Policies | Enforce compute configuration and tagging requirements |
| AWS | IAM RequestTag conditions | Enforce tags directly at the AWS API level |

AWS IAM enforcement provides an additional security
and cost governance boundary.

## 7. AWS Service Control Policies (SCPs)

Service Control Policies are AWS Organizations guardrails
that define the maximum available permissions for
AWS accounts and organizational units (OUs).

SCPs do not grant permissions directly.

An action allowed by an IAM permissions policy may
still be denied by an SCP or permissions boundary.

### Effective Permissions

AWS authorization depends on multiple policy layers:

- IAM Trust Policy;
- IAM Permissions Policy;
- Permissions Boundaries;
- Service Control Policies;
- Other applicable AWS authorization policies.

An applicable explicit deny overrides an allow.

### Common Enterprise Restrictions

Enterprise AWS organizations may restrict:

- Allowed EC2 instance types;
- Allowed AWS regions;
- Required resource tags;
- Cross-account role assumptions;
- IAM role creation;
- Service-linked role creation.

These restrictions must be reconciled with Databricks
infrastructure requirements.

## 8. Common SCP Conflicts

### UnauthorizedOperation on RunInstances

Possible causes:

- Restricted EC2 instance types;
- Restricted AWS regions;
- Missing mandatory resource tags.

Resolution:

- Align Databricks Compute Policies with AWS SCPs.
- Restrict compute to approved instance types.
- Configure required tags.
- Ensure workloads use approved regions.

### Role Assumption Denied

Possible causes:

- Incorrect trust policy;
- Incorrect External ID;
- Applicable organization-level restrictions on role assumption.

Resolution:

- Validate the trusted Databricks AWS principal.
- Validate the Databricks account ID.
- Review applicable AWS organization guardrails.
- Coordinate narrowly scoped exceptions with AWS administrators
  when necessary.

### Service-Linked Role Creation Failure

Possible cause:

- SCP denying `iam:CreateServiceLinkedRole`.

Resolution:

- Pre-create the EC2 Spot service-linked role centrally.
- Coordinate with the AWS organization administrators.

### Works in Development but Fails in Production

Possible causes:

- Different Organizational Units (OUs);
- Different SCP configurations;
- Different permissions boundaries;
- More restrictive production security policies.

Resolution:

- Compare effective permissions between environments.
- Validate deployments independently for each OU.
- Avoid assuming identical account templates guarantee
  identical effective permissions.

### Troubleshooting Reference

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `UnauthorizedOperation` | Instance, region, or tag restrictions | Align Compute Policies with SCPs |
| `AssumeRole` denied | Trust policy or applicable guardrails | Validate principal and External ID |
| Service-linked role failure | IAM creation restrictions | Pre-create the required role |
| Dev works, prod fails | Different effective policies | Compare OU policies and boundaries |

## 9. IAM Troubleshooting Strategy

Troubleshooting cross-account IAM failures should follow
a structured sequence.

### Step 1 - Trust Policy

Determine whether Databricks can successfully assume
the cross-account IAM role.

Verify:

- Trusted AWS principal;
- Role ARN;
- External ID;
- `sts:AssumeRole` authorization;
- CloudTrail role assumption events.

### Step 2 - Permissions Policy

If role assumption succeeds, identify which AWS API
operation failed.

Verify:

- Required IAM actions;
- Resource ARNs;
- VPC restrictions;
- Security group restrictions;
- Resource tag conditions;
- Request tag conditions.

### Step 3 - Organization Guardrails

If the role has the required permissions, investigate
additional AWS authorization restrictions.

Verify:

- Service Control Policies;
- Permissions Boundaries;
- Explicit deny statements;
- Organizational Unit policies;
- Environment-specific restrictions.

### Troubleshooting Flow

    Cluster Launch Failure
        |
        v
    Did AssumeRole succeed?
        |
        |-- No --> Review Trust Policy and External ID
        |
        |-- Yes
              |
              v
        Identify Failed AWS API Call
              |
              v
        Review IAM Permissions Policy
              |
              v
        Review SCPs and Permissions Boundaries
              |
              v
        Resolve Authorization Conflict

AWS CloudTrail is an essential tool for identifying
failed role assumptions and unauthorized API operations.

## 10. Security Best Practices

- Use temporary AWS STS credentials.
- Avoid permanent AWS access keys.
- Configure the correct Databricks AWS principal.
- Use the Databricks account ID as the External ID.
- Apply least-privilege IAM permissions.
- Prefer customer-managed VPCs when greater control is required.
- Restrict IAM permissions to approved resources.
- Enforce mandatory resource tags.
- Align Databricks Compute Policies with AWS SCPs.
- Monitor role assumptions through CloudTrail.
- Validate deployments independently across Organizational Units.
- Review effective permissions before production deployments.

## 11. Key Takeaways

- Classic Databricks operates AWS infrastructure through
  a cross-account IAM role.
- The Trust Policy defines who can assume the role.
- The Permissions Policy defines authorized AWS actions.
- AWS STS provides temporary credentials.
- The commercial Databricks AWS principal is `414351767826`.
- GovCloud environments use different AWS principal accounts.
- The External ID must equal the Databricks account ID.
- External ID protects against the Confused Deputy problem.
- Databricks-managed VPC requires the broadest permissions.
- Customer-managed VPC reduces infrastructure permissions.
- Custom restrictions provide the strongest IAM isolation.
- Security-group restrictions prevent role reuse across workspaces.
- `aws:RequestTag` conditions enforce mandatory resource tags.
- SCPs restrict maximum available permissions.
- Applicable explicit denies override IAM allows.
- Enterprise SCP conflicts frequently appear during cluster launch.
- CloudTrail provides visibility into role assumptions
  and AWS API operations.
- Troubleshoot in the following order:
  Trust Policy > Permissions Policy > Organization Guardrails.

## 12. Important Terminology

| Acronym | Meaning |
|---|---|
| IAM | Identity and Access Management |
| STS | Security Token Service |
| ARN | Amazon Resource Name |
| SCP | Service Control Policy |
| OU | Organizational Unit |
| VPC | Virtual Private Cloud |
| EC2 | Elastic Compute Cloud |
| API | Application Programming Interface |
| SLR | Service-Linked Role |
| UC | Unity Catalog |