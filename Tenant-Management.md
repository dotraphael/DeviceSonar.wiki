Create and manage isolated organisational units within DeviceSonar.

## What is a Tenant?

A **tenant** is an isolated organisational unit within DeviceSonar. Each tenant has its own:

- Devices and device groups
- Users with role-based access
- Inventory rules and policies
- Encryption keys (isolated from other tenants)
- Data retention settings
- API keys (Write Key and Read Key)

Data is fully isolated between tenants - users in one tenant cannot see data from another tenant.

## Creating a Tenant

1. Navigate to **Admin > Tenants > List**
2. Click **Create Tenant**
3. Enter the tenant name
4. Configure device limits and data retention
5. Save - the system generates encryption keys and API keys automatically

## Features and Limits

There are no tenant editions. Every tenant gets every feature, including device compliance posture scoring, the compliance and vulnerability dashboards, executive reports, the Reporting API, API Read Keys, Power BI integration, CVE overrides, and software mappings.

There is no product-wide cap on the number of devices, tenants, inventory rules, super admins, or alert rules. The per-tenant limits a SuperAdmin sets on each tenant (max devices, max admins, write/read keys, groups, rules, subscriptions, alert rules) still apply.

| Limit | Value |
| --- | --- |
| Data Retention | Configurable per tenant, no upper cap |
| Report / Inventory Data API Date Range | 90 days per request |
| Audit Log Retention | 365 days by default, up to 1825 days |

## Tenant Settings

Each tenant has its own configuration managed at **Customer > Settings**, accessible to both Super Admin and Tenant Admin.

### Email / SMTP Configuration

SMTP settings are configured per-tenant. Each tenant can have its own email delivery settings for alert notifications, report subscriptions, and password reset emails.

| Setting | Description | Example |
| --- | --- | --- |
| SMTP Host | Mail server hostname | smtp.office365.com |
| SMTP Port | Mail server port | 587 |
| SMTP Username | Authentication username | noreply@company.com |
| SMTP Password | Authentication password (stored encrypted) | - |
| From Address | Sender email address | noreply@company.com |
| Use SSL/TLS | Enable encrypted connection | Yes |

### Company Logo

Tenant administrators can upload a company logo from **Customer > Tenant Information**. The logo appears on exported PDF reports.

- **Formats:** PNG or JPG/JPEG
- **Maximum size:** 750KB
- **Minimum height:** 72px

The logo is stored as binary data in the database and can be uploaded, previewed, or removed from the Tenant Information page.

### Warranty API Integration

Warranty API credentials are configured per-tenant. DeviceSonar retrieves warranty information from device manufacturers using each tenant's own credentials.

| Manufacturer | Required Credentials |
| --- | --- |
| Dell TechDirect | Client ID, Client Secret |
| HP Warranty API | API Key, API Secret |
| Lenovo Support API | Client ID |
| Fujitsu Support API | API Key |

Once configured, the warranty collection service processes each tenant's devices with that tenant's credentials.

## API Keys

Each tenant has two types of API keys, managed at **Customer > Keys**:

### Write Key

Used by agents to authenticate when submitting inventory data. This is the key you configure in each agent's `config.json` (the `WriteKey` field).

- Sent by the agent in the `X-Api-Key` HTTP header
- Can be regenerated (all agents must then be reconfigured)

> [!WARNING]
> **Warning**
>
> Regenerating a Write Key immediately invalidates the old key. All agents using the old key will fail to authenticate until reconfigured.

### Read Key

Used for read-only access, primarily for:

- Report export integrations
- PowerBI connections
- External monitoring tools

## Tenant Configuration

Tenant-specific settings are managed within the tenant context:

- **Inventory Policies** (`Customer > Policies`): Tenant-specific inventory rules that supplement global rules
- **Device Groups** (`Customer > Groups`): Logical grouping of devices
- **Software Mappings** (`Customer > Software Mappings`): Custom software name mappings
- **Data Management** (`Customer > Data`): Data lifecycle and retention management
