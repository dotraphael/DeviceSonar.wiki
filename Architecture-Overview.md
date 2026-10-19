DeviceSonar uses a client-server architecture where lightweight Windows agents collect inventory data and submit it to a central server for processing, storage, and visualisation.

## System Architecture

The platform consists of three primary components: the Windows Agent, the Server Web Portal, and the Database. Agents communicate with the server exclusively over HTTPS.

<img width="1408" height="768" alt="DeviceSonar system architecture: Windows agents communicate over HTTPS with the ASP.NET Core server, which stores data in MariaDB or SQL Server" src="https://github.com/user-attachments/assets/f86a6a5d-544a-4332-b297-579d823bf6bd" />
*Figure 1: High-level system architecture showing agent-to-server communication over HTTPS*

## Agent Workflow

Each agent follows a recurring cycle of synchronisation, collection, and submission. Rule sync and data submission run every hour, while data collection runs once a day. The server processing interval is configured by the IT administrator.

<img width="1408" height="768" alt="Agent workflow: Rule Sync (hourly) to Data Collection (daily) to Data Submission (hourly) to Server Processing (admin-configured)" src="https://github.com/user-attachments/assets/61bf19ea-ca91-4dad-90a3-03a4cee2835a" />
*Figure 2: Agent data collection and submission workflow*

## Components

### Windows Agent

The DeviceSonar Agent runs on each managed Windows device as a set of scheduled tasks. It is responsible for:

- **Rule synchronisation** - downloads the latest inventory collection rules from the server every hour, ensuring each device always collects the data your organisation needs.
- **Data collection** - gathers hardware and software information once a day using WMI queries, Windows Registry reads, and PowerShell scripts defined by the active inventory rules.
- **Local storage** - stores collected data in a local LiteDB database, providing resilience against network outages. Data is queued locally until it can be successfully submitted.
- **Encrypted submission** - encrypts inventory data with the device-specific key and transmits it to the server every hour. Collected data is always encrypted before transmission, regardless of the transport protocol used.

### Server Web Portal

The server is an ASP.NET Core 10 application built with Blazor for the interactive dashboard. It serves multiple roles:

- **REST API** - provides endpoints for agent communication including rule distribution, data submission, and health checks.
- **Interactive dashboard** - Blazor-based web interface for browsing devices, reviewing inventory, analyzing vulnerabilities, managing alerts, and generating reports.
- **Background services** - hosted services that continuously process incoming inventory data, run vulnerability analysis against CVE databases, evaluate alert rules, and perform database maintenance tasks.
- **Inventory processing** - parses, validates, and normalises submitted data on a configurable schedule, storing results in the database and triggering any relevant alert evaluations.

### Database

DeviceSonar stores all persistent data in a relational database:

- **MariaDB 11.8+** - the default database engine. Recommended for most deployments.
- **SQL Server 2019+** - supported on every installation. Suitable for organizations that have standardised on Microsoft SQL Server infrastructure.

The database holds tenant configurations, device records, inventory snapshots, software catalogues, vulnerability mappings, alert rules, user accounts, and audit logs.

### Update Server

DeviceSonar maintains a global update server at `github.com/dotraphael/DeviceSonar` that provides:

- Inventory rule updates with new data collection definitions as Windows evolves.
- Software catalogue synchronisation with the latest entries.
- CVE Override database updates for vulnerability mapping.

Connectivity to the update server is optional but recommended. Without it, your deployment will continue to function using its existing rules and catalogues but will not receive updates.

## Data Flow

Understanding how data moves through DeviceSonar is important for planning your deployment and troubleshooting issues:

1. **Collection** - the agent executes inventory rules on the local device, querying WMI, the Registry, and running PowerShell scripts to gather hardware and software data.
2. **Encryption** - collected data is encrypted using the device-specific encryption key before leaving the machine.
3. **Transmission** - encrypted payloads are sent to the server over HTTPS on the configured port.
4. **Processing** - the server decrypts the data, validates it, and stores it in the database. Background services run vulnerability analysis and alert rule evaluation.
5. **Visualisation** - processed data is available in the web portal dashboard, where administrators can browse devices, review inventory, investigate vulnerabilities, and generate reports using the built-in reporting tools. Data can additionally be consumed via PowerBI or other third-party analytics tools using API Read Keys for advanced reporting and custom dashboards.

## Security Model

DeviceSonar uses a layered encryption model to protect data both in transit and at rest:

- **Master key** - a server-level key that encrypts all tenant-level keys. Generated during initial server setup and must be securely backed up.
- **Tenant keys** - each tenant has its own encryption key, derived and protected by the master key. Ensures complete data isolation between tenants.
- **Device keys** - each device receives a unique key encrypted by its tenant key. Used to encrypt inventory data before transmission.

Agent-to-server communication can be encrypted in transit using HTTPS. Regardless of the transport protocol, collected inventory data is always encrypted before transmission using the device-specific encryption key, ensuring data confidentiality even over unencrypted connections. The web portal uses JWT-based authentication for user sessions, while agents authenticate using API keys assigned during registration.

> [!NOTE]
> **Encryption Key Backup**
>
> The master encryption key is generated once during server setup. If this key is lost, encrypted data cannot be recovered. Always store a secure backup of your master key immediately after installation.
