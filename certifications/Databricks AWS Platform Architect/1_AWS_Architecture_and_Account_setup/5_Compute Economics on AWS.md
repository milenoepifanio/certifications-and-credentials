# 1.5 - Compute Economics on AWS

## 1. Compute Cost Model

Classic Compute on AWS has two independent cost components:

- Databricks costs (DBUs);
- AWS infrastructure costs.

Both components must be evaluated together to optimize
the total cost of a workload.

### Databricks Costs

Databricks Unit (DBU) consumption is calculated according
to the workload SKU and its corresponding rate.

Main compute SKUs:

- All-Purpose Compute;
- Jobs Compute;
- Databricks SQL;
- Serverless Compute.

Important considerations:

- Jobs Compute is cheaper than All-Purpose Compute.
- Serverless DBUs include the underlying machine costs.
- DBU consumption is available in `system.billing.usage`.

### AWS Infrastructure Costs

Classic Compute generates additional infrastructure costs
in the customer's AWS account.

Main cost components:

- EC2 instances (On-Demand or Spot);
- EBS volumes;
- NAT Gateway data processing;
- S3 requests;
- Data transfer.

AWS infrastructure costs can be monitored through:

- AWS Cost Explorer;
- AWS Cost and Usage Report (CUR);
- AWS Budgets.

### Cost Model Comparison

| Component | Classic Compute | Serverless Compute |
|---|---|---|
| DBUs | Charged separately | Includes machine costs |
| EC2 | Customer AWS bill | Included in DBUs |
| EBS | Customer AWS bill | Managed by Databricks |
| Infrastructure management | Customer and Databricks | Databricks |

Classic Compute Cost = DBU Cost + AWS Infrastructure Cost

Optimizing only one component may result in higher
overall workload costs.

## 2. Fleet Instance Types

Fleet instance types dynamically select an appropriate
EC2 instance family at cluster launch.

Instead of specifying an exact instance family, the
customer specifies an instance category and size.

Example:

`mgd-fleet.xlarge`

Databricks selects an available instance based on:

- Instance capacity;
- Spot availability;
- Pricing signals.

### Fleet Naming Convention

| Identifier | Meaning |
|---|---|
| `m` | General-purpose |
| `c` | Compute-optimized |
| `r` | Memory-optimized |
| `g` | AWS Graviton (Arm64) |
| `d` | Local disk (NVMe) |
| `fleet` | Dynamic instance selection |

### Examples

| Instance Type | Description |
|---|---|
| `m-fleet.xlarge` | General-purpose fleet |
| `c-fleet.xlarge` | Compute-optimized fleet |
| `r-fleet.xlarge` | Memory-optimized fleet |
| `mgd-fleet.xlarge` | Graviton general-purpose fleet with local disk |

### Fleet Requirements

- Fleet sizes start at `.xlarge`.
- There is no `.large` fleet size.
- Instance selection occurs at cluster launch.
- Fleets without the `d` suffix have no local disk.
- At least one EBS volume must be configured through
  `aws_attributes.ebs_volume_*` when local disk is absent.
- Missing required EBS configuration causes cluster
  creation to fail.

### Benefits

- Fewer capacity-related launch failures;
- Greater instance availability;
- Improved cost optimization;
- Reduced dependency on specific EC2 instance families.

## 3. AWS Graviton

AWS Graviton processors use the Arm64 architecture and
provide improved price-performance for many Spark workloads.

Examples of Graviton instance families:

- `m7g`: General-purpose;
- `c7g`: Compute-optimized;
- `r7g`: Memory-optimized.

### Benefits

- Better price-performance;
- Potentially lower infrastructure costs;
- Suitable for many distributed Spark workloads.

### Considerations

- Validate application and library compatibility.
- Native x86 dependencies may not support Arm64.
- Instance availability varies by region and generation.

Graviton should be evaluated as a cost optimization
option for compatible workloads.

## 4. Spot Instances and Fallback

AWS Spot Instances provide discounted EC2 capacity
but can be interrupted when AWS needs to reclaim it.

Databricks supports combining Spot and On-Demand instances
within the same cluster.

### Recommended Cluster Configuration

- Driver: On-Demand instance;
- Workers: Spot instances;
- Fallback: On-Demand when Spot capacity is unavailable.

Losing the driver terminates the cluster, making
driver reliability particularly important.

### Configuration Parameters

| Parameter | Description |
|---|---|
| `SPOT_WITH_FALLBACK` | Uses On-Demand when Spot is unavailable |
| `first_on_demand` | Number of initial nodes using On-Demand |

Recommended API configuration:

    {
        "aws_attributes": {
            "availability": "SPOT_WITH_FALLBACK",
            "first_on_demand": 1
        }
    }

### Important Behavior

- The Databricks UI keeps the first node On-Demand.
- The API default for `first_on_demand` is `0`.
- When using the API, CLI, or Terraform, explicitly
  configure `first_on_demand: 1`.
- This ensures the driver runs on an On-Demand instance.

### Workload Recommendations

| Workload | Recommended Compute Strategy |
|---|---|
| Batch ETL | Spot workers + On-Demand driver |
| Scheduled jobs | Spot workers + On-Demand driver |
| Non-interactive processing | Spot with fallback |
| Interactive workloads | Prefer On-Demand for reliability |
| SLA-critical workloads | Prefer On-Demand for reliability |

## 5. Recommended Cost Optimization Strategy

For non-interactive workloads, the recommended starting
configuration combines:

- Jobs Compute;
- Fleet instance types;
- AWS Graviton;
- Spot workers;
- On-Demand driver;
- On-Demand fallback.

This strategy balances:

- DBU costs;
- AWS infrastructure costs;
- Instance availability;
- Cluster reliability.

Interactive and SLA-critical workloads may require
On-Demand instances to reduce interruption risks.

## 6. Cost Attribution with Tags

Custom compute tags allow organizations to attribute
Databricks and AWS infrastructure costs to specific
teams, projects, and business domains.

Example tags:

    cost_center = analytics
    project = alpine-dev

### Tag Propagation

    Databricks Compute Custom Tags
        |
        |-- Databricks Billing
        |       system.billing.usage
        |       custom_tags column
        |
        |-- AWS Infrastructure
                EC2 Instances
                EBS Volumes
                    |
                    AWS Cost Allocation Tags
                    |
                    Cost Explorer / CUR

Custom compute tags propagate to EC2 instances and
EBS volumes launched by Databricks.

The same tag keys can be used to correlate Databricks
DBU costs with AWS infrastructure costs.

### Common Tagging Dimensions

- Cost center;
- Project;
- Environment;
- Business domain;
- Team;
- Application.

## 7. AWS Cost Allocation Tags

AWS tags must be activated as Cost Allocation Tags
before they become available for cost analysis.

### Activation Process

1. Define custom tags in Databricks Compute.
2. Launch the AWS infrastructure.
3. Access the AWS Billing Console.
4. Activate the corresponding Cost Allocation Tags.
5. Group and analyze costs using Cost Explorer or CUR.

### Activation Requirements

- Activation must occur in the AWS Organization's
  management (payer) account.
- Member accounts receive `AccessDenied` when attempting
  to activate these tags.
- Activation is required once per tag key.
- A new tag key may take up to 24 hours to appear.
- Activation may take an additional 24 hours.
- The complete process may take up to 48 hours.
- Only costs incurred after activation carry the
  activated cost allocation tag.

## 8. Instance Pools and Tags

Instance pools have different tag propagation behavior.

| Compute Deployment | Tags Propagated to AWS |
|---|---|
| Direct cluster deployment | Cluster tags |
| Instance pool deployment | Pool tags |

When clusters use instance pools, the pool's tags
are propagated to the underlying EC2 infrastructure.

Therefore, organizations should standardize tags
at the pool level when using instance pools.

## 9. Tag Enforcement

Tagging requirements can be enforced at both the
Databricks and AWS levels.

### Databricks Compute Policies

Compute policies can:

- Require specific tag keys;
- Standardize compute configurations;
- Enforce organizational cost attribution requirements.

### AWS IAM Policies

The cross-account IAM role can enforce tagging
requirements using IAM conditions.

Main conditions:

- `aws:RequestTag`;
- `ec2:CreateAction`.

These conditions can require specific tags during
EC2 instance creation.

### Enforcement Comparison

| Layer | Mechanism |
|---|---|
| Databricks | Compute Policies |
| AWS | IAM Conditions |
| Cost Reporting | Cost Allocation Tags |

Combining both enforcement layers improves cost
governance and prevents untagged infrastructure.

## 10. Budget Management

Both Databricks and AWS budgets should be configured
to monitor the complete Classic Compute cost.

| Tool | Monitored Costs |
|---|---|
| Databricks Budgets | DBU consumption |
| AWS Budgets | AWS infrastructure costs |
| AWS Cost Explorer | Infrastructure cost analysis |
| AWS CUR | Detailed infrastructure billing |
| `system.billing.usage` | Databricks usage analysis |

Monitoring only Databricks or AWS provides an incomplete
view of total Classic Compute spending.

## 11. Key Takeaways

- Classic Compute costs consist of DBUs and AWS
  infrastructure charges.
- Serverless DBUs include the underlying machine costs.
- Jobs Compute is cheaper than All-Purpose Compute.
- Fleet instance types dynamically select instances at launch.
- Fleet sizes start at `.xlarge`.
- Fleets without local disk require EBS configuration.
- Graviton uses Arm64 and improves price-performance
  for many Spark workloads.
- Native x86 dependencies must be validated before
  adopting Graviton.
- Spot Instances reduce costs but introduce interruption risks.
- Keep the driver On-Demand using `first_on_demand: 1`.
- Use `SPOT_WITH_FALLBACK` for worker availability.
- The API default for `first_on_demand` is `0`.
- Cluster tags propagate to EC2 instances and EBS volumes.
- Instance pool deployments propagate pool tags to AWS.
- Cost Allocation Tags must be activated in the AWS
  management (payer) account.
- Tag activation may take up to 48 hours.
- Cost Allocation Tags apply to post-activation costs.
- Enforce tags using Databricks Compute Policies and
  AWS IAM conditions.
- Configure both Databricks Budgets and AWS Budgets.
- Optimize DBU and AWS infrastructure costs together.