Generate built-in and custom reports on device inventory, software changes, and compliance status. Export to PDF, integrate with PowerBI, and schedule automated delivery.

## Built-in Reports

DeviceSonar includes three standard report types that cover the most common reporting needs:

- **📋 Inventory Report** - A point-in-time snapshot of all devices showing hardware specifications, installed software, warranty status, and configuration data collected by active inventory rules.
- **🔄 Change Report** - Shows what changed between collection cycles, including newly installed software, removed applications, hardware changes, and configuration modifications.
- **📈 Executive Reports** - High-level summaries designed for management, covering application and hardware rationalisation across your fleet.

## Executive Reports

Executive reports provide strategic insights for IT management and decision-makers. Navigate to **Analytics > Executive Reports** to access these reports.

### Application Rationalisation

Analyses installed software across your device fleet to identify opportunities for consolidation and cost savings:

- Software installation counts across all devices
- Duplicate or redundant applications performing the same function
- Unused or rarely installed software that could be decommissioned
- License optimisation opportunities based on actual usage
- Software version distribution showing outdated installations

### Hardware Rationalisation

Analyses hardware inventory to support refresh planning and lifecycle management:

- Device age distribution and warranty status across the fleet
- Hardware specification analysis (CPU, RAM, disk) to identify under-performing devices
- End-of-life and end-of-support hardware identification
- Refresh cycle planning based on device age and performance metrics
- Cost projection for hardware replacement programmes

### OS Environment Rationalisation

Analyses the operating system environment across the selected group to identify upgrade opportunities:

- Operating system version distribution and upgrade readiness
- Microsoft Office / Microsoft 365 version analysis and upgrade paths
- Browser version distribution (Edge, Chrome, Firefox) and update compliance
- Browser extension inventory and analysis
- Software update status leveraging the software update checks
- Environment modernisation recommendations

**Prerequisite:** Devices must have submitted inventory data from `SystemInformation`, `AddRemovePrograms`, `AppxPackage`, `AppxProvisionedPackage`, and `BrowserExtension`.

### Security Compliance (Cyber Essentials Plus)

Analyses the security posture of devices in the selected group against Cyber Essentials Plus certification requirements:

- Patch management assessment based on software update compliance and CVE vulnerability exposure
- Secure configuration analysis using Microsoft Security Baselines for Windows, Edge, and Microsoft 365 Apps
- System settings review covering firewall, user access control, screen lock, and remote desktop policies
- Malware protection status verification across the fleet
- Overall Cyber Essentials Plus readiness scoring and gap analysis
- Prioritised remediation recommendations for each control area

**Prerequisite:** Devices must have submitted inventory data from `CpeVulnerabilityStatus`, Microsoft Security Baseline rules (e.g. `MSBaselineApps`, `MSBaselineEdge`, `MSBaselineW11`), `SoftwareUpdateStatus`, and `SystemSettings`.

### Security Baseline

Consolidated Word document covering the tenant's Microsoft Security Baseline posture end to end:

- Executive summary with fleet-wide score, tier distribution, and 30-day trend
- Top 10 worst-performing devices and top 5 failing settings per baseline
- Per-device, per-baseline scores for every assessed device (full list)
- Per-setting compliance rate across the fleet for each baseline
- Methodology - scoring weights, snapshot policy, and data freshness notes

**Prerequisite:** Devices must have been assessed against at least one Microsoft Security Baseline rule (e.g. `MSBaselineApps`, `MSBaselineEdge`, `MSBaselineW11`) and inventory has been processed.

## Custom Reports

Create saved reports with custom queries tailored to your organisation's specific needs. Custom reports support:

- Filtering by device group to focus on specific departments or locations.
- Date range selection to analyze data over a specific time period.
- Filtering by specific inventory fields to narrow the scope of the report.
- Join queries to combine data from multiple inventory collections into a single report.

## Report Features

| Feature | Details |
| --- | --- |
| **Date range selection** | Up to 90 days per request (Reporting API and inventory data API) |
| **Device group filtering** | Scope reports to one or more device groups |
| **PDF export** | Generate formatted PDF documents using QuestPDF |
| **Data export** | Export raw data for external analysis |

## Report Subscriptions

Schedule reports to be automatically generated and delivered via email on a recurring basis. Subscription options include:

- **Daily** - report generated and sent every day at the configured time.
- **Weekly** - report generated and sent once per week on a selected day.
- **Monthly** - report generated and sent on a specified day each month.

Report subscriptions require SMTP to be configured in the tenant settings. Navigate to **Customer > Settings** to configure your tenant's SMTP server.

## PowerBI Integration

Connect Power BI to DeviceSonar for advanced analytics, custom visualisations, and interactive dashboards. Navigate to **Reports > Power BI** to view connection details.

### Connecting Power BI

1. Navigate to **Reports > Power BI** in the portal
2. Copy the **API Read Key** and **Base URL** displayed on the page
3. In Power BI Desktop, select **Get Data > Web**
4. Enter the API URL for the inventory rule you want to query, e.g.:<br>`https://<server>/api/v1/reporting/<rule-name>`
5. Add HTTP headers: `X-Api-Key` (your Read Key) and `X-Tenant-Name` (your tenant)

### OData Filtering

The Reporting API supports OData query parameters for filtering data:

```
# Filter by specific field value
/api/v1/reporting/Win32_OperatingSystem?$filter=Caption eq 'Microsoft Windows 11 Pro'

# Filter with multiple conditions
/api/v1/reporting/Win32_ComputerSystem?$filter=TotalPhysicalMemory gt 8589934592

# Select specific fields
/api/v1/reporting/Win32_Processor?$select=Name,NumberOfCores,MaxClockSpeed
```

### Group Restrictions

API Read Keys can be restricted to specific device groups, limiting the data that Power BI can access. This allows you to create separate Power BI reports for different departments or locations without exposing data across groups.

## CSV Export

All reports support CSV export for external analysis. Software lists can also be exported as CSV for unsynced (manual) global rules. Click the **Export** button on any report view to download the data.

## Saved Reports

Save report configurations as reusable templates to avoid recreating complex reports each time. Saved reports can be shared with other users in the same tenant. Navigate to **Reports > Dashboard** to manage your saved report templates.

## Data Retention Impact

Reports can only display data that falls within the configured data retention period. Data beyond the retention window is automatically purged by the maintenance service and is no longer available for reporting.

Data retention is configured per tenant and has no upper cap.
