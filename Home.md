DeviceSonar is a Windows device inventory and management platform built for IT teams. It fills the gap that exists in Intune and other MDM solutions when it comes to detailed inventory collection, vulnerability tracking, alerting, and reporting. Through a client-server architecture with a web portal and lightweight Windows agents, DeviceSonar provides the depth of visibility that endpoint management tools were not designed to deliver.

## What is DeviceSonar?

DeviceSonar helps IT administrators maintain complete visibility over their Windows device fleet. Agents installed on each managed device collect detailed hardware and software inventory data using WMI, Windows Registry, and PowerShell. This data is encrypted, transmitted securely to a central server, and made available through an interactive web dashboard.

The platform goes beyond simple inventory collection. DeviceSonar maps installed software against known CVE databases to surface vulnerabilities, lets you define custom alert rules to enforce compliance policies, and generates reports that can be exported to PDF or integrated with PowerBI.

## Key Capabilities

- **📦 Device Inventory** - Automated hardware and software data collection from Windows machines via WMI, Registry, and PowerShell. Tracks processors, memory, disks, network adapters, installed applications, services, and more.
- **💿 Software Intelligence** - Comprehensive software catalogue with automatic categorisation, version tracking, and detection of outdated or unauthorised software across your fleet.
- **🛡 Vulnerability Management** - CVE mapping to installed software across your fleet. Severity tracking with CVSS scores, automated analysis, and prioritised remediation guidance for your security team.
- **🔔 Compliance & Alerts** - Define custom alert rules based on inventory data. Schedule compliance checks that run automatically and receive email notifications when devices fall out of policy.
- **📊 Reporting** - Built-in and custom report templates with PDF export. PowerBI integration for advanced analytics. Schedule reports and distribute them via email subscriptions.
- **🏢 Multi-Tenancy** - Fully isolated tenants with per-tenant encryption keys, inventory rules, compliance policies, and user management. Ideal for MSPs and large organisations with multiple divisions.

## Who is DeviceSonar For?

DeviceSonar is designed for professionals who manage Windows device fleets:

- **IT Administrators** who need a clear, centralised view of all hardware and software assets across the organisation.
- **System Engineers** responsible for maintaining consistent configurations, monitoring system health, planning hardware and software refresh cycles, and ensuring devices remain up to date.
- **Security Teams** tasked with identifying vulnerabilities, enforcing software policies, and ensuring compliance with internal or regulatory standards.

## Features and Limits

DeviceSonar needs no licence file or key and has no editions. Every installation and every tenant gets the full feature set: vulnerability scanning with CVE database sync, software list sync, global rule updates, CVE overrides, software mappings, device compliance posture scoring, the compliance and vulnerability dashboards, executive reports, the Reporting API, API Read Keys, and PowerBI integration.

| Item | Value |
| --- | --- |
| Database | MariaDB/MySQL or SQL Server, on every installation |
| Devices, tenants, inventory rules, super admins, alert rules | No product-wide cap. All items are available. You decide the limitations per tenant. |
| Data Retention | Configurable per tenant, no upper cap |
| Report / inventory data API date range | 90 days per request |
| Audit Log Retention | 365 days by default, up to 1825 days |

## Feedback

We value your input. If you have suggestions, feature requests, or bug reports, or need help with your deployment:

- [Submit Feature Ideas](https://github.com/dotraphael/DeviceSonar) - vote on and suggest new features
- [Submit Issues](https://github.com/dotraphael/DeviceSonar) - report bugs or request assistance
- [Commercial Support](https://www.rflsystems.co.uk) - professional support for your DeviceSonar deployment
