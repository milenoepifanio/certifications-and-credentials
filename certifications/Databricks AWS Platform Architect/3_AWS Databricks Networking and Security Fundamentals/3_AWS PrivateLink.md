# 3.3 - AWS PrivateLink

## 1. AWS PrivateLink Overview

AWS PrivateLink enables private connectivity between
Databricks and customer networks without requiring
communication through the public internet.

It provides private access to Databricks services
through VPC interface endpoints.

Databricks supports two main PrivateLink directions:

- Back-end PrivateLink;
- Front-end PrivateLink.

### Main Benefits

- Reduced public internet exposure;
- Private control plane communication;
- Private workspace access;
- Improved network isolation;
- Support for regulated environments;
- Integration with enterprise security architectures;
- Reduced network attack surface.

PrivateLink complements other security mechanisms,
including Secure Cluster Connectivity, firewall
inspection, endpoint policies, and Unity Catalog.

## 2. PrivateLink Prerequisites

According to the course material, implementing
PrivateLink for Classic workspaces requires:

| Requirement | Description |
|---|---|
| Enterprise Tier | Required Databricks pricing tier |
| Customer-Managed VPC | Customer-controlled AWS network |
| Secure Cluster Connectivity | Secure outbound cluster communication |

All prerequisites should be satisfied before
implementing the PrivateLink architecture.

### Important Architectural Decision

A workspace created with a Databricks-managed VPC
cannot later be converted to a customer-managed VPC.

Therefore, future PrivateLink requirements should
be considered during initial workspace deployment.

## 3. Front-End and Back-End PrivateLink

PrivateLink addresses two independent communication
paths within the Databricks architecture.

### Architecture

    Corporate Network
        |
        Users
        |
        Direct Connect / VPN
        |
        v
    Transit VPC
        |
        Front-End VPC Endpoint
        |
        v
    Databricks Control Plane
        ^
        |
        |-- Back-End REST API Endpoint
        |
        |-- Back-End SCC Relay Endpoint
        |
    Customer-Managed VPC
        |
        Databricks Classic Compute

### Communication Directions

| Direction | Source | Destination |
|---|---|---|
| Front-end | Users and client applications | Databricks workspace |
| Back-end | Classic Compute nodes | Databricks control plane |

Both directions can be implemented together
to establish private workspace access and
private compute-to-control-plane communication.

## 4. Back-End PrivateLink

Back-end PrivateLink provides private communication
between the Databricks Classic Compute plane and
the Databricks control plane.

It removes the need to use public internet paths
for the supported control plane connections.

### Required VPC Endpoints

Two interface endpoints are required:

| Endpoint | Purpose |
|---|---|
| Workspace / REST API Endpoint | Compute plane communication with Databricks APIs |
| SCC Relay Endpoint | Secure Cluster Connectivity communication |

### Architecture

    Customer-Managed VPC
        |
        Databricks Classic Compute
        |
        |-- REST API Interface Endpoint
        |       |
        |       Databricks Workspace Service
        |
        |-- SCC Relay Interface Endpoint
                |
                Databricks SCC Relay Service

Both endpoints connect to regional Databricks
endpoint services.

### Configuration Procedure

1. Verify PrivateLink prerequisites.
2. Identify the regional Databricks endpoint services.
3. Create the REST API interface endpoint.
4. Create the SCC relay interface endpoint.
5. Configure endpoint security groups.
6. Register both endpoints in the Databricks account.
7. Reference the registered endpoints in the workspace
   network configuration.
8. Validate compute-to-control-plane connectivity.

### Important Rule

Creating the AWS endpoints alone is not sufficient.

The endpoints must also be registered with Databricks
and associated with the appropriate workspace
network configuration.

## 5. Front-End PrivateLink

Front-end PrivateLink provides private access
from users and client applications to a Databricks
workspace.

It enables workspace access through a private
corporate network.

### Supported Access Sources

- Corporate office networks;
- On-premises infrastructure;
- Enterprise VPN connections;
- AWS Direct Connect;
- Authorized AWS VPCs;
- Internal applications and automation systems.

### Architecture

    Corporate Users
        |
        v
    Corporate Network
        |
        v
    Direct Connect / VPN
        |
        v
    Transit VPC
        |
        v
    Front-End Interface Endpoint
        |
        v
    Databricks Workspace Service

The front-end endpoint must be located in a VPC
that authorized users and applications can reach.

### Configuration Procedure

1. Select a VPC reachable from the corporate network.
2. Create an interface endpoint for the regional
   Databricks workspace service.
3. Configure endpoint security groups.
4. Register the endpoint in the Databricks account.
5. Configure private DNS resolution.
6. Configure Private Access Settings.
7. Validate private workspace access.
8. Disable public access when appropriate.

## 6. Front-End vs. Back-End PrivateLink

| Feature | Front-End PrivateLink | Back-End PrivateLink |
|---|---|---|
| Primary purpose | Private workspace access | Private control plane communication |
| Source | Users and applications | Classic Compute |
| Destination | Workspace service | Control plane services |
| Required endpoint types | Workspace service | Workspace service and SCC relay |
| Main endpoint ports | 443 | 443 and 6666 |
| Configuration association | Private Access Settings | Workspace network configuration |
| DNS considerations | Corporate private DNS | Compute plane endpoint resolution |
| Serverless compute networking | Not its purpose | Not used by Serverless Compute |

### Core Distinction

    Front-End PrivateLink
        = Users to Databricks

    Back-End PrivateLink
        = Classic Compute to Databricks Control Plane

Implementing only one direction does not automatically
make the other communication path private.

## 7. Regional Endpoint Services

Databricks publishes AWS PrivateLink endpoint
service names for supported AWS regions.

These service names identify the Databricks-managed
services to which customer interface endpoints connect.

### Required Regional Services

- Workspace / REST API service;
- Secure Cluster Connectivity relay service.

### Important Considerations

- Endpoint service names vary by AWS region.
- Use the services corresponding to the workspace region.
- Do not assume service names are identical across regions.
- Copy endpoint service names from current documentation.
- Validate endpoint acceptance before testing connectivity.

Incorrect regional endpoint service configuration
can prevent successful PrivateLink connectivity.

## 8. PrivateLink Security Groups

Interface endpoints require security groups
that permit connections from authorized sources.

### Back-End Endpoint Rules

| Endpoint | Port | Source |
|---|---:|---|
| Workspace / REST API | TCP 443 | Authorized cluster subnets or security groups |
| SCC Relay | TCP 6666 | Authorized cluster subnets or security groups |

### Front-End Endpoint Rules

| Endpoint | Port | Source |
|---|---:|---|
| Workspace Service | TCP 443 | Authorized corporate networks or client resources |

### Security Best Practices

- Restrict endpoint access to approved network sources.
- Avoid unnecessary broad CIDR ranges.
- Configure required compute plane egress rules.
- Verify routing between clients and endpoints.
- Maintain internal cluster security group rules.

PrivateLink endpoint security groups do not replace
the workspace security group requirements introduced
in Section 3.1.

## 9. Private Access Settings (PAS)

Private Access Settings define how users and
applications can access a Databricks workspace
through public and private network paths.

A PAS object is created at the Databricks account
level and associated with a workspace.

### Main Configuration Fields

- `public_access_enabled`;
- `private_access_level`.

These settings determine:

- Whether public workspace access is permitted;
- Which registered VPC endpoints may connect.

PAS primarily controls front-end workspace access.

Back-end PrivateLink is configured through the
workspace network configuration.

## 10. Public Access Configuration

The `public_access_enabled` setting determines
whether the workspace permits public access.

### Public Access Enabled

    public_access_enabled = true

Characteristics:

- Public workspace access is permitted.
- Authorized PrivateLink access is also permitted.
- Public access can be restricted through IP access lists.
- Useful during PrivateLink migration and validation.

### Public Access Disabled

    public_access_enabled = false

Characteristics:

- Public workspace access is disabled.
- Front-end access requires authorized PrivateLink connectivity.
- Suitable for private production environments.
- Requires functioning private DNS and endpoint connectivity.

### Default Behavior

The default value is:

    public_access_enabled = false

However, this default applies when a PAS object
is attached to the workspace.

## 11. Private Access Levels

The `private_access_level` setting determines
which registered VPC endpoints may access a workspace.

Two access levels are available:

- `ACCOUNT`;
- `ENDPOINT`.

### ACCOUNT-Level Access

    private_access_level = ACCOUNT

Any eligible VPC endpoint registered in the
Databricks account may connect to the workspace.

### Characteristics

- Broader endpoint access;
- Simplified administration;
- Useful for shared corporate connectivity;
- Less granular network isolation.

### ENDPOINT-Level Access

    private_access_level = ENDPOINT

Only explicitly authorized VPC endpoints may
connect to the workspace.

### Characteristics

- Granular endpoint authorization;
- Stronger network isolation;
- Explicit endpoint allow-list;
- Suitable for regulated production environments.

### Access Level Comparison

| Feature | ACCOUNT | ENDPOINT |
|---|---|---|
| Allowed endpoints | Eligible registered account endpoints | Explicitly listed endpoints |
| Administrative complexity | Lower | Higher |
| Network access granularity | Lower | Higher |
| Workspace isolation | Broader access | More restrictive |
| Typical use case | Shared enterprise connectivity | Restricted production access |

## 12. Private Access Settings Decision Matrix

| PAS Attached | Public Access Enabled | Private Access Level | Result |
|---|---|---|---|
| No | Not applicable | Not applicable | Public access; private front-end access denied |
| Yes | `true` | `ACCOUNT` | Public access and eligible account endpoints |
| Yes | `true` | `ENDPOINT` | Public access and explicitly approved endpoints |
| Yes | `false` | `ACCOUNT` | Private access through eligible account endpoints |
| Yes | `false` | `ENDPOINT` | Private access through explicitly approved endpoints |

### Important Assessment Rules

    No PAS attached
        = Public workspace access

    PAS attached without public_access_enabled
        = Private-only workspace access

    ACCOUNT
        = Eligible registered account endpoints

    ENDPOINT
        = Explicitly authorized endpoints

The distinction between an absent PAS object and
an attached PAS with default settings is critical.

## 13. Preventing Workspace Lockout

Disabling public access before private connectivity
is operational can lock administrators and users
out of the workspace.

### Incorrect Implementation Sequence

    Create Private Access Settings
        |
        v
    Disable Public Access
        |
        v
    Front-End Endpoint Not Ready
        |
        v
    Private DNS Not Configured
        |
        v
    Workspace Access Failure

### Recommended Migration Sequence

1. Configure back-end PrivateLink.
2. Validate Classic Compute connectivity.
3. Configure front-end PrivateLink.
4. Register the front-end endpoint.
5. Configure private DNS.
6. Keep public access enabled during validation.
7. Test workspace access from the corporate network.
8. Validate SSO authentication.
9. Validate administrative access.
10. Disable public access.
11. Verify private access again.

### Correct Implementation Flow

    Back-End PrivateLink
        |
        v
    Validate Compute Connectivity
        |
        v
    Front-End PrivateLink
        |
        v
    Configure Private DNS
        |
        v
    Validate Private Workspace Access
        |
        v
    Disable Public Access
        |
        v
    Private-Only Workspace

### Core Rule

Never disable public access before verifying
that the required private access path works.

## 14. Automated PrivateLink Deployment

Terraform and other Infrastructure as Code tools
can automate PrivateLink deployment.

For new workspaces, automation can validate
endpoint readiness and private DNS before
creating the workspace with its final PAS.

### Example Deployment Flow

    CI/CD Pipeline
        |
        v
    Create AWS Interface Endpoints
        |
        v
    Validate Endpoint Availability
        |
        v
    Register Databricks Endpoints
        |
        v
    Validate Private DNS
        |
        v
    Create Network Configuration
        |
        v
    Create Private Access Settings
        |
        v
    Create Workspace
        |
        v
    Validate Private Workspace Connectivity

### Final PAS Configuration

    public_access_enabled = false
    private_access_level   = ENDPOINT

This approach avoids temporarily exposing a new
workspace through a public access configuration.

Full workspace connectivity and authentication
must still be validated after deployment.

### Terraform Responsibilities

Terraform can manage:

- AWS interface endpoints;
- Endpoint security groups;
- Private DNS infrastructure;
- Databricks endpoint registrations;
- Network configurations;
- Private Access Settings;
- Workspace deployment.

This follows the automation principles introduced
in Section 2.6.

## 15. Private DNS Configuration

DNS resolution is a critical component of
front-end PrivateLink.

The Databricks workspace hostname must resolve
to the appropriate private endpoint addresses
from the authorized corporate network.

### Public DNS Resolution

    Workspace Hostname
        |
        v
    Public DNS Resolution
        |
        v
    Public Databricks Endpoint

### Private DNS Resolution

    Workspace Hostname
        |
        v
    Corporate DNS
        |
        v
    Private DNS Resolution
        |
        v
    PrivateLink Endpoint IP Address
        |
        v
    Databricks Workspace

### Supported DNS Architecture Components

- Amazon Route 53 Private Hosted Zones;
- Route 53 Resolver endpoints;
- Corporate DNS servers;
- Conditional DNS forwarding;
- Hybrid DNS resolution.

### Hybrid DNS Example

    Corporate User
        |
        v
    Corporate DNS Server
        |
        Conditional Forwarding
        |
        v
    Route 53 Resolver
        |
        v
    Private Hosted Zone
        |
        v
    PrivateLink Endpoint Address

The exact DNS configuration depends on the
organization's network topology and endpoint setup.

## 16. DNS Troubleshooting

Many front-end PrivateLink connectivity problems
are caused by incorrect DNS resolution.

### Common DNS Problems

- Workspace hostname resolves to a public IP address;
- Missing private DNS records;
- Incorrect conditional forwarding;
- Private Hosted Zone not associated with the correct VPC;
- Corporate DNS cannot reach the AWS resolver;
- Incorrect DNS configuration across connected networks.

### Example Validation Commands

    nslookup <workspace-hostname>

    dig <workspace-hostname>

    curl -I https://<workspace-hostname>

These commands help investigate:

- DNS resolution;
- Returned IP addresses;
- HTTPS connectivity;
- Endpoint accessibility.

Successful DNS resolution alone does not guarantee
successful authentication or workspace authorization.

### Recommended Investigation Order

1. Verify the workspace hostname.
2. Check DNS resolution from the client network.
3. Confirm the returned endpoint addresses.
4. Verify private network routing.
5. Verify endpoint security group rules.
6. Verify HTTPS connectivity.
7. Verify PAS configuration.
8. Validate authentication.

## 17. Air-Gapped Network Pattern

An air-gapped-style Databricks architecture combines
private workspace access, private control plane
communication, and restricted internet egress.

### Required Components

- Enterprise Tier;
- Customer-Managed VPC;
- Secure Cluster Connectivity;
- Back-End PrivateLink;
- Front-End PrivateLink;
- Private Access Settings;
- Explicit endpoint authorization;
- Private DNS;
- Restricted firewall egress;
- Required private AWS service endpoints.

### PAS Configuration

    public_access_enabled = false

    private_access_level = ENDPOINT

### Reference Architecture

    Corporate Network
        |
        Direct Connect / VPN
        |
        v
    Transit VPC
        |
        Front-End PrivateLink
        |
        v
    Databricks Control Plane
        ^
        |
        |-- REST API PrivateLink Endpoint
        |
        |-- SCC Relay PrivateLink Endpoint
        |
    Customer-Managed VPC
        |
        Private Compute Subnets
        |
        |-- S3 Gateway Endpoint
        |
        |-- STS Interface Endpoint
        |
        |-- Kinesis Interface Endpoint
        |
        |-- Restricted Firewall
                |
                X Public Internet Egress

### Security Characteristics

- No public workspace access;
- No public IP addresses on Classic Compute nodes;
- Private control plane communication;
- Explicitly authorized front-end endpoints;
- Restricted internet egress;
- Private access to required AWS services.

### Important Limitation

PrivateLink does not automatically eliminate every
internet dependency.

Package repositories, authentication services,
external APIs, and other workload dependencies
must be addressed separately.

The term air-gapped in this context describes
network isolation from the public internet,
not complete physical isolation from all
external systems.

## 18. PrivateLink and Single Sign-On (SSO)

Private workspace connectivity must also support
the organization's authentication architecture.

### Authentication Considerations

- Identity Provider connectivity;
- SSO redirect URLs;
- Browser authentication flows;
- Corporate DNS resolution;
- Authentication callback accessibility;
- Administrative recovery access.

### Potential Failure Scenario

    User Reaches Workspace Privately
        |
        v
    Authentication Redirect
        |
        v
    Identity Provider Unreachable
        |
        v
    Login Failure

A successful PrivateLink connection does not
guarantee that the complete SSO authentication
flow is operational.

Validate both workspace connectivity and
authentication before disabling public access.

## 19. PrivateLink and Serverless Compute

Serverless Compute uses a different networking
architecture from Classic Compute.

Classic Compute runs within the customer's
AWS environment, while Serverless Compute
runs within Databricks-managed infrastructure.

### Networking Comparison

| Feature | Classic Compute | Serverless Compute |
|---|---|---|
| Compute plane location | Customer AWS account | Databricks-managed account |
| Customer-managed VPC | Supported | Not used for compute hosting |
| Customer back-end PrivateLink endpoints | Supported | Not used |
| Private connectivity mechanism | Workspace network configuration | Serverless-specific networking |
| Network Connectivity Configuration (NCC) | Not the primary mechanism | Used for supported private connectivity |

Serverless Compute does not use the back-end
PrivateLink endpoints configured for Classic Compute.

Its private connectivity mechanisms are covered
in Section 3.4.

### Important Rule

    Classic PrivateLink
        != Serverless Private Connectivity

A workspace may contain both compute models,
but their network connectivity must be
configured and evaluated separately.

## 20. Operational Considerations

### Endpoint Acceptance

Newly created interface endpoints may require
time before becoming available.

Do not assume that endpoint creation immediately
means the private connection is operational.

### DNS Propagation

DNS changes may require time to propagate
through corporate and AWS DNS infrastructure.

### Availability

Production architectures should consider:

- Multiple Availability Zones;
- Endpoint availability;
- DNS resolver availability;
- Corporate network redundancy;
- Direct Connect or VPN resilience.

### Cost Considerations

AWS interface endpoints can introduce:

- Hourly endpoint charges;
- Data processing charges;
- Cross-AZ networking costs, where applicable.

PrivateLink improves network isolation but does
not necessarily reduce total infrastructure costs.

## 21. PrivateLink Troubleshooting Framework

| Symptom | Potential Cause | Investigation |
|---|---|---|
| Workspace inaccessible after disabling public access | Front-end path not operational | Check endpoint, DNS, routing and PAS |
| Workspace hostname resolves publicly | Incorrect private DNS | Check DNS records and forwarding |
| Classic cluster cannot reach control plane | REST API endpoint unavailable | Check endpoint registration and network configuration |
| SCC relay connection fails | Port 6666 blocked | Check endpoint and compute security groups |
| Endpoint remains unavailable | Acceptance or service configuration issue | Check endpoint state and regional service name |
| Private endpoint connection rejected | Incorrect PAS access level | Check ACCOUNT or ENDPOINT authorization |
| One endpoint works but another is denied | Endpoint missing from PAS allow-list | Review registered endpoint identifiers |
| Workspace loads but login fails | SSO redirect or IdP connectivity issue | Validate authentication flow |
| Serverless cannot reach a private resource | Incorrect networking mechanism | Review serverless networking configuration |
| Cluster cannot access S3 | Missing endpoint, route or policy authorization | Review S3 connectivity separately |

### Troubleshooting Principle

Identify which communication path is failing:

    User to Workspace
        = Front-End PrivateLink

    Classic Compute to Control Plane
        = Back-End PrivateLink

    Classic Compute to AWS Services
        = AWS VPC Endpoints / Approved Egress

    Serverless Compute to Private Resources
        = Serverless Networking Configuration

Each path has different configuration and
authorization requirements.

## 22. Security and Architecture Best Practices

- Verify PrivateLink prerequisites before deployment.
- Prefer customer-managed VPCs for Classic production.
- Enable Secure Cluster Connectivity.
- Use regional Databricks endpoint service names.
- Configure both required back-end endpoints.
- Register endpoints in the Databricks account.
- Associate back-end endpoints with network configurations.
- Restrict endpoint security group access.
- Configure private DNS for front-end connectivity.
- Validate private access before disabling public access.
- Prefer ENDPOINT-level PAS for restricted environments.
- Validate complete SSO authentication flows.
- Maintain appropriate emergency administrative access.
- Configure required private AWS service endpoints.
- Combine PrivateLink with firewall egress restrictions.
- Manage network configurations through Terraform.
- Monitor endpoint availability and connectivity.
- Treat Classic and Serverless networking separately.

## 23. Key Takeaways

- AWS PrivateLink provides private Databricks connectivity.
- Classic PrivateLink requires Enterprise Tier,
  Customer-Managed VPC, and SCC according to the course.
- Front-end PrivateLink connects users to the workspace.
- Back-end PrivateLink connects Classic Compute
  to the Databricks control plane.
- Back-end PrivateLink requires two interface endpoints:
  Workspace / REST API and SCC Relay.
- Both back-end endpoints must be registered
  and referenced in the network configuration.
- Endpoint service names are region-specific.
- HTTPS communication uses port 443.
- PrivateLink SCC relay communication uses port 6666.
- PAS controls front-end workspace access.
- `public_access_enabled` defaults to `false`
  when a PAS object is attached.
- No PAS attached means public workspace access
  and no private front-end access.
- `ACCOUNT` allows eligible registered account endpoints.
- `ENDPOINT` allows explicitly authorized endpoints.
- Disabling public access prematurely can cause lockout.
- Validate private connectivity before disabling public access.
- Automated deployments can create workspaces
  with their final private-only configuration.
- Private DNS is essential for front-end PrivateLink.
- Many front-end connectivity failures are DNS-related.
- SSO authentication must work through the private path.
- PrivateLink does not automatically block all internet egress.
- Air-gapped-style architectures require additional
  firewall and private endpoint controls.
- Serverless Compute does not use Classic back-end endpoints.

## 24. Important Terminology

| Acronym | Meaning |
|---|---|
| VPC | Virtual Private Cloud |
| PAS | Private Access Settings |
| SCC | Secure Cluster Connectivity |
| DNS | Domain Name System |
| SG | Security Group |
| AZ | Availability Zone |
| VPN | Virtual Private Network |
| DX | AWS Direct Connect |
| TGW | Transit Gateway |
| API | Application Programming Interface |
| REST | Representational State Transfer |
| HTTPS | Hypertext Transfer Protocol Secure |
| SSO | Single Sign-On |
| IdP | Identity Provider |
| NCC | Network Connectivity Configuration |
| ENI | Elastic Network Interface |
| IaC | Infrastructure as Code |
| CIDR | Classless Inter-Domain Routing |

## 25. Core Concepts to Remember

    AWS PrivateLink
        = Private connectivity to Databricks services

    Front-End PrivateLink
        = Users and applications to workspace

    Back-End PrivateLink
        = Classic Compute to control plane

    REST API Endpoint
        = Private control plane API communication

    SCC Relay Endpoint
        = Private secure cluster communication

    Port 443
        = HTTPS and workspace API connectivity

    Port 6666
        = PrivateLink SCC relay connectivity

    Private Access Settings
        = Front-end workspace access policy

    public_access_enabled = true
        = Public and authorized private access

    public_access_enabled = false
        = Private-only workspace access

    No PAS
        = Public workspace; private front-end access denied

    ACCOUNT
        = Eligible registered account endpoints

    ENDPOINT
        = Explicitly authorized endpoints

    Private DNS
        = Workspace hostname resolves to private endpoint

    Safe Migration
        = Configure + Validate + Disable Public Access

    Air-Gapped-Style Architecture
        = Front-End PrivateLink
        + Back-End PrivateLink
        + Private-Only PAS
        + ENDPOINT-Level Authorization
        + Restricted Internet Egress
        + Private AWS Service Endpoints

    Classic PrivateLink
        != Serverless Private Connectivity

## 26. Study Notes

This summary is based on the supplied lecture material.

The PAS decision matrix, deployment workflows,
DNS troubleshooting commands, cost considerations,
and troubleshooting framework were added to reinforce
practical understanding.

The most important assessment concepts are:

- Distinguishing front-end from back-end PrivateLink;
- Identifying the two required back-end endpoints;
- Understanding PAS default behavior;
- Distinguishing ACCOUNT from ENDPOINT access;
- Preventing workspace lockout;
- Understanding the role of private DNS;
- Separating Classic and Serverless networking.

Product-specific prerequisites, regional endpoint service names, Terraform compatibility, and networking requirements have not been independently verified and should be checked against current Databricks documentation before production implementation.