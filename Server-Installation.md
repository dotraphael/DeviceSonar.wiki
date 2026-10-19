The DeviceSonar server ships as a Linux Docker container. Run it on Docker Desktop, a Linux host, AWS, or Azure.

## What You Download

Two files that can be downloaded from https://github.com/dotraphael/DeviceSonar/releases pair together for every release:

| File | Purpose |
| --- | --- |
| `devicesonar-web-<version>.tar.gz` | Gzipped Docker image tarball. Self-contained - no host .NET runtime needed. |
| `devicesonar-deploy-<version>.zip` | Deploy bundle: `docker-compose.yml`, `.env.example`, and `README.md`. |

The image also ships the Windows agent and tools MSI installers - once the portal is running, download them straight from the server (see the Agent Installers section below).

Also required (no licence file or licence key is needed):

- An external MariaDB 11.8+ or SQL Server 2019+ instance reachable from wherever the container runs.
- Two base64-encoded 32-byte secrets - the master encryption key and the JWT signing key. Commands are below.

## Generate the Secrets

Run each command twice - once for `Encryption__MasterKey`, once for `Jwt__SigningKey`.

> [!WARNING]
> **Back up `Encryption__MasterKey`**
>
> If the master encryption key is lost, every encrypted tenant and device key becomes permanently unrecoverable. Save it somewhere durable before you start the container.

### Linux / macOS / Git Bash

```
openssl rand -base64 32
```

### Windows PowerShell 5+

```
$b=[byte[]]::new(32);[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b);[Convert]::ToBase64String($b)
```

## Install on Windows (Docker Desktop)

Best for a single-server deployment on a Windows Server or Windows 11 host. Docker Desktop uses WSL 2 to run the Linux container under the hood.

1. Install **Docker Desktop 4.x** with the WSL 2 backend enabled. Verify with `docker compose version` (must be v2+).
2. Unzip `devicesonar-deploy-<version>.zip` and open PowerShell in that folder.
3. Load the image:

   ```
   docker load -i ..\devicesonar-web-<version>.tar.gz
   docker images devicesonar/web
   ```
4. Copy the env template and edit it:

   ```
   copy .env.example .env
   notepad .env
   ```

   Fill in `DEVICESONAR_VERSION`, `ConnectionStrings__DeviceSonar`, `Encryption__MasterKey`, and `Jwt__SigningKey`. Values are passed verbatim - no escaping of `$`, `!`, or quotes.
5. Create the mount directories:

   ```
   mkdir recovery, certs, logs
   ```

   The server writes its super-admin recovery key to `recovery\recovery.key` on first start (see **Emergency SuperAdmin Password Reset** below).
6. Start the stack:

   ```
   docker compose up -d
   docker compose logs -f web
   ```
7. Browse to `http://<host>:8080`.

## Install on Linux

The native target. Lowest resource overhead, and works with any OCI-compatible runtime.

1. Install **Docker Engine 24.0+** (or Podman) with the Compose v2 plugin. Verify with `docker compose version`.
2. Unzip the deploy bundle and enter the directory:

   ```
   unzip devicesonar-deploy-<version>.zip
   cd devicesonar-deploy-<version>
   ```
3. Load the image:

   ```
   docker load -i ../devicesonar-web-<version>.tar.gz
   docker images devicesonar/web
   ```
4. Copy the env template, edit it, and create the mount directories:

   ```
   cp .env.example .env
   $EDITOR .env
   mkdir recovery certs logs
   sudo chown 1654:1654 recovery logs
   ```

   The container runs as UID 1654, so `recovery/` and `logs/` must be writable by that UID. The server writes its super-admin recovery key to `recovery/recovery.key` on first start (see **Emergency SuperAdmin Password Reset** below).
5. Start the stack:

   ```
   docker compose up -d
   docker compose logs -f web
   ```
6. Browse to `http://<host>:8080`.

## Install on AWS

Push the image to Amazon Elastic Container Registry (ECR), then reference it from ECS, EKS, or an EC2 host. The steps below outline ECS with Fargate; EKS and EC2 follow the same image-push pattern.

1. **Create an ECR repository** and authenticate Docker to it:

   ```
   aws ecr create-repository --repository-name devicesonar/web
   aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com
   ```
2. **Load, tag, and push** the image to ECR:

   ```
   docker load -i devicesonar-web-<version>.tar.gz
   docker tag devicesonar/web:<version> <acct>.dkr.ecr.<region>.amazonaws.com/devicesonar/web:<version>
   docker push <acct>.dkr.ecr.<region>.amazonaws.com/devicesonar/web:<version>
   ```
3. **Provision a database**: create an RDS for MariaDB or RDS for SQL Server instance. Note the endpoint, port, database name, user, and password.
4. **Store secrets** in AWS Secrets Manager or SSM Parameter Store: connection string, master key, JWT signing key.
5. **Create an ECS task definition** with:
   - Image: your ECR URI
   - Port mapping: container port `8080`
   - Environment variables injected from Secrets Manager: `ConnectionStrings__DeviceSonar`, `Encryption__MasterKey`, `Jwt__SigningKey`, plus any of `Database__Provider`, `DeviceSonar__Network__*` you need.
   - `SuperAdminCommands__RecoveryKeyPath=/app/recovery/recovery.key`.
   - A mounted EFS volume for `/app/recovery` (holds the generated `recovery.key`) and `/app/Logs`.
   - A health check hitting `http://localhost:8080/health/live`.
6. **Create an ECS service** with desired count 1, behind an Application Load Balancer. Configure the ALB to terminate TLS with ACM and forward to the container on port 8080.
7. Verify in the target group that the task reaches **Healthy**, then browse to the ALB DNS name.

## Install on Azure

Push the image to Azure Container Registry (ACR), then reference it from Azure Container Apps, AKS, or Azure Container Instances. The steps below outline Container Apps.

1. **Create an ACR** and authenticate Docker to it:

   ```
   az acr create --name <acrName> --resource-group <rg> --sku Basic
   az acr login --name <acrName>
   ```
2. **Load, tag, and push** the image to ACR:

   ```
   docker load -i devicesonar-web-<version>.tar.gz
   docker tag devicesonar/web:<version> <acrName>.azurecr.io/devicesonar/web:<version>
   docker push <acrName>.azurecr.io/devicesonar/web:<version>
   ```
3. **Provision a database**: Azure Database for MariaDB/MySQL flexible server, or Azure SQL. Note the endpoint, port, database name, user, and password.
4. **Store secrets** in Azure Key Vault and expose them to the app as environment-variable references.
5. **Create a Container App**:

   ```
   az containerapp create \
     --name devicesonar-web \
     --resource-group <rg> \
     --environment <envName> \
     --image <acrName>.azurecr.io/devicesonar/web:<version> \
     --target-port 8080 \
     --ingress external \
     --min-replicas 1 --max-replicas 1 \
     --secrets "conn=<kv-ref>" "master=<kv-ref>" "jwt=<kv-ref>" \
     --env-vars "ConnectionStrings__DeviceSonar=secretref:conn" \
                "Encryption__MasterKey=secretref:master" \
                "Jwt__SigningKey=secretref:jwt" \
                "Database__Provider=MariaDB" \
                "SuperAdminCommands__RecoveryKeyPath=/app/recovery/recovery.key"
   ```
6. **Mount a file share** for the recovery key. Create an Azure Files share and mount it read-write at `/app/recovery`; the server writes `recovery.key` there on first start.
7. **Configure a custom domain + certificate** on the Container App ingress. Container Apps handles TLS termination for you - keep the container on HTTP internally.
8. Browse to the Container App's FQDN.

> [!NOTE]
> **TLS in managed services**
>
> AWS ALB, Azure Application Gateway / Container Apps ingress, and Kubernetes ingress controllers (with cert-manager) all handle TLS termination better than the in-container Kestrel option. Leave the container on HTTP and let the platform manage certificate rotation.

## Agent Installers

The container image ships the Windows agent and tools MSI installers and serves them as static downloads from the portal root:

- `http(s)://<host>:<port>/DeviceSonar.Installer.Agent.msi` - the Windows inventory agent (see [Agent Installation](Agent-Installation)).
- `http(s)://<host>:<port>/DeviceSonar.Installer.Tools.msi` - super-admin command-line utilities for server operators (e.g. emergency password reset).

No separate portal download is needed - every deployed server carries the matching installer version for its release.

## Emergency SuperAdmin Password Reset

If every SuperAdmin is locked out, reset the built-in `admin` account with the `resetpwd` command of `DeviceSonar.SuperAdminCommands.exe`, which `DeviceSonar.Installer.Tools.msi` installs on a Windows machine (see Agent Installers above).

The command proves you have file-system access to the server by presenting the server's **recovery key file**:

- On startup the server generates a random recovery key file if one does not exist yet, and logs the file's path.
- Default location: `App_Data\recovery.key` under the web app's install folder. Override it with `SuperAdminCommands:RecoveryKeyPath` (environment variable `SuperAdminCommands__RecoveryKeyPath`).
- The deploy bundle's `docker-compose.yml` sets `SuperAdminCommands__RecoveryKeyPath=/app/recovery/recovery.key`, so the file appears on the host at `./recovery/recovery.key`.

To reset the password:

1. Copy the recovery key file to the machine where the tools are installed.
2. Run:

   ```
   DeviceSonar.SuperAdminCommands.exe resetpwd --recovery-key-file <path-to-recovery.key> --server-url https://<host>:<port> [--disable-mfa] [--bypass-untrusted-cert]
   ```

   `--disable-mfa` also removes MFA from the `admin` account. `--bypass-untrusted-cert` skips TLS certificate validation - use it only against a server you own that has a self-signed certificate.
3. Log in as `admin` with the password `ChangeMe!123` and set a new password when prompted.

The reset re-activates the `admin` account (recreating it, or restoring its SuperAdmin role, if needed), clears any lockout, and forces a password change at the next login.

> [!WARNING]
> **Treat `recovery.key` like a password**
>
> Anyone holding the file can reset the SuperAdmin password on that server. Delete the copy from the tools machine when you are done. To rotate the key, delete the file and restart the server - a new key is generated on startup.

> [!NOTE]
> **Multiple web replicas**
>
> Point every replica at the same shared key file (for example a shared volume mounted at `/app/recovery`), so the key you present is valid whichever replica handles the request.

If the key location is not writable, the server still starts, but it logs an error and `resetpwd` is unavailable until the file can be created.

## Upgrading to a Newer Version

1. Download the new `devicesonar-web-<newversion>.tar.gz`.
2. Load it: `docker load -i devicesonar-web-<newversion>.tar.gz` (Docker Desktop / self-hosted) or push to ECR/ACR (cloud).
3. Update `DEVICESONAR_VERSION` in `.env` (or the image tag in your task definition / Container App).
4. Apply: `docker compose up -d` (Compose) or update the service revision (ECS/Container Apps). Database migrations run automatically on startup.

Roll back by setting the previous tag and reapplying.

## Uninstall

Compose: `docker compose down` stops and removes the container. Add `-v` to also drop any named volumes. Your `./recovery`, `./certs`, and `./logs` bind mounts on the host are left untouched. Cloud: delete the ECS service / Container App, then the ECR / ACR repository.

## Post-Installation

1. Navigate to the portal URL and log in with the default super admin credentials.
2. Change the default SuperAdmin password on first login.
3. Configure **system settings** under Admin > Settings (date/time format, processing intervals, security policies).
4. Create your first **tenant**.
5. Configure **SMTP/email** settings under Tenant Settings.
6. Generate a **Write Key** for agent authentication.
7. Keep the **recovery key file** safe (its path is logged at startup) - you need it for an emergency SuperAdmin password reset.
