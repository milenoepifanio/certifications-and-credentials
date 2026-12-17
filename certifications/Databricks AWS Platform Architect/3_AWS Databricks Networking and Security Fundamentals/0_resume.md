# Module 3 - Networking, Security and Compliance on AWS

## 3.1 - Customer-Managed VPC

Classic Compute runs in the customer AWS account. A customer-managed VPC provides control over routing, security groups, private connectivity and egress inspection. A Databricks-managed VPC cannot later be converted into a customer-managed VPC; migration requires a replacement workspace.

### Network Requirements

- Enable both VPC DNS support and DNS hostnames.
- Provide at least two private subnets in different Availability Zones, with subnet CIDRs between /17 and /26.
- Prefer dedicated subnets and security groups for production workspaces. Shared subnets require capacity planning across all workloads; network configuration objects cannot be reused across workspaces.
- Secure Cluster Connectivity (SCC) eliminates public IPs on Classic Compute nodes and inbound control-plane connections, but does not eliminate internal node-to-node traffic.
- Provide approved outbound connectivity through NAT or a firewall. S3 gateway endpoints and STS/Kinesis interface endpoints are recommended where applicable.

### Subnet Capacity

Each compute node consumes two IP addresses. AWS reserves five addresses per subnet. The theoretical maximum is `floor((2^(32-prefix)-5)/2)` nodes.

| Subnet | Theoretical maximum nodes |
|---|---:|
| /26 | 29 |
| /24 | 125 |
| /21 | 1,021 |
| /17 | 16,381 |

Account for drivers, workers, concurrent clusters, autoscaling, other ENIs and uneven AZ utilization. These are theoretical limits, not guaranteed capacity. To expand a customer-managed network, provision suitable subnets and update the workspace network configuration according to supported procedures.

### Security Groups and Ports

Allow all TCP and UDP traffic between members of the workspace security group in both ingress and egress. Terraform configurations that remove default outbound rules can accidentally break internal cluster communication.

| TCP port | Purpose |
|---|---|
| 443 | HTTPS |
| 8443, 8445 | Compute/control-plane API communication |
| 8444 | Unity Catalog logging and lineage |
| 8446-8451 | Reserved connectivity requirements |
| 3306 | Legacy Hive metastore, where applicable |
| 6666 | PrivateLink SCC relay |
| 2443 | FIPS connectivity for CSP |
| 5432 | Lakebase, where applicable |
| 53 (TCP/UDP) | Custom DNS, where applicable |

Verify current regional port requirements before production deployment. A cluster appearing RUNNING while executors fail to register can indicate missing self-referencing egress rules.

## 3.2 - Egress Control and Inspection

### Egress Architecture

| Pattern | Appropriate use |
|---|---|
| NAT-only | Simple development or sandbox connectivity; no destination-level inspection |
| Centralized inspection | Production workloads requiring consistent outbound controls |
| Direct Connect | Private connectivity to on-premises resources; encryption is a separate consideration |

A hub-and-spoke architecture routes workspace VPC outbound traffic through Transit Gateway to an inspection VPC containing AWS Network Firewall or a network virtual appliance, followed by NAT and an internet gateway for approved public traffic. Ensure symmetric routing for stateful inspection and prevent unintended bypass routes.

- Prefer FQDN-based firewall allow-lists over hard-coded control-plane IP addresses, which can change.
- Allow required regional Databricks services, SCC, artifact repositories and approved workload dependencies.
- S3 gateway endpoints and STS/Kinesis interface endpoints provide private AWS service connectivity and may bypass internet inspection.
- Endpoint policies restrict permitted principals, actions and resources; they do not independently grant IAM permissions.
- S3 endpoint policies must permit required Databricks-operated regional artifact/system buckets as well as customer buckets. Overly restrictive policies can prevent cluster startup.

### Defense in Depth

| Control | Responsibility |
|---|---|
| SCC | Reduce inbound exposure |
| Firewall FQDN rules | Restrict arbitrary internet destinations |
| VPC endpoint policies | Restrict AWS service access, including attacker-controlled S3 buckets |
| IAM and Unity Catalog | Authorize credentials and data access |
| Audit logs and CloudTrail | Detect and investigate activity |

Private connectivity does not imply unrestricted authorization, and audit logs do not prevent exfiltration by themselves.

## 3.3 - AWS PrivateLink

Classic PrivateLink prerequisites in the course: Enterprise tier, customer-managed VPC and SCC.

| Feature | Front-end PrivateLink | Back-end PrivateLink |
|---|---|---|
| Path | Users/applications to workspace | Classic Compute to control plane |
| Endpoints | Workspace service | Workspace/REST API and SCC relay |
| Ports | TCP 443 | TCP 443 and 6666 |
| Association | Private Access Settings (PAS) | Workspace network configuration |

Create regional AWS interface endpoints, configure their security groups, register them in the Databricks account, and associate them with the appropriate configuration. AWS endpoint creation alone is insufficient. Front-end endpoints can reside in a transit VPC reachable through corporate VPN or Direct Connect.

### Private Access Settings (PAS)

| PAS attached | `public_access_enabled` | `private_access_level` | Result |
|---|---|---|---|
| No | N/A | N/A | Public workspace; private front-end access denied |
| Yes | `true` | `ACCOUNT` | Public and eligible registered account endpoints |
| Yes | `true` | `ENDPOINT` | Public and explicitly approved endpoints |
| Yes | `false` | `ACCOUNT` | Private-only through eligible registered account endpoints |
| Yes | `false` | `ENDPOINT` | Private-only through explicitly approved endpoints |

The default `public_access_enabled` is `false` when PAS is attached. This is different from having no PAS. Public access, when enabled, can be restricted using IP access lists.

### Safe Deployment

1. Configure and validate back-end PrivateLink.
2. Configure and register the front-end endpoint.
3. Configure private DNS using appropriate Route 53 private hosted zones, resolvers and corporate conditional forwarding.
4. Keep public access enabled during migration until private workspace access, SSO and administrative access are validated.
5. Disable public access and verify connectivity again.

For new automated deployments, validate endpoint readiness and DNS prerequisites before creating the workspace with its final private-only PAS, then test the actual workspace and authentication.

An air-gapped-style architecture combines both PrivateLink directions, `public_access_enabled=false`, `private_access_level=ENDPOINT`, restricted internet egress and required private AWS endpoints. PrivateLink alone does not eliminate package repository, identity provider or external API dependencies. This is network isolation, not physical isolation.

### Troubleshooting

| Symptom | Check |
|---|---|
| Workspace inaccessible after disabling public access | Front-end endpoint, DNS, routing, PAS |
| Workspace hostname resolves publicly | Private DNS and conditional forwarding |
| Cluster cannot reach control plane | Back-end REST API endpoint registration and association |
| SCC relay failure | TCP 6666 and endpoint security group |
| Private endpoint denied | PAS endpoint authorization |
| Workspace loads but login fails | SSO and identity provider connectivity |
| Serverless private resource unreachable | NCC, not Classic back-end endpoints |

## 3.4 - Serverless Networking

Serverless Compute runs in Databricks-managed infrastructure. Customer VPC route tables, security groups and Classic back-end PrivateLink endpoints do not directly govern it.

### Network Connectivity Configuration (NCC)

NCC is an account-level, regional object defining how Serverless Compute reaches external resources. Multiple workspaces can share an NCC; separate NCCs can isolate environments and reduce configuration blast radius.

| Course limit | Value |
|---|---:|
| Workspaces per NCC | 50 |
| NCCs per region per account | 20 |
| S3 private endpoints per region | 30 |
| Customer VPC resource private endpoints per region | 100 |

Legacy stable IP lists, including addresses copied from NCC default rules, were deprecated on May 25, 2026 according to the course. Stale allow-lists can cause HTTP 403. Automate synchronization from the published regional JSON egress IP list instead. Public IP allow-listing is not private connectivity.

### Private Connectivity

- NCC private endpoint rules connect Serverless Compute to supported AWS resources such as S3, DynamoDB, RDS and Redshift. AWS-managed resource private endpoint rules are Enterprise, gated Public Preview in the course material.
- Customer VPC services can use a Network Load Balancer, AWS PrivateLink endpoint service and NCC private endpoint rule.
- Validate endpoint acceptance, target health, DNS and application authorization.
- S3 bucket policies can require an approved endpoint using `aws:SourceVpce`, but must account for legitimate Classic, Serverless and administrative access paths.
- Private endpoints do not replace IAM, KMS, bucket policies or Unity Catalog grants. Private connectivity and supporting AWS infrastructure can incur additional costs.

### Egress Network Policies

NCC defines **how** Serverless reaches resources; Egress Network Policy defines **what** destinations it may reach. Policies are account-level and assigned to workspaces.

| Access mode | Behavior |
|---|---|
| Full Access (default) | No outbound destination restrictions from the network policy itself |
| Restricted Access | Only approved FQDNs, storage targets and applicable NCC private endpoints |

| Enforcement mode | Behavior | Audit event |
|---|---|---|
| `DRY_RUN` | Evaluates without blocking | `DRY_RUN_DENIAL` |
| `ENFORCED` (default) | Blocks unauthorized traffic | `DROP` |

Explicitly configure `DRY_RUN` and read back the policy before attaching it. Omitting the enforcement mode defaults to `ENFORCED` and can immediately break workloads.

### Monitoring and Safe Rollout

`system.access.outbound_network` records denials only, not successful outbound traffic. Relevant columns: `access_type`, `destination`, `destination_type` (DNS, IP, STORAGE), and `network_source_type` (originating workspace product).

```sql
SELECT destination, destination_type, network_source_type, COUNT(*) AS denial_count
FROM system.access.outbound_network
WHERE access_type = 'DRY_RUN_DENIAL'
GROUP BY destination, destination_type, network_source_type
ORDER BY denial_count DESC;
```

Use `DROP` instead to investigate actual blocks. Filter by relevant workspace and observation period in operational queries.

Safe rollout: define Restricted Access → explicitly set DRY_RUN → verify configuration → attach → execute representative workloads → investigate potential denials → approve only legitimate dependencies → enforce → monitor DROP events and workload success. No denials alone do not prove successful connectivity or policy effectiveness.

## 3.5 - Customer-Managed Keys

Workspace-level CMK requires Enterprise tier according to the course. Register an account-level key configuration referencing the AWS KMS key ARN, alias and encryption use case. Keys remain in the customer AWS account; the KMS policy authorizes Databricks usage.

| Resource | Encryption configuration |
|---|---|
| Notebooks, revisions, secrets, SQL history, dashboards, Genie assets, Git credentials | Managed Services Key |
| Serverless workspace default storage | Managed Services Key |
| Classic workspace root S3 bucket | Workspace Storage Key |
| Classic Compute EBS volumes | Optional Workspace Storage Key encryption |
| Customer-owned Unity Catalog storage | Separate S3 SSE-KMS configuration |
| Lakebase | Lakebase-specific CMK |

A Serverless workspace requires only the Managed Services Key for workspace-level CMK. Classic workspace encryption can use both key configuration types. The same KMS key can serve both purposes, but separate keys provide independent revocation and rotation boundaries.

### Authorization and Lifecycle

- Managed Services permissions include `kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey*` and `kms:DescribeKey` for the documented principal.
- Workspace Storage encryption requires appropriate S3/KMS authorization and additional EC2/EBS grant permissions when EBS encryption is enabled.
- Unity Catalog customer S3 storage requires the relevant storage credential role and KMS key policy authorization, including applicable `kms:Decrypt` and `kms:GenerateDataKey*` permissions.
- Disabling a key or removing authorization can make protected data inaccessible; timing may depend on caching and service behavior. Permanent deletion can make data unrecoverable.
- Automatic KMS key rotation is different from replacing a configured key ARN.
- Prefer configuring CMK at workspace creation. Adding it later requires terminating running compute; Workspace Storage Key updates can take up to 24 hours according to the course.
- Use change control and CloudTrail/EventBridge alerts for `PutKeyPolicy`, `DisableKey`, `ScheduleKeyDeletion`, `CreateGrant` and `RevokeGrant`.

## 3.6 - Compliance Posture on AWS

Compliance Security Profile (CSP) enforces a hardened workspace baseline. Enhanced Security Monitoring (ESM) provides additional host-level telemetry and security logs. Automatic Cluster Update supports ongoing infrastructure maintenance.

### CSP Controls

| Control | Requirement |
|---|---|
| Compute images | CIS Level 1 hardened |
| Cryptography | FIPS 140 validated modules |
| Compute instances | AWS Nitro-based supported instances |
| Transport encryption | TLS 1.2 or higher |
| FIPS network connectivity | TCP 2443 egress |

CSP and ESM are billed through the Enhanced Security and Compliance add-on or Mission Critical add-on according to the course. Do not confuse Enterprise tier with add-on entitlement. Review compute policies, pools, fleet selections, network rules and costs before enabling CSP.

### Compliance Standards and Deployment

Examples include HIPAA, PCI-DSS, FedRAMP Moderate/High, IRAP, HITRUST, C5, K-FSI, ISMAP, TISAX, CCCS Medium, UK Cyber Essentials Plus and DoD IL5.

- GovCloud workspaces have CSP enabled by default.
- FedRAMP High is associated with GovCloud deployments in the course.
- DoD IL5 is exclusive to Databricks for AWS GovCloud DoD (`us-gov-west-1`).
- Treat CSP as a one-way architectural decision: after regulated data has been processed, CSP and individual standards cannot be removed according to the course. Reverting requires a replacement workspace and governed migration.
- Account-level defaults can enforce CSP, ESM and Automatic Cluster Update on new workspaces; inventory existing workspaces separately.

### Authentication

Scoped PATs became GA in April 2026 according to the course, including announced support for CSP workspaces. Automatic scoping is a preview capability that narrows tokens based on observed API usage. Inventory broad PAT integrations and validate infrequent operations before narrowing scopes. Token scopes do not grant permissions beyond the identity's privileges. Prefer short-lived OAuth where supported.

### Audit Evidence

| Source | Evidence |
|---|---|
| `system.access.audit` | Databricks platform activity and principals |
| S3 audit delivery | Customer-retained Databricks audit evidence |
| AWS CloudTrail | AWS API activity, role assumptions, KMS and infrastructure changes |
| ESM logs | Additional host-level security telemetry |
| AWS Config | Resource configuration history and rule evaluations |

CloudTrail S3 object-level events require data event configuration. Collect CSP enablement and standards, audit delivery, CMK, network settings, compute policies and change approvals. Map controls to official compliance documentation and rehearse evidence collection. CSP does not automatically configure PrivateLink, CMK or Unity Catalog, and does not establish organizational compliance by itself.

## Exam Cheat Sheet

| Requirement or symptom | Key answer |
|---|---|
| Customer control of Classic networking | Customer-managed VPC |
| No public IPs on Classic nodes | SCC |
| Cluster running but executors fail | Check self-referencing SG ingress and egress |
| /26 subnet capacity | 29 theoretical nodes |
| Central outbound inspection | TGW + inspection VPC + firewall |
| Changing regional service IPs | FQDN allow-list |
| Private user access | Front-end PrivateLink + PAS + private DNS |
| Private Classic control-plane access | Back-end REST API and SCC relay endpoints |
| SCC relay PrivateLink port | TCP 6666 |
| Strict private-only front-end access | PAS false + ENDPOINT |
| Serverless private resource access | NCC private endpoint rule |
| Serverless outbound destination restrictions | Restricted Egress Network Policy |
| Safe network policy testing | Explicit DRY_RUN |
| Simulated versus actual denial | DRY_RUN_DENIAL versus DROP |
| Serverless network denial table | system.access.outbound_network |
| Control-plane and default storage CMK | Managed Services Key |
| Classic root bucket and optional EBS CMK | Workspace Storage Key |
| Customer S3 data lake encryption | Separate SSE-KMS configuration |
| FIPS connectivity | TCP 2443 |
| Hardened compliance baseline | CSP |
| Host security telemetry | ESM |
| AWS configuration history | AWS Config |
| AWS API activity | CloudTrail |

## 20 Potential Exam Traps

1. Databricks-managed VPCs cannot be converted to customer-managed VPCs in place.
2. Each Classic Compute node consumes two subnet IP addresses, not one.
3. SCC does not eliminate internal cluster communication requirements.
4. Self-referencing security group ingress alone is insufficient when outbound traffic is restricted.
5. S3 endpoint policies must allow required Databricks system/artifact buckets, not only customer data buckets.
6. Endpoint policies restrict access; they do not independently grant permissions.
7. Front-end and back-end PrivateLink protect different paths.
8. Back-end PrivateLink requires both REST API and SCC relay endpoints, registered and associated with the network configuration.
9. No PAS is different from PAS attached with default public access disabled.
10. Do not disable public access before validating private DNS, SSO and administrative access.
11. Classic back-end PrivateLink does not provide Serverless private connectivity.
12. NCC provides connectivity; Egress Network Policy governs allowed destinations.
13. Published egress IP allow-lists are not private endpoints.
14. Restricted network policies default to ENFORCED, not DRY_RUN.
15. DRY_RUN_DENIAL is simulated; DROP is an actual block. The outbound network table records only denials.
16. Managed Services CMK covers Serverless default storage, but not every customer-owned S3 bucket.
17. Workspace Storage CMK optionally covers Classic EBS; it does not cover Serverless EBS.
18. Revoking a KMS key can disrupt workloads, and deleting it can make data unrecoverable.
19. CSP is effectively irreversible after regulated data processing and restricts compute to supported Nitro instances; TCP 2443 must be available.
20. CSP does not automatically establish organizational compliance, and account defaults should not be assumed to retrofit existing workspaces.

## Study Notes

This consolidated summary is based on the six supplied study files. The last two source headings were labeled 4.1 and 4.2; they are grouped here as 3.5 and 3.6 to follow the Module 3 sequence. The exam traps are study interpretations, not official assessment questions. Product-specific limits, dates, availability, pricing, ports and policy requirements have not been independently verified against current documentation.
