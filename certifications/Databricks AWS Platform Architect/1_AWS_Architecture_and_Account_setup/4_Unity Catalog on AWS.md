# 1.4 - Unity Catalog on AWS

## 1. Unity Catalog Architecture

Unity Catalog (UC) separates data governance from physical
data storage.

- Governance is managed through the Unity Catalog metastore.
- Physical data is stored in S3 or Databricks-managed
  default storage.
- Storage locations can be defined at different levels
  of the Unity Catalog hierarchy.

### Regional Metastore

- One metastore per AWS region.
- Multiple workspaces in the same region can share a metastore.
- Automatically created metastores have no root storage.
- Creating metastores without root storage is the
  recommended architecture.
- Storage isolation should primarily occur at the catalog level.

### Unity Catalog Hierarchy

    Metastore (Regional)
        ├── Catalog
        │   ├── Schema
        │   │   ├── Tables
        │   │   ├── Views
        │   │   └── Volumes
        └── Workspace Catalog

The metastore provides centralized governance, while catalogs
and schemas organize data and define storage boundaries.

## 2. Managed Location Cascade

When a managed table or volume is created, Unity Catalog
resolves its physical storage location using the following
order of precedence:

1. Schema managed location;
2. Catalog managed location;
3. Metastore root storage.

The most specific configured location takes precedence.

| Level | Priority | Purpose |
|---|---|---|
| Schema | Highest | Specific storage requirements |
| Catalog | Intermediate | Business-domain isolation |
| Metastore | Lowest | Shared fallback storage |

### Example

    Metastore
        Root storage: Not configured

        Catalog: sales
            Managed location: s3://alpine-sales-managed/

            Schema: silver
                Uses catalog managed location

            Schema: gold
                Managed location: s3://alpine-sales-gold/

In this example:

- Silver tables use the catalog managed location.
- Gold tables use the schema managed location.
- The schema-level configuration overrides the catalog.

### Storage Design Best Practices

- Create metastores without root storage.
- Assign each business-domain catalog its own managed location.
- Use separate S3 buckets or prefixes for data isolation.
- Define appropriate IAM permission scopes.
- Use schema-level overrides only when necessary.

Common reasons for schema-level overrides:

- Data residency requirements;
- Different data lifecycle policies;
- Specific storage isolation requirements.

Without metastore root storage, creating managed objects
without an applicable managed location fails instead of
silently storing data in a shared bucket.

## 3. Workspace Catalogs

A workspace enabled for Unity Catalog can receive an
automatically created workspace catalog bound to that workspace.

The physical storage location depends on the workspace type.

### Classic Workspace

- Workspace catalog data resides in the workspace root bucket.
- The root bucket is registered through the Storage Configuration.
- Manually configured Classic workspaces require the optional
  IAM role (`role_arn`) to receive a workspace catalog.

### Serverless Workspace

- Workspace catalog data resides in default storage.
- Default storage is managed by Databricks.
- Storage resides in Databricks' AWS account.
- No customer-side S3 configuration is required.

### Workspace Catalog Comparison

| Feature | Classic Workspace | Serverless Workspace |
|---|---|---|
| Storage location | Workspace root bucket | Default storage |
| AWS account | Customer | Databricks |
| Storage management | Customer | Databricks |
| Bucket-level control | Available | Not available to customer |
| IAM configuration | Required for manually configured workspace catalogs | Managed by Databricks |

## 4. Default Storage

Default storage is a Databricks-managed storage solution
provided with Serverless workspaces.

### Benefits

- No S3 bucket provisioning.
- No customer-side storage configuration.
- Reduced operational complexity.
- Automatically integrated with Unity Catalog.

### Limitations

- Classic Compute cannot access default storage.
- Customers cannot configure bucket-level controls.
- External engine access through credential vending
  has additional limitations.
- Storage infrastructure is not directly visible
  to the customer.

### Mixed Compute Environments

Organizations using both Classic and Serverless Compute
should store shared data in customer-owned S3 buckets.

Governed access should be configured through:

- Unity Catalog Storage Credentials;
- Unity Catalog External Locations;
- Catalog Managed Locations.

This allows both compute models to access shared data
while maintaining centralized governance.

## 5. DBFS Deprecation

Databricks File System (DBFS) root and DBFS mounts
are deprecated.

New Databricks accounts are provisioned without:

- DBFS root;
- DBFS mounts.

These legacy storage mechanisms are replaced by
Unity Catalog-governed alternatives.

### Recommended Replacements

| Legacy Usage | Recommended Replacement |
|---|---|
| DBFS root files | Workspace Files or UC Volumes |
| DBFS mounts | UC External Locations |
| Shared files | UC Volumes |
| Library staging | UC Volumes |
| Data staging | UC Volumes |
| Mounted data lake buckets | UC External Locations |

### Legacy Workspaces

Older workspaces may still contain DBFS root storage
inside the workspace root bucket.

Recommended actions:

- Avoid creating new DBFS dependencies.
- Migrate existing DBFS mounts to External Locations.
- Migrate shared files and staging data to Volumes.
- Use Unity Catalog for centralized access control.
- Treat legacy DBFS storage as read-only history
  during migration.

## 6. Storage Architecture Best Practices

- Use one Unity Catalog metastore per AWS region.
- Avoid configuring metastore-level root storage.
- Define managed storage at the catalog level.
- Isolate business domains using dedicated S3 buckets
  or prefixes.
- Apply appropriate IAM permission scopes.
- Use schema-level storage overrides only when justified.
- Store shared Classic and Serverless data in customer S3.
- Replace DBFS dependencies with Unity Catalog objects.
- Use External Locations for governed access to existing
  data lake storage.
- Use Volumes for governed access to non-tabular files.

## 7. Key Takeaways

- Unity Catalog separates governance from physical storage.
- Each AWS region has one Unity Catalog metastore.
- Multiple workspaces can share the same regional metastore.
- Metastores without root storage are recommended.
- Managed storage resolution follows:
  Schema > Catalog > Metastore.
- Catalogs are the recommended storage isolation boundary.
- Schema managed locations override catalog managed locations.
- Classic workspace catalogs use the workspace root bucket.
- Serverless workspace catalogs use default storage.
- Default storage is managed by Databricks.
- Classic Compute cannot access default storage.
- Mixed compute environments should store shared data
  in customer-owned S3 buckets.
- DBFS root and mounts are deprecated.
- New Databricks accounts are DBFS-less.
- Unity Catalog Volumes, Workspace Files, and External
  Locations replace legacy DBFS functionality.