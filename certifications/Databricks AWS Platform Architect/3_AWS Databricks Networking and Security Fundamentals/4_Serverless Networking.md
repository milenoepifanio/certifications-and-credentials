# 3.4 - Serverless Networking

## 1. Serverless Networking Overview

Databricks Serverless Compute runs within
Databricks-managed AWS infrastructure rather than
the customer's AWS account.

Consequently, traditional customer-managed VPC
networking controls do not directly apply to
Serverless Compute.

Serverless networking relies on two primary mechanisms:

- Network Connectivity Configurations (NCCs);
- Egress Network Policies.

These mechanisms address different networking concerns.

| Mechanism | Responsibility |
|---|---|
| NCC | How Serverless Compute connects to resources |
| Egress Network Policy | Which destinations Serverless Compute may access |

Together, they provide connectivity management,
network isolation, and data exfiltration protection.

## 2. Classic vs. Serverless Networking

Classic Compute and Serverless Compute require
different networking architectures.

| Feature | Classic Compute | Serverless Compute |
|---|---|---|
| AWS account | Customer-managed | Databricks-managed |
| Compute VPC | Customer-controlled or Databricks-managed | Databricks-controlled |
| Customer security groups | Directly configurable | Not directly configurable |
| Customer route tables | Directly configurable in customer-managed VPCs | Not directly configurable |
| Egress inspection | Customer firewall | Egress Network Policies |
| Private connectivity | VPC endpoints and PrivateLink | NCC Private Endpoint Rules |
| Firewall allow-listing | Customer-controlled egress addresses | Published serverless egress IPs |
| Network administration | Customer infrastructure | Databricks account configurations |

### Core Distinction

    Classic Compute
        = Control the underlying network

    Serverless Compute
        = Configure connectivity and access policies

Serverless Compute does not use the customer-managed
back-end PrivateLink endpoints configured for
Classic Compute.

## 3. Network Connectivity Configuration (NCC)

A Network Connectivity Configuration is an
account-level, regional Databricks object that
defines how Serverless Compute connects to
external resources.

### Main Responsibilities

- Serverless connectivity configuration;
- Firewall enablement;
- Private endpoint management;
- Private connectivity to AWS services;
- Private connectivity to customer-managed services;
- Shared connectivity across multiple workspaces.

### Architecture

    Databricks Account
        |
        Network Connectivity Configuration
        |
        |-- Workspace A
        |
        |-- Workspace B
        |
        |-- Workspace C
        |
        v
    Serverless Compute
        |
        v
    Authorized External Resources

NCCs are created at the account level and
associated with workspaces in the corresponding region.

Multiple workspaces can share the same NCC.

## 4. NCC Limits

According to the supplied course material,
the following limits apply:

| Resource | Limit |
|---|---:|
| Workspaces per NCC | 50 |
| NCCs per region, per account | 20 |
| S3 private endpoints per region | 30 |
| Private endpoints for resources in customer VPCs per region | 100 |

### Architectural Considerations

Organizations should consider:

- Regional workload distribution;
- Environment isolation;
- Shared connectivity requirements;
- Private endpoint consumption;
- Future workspace growth;
- Network security boundaries.

These limits may change over time.

Always verify current NCC documentation before
designing large-scale Serverless deployments.

## 5. NCC Organization Strategy

NCCs can be organized according to environment,
business domain, or connectivity requirements.

### Example Architecture

    Databricks Account
        |
        AWS Region: us-east-1
        |
        |-- Development NCC
        |       Development Workspaces
        |
        |-- Staging NCC
        |       Staging Workspaces
        |
        |-- Production NCC
                Production Workspaces

### Benefits of Shared NCCs

- Reduced configuration duplication;
- Consistent connectivity configuration;
- Simplified endpoint administration;
- Centralized network management.

### Benefits of Separate NCCs

- Greater environment isolation;
- Reduced configuration blast radius;
- Independent private endpoint configurations;
- Separate connectivity requirements.

The appropriate strategy depends on organizational
security requirements and operational boundaries.

Separate NCCs do not replace Unity Catalog privileges
or workspace-level egress policies.

## 6. Legacy Stable IP Deprecation

According to the course material, legacy Serverless
stable IP lists were deprecated on May 25, 2026.

This includes IP addresses previously copied
from NCC default rules.

### Legacy Architecture

    Serverless Compute
        |
        v
    Legacy Stable IP Addresses
        |
        v
    Customer Firewall Allow-List
        |
        v
    External Resource

Organizations previously used these addresses
to authorize Serverless Compute connections.

### Deprecation Impact

Resources that continue to rely on outdated
IP allow-lists may reject Serverless requests.

Potential symptom:

    HTTP 403 Forbidden

A 403 response after the migration deadline
may indicate an outdated Serverless IP allow-list.

However, other authorization failures can also
produce HTTP 403 responses.

## 7. Replacement for Legacy Stable IPs

Databricks publishes Serverless egress IP addresses
through a JSON endpoint.

Organizations should automate consumption of this
published list rather than manually copying IP addresses.

### Recommended Architecture

    Databricks Published JSON Endpoint
        |
        v
    Automated IP Synchronization
        |
        v
    Customer Firewall Allow-List
        |
        v
    Authorized Serverless Connectivity

### Automation Workflow

1. Retrieve the published Serverless egress IP list.
2. Identify the applicable regional addresses.
3. Compare the addresses with existing firewall rules.
4. Update the authorized IP allow-list.
5. Validate resource connectivity.
6. Monitor future changes.

### Main Benefits

- Reduced manual maintenance;
- Lower risk of outdated firewall configurations;
- Improved connectivity reliability;
- Automated adaptation to infrastructure changes.

### Important Distinction

Published egress IP addresses support firewall
allow-listing.

They do not establish private network connectivity
or identify an individual Databricks user.

## 8. Public Allow-Listing vs. Private Connectivity

Two main approaches are available for connecting
Serverless Compute to customer resources.

| Feature | Published Egress IPs | NCC Private Endpoint Rules |
|---|---|---|
| Connectivity model | Public endpoint access | Private connectivity |
| Firewall allow-listing | Required when restricting by source IP | Private path authorization |
| Public network exposure | Possible | Reduced |
| Configuration | Automated IP synchronization | NCC endpoint rules |
| Infrastructure complexity | Generally lower | Generally higher |
| Primary use case | Publicly reachable resources | Private and regulated resources |

### Decision Rule

    Public resource with IP restrictions
        = Published Serverless egress IPs

    Resource requiring private connectivity
        = NCC Private Endpoint Rules

Use private endpoint rules when the communication
must not traverse the public internet.

## 9. NCC Private Endpoint Rules

Private Endpoint Rules allow Serverless Compute
to access supported AWS resources through
private connectivity.

These connections are configured through NCCs.

### Feature Availability

According to the course material, private endpoint
rules to AWS-managed resources are:

- Public Preview;
- Enterprise tier;
- Gated;
- Subject to account-team enablement.

Feature availability and supported targets should
be verified before implementation.

### Supported Resource Examples

- Amazon S3;
- Amazon DynamoDB;
- Amazon RDS;
- Amazon Redshift;
- Other supported AWS-managed services;
- Customer-managed services exposed through
  supported PrivateLink endpoint services.

### Architecture

    Databricks AWS Account
        |
        Serverless Compute
        |
        NCC Private Endpoint Rules
        |
        Private Connectivity
        |
        v
    Customer AWS Account
        |
        |-- Amazon S3
        |
        |-- Supported AWS Services
        |
        |-- Customer Private Services

The customer does not directly manage the
underlying Serverless Compute VPC.

Connectivity is established through Databricks
account-level network configurations.

## 10. Private Endpoint Configuration Workflow

A general implementation workflow includes:

1. Verify Enterprise tier and feature availability.
2. Create or identify the regional NCC.
3. Associate the NCC with the required workspaces.
4. Identify the target AWS resource or endpoint service.
5. Create the appropriate private endpoint rule.
6. Complete endpoint acceptance when required.
7. Configure resource authorization policies.
8. Validate private connectivity.
9. Restrict alternative public access paths.
10. Monitor connectivity and costs.

The exact configuration procedure depends on
the target AWS service and supported endpoint type.

## 11. Private Connectivity to Amazon S3

NCC private endpoint rules can provide private
Serverless connectivity to Amazon S3.

### Architecture

    Serverless Compute
        |
        v
    Network Connectivity Configuration
        |
        v
    S3 Private Endpoint Rule
        |
        v
    Amazon S3 Bucket

### Example Resource

    s3://alpine-analytics-lake/

### Main Benefits

- Private storage connectivity;
- Reduced public network exposure;
- Support for restrictive bucket policies;
- Improved network-level data protection;
- Integration with Unity Catalog governance.

### Authorization Requirements

Private connectivity does not automatically
grant access to S3 data.

The request must also satisfy applicable:

- IAM permissions;
- S3 bucket policies;
- KMS key policies;
- Unity Catalog privileges.

## 12. Restricting S3 Buckets to Private Access

Once Serverless Compute can access an S3 bucket
through a private endpoint, the bucket policy
can be configured to require the approved
private network path.

### Security Architecture

    S3 Bucket
        |
        |-- Approved Private Endpoint
        |       Access permitted when authorized
        |
        |-- Unauthorized Network Path
                Access denied

### Potential Policy Condition

    aws:SourceVpce

This condition can restrict applicable requests
to approved VPC endpoints.

### Defense-in-Depth Model

    NCC Private Endpoint
        = Private network connectivity

    S3 Bucket Policy
        = Network and resource access restrictions

    IAM Role
        = AWS authorization

    Unity Catalog
        = Databricks data authorization

    Audit Logs
        = Security visibility

### Important Considerations

Restrictive bucket policies must account for
legitimate access paths, including:

- Unity Catalog Storage Credential roles;
- Classic Compute, when applicable;
- Approved Serverless private endpoints;
- Required AWS service integrations;
- Documented emergency administrative access.

Incorrect explicit-deny policies can block
legitimate workloads and administrative operations.

Validate all required access paths before
enforcing private-only bucket access.

## 13. Network Load Balancer (NLB) Pattern

Private services running inside customer-managed
VPCs can be exposed to Serverless Compute through
an AWS PrivateLink endpoint service.

The standard pattern uses a Network Load Balancer.

### Architecture

    Databricks AWS Account
        |
        Serverless Compute
        |
        NCC Private Endpoint Rule
        |
        v
    AWS PrivateLink
        |
        v
    Customer AWS Account
        |
        Customer-Managed VPC
        |
        Network Load Balancer
        |
        |-- Internal API
        |
        |-- Private Application
        |
        |-- Supported Database Service

### Required Components

- Customer-managed VPC;
- Private service or application;
- Network Load Balancer;
- Appropriate target groups;
- AWS VPC Endpoint Service;
- NCC Private Endpoint Rule;
- Required network and application permissions.

### Common Use Cases

- Internal REST APIs;
- Private enterprise applications;
- Internal data services;
- Supported database connectivity patterns;
- Services that must remain inaccessible
  through the public internet.

### Important Consideration

Database and application targets must be compatible
with the selected NLB and PrivateLink architecture.

Target registration, health checks, DNS, and
application authentication require separate validation.

## 14. Serverless Private Connectivity Costs

Serverless private connectivity introduces
additional networking costs.

Potential cost components include:

- Private connectivity charges;
- Data processing charges;
- Network Load Balancer charges;
- AWS PrivateLink-related charges;
- Cross-AZ data transfer, where applicable;
- Other supporting AWS infrastructure.

### Cost Model

    Total Serverless Workload Cost
        =
        Serverless Compute Consumption
        + Private Connectivity Charges
        + Applicable Data Processing Charges
        + Supporting Customer AWS Infrastructure

Serverless compute infrastructure is included
in its applicable consumption pricing, but
additional networking and supporting AWS resources
may introduce separate costs.

Private-only networking should be evaluated
against security, compliance, and cost requirements.

## 15. Serverless Egress Network Policies

Egress Network Policies govern which destinations
Serverless Compute may access.

According to the course material, this capability
is Generally Available (GA).

Policies are managed at the account level and
assigned to workspaces.

### Main Responsibilities

- Restrict outbound network access;
- Define approved external destinations;
- Control access to storage resources;
- Reduce data exfiltration risks;
- Prevent unauthorized external communication;
- Support controlled policy rollout.

### NCC vs. Network Policy

    NCC
        = How Serverless Compute reaches resources

    Egress Network Policy
        = What Serverless Compute is allowed to reach

Private connectivity alone does not provide
complete outbound access governance.

## 16. Full Access vs. Restricted Access

Serverless Egress Network Policies support
two main access modes.

### Full Access

Allows unrestricted outbound network access
from the network policy perspective.

Characteristics:

- Default posture;
- Minimal network policy restrictions;
- Simplified workload development;
- Suitable for sandbox environments;
- Limited network-level exfiltration protection.

IAM, resource policies, and Unity Catalog
authorization still apply.

### Restricted Access

Allows access only to permitted destinations,
including applicable:

- Approved FQDNs;
- Approved storage targets;
- Resources reachable through NCC private endpoints.

Characteristics:

- Explicit destination authorization;
- Reduced unauthorized outbound communication;
- Improved exfiltration protection;
- Suitable for regulated production environments.

### Access Mode Comparison

| Feature | Full Access | Restricted Access |
|---|---|---|
| Outbound destination restrictions | No | Yes |
| Explicit allow-list | Not required | Required |
| Operational complexity | Lower | Higher |
| Exfiltration protection | Limited | Stronger |
| Typical environment | Sandbox | Production |

## 17. Network Policy Enforcement Modes

Restricted Access policies can be evaluated
using different enforcement modes.

### ENFORCED

    enforcement_mode = ENFORCED

The policy actively blocks unauthorized traffic.

Characteristics:

- Unauthorized connections are denied;
- Workloads may fail if dependencies are missing;
- Actual blocked traffic is recorded;
- Intended for validated production policies.

### DRY_RUN

    enforcement_mode = DRY_RUN

The policy evaluates traffic without blocking it.

Characteristics:

- Workloads continue running;
- Potential policy violations are recorded;
- Missing dependencies can be identified;
- Supports safe policy rollout.

### Enforcement Mode Comparison

| Feature | DRY_RUN | ENFORCED |
|---|---|---|
| Evaluates traffic | Yes | Yes |
| Blocks unauthorized traffic | No | Yes |
| Records policy denials | Simulated | Actual |
| Primary purpose | Validation | Enforcement |
| Workload disruption risk | Lower | Higher |

Dry-run is an enforcement mode for evaluating
a restricted policy, not a separate destination
access mode.

## 18. The Default Enforcement Trap

The default enforcement mode is:

    enforcement_mode = ENFORCED

Dry-run must be explicitly requested.

### Incorrect Deployment

    Create Restricted Policy
        |
        Missing enforcement_mode
        |
        v
    Default: ENFORCED
        |
        v
    Attach Policy to Production Workspace
        |
        v
    Unexpected Workload Failures

A missing or incorrectly positioned configuration
field can result in immediate enforcement.

### Correct Deployment

    Create Restricted Policy
        |
        enforcement_mode = DRY_RUN
        |
        v
    Read Policy Configuration Back
        |
        Confirm DRY_RUN
        |
        v
    Attach Policy to Workspace
        |
        v
    Observe Potential Denials

### Core Rule

Never assume that a newly created restricted
network policy is operating in dry-run mode.

Read the policy configuration back and verify
the actual enforcement mode before attaching it
to production workspaces.

## 19. Outbound Network System Table

Databricks provides a system table for monitoring
Serverless outbound network policy denials.

### System Table

    system.access.outbound_network

This table provides evidence for network policy
validation and enforcement.

### Important Limitation

The table records denials only.

It does not contain a complete record of all
successful outbound network connections.

### Main Columns

| Column | Purpose |
|---|---|
| `access_type` | Identifies simulated or actual denial |
| `destination` | Identifies the attempted destination |
| `destination_type` | Classifies the destination |
| `network_source_type` | Identifies the workspace product generating traffic |

Additional fields may be available depending
on the current system table schema.

## 20. Network Access Types

The `access_type` column identifies whether
a network policy denial was simulated or enforced.

### DRY_RUN_DENIAL

    access_type = DRY_RUN_DENIAL

Indicates traffic that would have been blocked
if the policy had been enforced.

The network policy itself does not block
the connection in dry-run mode.

### DROP

    access_type = DROP

Indicates traffic that was actually blocked
by an enforced network policy.

### Access Type Comparison

| Access Type | Policy Mode | Traffic Blocked by Policy |
|---|---|---|
| `DRY_RUN_DENIAL` | DRY_RUN | No |
| `DROP` | ENFORCED | Yes |

### Core Distinction

    DRY_RUN_DENIAL
        = Would have been blocked

    DROP
        = Was actually blocked

## 21. Network Destination Types

The `destination_type` column identifies
the category of the attempted destination.

| Destination Type | Meaning |
|---|---|
| `DNS` | Domain-based destination |
| `IP` | IP address destination |
| `STORAGE` | Storage resource destination |

### Network Source Type

The `network_source_type` column identifies
which workspace product generated the traffic.

This helps determine which workload category
requires a particular external dependency.

### Investigation Example

    Destination: External Package Repository

    Destination Type: DNS

    Access Type: DRY_RUN_DENIAL

    Investigation:
        Determine whether the repository is
        an approved workload dependency.

## 22. Querying Network Policy Denials

### View Recorded Denials

    SELECT
        access_type,
        destination,
        destination_type,
        network_source_type
    FROM system.access.outbound_network;

### Identify Potential Denials

    SELECT
        destination,
        destination_type,
        network_source_type,
        COUNT(*) AS denial_count
    FROM system.access.outbound_network
    WHERE access_type = 'DRY_RUN_DENIAL'
    GROUP BY
        destination,
        destination_type,
        network_source_type
    ORDER BY denial_count DESC;

This query helps identify destinations that
would be blocked by the proposed policy.

### Identify Actual Blocked Traffic

    SELECT
        destination,
        destination_type,
        network_source_type,
        COUNT(*) AS drop_count
    FROM system.access.outbound_network
    WHERE access_type = 'DROP'
    GROUP BY
        destination,
        destination_type,
        network_source_type
    ORDER BY drop_count DESC;

This query helps investigate actual network
policy violations after enforcement.

### Production Consideration

Operational queries should also filter by
the relevant workspace and observation period
using the available system table fields.

Historical denials from previous policy versions
should not be confused with current policy behavior.

## 23. Safe Network Policy Rollout

The recommended rollout strategy follows
a dry-run-then-enforce approach.

### Rollout Workflow

    Define Restricted Network Policy
        |
        v
    Explicitly Enable DRY_RUN
        |
        v
    Read Back and Validate Policy
        |
        v
    Attach Policy to Workspace
        |
        v
    Execute Representative Workloads
        |
        v
    Query system.access.outbound_network
        |
        v
    Analyze DRY_RUN_DENIAL Events
        |
        v
    Update Approved Destinations
        |
        v
    Repeat Validation
        |
        v
    Switch to ENFORCED
        |
        v
    Monitor DROP Events
        |
        v
    Validate Production Workloads

### Step 1 - Define Restricted Policy

Identify expected destinations, storage resources,
and private connectivity requirements.

### Step 2 - Enable Dry-Run

Explicitly configure:

    enforcement_mode = DRY_RUN

Read the policy back to confirm its configuration.

### Step 3 - Execute Representative Workloads

Run workloads covering expected production behavior:

- ETL pipelines;
- Scheduled jobs;
- Interactive workloads;
- Package installation;
- External API integrations;
- Storage operations.

### Step 4 - Analyze Potential Denials

Query:

    system.access.outbound_network

Filter:

    access_type = 'DRY_RUN_DENIAL'

Classify each destination as:

- Approved dependency;
- Unauthorized destination;
- Unknown destination requiring investigation.

### Step 5 - Refine the Allow-List

Add legitimate destinations after validating
their business and technical requirements.

Do not automatically approve every destination
observed during dry-run.

### Step 6 - Enforce the Policy

After validating representative workloads,
change the enforcement mode to:

    enforcement_mode = ENFORCED

### Step 7 - Monitor Actual Denials

Investigate:

    access_type = 'DROP'

Confirm that remaining blocked destinations
are those the organization intended to restrict.

## 24. Validating Policy Effectiveness

The outbound network system table records
only simulated or actual denials.

It does not record allowed traffic.

### Incorrect Interpretation

    No DROP Events
        = All Workloads Are Working

This conclusion is not necessarily valid.

An absence of denial events could also mean
that the relevant workloads were not executed
or that events are not yet available.

### Correct Validation

    No Unexpected Denials
        +
    Successful Representative Workloads
        +
    Expected Denials for Unauthorized Destinations
        =
    Evidence of Correct Policy Behavior

### Validation Matrix

| Observation | Interpretation |
|---|---|
| Approved destination generates `DRY_RUN_DENIAL` | Allow-list requires review |
| Unauthorized destination generates `DRY_RUN_DENIAL` | Expected potential restriction |
| Approved destination generates `DROP` | Potential production over-blocking |
| Unauthorized destination generates `DROP` | Expected enforcement |
| No denial for an approved destination and workload succeeds | Evidence of correct authorization |
| No denial events and no workload execution | Insufficient validation |

### Core Rule

The absence of legitimate production destinations
from denial records must be corroborated by
successful workload execution.

## 25. Serverless Data Exfiltration Protection

Serverless networking combines connectivity,
destination restrictions, resource authorization,
and governance.

### Defense-in-Depth Architecture

    Serverless Compute
        |
        |-- Layer 1: NCC Private Endpoint Rules
        |       Private resource connectivity
        |
        |-- Layer 2: Egress Network Policies
        |       Approved destination restrictions
        |
        |-- Layer 3: AWS Resource Policies
        |       Resource and network path restrictions
        |
        |-- Layer 4: Unity Catalog
        |       Data and credential authorization
        |
        |-- Layer 5: Audit and Monitoring
                Security visibility and investigation

### Security Control Mapping

| Threat | Primary Security Control |
|---|---|
| Unauthorized internet destination | Egress Network Policy |
| Unauthorized storage destination | Restricted storage targets |
| Public network exposure of private resources | NCC Private Endpoint Rules |
| S3 access through unauthorized network paths | S3 Bucket Policy |
| Unauthorized table access | Unity Catalog |
| Excessive credential privileges | IAM and Unity Catalog |
| Unexpected outbound network denial | Outbound Network System Table |
| Unexpected AWS IAM role usage | AWS CloudTrail |

No individual mechanism provides complete
data exfiltration protection.

## 26. Classic vs. Serverless Exfiltration Controls

The underlying networking models differ,
but both architectures require layered security.

| Security Objective | Classic Compute | Serverless Compute |
|---|---|---|
| Network ownership | Customer-controlled or Databricks-managed VPC | Databricks-managed infrastructure |
| Internet egress restrictions | Firewall FQDN rules | Egress Network Policies |
| Private resource access | Customer VPC endpoints | NCC Private Endpoint Rules |
| Storage restrictions | Endpoint and bucket policies | Network policies and bucket policies |
| Data governance | Unity Catalog | Unity Catalog |
| Credential authorization | IAM and UC | IAM and UC |
| Security monitoring | Audit logs and CloudTrail | Audit logs, outbound network table and CloudTrail |
| Safe policy rollout | Firewall testing and staged deployment | DRY_RUN followed by ENFORCED |

### Core Distinction

    Classic Network Security
        = Control the infrastructure and traffic paths

    Serverless Network Security
        = Configure private connectivity and
          authorized outbound destinations

## 27. Recommended Production Architecture

    Databricks Account
        |
        AWS Region
        |
        |-- Production NCC
        |       |
        |       |-- S3 Private Endpoint Rules
        |       |
        |       |-- AWS Service Private Endpoint Rules
        |       |
        |       |-- Customer NLB Endpoint Rules
        |
        |-- Restricted Egress Network Policy
        |       |
        |       |-- Approved FQDNs
        |       |
        |       |-- Approved Storage Targets
        |       |
        |       |-- ENFORCED
        |
        v
    Production Workspace
        |
        Serverless Compute
        |
        |-- Private S3 Connectivity
        |
        |-- Supported Private AWS Services
        |
        |-- Internal APIs via PrivateLink
        |
        |-- Approved External Destinations
        |
        |-- Unity Catalog Governance
        |
        v
    Security Monitoring
        |
        |-- system.access.outbound_network
        |
        |-- system.access.audit
        |
        |-- AWS CloudTrail
        |
        v
    Security Alerts and Incident Investigation

This architecture combines:

- Private connectivity;
- Restricted outbound communication;
- Centralized governance;
- Resource-level authorization;
- Continuous security monitoring.

## 28. Serverless Networking Troubleshooting

| Symptom | Potential Cause | Investigation |
|---|---|---|
| HTTP 403 after stable IP deprecation | Outdated firewall allow-list | Verify published egress IPs |
| Private S3 resource unreachable | Missing or unavailable endpoint rule | Review NCC configuration |
| Internal API unreachable | NLB or endpoint service issue | Check target health and endpoint status |
| Serverless cannot access an approved bucket | IAM, bucket policy or network restriction | Review authorization layers |
| Workloads fail immediately after policy attachment | Default ENFORCED mode | Read policy enforcement configuration |
| Legitimate dependency generates `DRY_RUN_DENIAL` | Missing approved destination | Review and refine allow-list |
| Production destination generates `DROP` | Policy over-blocking | Investigate enforced policy |
| No successful traffic records | Denial-only system table | Validate actual workload execution |
| Classic PrivateLink works but Serverless fails | Different networking architecture | Configure Serverless NCC |
| Unexpected networking costs | Private connectivity or supporting AWS charges | Review billing and usage |

### Recommended Investigation Order

1. Identify whether the workload uses Classic
   or Serverless Compute.
2. Identify the destination and required network path.
3. Verify workspace NCC association.
4. Verify private endpoint availability.
5. Verify published egress IPs when applicable.
6. Review Egress Network Policy configuration.
7. Query `system.access.outbound_network`.
8. Review AWS resource and IAM policies.
9. Review Unity Catalog privileges.
10. Validate workload execution.

## 29. Serverless Networking Best Practices

- Treat Classic and Serverless networking separately.
- Organize NCCs according to connectivity requirements.
- Associate NCCs with the appropriate regional workspaces.
- Monitor NCC and private endpoint limits.
- Avoid deprecated legacy stable IP lists.
- Automate consumption of published egress IP addresses.
- Prefer private endpoints for sensitive resources.
- Verify private endpoint feature availability.
- Use NLB-based PrivateLink for supported internal services.
- Restrict sensitive S3 buckets to approved network paths.
- Maintain least-privilege IAM permissions.
- Enforce Unity Catalog governance.
- Prefer Restricted Access for regulated production.
- Explicitly configure DRY_RUN before policy validation.
- Read policy configurations back before attachment.
- Execute representative production workloads.
- Investigate DRY_RUN_DENIAL events.
- Approve only legitimate destinations.
- Enforce policies after successful validation.
- Monitor DROP events continuously.
- Corroborate denial records with workload execution.
- Evaluate private connectivity costs.
- Manage networking configurations through automation.

## 30. Key Takeaways

- Serverless Compute runs in Databricks-managed
  AWS infrastructure.
- Customer-managed VPC tools do not directly apply
  to Serverless Compute.
- NCCs are account-level, regional objects.
- An NCC defines how Serverless Compute connects
  to external resources.
- Each NCC supports up to 50 workspaces according
  to the course material.
- Each account supports up to 20 NCCs per region.
- Regional private endpoint limits must be considered.
- Legacy Serverless stable IP lists were deprecated
  on May 25, 2026, according to the course.
- Outdated IP allow-lists may cause HTTP 403 responses.
- Published JSON egress IP lists replace manually
  maintained legacy stable IP lists.
- Automate consumption of published IP addresses.
- NCC Private Endpoint Rules provide private connectivity.
- Private endpoint rules to AWS-managed resources
  are Public Preview, Enterprise, and gated according
  to the course material.
- Supported private targets include S3 and other
  AWS-managed services.
- Internal customer services can use the NLB
  and PrivateLink endpoint service pattern.
- S3 bucket policies can restrict access to approved
  private network paths.
- Private connectivity introduces additional costs.
- Egress Network Policies govern allowed destinations.
- Full Access permits unrestricted outbound access
  from the network policy perspective.
- Restricted Access limits outbound destinations.
- DRY_RUN evaluates restrictions without blocking traffic.
- ENFORCED actively blocks unauthorized traffic.
- The default enforcement mode is ENFORCED.
- DRY_RUN must be explicitly configured and verified.
- `system.access.outbound_network` records denials only.
- `DRY_RUN_DENIAL` identifies potential blocked traffic.
- `DROP` identifies actually blocked traffic.
- Destination types include DNS, IP, and STORAGE.
- `network_source_type` identifies the originating
  workspace product.
- Safe rollout requires dry-run, investigation,
  allow-list refinement, enforcement, and monitoring.
- Absence of denials must be corroborated by
  successful workload execution.

## 31. Important Terminology

| Acronym | Meaning |
|---|---|
| NCC | Network Connectivity Configuration |
| VPC | Virtual Private Cloud |
| NLB | Network Load Balancer |
| FQDN | Fully Qualified Domain Name |
| DNS | Domain Name System |
| IP | Internet Protocol |
| IAM | Identity and Access Management |
| UC | Unity Catalog |
| S3 | Simple Storage Service |
| RDS | Relational Database Service |
| KMS | Key Management Service |
| GA | General Availability |
| JSON | JavaScript Object Notation |
| API | Application Programming Interface |
| IaC | Infrastructure as Code |
| AZ | Availability Zone |
| HTTP | Hypertext Transfer Protocol |

## 32. Core Concepts to Remember

    Serverless Compute
        = Compute hosted in Databricks-managed infrastructure

    NCC
        = How Serverless Compute reaches resources

    Egress Network Policy
        = What Serverless Compute may reach

    NCC Scope
        = Account-level and regional

    NCC Workspace Limit
        = 50 workspaces per NCC

    NCC Regional Limit
        = 20 NCCs per region per account

    Legacy Stable IP Deprecation
        = May 25, 2026

    Published JSON Egress IP List
        = Replacement for legacy IP allow-listing

    Private Endpoint Rule
        = Private Serverless resource connectivity

    NLB + Endpoint Service
        = Private access to supported customer services

    S3 Bucket Policy
        = Resource and network path authorization

    Full Access
        = Unrestricted outbound network policy

    Restricted Access
        = Explicitly permitted destinations

    DRY_RUN
        = Evaluate without blocking

    ENFORCED
        = Evaluate and block unauthorized traffic

    Default Enforcement Mode
        = ENFORCED

    system.access.outbound_network
        = Serverless outbound denial evidence

    DRY_RUN_DENIAL
        = Traffic that would have been blocked

    DROP
        = Traffic that was actually blocked

    destination_type
        = DNS, IP, or STORAGE

    network_source_type
        = Originating workspace product

    Safe Policy Rollout
        = Dry-Run
        + Investigate
        + Refine
        + Enforce
        + Monitor

    Correct Policy Validation
        = No Unexpected Denials
        + Successful Workloads
        + Expected Unauthorized Traffic Restrictions

    Serverless Network Security
        = NCC
        + Private Endpoint Rules
        + Egress Network Policies
        + AWS Resource Policies
        + Unity Catalog
        + Audit and Monitoring

## 33. Study Notes

This summary is based on the supplied lecture material.

The extended architecture diagrams, SQL queries,
environment organization strategy, troubleshooting
framework, and security comparisons were added to
reinforce practical understanding.

The most important assessment concepts are:

- Distinguishing NCCs from Egress Network Policies;
- Understanding the legacy stable IP deprecation;
- Knowing when to use published IPs or private endpoints;
- Understanding the NLB PrivateLink pattern;
- Distinguishing Full Access from Restricted Access;
- Remembering that ENFORCED is the default;
- Distinguishing DRY_RUN_DENIAL from DROP;
- Remembering that the outbound network table
  contains denials only;
- Understanding the dry-run-then-enforce rollout;
- Separating Classic and Serverless networking.

Feature availability, deprecation dates, regional limits,
pricing, supported private endpoint targets, and system
table schemas reflect the supplied course material
and have not been independently verified.

Always consult current Databricks documentation
before production implementation.