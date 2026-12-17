# 3.2 - Egress Control and Inspection

## 1. Egress Control Overview

Egress control determines which external services,
networks, and destinations Databricks compute nodes
are allowed to access.

A NAT-only architecture provides outbound connectivity
but does not enforce destination-level restrictions
by itself.

Production and regulated environments require
additional security layers to prevent:

- Unauthorized external communication;
- Data exfiltration;
- Access to unauthorized S3 buckets;
- Downloads from untrusted package repositories;
- Unauthorized credential usage;
- Governance bypass.

The recommended architecture combines network security,
AWS endpoint policies, Unity Catalog, and auditing.

## 2. NAT-Only vs. Inspected Egress

### NAT-Only Architecture

    Databricks Compute
        |
        v
    NAT Gateway
        |
        v
    Internet

### Characteristics

- Simple deployment;
- Lower architectural complexity;
- No centralized traffic inspection;
- No destination-level filtering by NAT itself;
- Suitable for sandbox environments;
- Limited protection against data exfiltration.

A NAT Gateway provides outbound connectivity,
not a complete network security solution.

### Inspected Egress Architecture

    Databricks Compute
        |
        v
    Transit Gateway
        |
        v
    Inspection VPC
        |
        v
    Network Firewall
        |
        v
    NAT Gateway
        |
        v
    Approved Internet Destinations

### Characteristics

- Centralized traffic inspection;
- Destination filtering;
- Consistent security policies;
- Controlled internet access;
- Improved network observability;
- Greater architectural complexity;
- Suitable for regulated production environments.

### Architecture Comparison

| Feature | NAT-Only | Inspected Egress |
|---|---|---|
| Internet connectivity | Yes | Yes |
| Centralized inspection | No | Yes |
| FQDN filtering | No | Yes |
| Destination restrictions | Limited | Supported |
| Operational complexity | Lower | Higher |
| Infrastructure costs | Generally lower | Generally higher |
| Exfiltration protection | Limited | Stronger |
| Recommended environment | Sandbox | Regulated production |

## 3. Hub-and-Spoke Network Architecture

A Hub-and-Spoke architecture centralizes network
inspection across multiple Databricks VPCs.

Each Databricks VPC acts as a spoke, while a
dedicated Inspection VPC acts as the central hub.

### Reference Architecture

    Development VPC
        |
        |-- Databricks Cluster Subnets
        |
        v
    AWS Transit Gateway <---- Staging VPC
        ^                         |
        |                         Databricks Clusters
        |
    Production VPC
        |
        |-- Databricks Cluster Subnets

    AWS Transit Gateway
        |
        v
    Inspection VPC
        |
        v
    AWS Network Firewall / NVA
        |
        v
    NAT Gateway
        |
        v
    Internet

### Main Components

- Databricks spoke VPCs;
- Private compute subnets;
- AWS Transit Gateway;
- Centralized Inspection VPC;
- AWS Network Firewall or Network Virtual Appliance;
- NAT Gateway;
- Internet Gateway.

### Benefits

- Centralized security enforcement;
- Shared inspection infrastructure;
- Consistent egress policies;
- Simplified security administration;
- Reduced duplication of firewall infrastructure;
- Improved network governance.

## 4. AWS Transit Gateway

AWS Transit Gateway (TGW) provides centralized
connectivity between VPCs and external networks.

It acts as a regional network routing hub.

### Connected Resources

- Development VPCs;
- Staging VPCs;
- Production VPCs;
- Inspection VPCs;
- On-premises networks;
- Other authorized network environments.

### Routing Strategy

Databricks spoke route tables direct default
outbound traffic to the Transit Gateway.

    Destination: 0.0.0.0/0
    Target: Transit Gateway

The Transit Gateway routes this traffic toward
the Inspection VPC.

The firewall evaluates the traffic before approved
connections are forwarded through the NAT Gateway.

### Traffic Flow

    Databricks Cluster
        |
        v
    Spoke Route Table
        |
        v
    Transit Gateway
        |
        v
    Inspection VPC
        |
        v
    Firewall Inspection
        |
        |-- Allowed --> NAT Gateway --> Internet
        |
        |-- Denied  --> Blocked

More-specific routes, such as those associated
with VPC endpoints, may bypass the internet
inspection path.

This is why endpoint policies are also required.

## 5. Centralized Firewall Inspection

The Inspection VPC contains the infrastructure
responsible for inspecting outbound traffic.

Supported inspection mechanisms include:

- AWS Network Firewall;
- Third-party Network Virtual Appliances (NVAs);
- Enterprise firewall solutions.

### Firewall Responsibilities

- Inspect outbound connections;
- Enforce approved destination lists;
- Block unauthorized internet destinations;
- Restrict external package repositories;
- Generate network security logs;
- Support centralized security monitoring.

### Architectural Considerations

- Maintain symmetric routing through stateful firewalls.
- Prevent unintended inspection bypass paths.
- Configure appropriate Transit Gateway route tables.
- Monitor firewall capacity and availability.
- Maintain consistent security policies across spokes.

## 6. FQDN-Based Egress Filtering

Databricks recommends filtering outbound traffic
using Fully Qualified Domain Names (FQDNs)
rather than fixed IP addresses.

### Why FQDN Filtering?

Databricks infrastructure IP addresses may change
over time.

Documented service domain names provide a more
stable basis for maintaining allow-lists.

### Approved Destination Categories

- Regional Databricks control plane endpoints;
- Secure Cluster Connectivity relay endpoints;
- Databricks artifact repositories;
- Approved package repositories;
- Authorized external APIs;
- Organization-specific services.

### IP Filtering vs. FQDN Filtering

| Feature | IP Filtering | FQDN Filtering |
|---|---|---|
| Filtering identifier | IP address | Domain name |
| Resilience to IP changes | Lower | Higher |
| Maintenance requirements | Higher for dynamic services | Generally lower |
| Databricks endpoint compatibility | Less flexible | Recommended |
| Main use case | Stable network destinations | Cloud service destinations |

### Security Considerations

FQDN filtering is not equivalent to complete
application-level inspection.

Its effectiveness depends on the firewall's
inspection capabilities, protocols, and configuration.

An approved destination may still be misused
if additional authorization controls are missing.

Always use the documented regional Databricks
endpoint list when configuring firewall policies.

## 7. AWS Direct Connect

AWS Direct Connect provides dedicated network
connectivity between on-premises infrastructure
and AWS.

It enables Databricks workloads to access internal
enterprise systems without using the public
internet path.

### Architecture

    On-Premises Network
        |
        |-- Oracle Database
        |-- SQL Server
        |-- Internal APIs
        |-- Enterprise Applications
        |
        v
    AWS Direct Connect
        |
        v
    Direct Connect Gateway
        |
        v
    AWS Transit Gateway
        |
        v
    Databricks VPC
        |
        v
    Databricks Compute

### Common Use Cases

- Accessing on-premises databases;
- Hybrid data ingestion;
- Enterprise ETL pipelines;
- Accessing internal APIs;
- Integrating legacy systems;
- Hybrid cloud data architectures.

### Main Benefits

- Private network connectivity;
- Reduced dependency on public internet routing;
- More predictable network performance;
- Enterprise network integration;
- Support for regulated environments.

Direct Connect does not provide encryption by
default. Additional encryption controls may be
required depending on organizational policies.

## 8. VPC Endpoints

VPC endpoints provide private connectivity
between resources inside a VPC and supported
AWS services.

They serve two important purposes:

1. Keep supported AWS service traffic off the
   public internet and NAT path.
2. Restrict which AWS resources workloads can access
   through endpoint policies, where supported.

### Recommended Baseline Endpoints

| AWS Service | Endpoint Type |
|---|---|
| Amazon S3 | Gateway Endpoint |
| AWS STS | Interface Endpoint |
| Amazon Kinesis | Interface Endpoint |

### Traffic Architecture

    Databricks Compute
        |
        |-- S3 Gateway Endpoint
        |       Amazon S3
        |
        |-- STS Interface Endpoint
        |       AWS STS
        |
        |-- Kinesis Interface Endpoint
        |       Amazon Kinesis
        |
        |-- Transit Gateway
                Inspection VPC
                    |
                    Firewall
                    |
                    NAT Gateway
                    |
                    Internet

AWS service traffic can follow a private path
that does not pass through the centralized
internet firewall.

## 9. VPC Endpoint Policies

Endpoint policies control which AWS resources
and operations can be accessed through an endpoint,
when supported by the corresponding AWS service.

### S3 Endpoint Policy

An S3 endpoint policy can restrict access to:

- Approved customer-owned buckets;
- Approved bucket prefixes;
- Required Databricks-operated buckets;
- Authorized S3 operations;
- Authorized AWS principals.

### Example Policy Scope

    Allowed:
        s3://company-data-lake/
        s3://company-artifacts/
        Required regional Databricks buckets

    Not Allowed:
        Unauthorized external buckets
        Attacker-owned buckets

### Authorization Layers

S3 access may depend on multiple authorization
mechanisms:

- IAM permissions policies;
- S3 bucket policies;
- VPC endpoint policies;
- KMS key policies;
- Unity Catalog privileges.

An endpoint policy does not independently grant
access to an AWS resource.

The request must also satisfy the applicable
IAM and resource authorization requirements.

## 10. Databricks-Operated S3 Buckets

Databricks workloads require access to certain
Databricks-operated S3 buckets.

These buckets may contain:

- Runtime artifacts;
- System data;
- Infrastructure dependencies;
- Other platform-required resources.

The required bucket list varies by AWS region.

### Common Configuration Mistake

    S3 Endpoint Policy
        |
        |-- Customer Buckets: Allowed
        |
        |-- Databricks Buckets: Denied
        |
        v
    Cluster Launch Failure

An endpoint policy that allows only customer-owned
buckets can prevent Databricks clusters from
starting successfully.

### Recommended Configuration

Allow both:

- Required customer-owned S3 buckets;
- Required regional Databricks-operated S3 buckets.

Always consult the current regional documentation
before implementing restrictive endpoint policies.

## 11. Data Exfiltration Protection

Data exfiltration occurs when data is transferred
to an unauthorized external destination.

Potential exfiltration paths include:

- Arbitrary internet hosts;
- Unauthorized external APIs;
- Attacker-controlled S3 buckets;
- Unauthorized package repositories;
- Misuse of approved storage credentials;
- Direct access that bypasses Unity Catalog.

A single security mechanism cannot effectively
address every possible exfiltration path.

Databricks recommends a layered defense architecture.

## 12. Layer 1 - Secure Cluster Connectivity

Secure Cluster Connectivity (SCC) reduces the
inbound network attack surface.

### Security Characteristics

- No public IP addresses on cluster nodes;
- No inbound connections from the control plane;
- Outbound connectivity through the SCC relay;
- Reduced direct exposure to the public internet.

### Architecture

    Databricks Compute
        |
        Outbound Secure Connection
        |
        v
    SCC Relay
        |
        v
    Databricks Control Plane

### Threat Addressed

- Direct inbound access to compute nodes;
- Publicly exposed cluster infrastructure;
- Unnecessary inbound network connectivity.

### Limitation

SCC does not restrict which external destinations
a workload can access through outbound connections.

Internal node-to-node security group rules are
still required.

## 13. Layer 2 - Firewall FQDN Rules

Centralized firewall inspection restricts outbound
internet communication to approved destinations.

### Threat Addressed

- Bulk data exfiltration to arbitrary internet hosts;
- Unauthorized external APIs;
- Unapproved package repositories;
- Unauthorized outbound network connections.

### Example

    Databricks Compute
        |
        v
    Firewall
        |
        |-- Approved Databricks Endpoint --> Allowed
        |
        |-- Approved Package Repository --> Allowed
        |
        |-- Unauthorized Internet Host --> Blocked

### Limitation

The firewall may not inspect traffic routed
directly through private AWS VPC endpoints.

It also cannot independently prevent misuse
of every approved destination.

## 14. Layer 3 - Endpoint Policies

VPC endpoint policies restrict access to AWS
resources through private network paths.

### Threat Addressed

- Data exfiltration to unauthorized S3 buckets;
- Access to attacker-controlled AWS resources;
- Bypassing internet firewall restrictions through
  private AWS connectivity.

### Example

    Databricks Compute
        |
        v
    S3 Gateway Endpoint
        |
        |-- Approved Data Lake Bucket --> Allowed
        |
        |-- Required Databricks Bucket --> Allowed
        |
        |-- Attacker-Owned Bucket --> Blocked

### Limitation

Endpoint policies do not replace:

- IAM permissions;
- S3 bucket policies;
- Unity Catalog governance;
- Firewall inspection;
- Audit monitoring.

They apply to requests that traverse the
corresponding endpoint.

## 15. Layer 4 - Unity Catalog and Audit

Unity Catalog governs access to data, storage
credentials, service credentials, and other
supported securable objects.

### Governance Mechanisms

- Storage Credentials;
- Service Credentials;
- External Locations;
- Catalog and schema privileges;
- Table and volume privileges;
- Principal-level access control.

### Threat Addressed

- Unauthorized data access;
- Excessive credential permissions;
- Credential misuse;
- Insider threats;
- Unauthorized access within approved network paths.

### Audit Mechanisms

The three audit witnesses introduced in Section 2.5
provide complementary monitoring capabilities:

- `system.access.audit`;
- S3 Audit Log Delivery;
- AWS CloudTrail.

### Security Architecture

    User / Service Principal
        |
        v
    Unity Catalog Authorization
        |
        v
    Scoped IAM Credential
        |
        v
    Approved AWS Resource
        |
        v
    Audit and Monitoring

Unity Catalog limits authorized access, while
audit mechanisms provide detection, accountability,
and investigation capabilities.

Auditing alone does not prevent credential misuse.

## 16. Layered Exfiltration Defense Comparison

| Layer | Security Mechanism | Primary Threat Addressed |
|---|---|---|
| Layer 1 | Secure Cluster Connectivity | Inbound network exposure |
| Layer 2 | Firewall FQDN Rules | Unauthorized internet egress |
| Layer 3 | VPC Endpoint Policies | Unauthorized private AWS egress |
| Layer 4 | Unity Catalog + Audit | Unauthorized data access and credential misuse |

### Defense-in-Depth Architecture

    Databricks Compute
        |
        |-- Layer 1: SCC
        |       Reduce inbound exposure
        |
        |-- Layer 2: Firewall
        |       Restrict internet destinations
        |
        |-- Layer 3: Endpoint Policies
        |       Restrict private AWS destinations
        |
        |-- Layer 4: Unity Catalog + Audit
                Govern access and monitor activity

Each layer addresses a different security boundary.

Removing one layer can introduce an attack path
that the remaining layers do not fully cover.

## 17. Threat and Security Control Mapping

| Security Scenario | Primary Security Control |
|---|---|
| Direct inbound connection to a cluster node | SCC |
| Uploading data to an unauthorized internet host | Firewall FQDN Rules |
| Downloading packages from an unauthorized repository | Firewall FQDN Rules |
| Writing data to an unauthorized S3 bucket through a private endpoint | S3 Endpoint Policy |
| Reading a table without appropriate privileges | Unity Catalog |
| Using an unauthorized Service Credential | Unity Catalog `ACCESS` privilege |
| Investigating unexpected IAM role usage | AWS CloudTrail |
| Identifying the Databricks user responsible for an action | `system.access.audit` |
| Preserving long-term security evidence | S3 Audit Log Delivery |
| Accessing an internal on-premises database | Direct Connect + Transit Gateway |

### Important Exam Concept

Understand which security layer addresses each
specific threat.

Do not assume that a firewall, Unity Catalog,
or Secure Cluster Connectivity independently
provides complete exfiltration protection.

## 18. Network Security Troubleshooting

| Symptom | Potential Cause | Investigation |
|---|---|---|
| Cluster cannot start after restricting S3 access | Required Databricks buckets blocked | Review S3 endpoint policy |
| Cluster cannot reach the control plane | Required FQDN blocked | Review firewall allow-list |
| Package installation fails | Repository not authorized | Review approved repository list |
| On-premises database unreachable | Routing or Direct Connect issue | Review TGW routes and connectivity |
| S3 access denied through private connectivity | Endpoint, IAM or bucket policy restriction | Review authorization layers |
| Unexpected internet access | Inspection bypass or incorrect routing | Review spoke and TGW route tables |
| Unexpected S3 destination access | Overly permissive endpoint policy | Review approved bucket resources |
| Unauthorized data access | Excessive Unity Catalog privileges | Review grants and audit logs |
| Intermittent inspected connections | Asymmetric routing | Review firewall and TGW routing |

### Recommended Investigation Order

1. Identify the destination and traffic path.
2. Verify the applicable route tables.
3. Determine whether traffic uses NAT or a VPC endpoint.
4. Review firewall rules when using inspected egress.
5. Review endpoint policies for private AWS traffic.
6. Review IAM and resource policies.
7. Review Unity Catalog privileges.
8. Correlate Databricks audit logs and CloudTrail.

## 19. Recommended Production Architecture

    On-Premises Infrastructure
        |
        v
    AWS Direct Connect
        |
        v
    AWS Transit Gateway
        |
        |-- Development VPC
        |
        |-- Staging VPC
        |
        |-- Production VPC
        |
        |-- Inspection VPC
                |
                AWS Network Firewall
                |
                NAT Gateway
                |
                Internet Gateway
                |
                Approved Internet Destinations

    Databricks Spoke VPCs
        |
        |-- Private Compute Subnets
        |
        |-- Secure Cluster Connectivity
        |
        |-- S3 Gateway Endpoint
        |       Restricted Endpoint Policy
        |
        |-- STS Interface Endpoint
        |
        |-- Kinesis Interface Endpoint
        |
        |-- Unity Catalog
        |
        |-- Audit and Monitoring

This architecture combines:

- Private compute networking;
- Centralized egress inspection;
- Hybrid cloud connectivity;
- Restricted AWS service access;
- Centralized data governance;
- Security auditing.

## 20. Security and Architecture Best Practices

- Use customer-managed VPCs for advanced Classic
  Compute network security requirements.
- Enable Secure Cluster Connectivity.
- Avoid public IP addresses on compute nodes.
- Use centralized inspection for regulated environments.
- Connect Databricks VPCs through Transit Gateway.
- Route internet-bound traffic through the Inspection VPC.
- Prefer FQDN filtering over fixed IP filtering for
  documented Databricks service endpoints.
- Maintain regional Databricks endpoint allow-lists.
- Restrict package repositories to approved sources.
- Use VPC endpoints for supported AWS services.
- Apply restrictive endpoint policies where supported.
- Allow required regional Databricks-operated S3 buckets.
- Prevent unauthorized external S3 bucket access.
- Use Direct Connect for private on-premises integration.
- Apply least-privilege IAM permissions.
- Enforce Unity Catalog governance.
- Monitor Databricks audit logs and AWS CloudTrail.
- Prevent unintended network inspection bypass paths.
- Manage network and security configurations through IaC.
- Regularly review network security policies.

## 21. Key Takeaways

- NAT-only egress provides connectivity but does not
  independently enforce destination-level restrictions.
- Hub-and-Spoke architecture centralizes network inspection.
- Databricks VPCs act as network spokes.
- The Inspection VPC acts as the central security hub.
- Transit Gateway connects spokes, inspection infrastructure,
  and authorized external networks.
- AWS Network Firewall or NVAs inspect outbound traffic.
- FQDN filtering is preferred for dynamic Databricks endpoints.
- Direct Connect provides private on-premises connectivity.
- VPC endpoints keep supported AWS traffic off the NAT path.
- Endpoint policies restrict access to approved AWS resources.
- S3 endpoint policies must allow both customer-owned
  and required regional Databricks-operated buckets.
- Blocking required Databricks buckets can prevent
  cluster startup.
- SCC reduces the inbound network attack surface.
- Firewall rules restrict unauthorized internet egress.
- Endpoint policies restrict unauthorized private AWS egress.
- Unity Catalog limits authorized data and credential access.
- Audit logs provide detection and accountability.
- Effective exfiltration protection requires multiple
  complementary security layers.

## 22. Important Terminology

| Acronym | Meaning |
|---|---|
| VPC | Virtual Private Cloud |
| TGW | Transit Gateway |
| NAT | Network Address Translation |
| IGW | Internet Gateway |
| NVA | Network Virtual Appliance |
| FQDN | Fully Qualified Domain Name |
| SCC | Secure Cluster Connectivity |
| DX | AWS Direct Connect |
| IAM | Identity and Access Management |
| UC | Unity Catalog |
| STS | Security Token Service |
| S3 | Simple Storage Service |
| KMS | Key Management Service |
| SIEM | Security Information and Event Management |
| IaC | Infrastructure as Code |

## 23. Core Concepts to Remember

    NAT Gateway
        = Outbound internet connectivity

    Transit Gateway
        = Centralized network routing

    Hub-and-Spoke
        = Centralized inspection across multiple VPCs

    Inspection VPC
        = Centralized network security infrastructure

    Network Firewall
        = Outbound traffic inspection and filtering

    FQDN Filtering
        = Destination filtering based on domain names

    Direct Connect
        = Dedicated on-premises connectivity to AWS

    VPC Endpoint
        = Private connectivity to supported AWS services

    Endpoint Policy
        = Authorization restrictions on private AWS traffic

    Secure Cluster Connectivity
        = Reduced inbound network exposure

    Unity Catalog
        = Centralized data and credential governance

    Audit Logs
        = Security visibility and accountability

    Layer 1: SCC
        = Inbound protection

    Layer 2: Firewall
        = Internet egress protection

    Layer 3: Endpoint Policies
        = Private AWS egress protection

    Layer 4: Unity Catalog + Audit
        = Access governance and security monitoring

    Defense in Depth
        = SCC + Firewall + Endpoint Policies + UC + Audit

    Regulated Network Architecture
        = Customer-Managed VPC
        + Transit Gateway
        + Centralized Inspection
        + Private Endpoints
        + Restricted Egress
        + Unity Catalog Governance

## 24. Study Notes

This summary is based on the supplied lecture material.

The extended architecture diagrams, troubleshooting framework, threat mapping, and additional security considerations were added to reinforce practical understanding.

The most important assessment concept is identifying which security layer addresses each threat.

Regional endpoint requirements, supported endpoint policies, and Databricks-operated bucket lists have not been independently verified and should be checked against current documentation before production implementation.