Frequently asked questions about DeviceSonar installation, configuration, agents, security, and general usage.

## General Questions

### What databases does DeviceSonar support?

MariaDB 11.8+ and SQL Server 2019+, on every installation. MariaDB is the default and recommended for most deployments.

### Do I need a licence file or licence key?

No. DeviceSonar has no licence file, licence key, online licence check, or editions. Every installation can use MariaDB or SQL Server, and every tenant gets every feature, including vulnerability scanning, executive reports, the Reporting API, API Read Keys, and Power BI integration.

### Why is MariaDB rejecting my connection with an "access denied" or "unknown database" error even though the credentials look right?

MariaDB identifiers are **case sensitive** on Linux hosts (where the DeviceSonar container runs). The database name, the username, and the host part of the user grant must all match exactly - `DeviceSonar`, `devicesonar`, and `DEVICESONAR` are three different databases, and `'devicesonar'@'192.168.%'` is a different grant than `'DeviceSonar'@'192.168.%'`.

Typical symptoms:

- `Access denied for user 'DeviceSonar'@'...' (using password: YES)` - the user was granted as `'devicesonar'` but the connection string uses `DeviceSonar`.
- `Unknown database 'devicesonar'` - the schema was created as `DeviceSonar` but the connection string lower-cases it.

Fix by aligning the case across all three places: the `CREATE DATABASE` / `CREATE USER` / `GRANT` statements on the database, and the `Database=` and `User=` parts of `ConnectionStrings__DeviceSonar` in `.env`.

### How often does the agent collect data?

Collection of data runs once daily via scheduled tasks.

### Where are agent logs stored?

Agent logs are stored at `C:\ProgramData\DeviceSonar\Logs\agent.log` by default. The path can be changed in `config.json` or via the `--logpath` CLI option.

### How do I change the server port?

The server runs as a container. The port is controlled by two values in `.env` (next to `docker-compose.yml`):

- `HOST_PORT` - the port on the host that clients connect to. Default `8080`.
- `DeviceSonar__Network__Port` - the port the app listens on *inside* the container. Default `8080`; set to `8443` when terminating TLS in-container.

After editing `.env`, apply with `docker compose up -d`. For managed services (ECS, Container Apps, AKS), edit the corresponding task definition / Container App / ingress configuration instead. Either way, update each agent's server URL to match.

### What happens if the agent cannot reach the server?

Collected data is stored locally in the LiteDB database. The next time the agent can reach the server, it will submit the pending data. No data is lost due to temporary connectivity issues.

### How is data encrypted?

DeviceSonar uses a three-layer encryption model. A Master Key encrypts Tenant Keys, Tenant Keys encrypt Device Keys, and Device Keys encrypt the actual inventory data. All data is encrypted using AES. Passwords are hashed using Argon2. Data in transit is protected by HTTPS/TLS (if enabled).

### Can I run the agent without administrator privileges?

No. The agent requires Administrator privileges because WMI queries, registry access, and scheduled task registration all require elevation. Running without admin will prevent data collection.

### What is the default admin login?

Username: `admin`, Password: the value set in `DefaultTenantPassword` in `appsettings.json` (or `ChangeMe!123` if not changed). You must change the password on first login.

### How do I back up the database?

Use your database tool's backup functionality. For MariaDB: `mysqldump`. For SQL Server: SQL Server Management Studio backup. Also back up the Master Key from `appsettings.json` - without it, encrypted data cannot be decrypted.

### How many database connections does the server need?

The web container holds one DB connection per active processing thread (default `Processing:Threads=25`) plus a small overhead for background services and the admin UI. MariaDB's default `max_connections=151` is enough for small fleets but can be exhausted by heavy concurrent inventory processing or large deployments - typically surfacing as `Too many connections` at startup or as failed processing cycles. See the official MariaDB tuning guide for context: [Handling Too Many Connections](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/handling-too-many-connections).

Recommended `max_connections` by fleet size:

- Up to 500 devices - `151` (default; usually fine)
- 500-2,000 devices - `300`
- 2,000-5,000 devices - `500`
- 5,000+ devices - `1000` or higher

Set in `my.cnf` under `[mysqld]` (e.g. `max_connections = 300`) and restart the database. Verify with `SHOW VARIABLES LIKE 'max_connections'` and watch `SHOW STATUS LIKE 'Max_used_connections'` for the high-water mark since the last DB restart.

### Why isn't a newly registered device's data showing up in inventory yet?

Automatic background processing skips devices that were registered less than **1 hour ago**. Brand-new devices are typically still mid-onboarding - the agent submits the initial inventory across multiple rules over several minutes, and processing too early can race the agent and persist a half-submitted snapshot to the inventory tables. Letting the first hour of data accumulate before the first processing cycle gives the agent time to finish its initial submission.

Once the device crosses the 1-hour mark, the next background cycle picks it up automatically (default cycle interval is 5 minutes; configurable in **Admin > Settings**). Manual processing in **Administration > Processing** ignores this rule, so an operator can force a fresh device through immediately if needed - useful for onboarding troubleshooting or when you know the agent has already finished submitting.

The deferral count appears in the server log on each background cycle: `Process all (parallel): deferring N device(s) registered within the last 60 minute(s).`

### Can I migrate from MariaDB to SQL Server?

There is no built-in migration tool. You can export data from MariaDB and import into SQL Server, however, this process is not supported.

### How does the Hardware ID work?

The agent generates a unique Hardware ID from the motherboard serial number, manufacturer and model, the BIOS serial number and manufacturer, and the system UUID. This persists across OS reinstalls and BIOS updates (if hardware is unchanged) and allows the server to identify returning devices.

### How do I deploy the agent to many machines at once?

Use the MSI installer with silent install properties via your preferred deployment tool (Group Policy, SCCM/MECM, Intune, PDQ Deploy, etc.). Example:

```
msiexec /i DeviceSonar.Installer.Agent.msi /qn ^
  APIURL="https://devicesonar.company.com" ^
  APIKEY="dson_w_<key-value>" ^
  TENANTNAME="MyTenant"
```

The MSI handles all configuration, scheduled task creation, and certificate installation automatically. No manual file copying or post-install commands are needed.

### How does hardware warranty tracking work?

DeviceSonar can automatically retrieve warranty information from Dell, HP, Lenovo, and Fujitsu. Configure the manufacturer API credentials in **Tenant > Tenant Information > Warranty API Credentials** or **Tenants > Settings > Warranty API Credentials**. Once configured, the warranty collection service periodically queries manufacturer APIs using device serial numbers to populate warranty status, start date, and expiration date. Warranty data appears on device detail pages and can be included in reports.

### How can I increase logging verbosity for troubleshooting?

Edit `config.json` and change `LogLevel` to `"Debug"` or `"Verbose"` (most detailed). Restart the agent or wait for the next scheduled run. Remember to set it back to `"Information"` after troubleshooting to avoid filling disk space.
