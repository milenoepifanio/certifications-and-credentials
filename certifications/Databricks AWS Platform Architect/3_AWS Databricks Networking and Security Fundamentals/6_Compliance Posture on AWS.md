# 4.2 - Compliance Posture on AWS

## 1. Compliance Posture Overview

Databricks provides security and compliance capabilities
designed to support organizations operating in regulated
environments.

The Compliance Security Profile (CSP) hardens Databricks
workspaces by enforcing additional infrastructure,
encryption, and security requirements.

### Main Objectives

- Reduce infrastructure security risks;
- Enforce standardized security configurations;
- Protect sensitive and regulated data;
- Support regulatory compliance requirements;
- Improve security monitoring;
- Provide auditable evidence;
- Reduce configuration inconsistencies.

Enabling CSP supports compliance requirements but does
not automatically make an organization compliant.

Customers remain responsible for their own data governance,
access controls, operational procedures, and applicable
regulatory obligations.

## 2. Compliance Security Profile (CSP)

The Compliance Security Profile is a workspace-level
security configuration that enforces additional
security controls.

### Main Security Controls

- CIS Level 1 hardened compute images;
- FIPS 140 validated encryption modules;
- AWS Nitro-based instance types;
- TLS 1.2 or higher;
- Enhanced security monitoring integration;
- Additional compliance-related restrictions.

### Security Architecture

    Databricks Workspace
        |
        Compliance Security Profile
        |
        |-- Hardened Compute Images
        |
        |-- FIPS Encryption Modules
        |
        |-- Nitro-Based Compute
        |
        |-- TLS 1.2+
        |
        |-- Enhanced Security Monitoring
        |
        |-- Compliance Evidence

CSP establishes a stronger security baseline
for regulated workloads.

## 3. Hardened Compute Images

CSP enforces compute images hardened according
to CIS Level 1 security recommendations.

### CIS

The Center for Internet Security (CIS) publishes
security benchmarks for operating systems,
applications, and cloud infrastructure.

### CIS Level 1 Objectives

- Reduce unnecessary system exposure;
- Disable unnecessary services;
- Establish secure operating system configurations;
- Reduce common configuration vulnerabilities;
- Maintain practical operational functionality.

### Hardened Image Architecture

    Standard Compute Image
        |
        Security Hardening
        |
        |-- Secure System Configuration
        |-- Reduced Attack Surface
        |-- FIPS Validated Modules
        |
        v
    Compliance-Hardened Compute Image

CSP reduces the need for customers to implement
every infrastructure hardening control manually.

## 4. FIPS 140 Validated Encryption

FIPS 140 defines security requirements for
cryptographic modules.

Databricks CSP uses FIPS 140 validated encryption
modules as part of its hardened infrastructure.

### Main Objectives

- Standardize cryptographic security requirements;
- Support regulated encryption requirements;
- Reduce the use of unapproved cryptographic modules;
- Provide evidence of cryptographic validation.

### Important Distinction

    Encryption
        = Protecting information using cryptography

    FIPS Validation
        = Validating cryptographic modules against
          defined security requirements

Using encryption does not automatically mean
that the cryptographic implementation is
FIPS validated.

## 5. AWS Nitro-Based Compute

CSP restricts supported clusters and SQL warehouses
to AWS Nitro-based instance types.

AWS Nitro provides hardware-assisted infrastructure
security and virtualization capabilities.

### Main Security Benefits

- Hardware-level isolation;
- Memory encryption capabilities;
- Reduced hypervisor attack surface;
- Improved workload isolation;
- Dedicated infrastructure management components.

### Compute Restriction

    Available AWS Instance Types
        |
        Compliance Security Profile
        |
        |-- Supported Nitro Instances --> Allowed
        |
        |-- Non-Nitro Instances -------> Unavailable

Non-Nitro instance types are removed from
the available compute selection.

### Operational Impact

After enabling CSP, organizations should review:

- Existing cluster configurations;
- Compute policies;
- Instance pools;
- Fleet instance selections;
- Workload sizing;
- Instance availability;
- Compute costs.

Existing compute policies may reference instance
types that are no longer available under CSP.

## 6. TLS 1.2 or Higher

CSP enforces modern Transport Layer Security
requirements for supported connections.

### Required Security Baseline

    TLS Version >= 1.2

### Main Objectives

- Protect data in transit;
- Prevent the use of outdated TLS protocols;
- Support secure communication;
- Meet applicable compliance requirements.

### Encryption Comparison

| Security Mechanism | Primary Purpose |
|---|---|
| Customer-Managed Keys | Customer control over encryption keys |
| TLS | Encryption of data in transit |
| FIPS Validated Modules | Validated cryptographic implementations |
| Nitro | Hardware-assisted infrastructure security |
| CSP | Enforcement of a hardened security baseline |

These mechanisms address different security
requirements and complement each other.

## 7. FIPS Network Connectivity

CSP requires additional network connectivity
for FIPS-related communication.

### Required Egress Port

    TCP 2443

This port was introduced in the Customer-Managed
VPC networking requirements.

### Network Components to Review

- Workspace security groups;
- Firewall egress rules;
- Centralized inspection infrastructure;
- Network access control lists, when applicable;
- Approved Databricks network destinations.

### Architecture

    Databricks Classic Compute
        |
        TCP 2443
        |
        Approved Network Path
        |
        v
    Databricks FIPS Endpoint

### Potential Failure Scenario

    Enable Compliance Security Profile
        |
        Existing Firewall Blocks Port 2443
        |
        FIPS Connectivity Failure
        |
        Potential Compute or Workload Disruption

Validate required network connectivity before
enabling CSP in existing environments.

## 8. Enhanced Security Monitoring (ESM)

Enhanced Security Monitoring provides additional
security visibility into Databricks infrastructure.

CSP is commonly paired with ESM through the
Enhanced Security and Compliance add-on.

### Main Capabilities

- Hardened host infrastructure;
- Security monitoring agents;
- Additional security telemetry;
- Reviewable security logs;
- Improved security investigation capabilities.

### CSP vs. ESM

| Capability | CSP | ESM |
|---|---|---|
| Hardened compliance baseline | Yes | Complementary |
| FIPS encryption requirements | Yes | Not its primary purpose |
| Nitro instance restrictions | Yes | Not its primary purpose |
| Security monitoring | Complementary | Primary purpose |
| Host-level security visibility | Complementary | Yes |
| Security investigation evidence | Yes | Yes |

### Core Distinction

    CSP
        = Enforce a hardened compliance baseline

    ESM
        = Provide enhanced infrastructure security visibility

Both capabilities contribute to a stronger
security and compliance posture.

## 9. Enhanced Security and Compliance Add-On

Databricks provides additional security and
compliance capabilities through the Enhanced
Security and Compliance add-on.

### Associated Capabilities

- Compliance Security Profile;
- Enhanced Security Monitoring;
- Automatic Cluster Update.

These capabilities support security hardening,
monitoring, and infrastructure maintenance.

According to the course material, CSP and ESM
are billed through this add-on or the Mission
Critical add-on introduced in Section 1.6.

### Important Consideration

The Enterprise pricing tier and additional
security add-ons should not be treated as
identical concepts.

Organizations must verify applicable commercial
and feature requirements before deployment.

## 10. Automatic Cluster Update

Automatic Cluster Update supports infrastructure
maintenance by applying supported compute
updates according to platform configuration.

### Main Objectives

- Maintain supported compute infrastructure;
- Reduce exposure to outdated components;
- Support security patch management;
- Improve infrastructure maintenance consistency.

### Operational Considerations

Organizations should account for:

- Maintenance windows;
- Compute restarts;
- Long-running workloads;
- Scheduled jobs;
- Workload availability requirements;
- Operational communication.

Automatic updates complement CSP and ESM
by supporting ongoing infrastructure maintenance.

## 11. Supported Compliance Standards on AWS

According to the course material, CSP supports
more than a dozen compliance standards on AWS.

### Examples

| Standard | Primary Focus |
|---|---|
| HIPAA | Protection of healthcare information |
| PCI-DSS | Payment card data security |
| FedRAMP Moderate | US federal cloud security requirements |
| FedRAMP High | Higher-impact US federal cloud security requirements |
| IRAP | Australian government security assessment |
| HITRUST | Information security and risk management |
| C5 | German cloud security requirements |
| K-FSI | South Korean financial sector security |
| ISMAP | Japanese government cloud security assessment |
| TISAX | Automotive industry information security |
| CCCS Medium | Canadian cloud security requirements |
| UK Cyber Essentials Plus | UK cybersecurity assurance |
| DoD IL5 | US Department of Defense Impact Level 5 |

### Important Considerations

- Standard availability may vary by region.
- Some standards require specialized deployments.
- Feature availability may vary by compliance profile.
- Additional contractual requirements may apply.
- Customers remain responsible for applicable controls.

Always verify the current Databricks compliance
documentation before selecting a standard.

## 12. AWS GovCloud

AWS GovCloud provides specialized AWS regions
designed to support sensitive and regulated
government workloads.

Databricks offers specialized deployments
within AWS GovCloud.

### GovCloud-Specific Characteristics

According to the course material:

- CSP is enabled by default on all GovCloud workspaces.
- FedRAMP High is associated with GovCloud deployments.
- DoD IL5 is available exclusively through
  Databricks for AWS GovCloud DoD.
- The referenced GovCloud DoD deployment region
  is `us-gov-west-1`.

### Deployment Comparison

| Feature | Commercial AWS | AWS GovCloud |
|---|---|---|
| General enterprise workloads | Supported | Subject to eligibility and requirements |
| CSP | Configurable | Enabled by default |
| Commercial compliance standards | Supported where available | Verify availability |
| FedRAMP High | Not the deployment described in the course | Supported in applicable deployment |
| DoD IL5 | Not supported | Exclusive GovCloud DoD deployment |
| Regional infrastructure | Commercial AWS regions | Specialized government regions |

### Important Distinction

AWS GovCloud and Databricks for AWS GovCloud DoD
should not be treated as interchangeable deployments.

Specific compliance authorizations depend on
the selected environment.

## 13. Compliance Profile Irreversibility

Enabling CSP is intended to be a permanent
workspace-level security decision.

Once a workspace has processed regulated data,
the compliance security profile and its individual
standards cannot be removed according to the course.

### One-Way Door Architecture

    Standard Workspace
        |
        Enable Compliance Security Profile
        |
        Process Regulated Data
        |
        v
    Regulated Workspace
        |
        X Disable CSP

Reverting to a non-CSP environment requires
creating a replacement workspace and performing
an appropriately governed migration.

### Operational Impact

Before enabling CSP, evaluate:

- Compliance requirements;
- Workload compatibility;
- Supported compute instance types;
- Network connectivity;
- Authentication mechanisms;
- Security monitoring;
- Additional costs;
- Workspace lifecycle requirements.

### Core Rule

Treat CSP enablement as an architectural
commitment rather than a temporary security setting.

## 14. Account-Level Compliance Defaults

Databricks allows organizations to configure
account-level defaults for security capabilities
on newly created workspaces.

### Available Security Defaults

According to the course material:

- Compliance Security Profile;
- Enhanced Security Monitoring;
- Automatic Cluster Update.

### Architecture

    Databricks Account
        |
        Account-Level Security Defaults
        |
        |-- CSP Enabled
        |-- ESM Enabled
        |-- Automatic Cluster Update Enabled
        |
        |-- New Workspace A
        |
        |-- New Workspace B
        |
        |-- New Workspace C

### Main Benefits

- Consistent security posture;
- Reduced configuration drift;
- Standardized workspace deployment;
- Reduced risk of missing compliance controls;
- Improved organizational governance;
- Simplified compliance evidence collection.

### Important Distinction

Account-level defaults apply to new workspaces.

Existing workspaces should be inventoried and
evaluated separately rather than assumed to
inherit every newly configured default.

## 15. Enabling CSP in an Existing Workspace

A controlled deployment process should be used
when enabling CSP in an existing environment.

### Recommended Workflow

    Identify Compliance Requirements
        |
        v
    Review Workspace Configuration
        |
        v
    Validate Compute Compatibility
        |
        v
    Validate Network Requirements
        |
        v
    Review Authentication Integrations
        |
        v
    Configure Monitoring
        |
        v
    Obtain Security Approval
        |
        v
    Enable Compliance Security Profile
        |
        v
    Validate Workloads and Evidence

### Pre-Deployment Validation

- Confirm applicable compliance standards.
- Review existing compute policies.
- Identify unsupported instance types.
- Validate TCP port 2443 connectivity.
- Review personal access token integrations.
- Verify audit log availability.
- Review encryption configurations.
- Estimate additional security costs.
- Document the irreversible nature of enablement.

The exact enablement procedure should follow
current Databricks documentation.

## 16. Compute Policy Compatibility

CSP changes the available compute instance
selection by restricting non-Nitro instance types.

### Potential Compatibility Problem

    Existing Compute Policy
        |
        Requires Non-Nitro Instance
        |
        Enable CSP
        |
        Instance Becomes Unavailable
        |
        Compute Provisioning Failure

### Recommended Remediation

1. Inventory existing compute policies.
2. Identify configured AWS instance types.
3. Review supported Nitro-based alternatives.
4. Update compute policy restrictions.
5. Review fleet instance selections.
6. Validate instance pool compatibility.
7. Execute representative workloads.
8. Compare performance and costs.

### Important Consideration

Fleet instance types should also be reviewed
after enabling CSP.

The available instance selection must satisfy
both workload requirements and compliance
restrictions.

## 17. Scoped Personal Access Tokens

Personal Access Tokens (PATs) provide
authentication for supported Databricks APIs.

Traditional broad PATs may provide access to
many API operations available to the associated
identity.

Scoped PATs reduce this exposure by restricting
the API operations a token may perform.

### Feature Status

According to the course material:

- Scoped PATs became Generally Available
  in April 2026.
- Databricks announced scoped PAT support
  for CSP workspaces.
- Automatic token scoping remains a preview
  capability in the context of the lecture.

### Broad vs. Scoped PATs

| Feature | Broad PAT | Scoped PAT |
|---|---|---|
| API access scope | Broader | Explicitly restricted |
| Least-privilege alignment | Lower | Greater |
| Credential misuse exposure | Larger | Reduced |
| Integration compatibility | Broader by default | Requires scope validation |
| Security governance | Less granular | More granular |

### Core Distinction

    Broad PAT
        = Broad API access within identity permissions

    Scoped PAT
        = API access restricted to defined scopes

Token scopes do not independently grant
permissions that the associated identity
does not possess.

## 18. Automatic PAT Scoping

Automatic PAT scoping analyzes API usage
to identify the operations required by
an existing token.

### Conceptual Workflow

    Existing Broad PAT
        |
        Observe API Usage
        |
        Identify Required API Scopes
        |
        Narrow Token Permissions
        |
        v
    Scoped PAT

### Main Objectives

- Reduce unnecessary token permissions;
- Improve least-privilege authentication;
- Reduce credential misuse exposure;
- Support migration from broad PATs.

### Operational Risks

Integrations may fail if their required API
operations are not included in the resulting
token scope.

Infrequently executed operations may not
be represented in a limited observation period.

### Recommended Preparation

- Inventory existing PAT-based integrations.
- Identify token owners.
- Identify long-lived tokens.
- Review API dependencies.
- Include infrequently executed workflows.
- Validate required token scopes.
- Monitor authentication and authorization failures.
- Prefer short-lived OAuth authentication
  where supported.

OAuth workload identity federation remains
an important alternative to long-lived
automation credentials.

## 19. Compliance Costs

CSP and ESM introduce additional commercial
and operational considerations.

### Potential Cost Components

- Enhanced Security and Compliance add-on;
- Mission Critical add-on, where applicable;
- Changes to available compute instance types;
- Additional security monitoring;
- Audit log storage and processing;
- Customer-Managed Keys;
- Private networking infrastructure;
- Compliance administration.

### Conceptual Cost Model

    Total Regulated Platform Cost
        =
        Databricks Compute Consumption
        + Applicable AWS Infrastructure
        + Security and Compliance Add-On
        + Networking Costs
        + Encryption Costs
        + Audit and Monitoring Costs

Actual charges depend on the selected
deployment, compute model, commercial agreement,
and enabled capabilities.

CSP should be included in the architecture
and cost planning process before deployment.

## 20. Compliance Shared Responsibility

Databricks provides platform security controls,
but customers remain responsible for their
own compliance obligations.

### Responsibility Comparison

| Responsibility | Primary Owner |
|---|---|
| Platform infrastructure hardening | Databricks |
| CSP enforcement | Databricks |
| Supported platform cryptographic modules | Databricks |
| Workspace compliance configuration | Customer |
| User and service principal permissions | Customer |
| Unity Catalog governance | Customer |
| Customer-managed network configuration | Customer |
| Customer-managed KMS key administration | Customer |
| Data classification | Customer |
| Audit retention requirements | Customer |
| Incident response procedures | Shared |
| Regulatory compliance assessment | Customer and applicable assessors |

The exact responsibility boundaries depend on
the service, deployment model, and applicable
compliance standard.

### Important Rule

    CSP Enabled
        != Automatic Organizational Compliance

A hardened platform supports compliance,
but organizational processes and evidence
remain necessary.

## 21. Compliance Controls Documentation

Databricks publishes compliance controls
documentation and security reference architectures.

These resources help organizations understand
how platform capabilities map to security
and regulatory requirements.

### Example Control Mapping

| Security Requirement | Supporting Capability |
|---|---|
| Hardened compute infrastructure | CSP |
| Validated cryptographic modules | FIPS |
| Encryption in transit | TLS 1.2+ |
| Hardware-assisted isolation | AWS Nitro |
| Customer-controlled encryption | CMK |
| Private network communication | PrivateLink |
| Restricted outbound communication | Firewall or Serverless Network Policies |
| Data authorization | Unity Catalog |
| Security monitoring | ESM |
| Activity auditing | Databricks Audit Logs and CloudTrail |
| Configuration monitoring | AWS Config |
| Infrastructure maintenance | Automatic Cluster Update |

This mapping is illustrative and does not
replace an official compliance control assessment.

## 22. Compliance Evidence and Audit Artifacts

A regulated environment must provide evidence
that its security controls are configured
and operating as intended.

### Databricks Configuration Artifacts

- CSP enablement records;
- Enabled compliance standards;
- Account-level security defaults;
- Enhanced Security Monitoring configurations;
- Automatic Cluster Update configurations;
- Workspace security configurations;
- Compute policies;
- Audit log delivery configurations;
- Customer-Managed Key configurations;
- Unity Catalog access policies;
- Network connectivity configurations.

### AWS Configuration Artifacts

- VPC configurations;
- Security group rules;
- Route tables;
- Firewall policies;
- VPC endpoint configurations;
- IAM roles and policies;
- KMS key policies;
- S3 bucket policies;
- CloudTrail records;
- AWS Config records.

### Operational Artifacts

- Security change approvals;
- Infrastructure as Code repositories;
- Deployment records;
- Access review reports;
- Incident investigation records;
- Recovery procedures;
- Security monitoring reports.

Compliance evidence should demonstrate both
configuration and ongoing operational effectiveness.

## 23. The Three Audit Witnesses

The three audit witnesses introduced in
Section 2.5 remain important components
of compliance evidence.

### Witness 1 - Databricks System Audit Table

    system.access.audit

Provides SQL-accessible Databricks audit information.

Typical investigation objectives:

- Identify Databricks principals;
- Review workspace activity;
- Investigate administrative operations;
- Analyze data access-related events.

### Witness 2 - S3 Audit Log Delivery

Provides Databricks audit records delivered
to customer-controlled AWS storage.

Typical objectives:

- Independent retention management;
- Long-term evidence preservation;
- SIEM integration;
- Security investigation;
- Customer-controlled access policies.

### Witness 3 - AWS CloudTrail

Provides AWS-side evidence of applicable
API operations.

Typical investigation objectives:

- IAM role assumptions;
- KMS operations;
- AWS infrastructure changes;
- Resource policy modifications;
- Applicable S3 data access events.

S3 object-level activity requires appropriate
CloudTrail data event configuration.

### Witness Comparison

| Witness | Primary Evidence |
|---|---|
| `system.access.audit` | Databricks platform activity |
| S3 Audit Log Delivery | Customer-retained Databricks audit evidence |
| AWS CloudTrail | AWS infrastructure and API activity |

The two Databricks audit mechanisms provide
different access and retention paths for
related platform audit information.

CloudTrail provides an independent AWS-side
perspective.

## 24. Enhanced Security Monitoring Evidence

ESM provides additional infrastructure-level
security evidence.

### Evidence Categories

- Security monitoring logs;
- Host-level security telemetry;
- Security investigation records;
- Applicable monitoring events.

### Combined Evidence Architecture

    Databricks Workspace
        |
        |-- Databricks Audit Logs
        |
        |-- S3 Audit Log Delivery
        |
        |-- Enhanced Security Monitoring
        |
        v
    Customer Security Monitoring Platform
        ^
        |
        |-- AWS CloudTrail
        |
        |-- AWS Config
        |
        |-- KMS Security Events
        |
        |-- Network Security Logs

Combining multiple evidence sources improves
security visibility and investigation capabilities.

Exact ESM log availability and retrieval
procedures depend on the supported configuration.

## 25. AWS Config

AWS Config provides configuration history
and evaluation capabilities for supported
AWS resources.

### Main Objectives

- Record AWS resource configurations;
- Track configuration changes;
- Evaluate applicable configuration rules;
- Support compliance assessments;
- Identify configuration drift.

### CloudTrail vs. AWS Config

| Feature | CloudTrail | AWS Config |
|---|---|---|
| Primary purpose | API activity auditing | Resource configuration tracking |
| Identifies API caller | Yes, where recorded | Not its primary purpose |
| Tracks resource configuration history | Indirectly | Yes |
| Evaluates configuration rules | Not its primary purpose | Yes |
| Supports incident investigations | Yes | Yes |
| Supports compliance evidence | Yes | Yes |

### Core Distinction

    CloudTrail
        = Who performed an AWS operation and when

    AWS Config
        = How supported AWS resources were configured
          and how those configurations changed

Both services must be appropriately configured
to provide the required evidence.

## 26. Audit Readiness

Organizations should rehearse compliance
evidence collection before formal audits.

### Recommended Audit Preparation

1. Identify applicable compliance standards.
2. Map required controls to platform capabilities.
3. Identify customer-owned responsibilities.
4. Collect CSP enablement records.
5. Verify security monitoring configurations.
6. Validate audit log delivery.
7. Review AWS CloudTrail coverage.
8. Review AWS Config recording and rules.
9. Collect encryption configuration evidence.
10. Collect network architecture documentation.
11. Review access control evidence.
12. Verify evidence retention requirements.
13. Document exceptions and remediation plans.
14. Rehearse producing evidence for auditors.

### Evidence Validation Questions

- Can we prove that CSP is enabled?
- Can we identify the selected compliance standards?
- Can we demonstrate that compute restrictions apply?
- Can we demonstrate encryption configuration?
- Can we identify who changed a security configuration?
- Can we retrieve historical audit records?
- Can we demonstrate private network restrictions?
- Can we explain how regulated data is authorized?
- Can we demonstrate that monitoring is operational?

Audit readiness requires more than enabling
security features.

The organization must be able to demonstrate
their configuration and effectiveness.

## 27. Compliance and Network Architecture

CSP complements the networking controls
introduced throughout Section 3.

### Recommended Regulated Classic Architecture

    Customer AWS Account
        |
        Customer-Managed VPC
        |
        |-- Private Compute Subnets
        |
        |-- Secure Cluster Connectivity
        |
        |-- Back-End PrivateLink
        |
        |-- Front-End PrivateLink
        |
        |-- Restricted Firewall Egress
        |
        |-- Required FIPS Connectivity: TCP 2443
        |
        |-- Scoped VPC Endpoint Policies
        |
        v
    Databricks Workspace
        |
        |-- Compliance Security Profile
        |
        |-- Enhanced Security Monitoring
        |
        |-- Automatic Cluster Update
        |
        |-- Customer-Managed Keys
        |
        |-- Unity Catalog
        |
        v
    Audit and Security Monitoring

### Important Distinction

CSP does not automatically configure every
networking, encryption, and governance control.

PrivateLink, CMK, endpoint policies, and
Unity Catalog require their own appropriate
configurations.

For Serverless Compute, use NCCs and Serverless
Egress Network Policies rather than relying
on Classic Compute network controls.

## 28. Compliance Defense-in-Depth

A regulated Databricks environment combines
multiple complementary security mechanisms.

| Layer | Security Mechanism | Primary Responsibility |
|---|---|---|
| Infrastructure | CSP and Nitro | Hardened compute infrastructure |
| Cryptography | FIPS and TLS | Validated cryptography and secure communication |
| Encryption | CMK | Customer-controlled key management |
| Networking | SCC and PrivateLink | Reduced public network exposure |
| Egress | Firewall or Network Policies | Restricted outbound communication |
| Authorization | IAM and Unity Catalog | Least-privilege access |
| Authentication | Scoped PATs and OAuth | Reduced credential exposure |
| Monitoring | ESM | Enhanced infrastructure security visibility |
| Auditing | Audit Logs and CloudTrail | Activity evidence |
| Configuration | AWS Config and Terraform | Configuration governance |

### Core Architecture

    Regulated Databricks Platform
        =
        Hardened Infrastructure
        + Secure Cryptography
        + Private Networking
        + Restricted Egress
        + Customer-Controlled Encryption
        + Least-Privilege Authorization
        + Security Monitoring
        + Auditable Evidence

No single control independently satisfies
every compliance requirement.

## 29. Compliance Troubleshooting Framework

| Symptom | Potential Cause | Investigation |
|---|---|---|
| Instance type unavailable | CSP Nitro restriction | Review supported instance types |
| Compute provisioning failure after CSP enablement | Incompatible compute policy | Review instance and fleet configurations |
| FIPS connectivity failure | TCP 2443 blocked | Review security groups and firewalls |
| API integration fails | Insufficient PAT scope | Review token scopes and identity permissions |
| Existing workspace lacks CSP | Account defaults apply to new workspaces | Review existing workspace configuration |
| Unable to disable CSP | Permanent compliance configuration | Review workspace replacement requirements |
| Missing audit evidence | Incorrect audit delivery configuration | Review system tables and S3 delivery |
| Missing AWS configuration history | AWS Config not recording applicable resources | Review AWS Config configuration |
| Missing S3 object-level activity | CloudTrail data events not enabled | Review CloudTrail coverage |
| Unexpected platform costs | Security add-on or compute changes | Review billing and commercial agreement |
| Encrypted resources inaccessible | KMS authorization or key state issue | Review CMK configuration and CloudTrail |

### Recommended Investigation Order

1. Identify the affected security control.
2. Verify CSP and enabled standards.
3. Review compute compatibility.
4. Verify network connectivity.
5. Review authentication and authorization.
6. Verify encryption configurations.
7. Review Databricks audit records.
8. Review ESM evidence.
9. Review AWS CloudTrail and AWS Config.
10. Document findings and remediation.

## 30. Compliance and Architecture Best Practices

- Identify regulatory requirements before deployment.
- Enable CSP from initial workspace creation when required.
- Treat CSP enablement as a permanent decision.
- Configure account-level security defaults deliberately.
- Enable Enhanced Security Monitoring where required.
- Configure Automatic Cluster Update appropriately.
- Review Nitro-based instance compatibility.
- Update compute policies and fleet selections.
- Validate TCP port 2443 connectivity.
- Inventory existing broad PAT integrations.
- Prefer least-privilege authentication.
- Use short-lived OAuth credentials where supported.
- Configure Customer-Managed Keys when required.
- Restrict public network exposure.
- Apply appropriate egress controls.
- Enforce Unity Catalog governance.
- Configure audit log delivery.
- Maintain appropriate CloudTrail coverage.
- Enable applicable AWS Config recording.
- Define evidence retention policies.
- Manage supported configurations through Terraform.
- Monitor configuration drift.
- Estimate additional compliance-related costs.
- Rehearse audit evidence collection.
- Document customer-owned compliance responsibilities.

## 31. Key Takeaways

- CSP enforces a hardened workspace security baseline.
- CSP uses CIS Level 1 hardened compute images.
- CSP uses FIPS 140 validated encryption modules.
- CSP restricts supported compute to AWS Nitro instances.
- CSP enforces TLS 1.2 or higher.
- FIPS-related connectivity requires TCP port 2443.
- CSP complements Enhanced Security Monitoring.
- Enhanced Security and Compliance capabilities include
  CSP, ESM, and Automatic Cluster Update.
- Databricks supports more than a dozen compliance
  standards on AWS according to the course.
- Supported standards include HIPAA, PCI-DSS,
  FedRAMP, HITRUST, and DoD IL5.
- FedRAMP High is associated with GovCloud deployments.
- DoD IL5 is exclusive to Databricks for AWS GovCloud DoD.
- The referenced GovCloud DoD region is `us-gov-west-1`.
- CSP is enabled by default on GovCloud workspaces.
- CSP enablement is effectively irreversible once
  regulated data has been processed.
- Reverting requires a replacement workspace.
- Account-level defaults can enforce security
  configurations on newly created workspaces.
- Existing compute policies must be reviewed after
  enabling CSP.
- Non-Nitro instance types become unavailable.
- Scoped PATs became GA in April 2026 according
  to the course material.
- Automatic PAT scoping is a preview capability
  in the context of the lecture.
- Inventory integrations that depend on broad PATs.
- CSP and ESM introduce additional security add-on costs.
- Compliance evidence includes configuration records,
  audit logs, ESM logs, and AWS-side artifacts.
- The three audit witnesses remain essential:
  system audit tables, S3 audit delivery, and CloudTrail.
- AWS Config provides resource configuration evidence.
- Compliance controls must be mapped to applicable
  regulatory requirements.
- Organizations should rehearse producing audit evidence.
- Enabling CSP does not automatically establish
  organizational compliance.

## 32. Important Terminology

| Acronym | Meaning |
|---|---|
| CSP | Compliance Security Profile |
| ESM | Enhanced Security Monitoring |
| CIS | Center for Internet Security |
| FIPS | Federal Information Processing Standards |
| TLS | Transport Layer Security |
| PAT | Personal Access Token |
| CMK | Customer-Managed Key |
| KMS | Key Management Service |
| HIPAA | Health Insurance Portability and Accountability Act |
| PCI-DSS | Payment Card Industry Data Security Standard |
| FedRAMP | Federal Risk and Authorization Management Program |
| IRAP | Information Security Registered Assessors Program |
| HITRUST | Health Information Trust Alliance |
| C5 | Cloud Computing Compliance Criteria Catalogue |
| ISMAP | Information System Security Management and Assessment Program |
| TISAX | Trusted Information Security Assessment Exchange |
| CCCS | Canadian Centre for Cyber Security |
| DoD | Department of Defense |
| IL5 | Impact Level 5 |
| IAM | Identity and Access Management |
| UC | Unity Catalog |
| SIEM | Security Information and Event Management |
| IaC | Infrastructure as Code |
| GA | General Availability |

## 33. Core Concepts to Remember

    Compliance Security Profile
        = Hardened workspace security baseline

    CIS Level 1
        = Standardized infrastructure hardening

    FIPS 140
        = Validated cryptographic modules

    AWS Nitro
        = Hardware-assisted infrastructure isolation

    CSP Compute Restriction
        = Supported Nitro instance types only

    TLS Requirement
        = TLS 1.2 or higher

    Port 2443
        = FIPS network connectivity

    Enhanced Security Monitoring
        = Additional infrastructure security visibility

    Automatic Cluster Update
        = Supported infrastructure maintenance and updates

    Enhanced Security and Compliance Add-On
        = CSP + ESM + Automatic Cluster Update

    GovCloud
        = Specialized regulated AWS environment

    FedRAMP High
        = Applicable GovCloud deployment

    DoD IL5
        = Databricks for AWS GovCloud DoD

    GovCloud CSP Default
        = Enabled

    CSP One-Way Door
        = Permanent compliance configuration

    Account-Level Security Default
        = Standardized security for new workspaces

    Scoped PAT
        = Token restricted to defined API scopes

    Automatic PAT Scoping
        = Narrow token access based on observed API usage

    Databricks Audit System Table
        = SQL-accessible platform activity evidence

    S3 Audit Log Delivery
        = Customer-retained Databricks audit evidence

    AWS CloudTrail
        = AWS API activity evidence

    AWS Config
        = AWS resource configuration evidence

    Compliance Evidence
        = Databricks Configuration Records
        + Three Audit Witnesses
        + ESM Logs
        + AWS-Side Artifacts

    Audit Readiness
        = Configured Controls
        + Operational Validation
        + Retained Evidence
        + Rehearsed Evidence Collection

    Production Compliance Strategy
        = CSP
        + ESM
        + Automatic Cluster Update
        + CMK
        + Secure Networking
        + Unity Catalog
        + Least-Privilege Authentication
        + Continuous Monitoring
        + Auditable Evidence

    CSP Enabled
        != Automatic Organizational Compliance

## 34. Study Notes

This summary is based on the supplied lecture material.

The shared responsibility comparison, compliance
control mapping, AWS Config explanation, deployment
workflow, troubleshooting framework, and audit readiness
checklist were added to reinforce practical understanding.

The most important assessment concepts are:

- Identifying the security controls enforced by CSP;
- Understanding CIS Level 1 and FIPS validation;
- Remembering the Nitro-only compute restriction;
- Remembering the TLS 1.2+ requirement;
- Remembering TCP port 2443 for FIPS connectivity;
- Distinguishing CSP from Enhanced Security Monitoring;
- Understanding the GovCloud compliance requirements;
- Remembering that DoD IL5 is exclusive to GovCloud DoD;
- Understanding the irreversible nature of CSP;
- Understanding account-level security defaults;
- Recognizing the operational impact on compute policies;
- Understanding scoped PATs and automatic token scoping;
- Recognizing additional security and compliance costs;
- Identifying the three audit witnesses;
- Distinguishing CloudTrail from AWS Config;
- Understanding how to produce compliance evidence.

Product-specific compliance authorizations, regional
availability, PAT rollout dates, security add-on pricing,
and exact enablement requirements reflect the supplied
course material and have not been independently verified.

Always consult current Databricks and AWS compliance
documentation before implementing regulated production
environments.