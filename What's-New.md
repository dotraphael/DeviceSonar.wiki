## Version 1.0 (v2026.10) - Initial Release

DeviceSonar 1.0 is the first public release of the platform. Key capabilities:

- **Server as a Linux Docker container.** A self-contained `linux-x64` image ships as a tarball; a deploy bundle with `docker-compose.yml`, `.env.example`, and a setup guide pairs with it. Runs on Docker Desktop (Windows/macOS), Linux hosts, and managed container services on AWS (ECS/EKS) and Azure (Container Apps / AKS).
- MSI installer for the agent with full wizard UI and silent install support
- MariaDB/MySQL and SQL Server database support - always external, provisioned by the customer
- Multi-tenant architecture with isolated data and encryption
- Inventory collection via WMI, Registry, and PowerShell rules
- Software catalog with automatic updates
- Vulnerability checks against CVE database
- Executive Reports
- Power BI integration
- Alert rules with email notifications
- Per-tenant SMTP and warranty API configuration
- Agent scheduled tasks with automatic data collection and submission
- Environment-variable-driven configuration: `ConnectionStrings__DeviceSonar`, `Encryption__MasterKey`, `Jwt__SigningKey`, `DeviceSonar__Network__*`, `Database__Provider`, `Sync__BaseUrl`, `SuperAdminCommands__RecoveryKeyPath`, plus optional tuning (`Processing__Threads`, `Inventory__MaxSubmissionSizeMB`, `Database__ServerVersion`, `Blazor__DetailedCircuitErrors`, `Metrics__AllowRemote`) - all supplied via `.env` and mounted volumes.
- Forwarded headers (`X-Forwarded-For`, `X-Forwarded-Proto`) for reverse-proxy deployments; `/health/live` and `/health/ready` endpoints for orchestrator probes.
