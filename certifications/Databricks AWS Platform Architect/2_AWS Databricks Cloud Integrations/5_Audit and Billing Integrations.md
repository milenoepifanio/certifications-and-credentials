# 2.5 - Audit and Billing Integrations

## 1. Audit and Billing Architecture

Operating Databricks on AWS requires visibility across both the Databricks platform and the AWS infrastructure.

A single operation, such as launching a cluster, can generate records across three independent audit sources:

- Databricks System Tables;
- S3 Audit Log Delivery;
- AWS CloudTrail.

Each source provides a different perspective on the same operation.

Combining these sources enables:

- Security monitoring;
- Incident investigation;
- Compliance auditing;
- Infrastructure troubleshooting;
- Cost attribution;
- Operational observability.

## 2. The Three Audit Witnesses

The three-witness model combines Databricks and AWS audit information to provide comprehensive visibility.

### Audit Architecture

    User Creates a Cluster
        |
        |-- Databricks System Tables
        |       Who, what, and when
        |
        |-- S3 Audit Log Delivery
        |       Long-term evidence archive
        |
        |-- AWS CloudTrail
                AWS API operations and IAM activity

### Audit Source Comparison

| Audit Source | Primary Purpose | Format |
|---|---|---|
| `system.access.audit` | Operational investigation | SQL-queryable table |
| S3 Audit Log Delivery | Long-term evidence archive | JSON files |
| AWS CloudTrail | AWS infrastructure and IAM auditing | JSON events |

These sources complement each other rather than
replace one another.

## 3. Databricks Audit System Table

The primary Databricks audit system table is:

    system.access.audit

It provides SQL-queryable audit events for Databricks
workspaces within the region.

### Main Characteristics

- Regional audit visibility;
- SQL-based investigation;
- Unity Catalog governance;
- User and service principal identification;
- Workspace activity monitoring;
- Integration with other system tables;
- Finite retention period.

### Auditable Information

Audit events can provide information about:

- User identity;
- Workspace ID;
- Service name;
- Action name;
- Event timestamp;
- Request parameters;
- Response status;
- Authentication and authorization failures.

### Example Query

    SELECT
        event_time,
        workspace_id,
        user_identity,
        service_name,
        action_name,
        response
    FROM system.access.audit
    ORDER BY event_time DESC;

### Integration with Other System Tables

Audit information can be correlated with:

- `system.billing.usage`;
- `system.billing.list_prices`;
- `system.access.table_lineage`;
- `system.access.column_lineage`.

This enables investigations involving security, data access, workload activity, and consumption.

### Retention Considerations

System tables have finite retention periods.

Organizations requiring long-term audit evidence should configure S3 Audit Log Delivery.

## 4. S3 Audit Log Delivery

Databricks can deliver audit logs directly to an S3 bucket in the customer's AWS account.

This provides a customer-controlled audit archive.

### Architecture

    Databricks Account
        |
        v
    Audit Log Delivery Configuration
        |
        v
    Delivery IAM Role
        |
        v
    Customer S3 Bucket
        |
        v
    Long-Term Audit Archive

### Configuration Requirements

Audit Log Delivery is configured through the Databricks Account API.

Required components include:

- Customer-owned S3 bucket;
- Delivery IAM role;
- Appropriate IAM permissions;
- S3 bucket policy;
- Log delivery configuration.

### Log Format and Partitioning

Audit logs are delivered as JSON files.

Files are partitioned by workspace and date.

Example structure:

    s3://alpine-audit-logs/
        |
        |-- workspaceId=0/
        |       date=2026-12-17/
        |
        |-- workspaceId=123456/
        |       date=2026-12-17/
        |
        |-- workspaceId=789012/
                date=2026-12-17/

### Workspace ID Convention

| Workspace ID | Event Scope |
|---|---|
| `workspaceId=0` | Account-level events |
| `workspaceId=<id>` | Workspace-level events |

### Log Delivery Configuration Limits

| Configuration Scope | Maximum Enabled Configurations |
|---|---|
| Account-level | 2 per log type |
| Workspace-filtered | 2 per workspace, per log type |

Important considerations:

- Log delivery configurations can be disabled.
- Log delivery configurations cannot be deleted.
- Review existing configurations before creating new ones.

### Archive Benefits

The customer controls:

- Log retention;
- Storage lifecycle policies;
- Access permissions;
- Encryption;
- Evidence preservation;
- Integration with external security platforms.

Tamper resistance depends on the security controls configured on the destination bucket.

## 5. AWS CloudTrail

AWS CloudTrail records AWS API activity performed within the customer's AWS environment.

It provides visibility into what Databricks IAM roles actually do inside AWS.

### Main Auditable Operations

CloudTrail can record operations such as:

- `sts:AssumeRole`;
- `ec2:RunInstances`;
- S3 API operations;
- KMS API operations;
- AWS Glue API operations;
- IAM policy changes;
- S3 bucket policy changes.

It also records authorization failures for applicable API operations performed by assumed roles.

### IAM Roles to Monitor

- Workspace cross-account IAM roles;
- Unity Catalog Storage Credential roles;
- Unity Catalog Service Credential roles;
- Audit log delivery roles.

### Successful Role Assumption

When Databricks successfully assumes an IAM role, CloudTrail can record:

- Role ARN;
- Calling AWS principal;
- External ID;
- Event timestamp;
- STS operation;
- Temporary session information.

Subsequent AWS API activity can be correlated with the assumed role session.

## 6. CloudTrail Limitations

CloudTrail provides AWS-side visibility but does not contain all Databricks audit information.

### Databricks User Identity

CloudTrail does not directly identify the Databricks username responsible for an AWS API operation.

Instead, it identifies AWS principals and assumed IAM role sessions.

To identify the original Databricks user, correlate CloudTrail with `system.access.audit`.

### Cross-Account AssumeRole Denials

A denied cross-account `sts:AssumeRole` request is logged in the caller's AWS account, not the target role's account.

In this scenario, the caller is Databricks.

Therefore, the customer's CloudTrail does not show trust policy or External ID assumption failures.

### Trust Failure Investigation

Investigate failed role assumptions through:

- Databricks Storage Credential validation;
- Databricks validation error messages;
- `system.access.audit`;
- HTTP 403 authorization responses.

Example validation error:

    Not authorized to perform:
    sts:AssumeRole on resource ...

### Authorization Failure Comparison

| Failure | Customer CloudTrail Visibility |
|---|---|
| Incorrect External ID during cross-account assumption | No |
| Cross-account trust policy denial | No |
| Successful role assumption | Yes |
| `RunInstances` denied after assumption | Yes |
| KMS operation denied after assumption | Yes |
| S3 object operation denied after assumption | Requires relevant data event logging |

The distinction is important when troubleshooting IAM trust policies and permissions policies.

## 7. CloudTrail Management and Data Events

CloudTrail distinguishes between management events and data events.

### Management Events

Management events provide visibility into control plane operations.

Examples:

- `sts:AssumeRole`;
- `ec2:RunInstances`;
- IAM policy changes;
- S3 bucket policy changes;
- KMS API operations.

### Data Events

Data events provide visibility into resource-level operations, including S3 object access.

Examples:

- `s3:GetObject`;
- `s3:PutObject`;
- `s3:DeleteObject`.

S3 object-level data events must be explicitly enabled in CloudTrail.

Without data event logging, CloudTrail does not provide complete visibility into S3 object access.

### Event Comparison

| Event Category | Example | Logging Consideration |
|---|---|---|
| Management Event | `sts:AssumeRole` | Management event logging |
| Management Event | `ec2:RunInstances` | Management event logging |
| Data Event | `s3:GetObject` | Explicitly enable data events |
| Data Event | `s3:PutObject` | Explicitly enable data events |
| Data Event | `s3:DeleteObject` | Explicitly enable data events |

## 8. Correlating the Three Audit Witnesses

Audit sources should be correlated to reconstruct
the complete sequence of an operation.

### Example: Cluster Creation

    Databricks User
        |
        v
    Cluster Creation Request
        |
        | system.access.audit
        | Identifies the Databricks user and action
        |
        v
    Databricks Control Plane
        |
        | AWS CloudTrail
        | Successful sts:AssumeRole
        |
        v
    Customer Cross-Account IAM Role
        |
        | AWS CloudTrail
        | ec2:RunInstances
        |
        v
    EC2 Cluster Nodes
        |
        v
    S3 Audit Delivery
    Preserves Databricks audit evidence

### Correlation Keys

Common correlation dimensions include:

- Event timestamps;
- Time windows;
- IAM role ARNs;
- AWS role session identifiers;
- Workspace IDs, when available;
- Resource identifiers, when available.

CloudTrail does not directly contain Databricks
usernames, so cross-platform correlation is required.

### Investigation Framework

| Investigation Question | Primary Source |
|---|---|
| Who created a cluster? | `system.access.audit` |
| When was the cluster created? | System Tables / CloudTrail |
| Which IAM role was assumed? | CloudTrail |
| Which EC2 instances were launched? | CloudTrail |
| Why did a cross-account trust validation fail? | Databricks validation / audit table |
| Which AWS API operation was denied after assumption? | CloudTrail |
| Where is long-term Databricks audit evidence stored? | S3 Audit Log Delivery |
| Was an IAM role used outside Databricks? | CloudTrail |

## 9. Billing Integration Architecture

Classic Compute generates two independent billing
sources:

- Databricks DBU consumption;
- AWS infrastructure consumption.

A complete cost analysis requires combining both.

### Billing Architecture

    Databricks Compute
        |
        |-- Databricks Billing
        |       system.billing.usage
        |       system.billing.list_prices
        |
        |-- AWS Infrastructure Billing
                AWS Cost and Usage Report (CUR)
                    |
                    v
                Amazon S3
                    |
                    v
                Unity Catalog External Location
                    |
                    v
                Databricks Table

Both billing sources can be analyzed within Databricks.

## 10. Databricks Billing System Tables

### Usage Table

    system.billing.usage

Provides information about Databricks consumption.

Common information includes:

- DBU quantities;
- SKU names;
- Workspace identifiers;
- Usage dates;
- Usage metadata;
- Custom tags.

### List Prices Table

    system.billing.list_prices

Provides Databricks SKU list-price information.

It can be joined with the usage table to calculate
estimated Databricks consumption costs.

### Cost Calculation

    Estimated Databricks Cost = DBU Quantity x SKU List Price

List-price calculations support internal cost reporting
and showback.

However, list-price estimates may differ from actual
invoices because of negotiated discounts, commitments,
and commercial agreements.

Price joins should also respect the SKU's applicable
pricing period and currency.

## 11. AWS Cost and Usage Report (CUR)

The AWS Cost and Usage Report provides detailed
information about AWS infrastructure consumption.

### Common Cost Components

- EC2 instance usage;
- EBS volumes;
- NAT Gateway charges;
- Data transfer;
- S3 requests;
- Other AWS infrastructure costs.

### CUR Integration with Databricks

1. Configure AWS Cost and Usage Report delivery.
2. Deliver the report to an S3 bucket in Parquet format.
3. Configure a Unity Catalog Storage Credential.
4. Create an External Location for the CUR path.
5. Expose the report as a queryable table.
6. Join AWS costs with Databricks billing system tables.

### Integration Flow

    AWS Billing
        |
        v
    Cost and Usage Report (CUR)
        |
        v
    Amazon S3 (Parquet)
        |
        v
    Unity Catalog External Location
        |
        v
    External Table
        |
        v
    SQL Cost Analysis

The CUR becomes another governed data source
within the Databricks platform.

## 12. Joining Databricks and AWS Billing

Databricks billing and AWS infrastructure costs
can be correlated using common cost allocation dimensions.

### Main Join Keys

| Join Key | Purpose |
|---|---|
| `cost_center` | Attribute costs to business units |
| `project` | Attribute costs to projects |
| Date | Align consumption periods |
| Instance-level identifiers | Detailed infrastructure investigation |
| Environment tag | Separate development, staging, and production costs |

### Example Cost Allocation Tags

    cost_center = analytics
    project = alpine-dev
    environment = production
    team = data-engineering

These tags must be consistently configured across
Databricks compute and AWS infrastructure.

AWS cost allocation tags must also be activated
in the AWS Billing Console.

### Billing Aggregation Strategy

Aggregate both billing sources to a common level
of granularity before joining them.

For example:

    Databricks Billing
        |
        Aggregate by date + cost_center + project
        |
        v
    Databricks Daily Cost

    AWS CUR
        |
        Aggregate by date + cost_center + project
        |
        v
    AWS Daily Cost

    Databricks Daily Cost + AWS Daily Cost
        |
        v
    Total Daily Workload Cost

Aggregating before joining prevents many-to-many
joins from incorrectly multiplying billing amounts.

### Total Cost Formula

    Total Classic Compute Cost =
        Databricks DBU Cost
        + AWS Infrastructure Cost

### Cost Reporting Example

| Cost Center | Databricks Cost | AWS Cost | Total Cost |
|---|---:|---:|---:|
| Analytics | $500 | $700 | $1,200 |
| Data Engineering | $800 | $1,000 | $1,800 |
| Machine Learning | $400 | $600 | $1,000 |
| Total | $1,700 | $2,300 | $4,000 |

The values above are illustrative.

This approach enables:

- Cost allocation;
- Team-level cost visibility;
- Project-level cost analysis;
- Internal showback;
- Chargeback strategies;
- FinOps reporting;
- Budget monitoring.

## 13. SIEM Integration

Security Information and Event Management (SIEM)
platforms collect, correlate, and analyze security events.

Databricks audit logs can be integrated with
external SIEM platforms.

Examples include:

- Splunk;
- Microsoft Sentinel;
- Other enterprise security monitoring platforms.

Three main integration patterns are available:

- Batch integration through S3;
- Near-real-time event processing;
- AWS-side security alarms.

## 14. Batch Integration through S3

The simplest integration pattern uses the S3
Audit Log Delivery bucket as the event source.

### Architecture

    Databricks Audit Logs
        |
        v
    S3 Audit Delivery Bucket
        |
        v
    S3 Event Notification
        |
        v
    SIEM S3 Collector
        |
        v
    Security Monitoring and Alerts

### Main Characteristics

- Low operational complexity;
- Customer-controlled audit archive;
- No dedicated Databricks processing pipeline;
- Typically minutes of latency;
- Suitable for standard security monitoring.

This approach is appropriate when immediate
event processing is not required.

## 15. Near-Real-Time Security Event Processing

Databricks can process audit system tables and
publish relevant security events to AWS messaging
and event-routing services.

### Supported Processing Tools

- Lakeflow Jobs;
- Spark Declarative Pipelines;
- Scheduled SQL or Spark workloads.

### AWS Integration Services

- Amazon EventBridge;
- Amazon SQS.

### Architecture

    system.access.audit
        |
        v
    Lakeflow Jobs / Spark Declarative Pipelines
        |
        v
    Filter and Enrich Security Events
        |
        |-- Amazon EventBridge
        |
        |-- Amazon SQS
        |
        v
    Downstream Security Systems
        |
        v
    Alerts and Incident Response

### Example Security Events

- Unauthorized access attempts;
- Repeated authorization failures;
- Unexpected administrative activity;
- Suspicious credential usage;
- Sensitive resource access;
- Security configuration changes.

Actual latency depends on system table event availability
and the processing schedule.

This approach provides greater flexibility for
filtering, enrichment, and custom alerting.

## 16. AWS-Side Security Alarms

AWS-side monitoring provides an independent security
layer that does not rely exclusively on Databricks
audit configurations.

### Architecture

    AWS API Activity
        |
        v
    AWS CloudTrail
        |
        v
    Amazon EventBridge Rules
        |
        v
    Security Alerts / Incident Response

### Recommended Monitoring Events

| Event | Security Concern |
|---|---|
| Unexpected successful `AssumeRole` on a UC role | Unauthorized role usage |
| S3 `AccessDenied` by a UC role | Storage authorization failure |
| KMS `AccessDenied` by a UC role | Encryption authorization failure |
| S3 bucket policy changes | Potential governance bypass |
| IAM trust policy changes | Unauthorized principal access |
| IAM permissions policy changes | Privilege escalation risk |

S3 object-level monitoring requires the relevant
CloudTrail data events to be enabled.

### Benefits

- Independent AWS-side monitoring;
- Detection of unexpected IAM role usage;
- Visibility into infrastructure-level security events;
- Alerts even when Databricks-side logging is misconfigured;
- Additional protection against governance bypass.

## 17. Security Monitoring Strategy Comparison

| Strategy | Data Source | Latency | Complexity |
|---|---|---|---|
| SQL Investigation | System Tables | Depends on event availability | Low |
| Batch SIEM | S3 Audit Logs | Typically minutes | Low |
| Near-Real-Time Processing | System Tables + Jobs/Pipelines | Schedule-dependent | Medium |
| AWS-Side Alarms | CloudTrail + EventBridge | Event-dependent | Medium |

A comprehensive monitoring strategy combines
multiple approaches.

## 18. Security and Billing Best Practices

### Audit and Security

- Use `system.access.audit` for daily investigations.
- Configure S3 Audit Log Delivery for long-term retention.
- Protect audit archives with appropriate bucket controls.
- Monitor AWS IAM roles through CloudTrail.
- Enable S3 object-level data events where required.
- Correlate audit events using timestamps and role ARNs.
- Diagnose cross-account trust failures on the Databricks side.
- Monitor IAM and bucket policy changes.
- Integrate audit events with enterprise SIEM platforms.
- Maintain independent AWS-side security alarms.

### Billing and FinOps

- Monitor both Databricks and AWS costs.
- Deliver AWS CUR reports to S3 in Parquet format.
- Govern CUR access through Unity Catalog.
- Standardize cost allocation tags.
- Activate AWS cost allocation tags.
- Aggregate billing sources before joining.
- Use `system.billing.list_prices` for list-price estimates.
- Distinguish estimated costs from actual invoiced costs.
- Implement team-level and project-level cost reporting.
- Review unallocated and untagged infrastructure costs.

## 19. Key Takeaways

- Databricks and AWS provide three complementary
  audit witnesses.
- `system.access.audit` is the primary SQL-queryable
  Databricks audit source.
- S3 Audit Log Delivery provides a customer-controlled
  long-term evidence archive.
- Account-level audit events use `workspaceId=0`.
- Audit delivery supports two enabled account-level
  configurations per log type.
- It also supports two workspace-filtered configurations
  per workspace, per log type.
- Log delivery configurations can be disabled but
  cannot be deleted.
- CloudTrail records successful IAM role assumptions
  and subsequent AWS API operations.
- Customer CloudTrail does not record denied cross-account
  role assumptions caused by trust policy or External ID failures.
- Diagnose trust failures through Databricks validation
  messages and audit HTTP 403 responses.
- CloudTrail does not directly identify Databricks usernames.
- Correlate audit sources using time windows and role ARNs.
- S3 object-level operations require CloudTrail data events.
- AWS CUR provides detailed infrastructure billing information.
- CUR reports can be delivered to S3 and governed through UC.
- `system.billing.usage` provides Databricks consumption data.
- `system.billing.list_prices` provides SKU list prices.
- Join billing sources using tags, dates, and available
  resource identifiers.
- Aggregate billing sources before joining to prevent
  duplicated costs.
- S3 audit delivery supports batch SIEM integration.
- Lakeflow Jobs and Spark Declarative Pipelines support
  near-real-time security event processing.
- EventBridge and SQS support downstream event routing.
- CloudTrail and EventBridge provide independent
  AWS-side security monitoring.

## 20. Important Terminology

| Acronym | Meaning |
|---|---|
| UC | Unity Catalog |
| IAM | Identity and Access Management |
| STS | Security Token Service |
| ARN | Amazon Resource Name |
| DBU | Databricks Unit |
| CUR | Cost and Usage Report |
| SIEM | Security Information and Event Management |
| SKU | Stock Keeping Unit |
| S3 | Simple Storage Service |
| SQS | Simple Queue Service |
| KMS | Key Management Service |
| EC2 | Elastic Compute Cloud |
| EBS | Elastic Block Store |
| NAT | Network Address Translation |
| API | Application Programming Interface |
| FinOps | Financial Operations |

## 21. Core Concepts to Remember

    system.access.audit
        = Who performed an action inside Databricks

    S3 Audit Log Delivery
        = Long-term Databricks audit evidence

    AWS CloudTrail
        = What happened inside the AWS account

    system.billing.usage
        = Databricks consumption

    system.billing.list_prices
        = Databricks SKU list prices

    AWS CUR
        = Detailed AWS infrastructure costs

    Cost Allocation Tags
        = Common billing attribution dimensions

    Amazon EventBridge
        = Security event routing

    Amazon SQS
        = Asynchronous event delivery

    SIEM
        = Centralized security monitoring and investigation

    Complete Audit Visibility
        = System Tables + S3 Audit Logs + CloudTrail

    Complete Classic Compute Cost
        = Databricks DBU Cost + AWS Infrastructure Cost

## 22. Study Notes

This summary is based on the supplied lecture material.

The SQL example, illustrative billing values, and pre-aggregation strategy were added to reinforce practical understanding of audit and billing integrations.

Product limits and feature behavior reflect the course material and have not been independently verified.