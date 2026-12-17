# 3.1 - Customer-Managed VPC

## 1. Customer-Managed VPC Overview

A Customer-Managed VPC allows organizations to deploy
Databricks Classic Compute within their own AWS network.

The customer controls:

- VPC configuration;
- Subnets;
- Route tables;
- Security groups;
- Network endpoints;
- Internet access;
- Firewall rules;
- Network security policies.

However, the network must satisfy Databricks requirements
to ensure proper communication between the compute plane
and the control plane.

### Main Benefits

- Greater network control;
- Custom security configurations;
- Integration with enterprise networks;
- Private connectivity;
- Improved network isolation;
- Support for organizational compliance requirements;
- Greater architectural flexibility.

## 2. Customer-Managed VPC Architecture

### Example Architecture

    Customer AWS Account
        |
        VPC: 10.30.0.0/16
        |
        |-- Availability Zone: us-east-1a
        |       |
        |       Private Subnet: 10.30.0.0/21
        |       Databricks Compute Nodes
        |
        |-- Availability Zone: us-east-1b
        |       |
        |       Private Subnet: 10.30.8.0/21
        |       Databricks Compute Nodes
        |
        |-- Workspace Security Group
        |
        |-- VPC Endpoints
        |       S3 Gateway Endpoint
        |       STS Interface Endpoint
        |       Kinesis Interface Endpoint
        |
        |-- Public Subnet
                |
                NAT Gateway
                |
                Internet Gateway
                |
                Databricks Control Plane

This architecture allows compute nodes to communicate
with required services without assigning public IP
addresses to individual nodes.

## 3. VPC Requirements Contract

Databricks requires customer-managed networks to meet
specific networking requirements.

### VPC Requirements

Both DNS settings must be enabled:

| VPC Attribute | Required Value |
|---|---|
| `enableDnsSupport` | `true` |
| `enableDnsHostnames` | `true` |

These settings support DNS resolution and communication
with Databricks infrastructure and AWS services.

### Subnet Requirements

- At least two private subnets;
- Subnets must reside in different Availability Zones;
- Subnet netmask must be between `/17` and `/26`;
- Subnets must have sufficient available IP addresses;
- Required outbound connectivity must be available.

### Network Configuration Requirements

- A network configuration object cannot be reused
  across multiple workspaces.
- Subnets can be shared between workspaces.
- Shared subnets must be sized for combined workloads.
- Databricks recommends dedicated subnets and security
  groups for each workspace.

### Requirements Summary

| Component | Requirement |
|---|---|
| DNS resolution | Enabled |
| DNS hostnames | Enabled |
| Minimum private subnets | 2 |
| Availability Zones | At least 2 |
| Subnet netmask | `/17` to `/26` |
| Public IPs on compute nodes | Not required with SCC |
| Outbound connectivity | NAT gateway or approved firewall path |
| Security groups | Required Databricks communication rules |

## 4. Availability Zones and Subnet Isolation

Deploying private subnets across multiple Availability
Zones provides architectural flexibility and supports
availability requirements.

### Recommended Workspace Isolation

    Customer-Managed VPC
        |
        |-- Development Workspace
        |       Private Subnets
        |       Development Security Group
        |
        |-- Staging Workspace
        |       Private Subnets
        |       Staging Security Group
        |
        |-- Production Workspace
                Private Subnets
                Production Security Group

Dedicated network resources provide:

- Reduced security blast radius;
- Independent IP address capacity;
- Simplified troubleshooting;
- Environment-level isolation;
- Independent network security policies.

Sharing subnets is supported, but it introduces
competition for available IP addresses.

Multiple Availability Zones do not automatically
guarantee that an individual cluster survives an
Availability Zone failure.

## 5. Secure Cluster Connectivity (SCC)

Secure Cluster Connectivity enables Databricks compute
nodes to communicate with the control plane through
outbound connections.

### Main Characteristics

- No public IP addresses on cluster nodes;
- No inbound control-plane connections required;
- Outbound communication with Databricks infrastructure;
- Reduced exposure to the public internet.

### Communication Flow

    Databricks Classic Compute
        |
        Outbound Connection
        |
        NAT Gateway / Firewall / PrivateLink
        |
        Databricks Control Plane

SCC eliminates the need to expose compute nodes
through publicly accessible inbound connections.

However, internal node-to-node communication
must still be permitted by security groups.

### Important Distinction

SCC does not eliminate all outbound connectivity
requirements.

Private compute nodes still require access to
Databricks infrastructure, AWS services, and other
approved workload dependencies.

## 6. Network Egress

Customer-managed VPCs must provide appropriate
outbound network connectivity.

### NAT Gateway Architecture

    Private Subnet
        |
        v
    Private Route Table
        |
        v
    NAT Gateway
        |
        v
    Public Subnet
        |
        v
    Internet Gateway
        |
        v
    External Services

The NAT Gateway allows private compute nodes to
initiate outbound internet connections without
receiving unsolicited inbound internet connections.

### Alternative Egress Mechanisms

Organizations may use:

- Centralized network firewalls;
- Enterprise-controlled egress networks;
- PrivateLink;
- VPC endpoints;
- Other approved network architectures.

The selected architecture must satisfy all required
Databricks connectivity dependencies.

## 7. Recommended VPC Endpoints

VPC endpoints provide private connectivity between
resources inside a VPC and supported AWS services.

The recommended baseline includes:

| AWS Service | Endpoint Type | Purpose |
|---|---|---|
| Amazon S3 | Gateway | Private object storage access |
| AWS STS | Interface | IAM role assumption |
| Amazon Kinesis | Interface | Logging and streaming-related communication |

### S3 Gateway Endpoint

Provides access to Amazon S3 without routing
supported S3 traffic through a NAT Gateway.

Benefits:

- Reduced NAT processing costs;
- Private AWS network connectivity;
- Improved storage access architecture.

### STS Interface Endpoint

Provides private connectivity to AWS Security
Token Service.

Common operations include:

- IAM role assumption;
- Temporary credential generation;
- Authentication-related API calls.

### Kinesis Interface Endpoint

Provides private connectivity to Amazon Kinesis
for applicable Databricks logging and streaming
operations.

### Endpoint Architecture

    Databricks Compute Nodes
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
        |-- NAT Gateway / Firewall
                Remaining outbound traffic

VPC endpoints reduce dependency on NAT Gateway
traffic but do not automatically eliminate every
outbound connectivity requirement.

Interface endpoints also introduce their own
hourly and data processing costs.

## 8. Subnet Sizing

Subnet sizing is a critical component of Databricks
network architecture.

According to the course sizing model, each Databricks
cluster node consumes two IP addresses:

- Management IP address;
- Spark IP address.

AWS reserves five IP addresses in each subnet.

### Subnet Capacity Formula

    Total IP Addresses = 2^(32 - CIDR Prefix)

    Available IP Addresses = Total IP Addresses - 5

    Maximum Nodes = floor(Available IP Addresses / 2)

Combined formula:

    max_nodes = floor((2^(32 - n) - 5) / 2)

Where:

- `n` is the subnet CIDR prefix;
- `5` represents AWS-reserved IP addresses;
- `2` represents IP addresses consumed per node;
- `floor` rounds down to the nearest integer.

## 9. Subnet Capacity Examples

| CIDR | Total IPs | Available IPs | Theoretical Maximum Nodes |
|---|---:|---:|---:|
| `/26` | 64 | 59 | 29 |
| `/25` | 128 | 123 | 61 |
| `/24` | 256 | 251 | 125 |
| `/23` | 512 | 507 | 253 |
| `/22` | 1,024 | 1,019 | 509 |
| `/21` | 2,048 | 2,043 | 1,021 |
| `/20` | 4,096 | 4,091 | 2,045 |
| `/19` | 8,192 | 8,187 | 4,093 |
| `/18` | 16,384 | 16,379 | 8,189 |
| `/17` | 32,768 | 32,763 | 16,381 |

These values represent theoretical capacity based
only on the Databricks sizing formula.

Actual capacity may be lower due to other network
interfaces, VPC endpoints, shared resources, and
AWS service quotas.

### Example: /24 Subnet

    Total IPs = 2^(32 - 24)
              = 256

    Available IPs = 256 - 5
                  = 251

    Maximum Nodes = floor(251 / 2)
                  = 125

### Example: /21 Subnet

    Total IPs = 2^(32 - 21)
              = 2,048

    Available IPs = 2,048 - 5
                  = 2,043

    Maximum Nodes = floor(2,043 / 2)
                  = 1,021

## 10. Capacity Planning

Subnet sizing should consider peak concurrent
compute consumption rather than average usage.

### Capacity Planning Factors

- Number of concurrent clusters;
- Driver nodes;
- Worker nodes;
- Maximum autoscaling configurations;
- Concurrent Lakeflow Jobs;
- Interactive workloads;
- Data pipelines;
- Shared workspace workloads;
- Other resources consuming subnet IP addresses;
- Future workload growth.

### Example Workload

| Workload | Concurrent Clusters | Nodes per Cluster | Total Nodes |
|---|---:|---:|---:|
| ETL Jobs | 5 | 11 | 55 |
| Interactive Compute | 3 | 6 | 18 |
| Data Pipelines | 4 | 8 | 32 |
| Total | 12 | - | 105 |

Assuming an illustrative 30% capacity headroom:

    Required Nodes = ceil(105 x 1.30)

    Required Nodes = 137

A `/24` subnet supports a theoretical maximum
of 125 nodes.

A `/23` subnet supports a theoretical maximum
of 253 nodes.

If all 137 nodes could be placed in the same
subnet, `/23` would be the safer choice.

Do not assume that cluster nodes will always be
distributed evenly across Availability Zones.

### Important Consideration

The 30% headroom is an illustrative planning
assumption, not a Databricks requirement.

Actual headroom should reflect workload behavior,
autoscaling patterns, and operational requirements.

## 11. IP Address Exhaustion

Insufficient subnet capacity can prevent Databricks
from provisioning additional compute nodes.

### Potential Symptoms

- Cluster startup failures;
- Worker provisioning failures;
- Autoscaling failures;
- Intermittent job failures;
- Delayed compute allocation;
- Insufficient available subnet IP addresses.

### Remediation

An existing AWS subnet cannot simply have its
CIDR block resized in place.

The general remediation process is:

1. Create new subnets with sufficient IP capacity.
2. Configure route tables and network connectivity.
3. Configure required security groups.
4. Create a new Databricks network configuration.
5. Update the workspace to use the new configuration.
6. Validate connectivity and workload execution.

This is supported for workspaces already using
customer-managed VPCs, subject to applicable
workspace update requirements.

Proper subnet sizing during initial deployment
reduces the need for disruptive network changes.

## 12. Security Group Requirements

Security groups control network traffic between
Databricks compute nodes and external services.

Two communication categories must be considered:

- Internal cluster communication;
- Outbound communication with required services.

### Internal Cluster Communication

| Direction | Protocol | Ports | Source / Destination |
|---|---|---|---|
| Ingress | TCP and UDP | All | Same security group |
| Egress | TCP and UDP | All | Same security group |

These rules enable communication between:

- Spark drivers;
- Spark executors;
- Worker nodes;
- Cluster management components.

Restricting internal cluster communication can
prevent Spark executors from registering with
the driver.

## 13. Required Outbound Ports

The following port requirements reflect the
supplied course material.

| Port | Purpose | Requirement |
|---|---|---|
| `443` | HTTPS, Databricks infrastructure, data sources, library repositories | Required |
| `8443` | Compute plane to control plane API | Required |
| `8444` | Unity Catalog logging and lineage streaming | Required |
| `8445` | Compute plane to control plane API | Required |
| `8446-8451` | Reserved Databricks communication ports | Required baseline |
| `3306` | Legacy Hive Metastore | Conditional |
| `6666` | Secure Cluster Connectivity relay with PrivateLink | Conditional |
| `2443` | FIPS connections | Conditional |
| `5432` | Classic Compute connections to Lakebase | Feature-dependent |
| `53` | Custom DNS server communication | Conditional |

### Conditional Port Requirements

#### Port 3306

Required for legacy Hive Metastore connectivity.

May be omitted when the environment is fully
migrated to Unity Catalog and has no remaining
legacy HMS dependency.

#### Port 6666

Required for the Secure Cluster Connectivity
relay when using PrivateLink.

#### Port 2443

Required when using the compliance security profile
and its applicable FIPS connectivity requirements.

#### Port 5432

Supports connections from Classic Compute to Lakebase.

#### Port 53

Required when using custom DNS servers.

DNS communication may require both TCP and UDP.

### Important Warning

Databricks networking requirements evolve as new
platform capabilities are introduced.

Always verify the current customer-managed VPC
documentation before implementing production
firewall or security group rules.

## 14. Terraform Security Group Pitfall

AWS security groups are commonly created with
a default allow-all outbound rule.

When Terraform manages security group egress,
that default behavior may be removed or replaced,
depending on the resource configuration.

If required self-referencing egress rules are
not explicitly configured, internal cluster
communication can fail.

### Failure Scenario

    Terraform Security Group
        |
        |-- Ingress from same security group
        |
        |-- Egress on port 443
        |
        |-- Missing internal self-referencing egress
        |
        v
    Cluster Status: RUNNING
        |
        v
    Spark Executors Fail to Register

The cluster may appear operational while distributed
Spark processing remains unavailable.

### Recommended Configuration

Explicitly configure:

- All TCP ingress from the same security group;
- All UDP ingress from the same security group;
- All TCP egress to the same security group;
- All UDP egress to the same security group;
- Required external egress ports.

### Troubleshooting Rule

If a cluster reaches RUNNING status but Spark
executors never register, inspect internal security
group egress rules early in the investigation.

## 15. Databricks-Managed vs. Customer-Managed VPC

Databricks Classic Compute supports two main
VPC deployment models.

### Databricks-Managed VPC

Databricks provisions and manages the workspace
network infrastructure in the customer's AWS account.

Main characteristics:

- Simpler initial deployment;
- Reduced network configuration effort;
- Less customer control over network architecture;
- Limited future network customization;
- Cannot be converted to a customer-managed VPC.

### Customer-Managed VPC

The customer provisions and manages the AWS
network infrastructure.

Main characteristics:

- Greater network control;
- Custom subnet sizing;
- Custom security groups;
- Custom routing and egress;
- Enterprise network integration;
- Ability to update workspace network configurations;
- Greater operational responsibility.

### Comparison

| Feature | Databricks-Managed VPC | Customer-Managed VPC |
|---|---|---|
| Initial deployment complexity | Lower | Higher |
| Network ownership and control | Databricks-managed | Customer-managed |
| Custom subnet sizing | Limited | Supported |
| Custom routing | Limited | Supported |
| Custom security groups | Limited | Supported |
| Enterprise firewall integration | Limited | Greater flexibility |
| Network configuration replacement | Not supported | Supported |
| Migration to customer-managed VPC | Not supported | Not applicable |
| Operational responsibility | Lower | Higher |
| Recommended for classic production | Generally no | Generally yes |

## 16. The One-Way Door Decision

The VPC deployment model must be selected before
creating a Classic workspace.

A workspace created using a Databricks-managed VPC
cannot later be converted to a customer-managed VPC.

### Unsupported Migration

    Databricks-Managed VPC Workspace
        |
        X
        |
    Customer-Managed VPC Workspace

Changing the deployment model requires creating
a new workspace and migrating the necessary resources
and workloads.

### Supported Network Update

    Customer-Managed VPC Workspace
        |
        v
    Existing Network Configuration
        |
        v
    New Network Configuration
        |
        |-- New Subnets
        |-- New Security Groups
        |
        v
    Updated Workspace Network

Customer-managed workspaces retain greater flexibility
for future network configuration changes.

### Production Recommendation

Prefer customer-managed VPCs when deploying
Classic production workspaces.

Databricks-managed VPCs may be appropriate for:

- Temporary environments;
- Disposable proof-of-concept workspaces;
- Short-lived experiments;
- Simple environments without advanced network requirements.

This decision applies to Classic workspace networking.
Serverless Compute uses a different networking model.

## 17. Network Troubleshooting Framework

| Symptom | Potential Cause | Investigation |
|---|---|---|
| Cluster cannot start | Insufficient IP addresses | Check subnet capacity |
| Cluster cannot reach control plane | Missing egress connectivity | Check routes, NAT, firewall and ports |
| Cluster RUNNING but executors unavailable | Missing internal SG egress | Check self-referencing rules |
| S3 connectivity failure | Endpoint, routing or policy issue | Check S3 endpoint and IAM policies |
| STS connectivity failure | Endpoint or DNS issue | Check STS endpoint and DNS |
| Unity Catalog logging failure | Blocked port 8444 | Check outbound rules |
| Legacy HMS connectivity failure | Blocked port 3306 | Check legacy dependencies |
| PrivateLink relay failure | Blocked port 6666 | Check SCC relay connectivity |
| Lakebase connectivity failure | Blocked port 5432 | Check network and database access |
| DNS resolution failure | Incorrect DNS configuration | Check VPC DNS and custom DNS rules |
| Unexpected NAT costs | Traffic bypassing VPC endpoints | Check endpoint and routing configuration |

### Recommended Investigation Order

1. Verify VPC DNS configuration.
2. Verify subnet IP availability.
3. Verify route tables.
4. Verify NAT Gateway or firewall connectivity.
5. Verify security group ingress and egress.
6. Verify VPC endpoint configuration.
7. Verify endpoint and resource policies.
8. Verify feature-specific port requirements.
9. Review AWS and Databricks audit information.

## 18. Network Architecture Best Practices

- Prefer customer-managed VPCs for Classic production
  workspaces.
- Enable DNS resolution and DNS hostnames.
- Use at least two private subnets in different AZs.
- Prefer dedicated subnets per workspace.
- Prefer dedicated security groups per workspace.
- Size subnets for peak concurrent compute consumption.
- Include autoscaling and future growth headroom.
- Avoid sizing based exclusively on average usage.
- Monitor available subnet IP addresses.
- Use Secure Cluster Connectivity.
- Avoid public IP addresses on compute nodes.
- Configure explicit internal ingress and egress rules.
- Provide approved outbound connectivity.
- Use an S3 Gateway Endpoint.
- Consider STS and Kinesis Interface Endpoints.
- Review NAT and endpoint-related costs.
- Verify current Databricks port requirements.
- Manage network configurations through Terraform.
- Validate network changes before production deployment.

## 19. Key Takeaways

- Customer-managed VPCs provide greater network control.
- DNS resolution and DNS hostnames must be enabled.
- At least two private subnets in different Availability
  Zones are required.
- Supported subnet netmasks range from `/17` to `/26`.
- Dedicated subnets and security groups are recommended
  for each workspace.
- Subnets may be shared, but network configuration
  objects cannot be reused across workspaces.
- Secure Cluster Connectivity eliminates public IP
  requirements for cluster nodes.
- Outbound connectivity remains necessary.
- Each cluster node consumes two IP addresses under
  the course sizing model.
- AWS reserves five IP addresses per subnet.
- Maximum theoretical node capacity is calculated as:

      floor((2^(32 - CIDR Prefix) - 5) / 2)

- A `/26` subnet supports 29 theoretical nodes.
- A `/24` subnet supports 125 theoretical nodes.
- A `/21` subnet supports 1,021 theoretical nodes.
- Size subnets for peak concurrency and autoscaling.
- Internal security group ingress and egress must
  permit node-to-node communication.
- Missing self-referencing egress can prevent Spark
  executors from registering.
- S3, STS, and Kinesis endpoints reduce NAT dependency.
- Port requirements must be verified against current
  Databricks documentation.
- Databricks-managed VPC workspaces cannot be converted
  to customer-managed VPC workspaces.
- Customer-managed workspaces can update their
  network configurations.
- Prefer customer-managed VPCs for Classic production
  environments requiring long-term flexibility.

## 20. Important Terminology

| Acronym | Meaning |
|---|---|
| VPC | Virtual Private Cloud |
| AZ | Availability Zone |
| CIDR | Classless Inter-Domain Routing |
| IP | Internet Protocol |
| DNS | Domain Name System |
| SG | Security Group |
| NAT | Network Address Translation |
| IGW | Internet Gateway |
| SCC | Secure Cluster Connectivity |
| STS | Security Token Service |
| S3 | Simple Storage Service |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| FIPS | Federal Information Processing Standards |
| HMS | Hive Metastore |
| UC | Unity Catalog |
| IaC | Infrastructure as Code |

## 21. Core Concepts to Remember

    Customer-Managed VPC
        = Customer-controlled Classic Compute networking

    Private Subnet
        = Compute network without direct public internet access

    Availability Zone
        = Isolated infrastructure location within an AWS region

    Security Group
        = Stateful network traffic control

    Secure Cluster Connectivity
        = Outbound control-plane connectivity without public node IPs

    NAT Gateway
        = Outbound internet access for private resources

    S3 Gateway Endpoint
        = Private S3 connectivity without NAT

    Interface Endpoint
        = Private connectivity to supported AWS services

    Subnet Capacity
        = floor((2^(32 - CIDR Prefix) - 5) / 2)

    Internal Security Group Rules
        = Node-to-node cluster communication

    Port 443
        = General HTTPS connectivity

    Port 8444
        = Unity Catalog logging and lineage streaming

    Port 6666
        = SCC relay connectivity with PrivateLink

    Port 2443
        = FIPS connectivity

    Port 5432
        = Lakebase connectivity

    One-Way Door
        = Managed VPC cannot become Customer-Managed VPC

    Production Network Architecture
        = Customer-Managed VPC
        + Private Subnets
        + Security Groups
        + Secure Cluster Connectivity
        + VPC Endpoints
        + Approved Egress

## 22. Study Notes

This summary is based on the supplied lecture material.

The extended subnet capacity table, illustrative capacity
planning scenario, troubleshooting framework, and
architecture comparisons were added to reinforce
practical understanding.

The subnet capacity calculations represent theoretical
limits rather than guaranteed compute capacity.

Product-specific networking requirements and port
assignments have not been independently verified
and should be checked against current Databricks
documentation before production implementation.