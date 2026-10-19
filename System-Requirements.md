Review the minimum and recommended requirements for the DeviceSonar server, Windows agents, and web portal before beginning installation.

## Server Requirements

The DeviceSonar server ships as a self-contained `linux-x64` Docker image. Anywhere that can run an OCI container is a supported deployment target - your own Windows/Linux host, or a managed service on AWS or Azure.

| Platform | Requirements | Notes |
| --- | --- | --- |
| **Windows 10/11 / Windows Server 2019+** | Docker Desktop 4.x (WSL 2 backend) or Docker Engine | No IIS, no .NET runtime on the host - the image is self-contained. |
| **Linux (any modern distribution)** | Docker Engine 24.0+ with Compose v2, or any OCI runtime (Podman, containerd) | The native deployment target. Lightest resource footprint. |
| **AWS** | ECS (Fargate or EC2), EKS, or EC2 with Docker installed | Push the image to ECR; reference it from an ECS task definition or Kubernetes Deployment. |
| **Azure** | Azure Container Apps, AKS, or Azure Container Instances | Push the image to Azure Container Registry (ACR); reference it from the compute resource. |

### Compute Resource Requirements

Two deployment shapes are supported. Pick the table that matches yours.

#### Separated Servers (web container and database on different hosts)

**Web server**

| Resource | Minimum | Recommended |
| --- | --- | --- |
| **CPU** | 4 vCPU | 8 vCPU |
| **RAM** | 4 GB | 16 GB or more |
| **Disk space (host)** | 2 GB - image (~250 MB compressed, ~700 MB unpacked) plus logs | 10 GB for log retention headroom |
| **Host architecture** | x86_64 / amd64 | Same - the image is built for `linux/amd64`. |

**Database server**

| Resource | Minimum | Recommended |
| --- | --- | --- |
| **CPU** | 4 vCPU | 8 vCPU |
| **RAM** | 8 GB | 32 GB |

> [!NOTE]
> **Sizing depends on the number of clients**
>
> Database sizing depends on the number of managed devices, the number of active inventory rules, and your retention policy. Scale up for larger fleets.

#### Co-Hosted (web container and database on the same host)

| Resource | Minimum | Recommended |
| --- | --- | --- |
| **CPU** | 6 vCPU | 8 vCPU |
| **RAM** | 8 GB | 32 GB |
| **Disk space (host)** | 2 GB - image (~250 MB compressed, ~700 MB unpacked) plus logs | 10 GB for log retention headroom |
| **Host architecture** | x86_64 / amd64 | Same - the image is built for `linux/amd64`. |

> [!NOTE]
> **Sizing depends on the number of clients**
>
> Co-hosted sizing depends on the number of managed devices. Scale up for larger fleets, or split the database onto its own host using the separated-servers sizing above.

## Database Requirements

DeviceSonar always uses an **external database**. You provision and manage it; the container connects to it over the network. A managed database service (AWS RDS, Azure Database for MariaDB/MySQL, Azure SQL) is the simplest option, but self-hosted instances are equally supported.

| Engine | Version | Notes |
| --- | --- | --- |
| **MariaDB** | 11.8 or newer | Default and recommended. MySQL 8.0+ is also compatible via the same Pomelo driver. |
| **SQL Server** | 2019 or newer | Supported on every installation. Set `Database__Provider=SqlServer`. |

> [!NOTE]
> **Connection details**
>
> The container reads `ConnectionStrings__DeviceSonar` from `.env`. The database user needs `CREATE`, `ALTER`, `INDEX`, `INSERT`, `UPDATE`, `DELETE`, and `SELECT` on the target schema - schema migrations run on first startup.

### MariaDB `max_connections`

The web container holds one DB connection per active processing thread (default `Processing:Threads=25`) plus a small overhead for background services and the admin UI. The default `max_connections=151` is enough for small fleets, but heavy concurrent inventory processing or large deployments can exhaust it and surface as `Too many connections` startup errors or processing-cycle failures. See the official MariaDB tuning guide for context: [Handling Too Many Connections](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/handling-too-many-connections).

| Fleet size | `max_connections` |
| --- | --- |
| Up to 500 devices | 151 (default - usually fine) |
| 500-2,000 devices | 300 |
| 2,000-5,000 devices | 500 |
| 5,000+ devices | 1000+ |

Set the value in `my.cnf` / `my.ini` under `[mysqld]` and restart the database:

```
[mysqld]
max_connections = 300
```

Verify with:

```
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Threads_connected';
SHOW STATUS LIKE 'Max_used_connections';
```

`Threads_connected` is the current count; `Max_used_connections` is the high-water mark since the last database restart.

## Network Requirements

### Inbound

| Port | Protocol | Source | Purpose |
| --- | --- | --- | --- |
| `8080` (default; override via `HOST_PORT`) | HTTP or HTTPS | Agents and operator browsers | Web portal, REST API, and agent inventory submission. |

For HTTPS you have two options: terminate TLS in-container by mounting a PFX (`./certs/server.pfx`) and setting `DeviceSonar__Network__Protocol=https`, or keep the container HTTP and run a reverse proxy (Caddy, Traefik, Nginx, AWS ALB, Azure Application Gateway) in front. The reverse-proxy route plays best with Let's Encrypt / cert-manager auto-rotation.

### Outbound

| Destination | Protocol / Port | Required? | Purpose |
| --- | --- | --- | --- |
| Your database host | MariaDB/MySQL 3306 or SQL Server 1433 (TCP) | Required | Schema migrations, tenant data, and all runtime queries. |
| `github.com/dotraphael/DeviceSonar` | HTTPS / 443 | Recommended | Global rule, software-list, and CVE database sync. GitHub serves the files from `raw.githubusercontent.com`, so allow that host as well. Without this access the server keeps running on its existing rules and catalogues. |
| SMTP relay (if configured) | SMTP / 25, 465, or 587 | Optional | Alert emails. Configured per tenant. |
| Warranty API endpoints (Dell, HP, Lenovo, Fujitsu) | HTTPS / 443 | Optional | Per-tenant warranty lookups. Only used if the tenant provides credentials. |

> [!NOTE]
> **Offline deployments**
>
> Without access to `github.com/dotraphael/DeviceSonar`, global rules, the software list, and CVE data are not updated automatically - the deployment continues with its existing rules and catalogues.

## Agent Requirements

The DeviceSonar Agent runs on Windows desktops and servers. Administrator privileges are required for full inventory data collection.

| Component | Requirement |
| --- | --- |
| **Operating System** | Windows 11 or Windows Server 2016+ |
| **Runtime** | .NET 10 Runtime (Desktop) |
| **Privileges** | Administrator (required for WMI and Registry access) |
| **Disk Space** | ~500 MB for the agent application and local LiteDB database |
| **PowerShell** | PowerShell 7+ |
| **Network** | HTTP or HTTPS access to the DeviceSonar server |

> [!WARNING]
> **Administrator Privileges**
>
> The agent must run with administrator privileges to access WMI classes, certain Registry keys, and execute PowerShell collection scripts. Running without administrator rights will result in incomplete inventory data.

> [!NOTE]
> **PowerShell Execution Policy**
>
> PowerShell must be allowed to run on agent machines so the installer can execute necessary setup scripts and the agent can run PowerShell-based inventory rules. Ensure the execution policy permits script execution.

## Web Portal Browser Requirements

The DeviceSonar web portal is a Blazor application that runs in modern web browsers. The following browsers are supported:

- Microsoft Edge (Chromium-based) - latest version
- Google Chrome - latest version
- Mozilla Firefox - latest version
- Safari - latest version

JavaScript must be enabled in the browser for the portal to function.

## Database Sizing Guidelines

Database storage requirements depend on the number of managed devices, the number of active inventory rules, and your data retention policy. Use the following estimates for capacity planning:

| Scenario | Devices | Retention | Estimated Storage |
| --- | --- | --- | --- |
| Small | 200 | 90 days | ~6 GB |
| Medium | 500 | 180 days | ~30 GB |
| Large | 1,000 | 365 days | ~120 GB |
| Very large | 5,000 | 365 days | ~600 GB |

> [!NOTE]
> **Storage Estimate**
>
> These estimates assume approximately 10 MB of database storage per device per month with a typical set of inventory rules enabled. Actual usage will vary depending on the number and complexity of your active rules, the amount of installed software on each device, and how frequently data changes.
