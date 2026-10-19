All server settings are supplied as environment variables, typically via the `.env` file next to `docker-compose.yml`.

## The `.env` File

The deploy bundle's `docker-compose.yml` pulls values from a sibling `.env` file via `env_file:` with `format: raw`. That means every value reaches the container **verbatim** - passwords with `$`, `!`, quotes, and other shell metacharacters go in literally, no escaping.

Copy the template to start:

```
cp .env.example .env
$EDITOR .env
```

## Environment Variable Reference

### Required

| Variable | Description |
| --- | --- |
| `DEVICESONAR_VERSION` | Image tag to run. Must match what you loaded with `docker load`. Used by Compose only; not read by the app. |
| `ConnectionStrings__DeviceSonar` | Database connection string. **Username and password are required** - trusted-connection / integrated-security / certificate-based authentication is not currently supported. Examples:<br>`Server=db;Port=3306;Database=DeviceSonar;User=devicesonar;Password=...;SslMode=Preferred;` (MariaDB)<br>`Server=db,1433;Database=DeviceSonar;User Id=devicesonar;Password=...;TrustServerCertificate=True;Encrypt=True;` (SQL Server) |
| `Database__Provider` | `MariaDB` (default) or `SqlServer`. Both are available on every installation. |
| `Encryption__MasterKey` | Base64-encoded 32 random bytes. Encrypts tenant and device keys. **Loss = irrecoverable data**. |
| `Jwt__SigningKey` | Base64-encoded 32 random bytes. Signs agent access tokens. Must decode to at least 32 UTF-8 bytes. Rotating this invalidates outstanding agent tokens. |

### Network

| Variable | Default | Description |
| --- | --- | --- |
| `DeviceSonar__Network__Protocol` | `http` | `http` or `https`. Only controls the in-container listener. |
| `DeviceSonar__Network__Port` | `8080` | Port the container listens on. Used by Compose for the container side of the port mapping and the healthcheck URL. |
| `HOST_PORT` | `8080` | Port on the host mapped to `DeviceSonar__Network__Port`. Compose-only. |
| `DeviceSonar__Network__TlsCertPath` | - | In-container path to a `.pfx` file. Set to `/app/certs/server.pfx` if you mount `./certs` from the host. |
| `DeviceSonar__Network__TlsCertPassword` | - | Password for the PFX, or blank for a password-less PFX. |

### Optional

| Variable | Default | Description |
| --- | --- | --- |
| `DefaultTenantPassword` | `ChangeMe!123` | Initial SuperAdmin password. Forced to change on first login. |
| `Sync__BaseUrl` | `https://github.com/dotraphael/DeviceSonar/raw/main/Updates/` | Base URL for global rule, software-list, and CVE database sync. On GitHub it must be a `raw/` URL; a `blob/` URL returns a web page instead of the file. **Only change this when DeviceSonar support asks you to.** |
| `SuperAdminCommands__RecoveryKeyPath` | `App_Data/recovery.key` under the app folder | Location of the super-admin recovery key file used by `resetpwd`. The deploy bundle's compose file sets it to `/app/recovery/recovery.key` (see Fixed in `docker-compose.yml` below). |
| `Processing__Threads` | `25` | Maximum number of devices processed in parallel. |
| `Inventory__MaxSubmissionSizeMB` | `5` | Maximum size of a single agent inventory submission, in megabytes. Submissions larger than this are rejected with HTTP 413 before the body is fully read. Raise it if your fleet's typical payload approaches this cap. |
| `Database__ServerVersion` | auto-detect | Pins the MariaDB version used for SQL generation (e.g. `11.8.0-mariadb`), skipping the startup detection round-trip. When unset, the version is auto-detected from the database; if the database is unreachable at that moment the app falls back to the minimum supported dialect (10.5) and logs a warning. |
| `Blazor__DetailedCircuitErrors` | `false` | Sends detailed Blazor circuit exception messages to the browser console. Off in production by default because it can leak internals; enable temporarily when DeviceSonar support asks for browser-side diagnostics. |

### Fixed in `docker-compose.yml`

These are hardcoded in the bundle's compose file and not in `.env`:

- `SuperAdminCommands__RecoveryKeyPath=/app/recovery/recovery.key`
- `ASPNETCORE_ENVIRONMENT=Production`

## Volume Mounts

The bundle's compose file bind-mounts three host directories into the container:

| Host path | Container path | Mode | Purpose |
| --- | --- | --- | --- |
| `./recovery` | `/app/recovery` | read-write | The server writes `recovery.key` here on first start. Must be writable by UID 1654. Treat the file as a secret. |
| `./certs` | `/app/certs` | read-only | Optional - the PFX for in-container TLS. |
| `./logs` | `/app/Logs` | read-write | Application log files, daily-rolling. |

## HTTPS Setup

Two supported shapes:

### 1. Reverse proxy (recommended)

Run a reverse proxy (Caddy, Traefik, Nginx, Kubernetes ingress, AWS ALB, Azure Application Gateway, Azure Container Apps ingress) in front and terminate TLS there. Keep the container on HTTP internally. Benefits:

- Automatic certificate rotation (Let's Encrypt / cert-manager / ACM / Key Vault).
- One cert for multiple services.
- The proxy handles `X-Forwarded-For` / `X-Forwarded-Proto`, which the app already honours.

Leave `DeviceSonar__Network__Protocol` unset (defaults to `http`) and don't define `DeviceSonar__Network__TlsCertPath`.

### 2. In-container TLS (Kestrel terminates)

Useful when you don't want a separate proxy. You need a single file: a PFX containing the certificate and its private key, placed at `./certs/server.pfx`. Pick one of the recipes below depending on what you have.

#### Option A - Convert an existing PEM cert + key (Linux / macOS / Git Bash)

```
openssl pkcs12 -export -out server.pfx -inkey key.pem -in cert.pem
```

#### Option B - Export an existing certificate from the Windows certificate store

Run as Administrator. Replace the thumbprint with the one for your cert (find it in `certlm.msc` under *Personal > Certificates*, or list from PowerShell with `Get-ChildItem Cert:\LocalMachine\My`).

```
$cert = Get-ChildItem -Path Cert:\LocalMachine\My\<THUMBPRINT>
$pwd  = ConvertTo-SecureString -String '<export-password>' -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath .\server.pfx -Password $pwd
```

The resulting `server.pfx` includes the private key, which is what Kestrel needs. The certificate must have been imported or generated with an **exportable** private key, otherwise `Export-PfxCertificate` will refuse.

#### Option C - Create a self-signed PFX on Windows (PowerShell 5+)

Run as Administrator. Adjust `-DnsName` to the hostname(s) clients will use.

```
$cert = New-SelfSignedCertificate `
    -DnsName 'devicesonar.local', 'devicesonar.company.com' `
    -CertStoreLocation 'Cert:\LocalMachine\My' `
    -NotAfter (Get-Date).AddYears(5) `
    -KeyExportPolicy Exportable `
    -KeyAlgorithm RSA -KeyLength 2048 `
    -HashAlgorithm SHA256
$pwd = ConvertTo-SecureString -String '<export-password>' -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath .\server.pfx -Password $pwd
```

#### Option D - Create a self-signed PFX on Linux or Windows via PowerShell Core

Uses .NET APIs directly, so it works on PowerShell 7+ on any OS (no Windows cert store needed). Adjust the DNS name and password.

```
$dns = 'devicesonar.local'
$pfxPassword = '<export-password>'

$rsa = [System.Security.Cryptography.RSA]::Create(2048)
$req = [System.Security.Cryptography.X509Certificates.CertificateRequest]::new(
    "CN=$dns",
    $rsa,
    [System.Security.Cryptography.HashAlgorithmName]::SHA256,
    [System.Security.Cryptography.RSASignaturePadding]::Pkcs1)

$san = [System.Security.Cryptography.X509Certificates.SubjectAlternativeNameBuilder]::new()
$san.AddDnsName($dns)
$req.CertificateExtensions.Add($san.Build())
$req.CertificateExtensions.Add(
    [System.Security.Cryptography.X509Certificates.X509BasicConstraintsExtension]::new($false, $false, 0, $true))
$req.CertificateExtensions.Add(
    [System.Security.Cryptography.X509Certificates.X509KeyUsageExtension]::new(
        'DigitalSignature, KeyEncipherment', $true))

$cert = $req.CreateSelfSigned([DateTimeOffset]::UtcNow.AddDays(-1), [DateTimeOffset]::UtcNow.AddYears(5))
$pfxBytes = $cert.Export(
    [System.Security.Cryptography.X509Certificates.X509ContentType]::Pfx,
    $pfxPassword)
[System.IO.File]::WriteAllBytes((Join-Path (Get-Location) 'server.pfx'), $pfxBytes)
```

> [!NOTE]
> **Self-signed certs and trust**
>
> Browsers will warn on first visit because the self-signed cert isn't chained to a trusted root. Import the public half of the cert into the *Trusted Root Certification Authorities* store on each client machine, or use your internal PKI / Let's Encrypt for a CA-issued certificate.

#### Wire the PFX into the container

1. Place the PFX at `./certs/server.pfx` (the host side of the volume mount).
2. Update `.env`:

   ```
   DeviceSonar__Network__Protocol=https
   DeviceSonar__Network__Port=8443
   HOST_PORT=443
   DeviceSonar__Network__TlsCertPath=/app/certs/server.pfx
   DeviceSonar__Network__TlsCertPassword=<export-password-or-blank>
   ```
3. Restart: `docker compose up -d`.

> [!WARNING]
> **Passwords with special characters**
>
> Avoid non-ASCII characters in the PFX export password - .NET on Linux reads PFX passwords differently depending on encoding, and “complex” passwords can fail to decrypt at startup. ASCII letters, digits, and standard punctuation are safe.

## Logging

Logs stream to stdout (captured by Docker) *and* to a daily-rolling file in the mounted `./logs` directory.

- Stream live: `docker compose logs -f web`
- View historical on the host: `./logs/devicesonar-YYYY-MM-DD.log`

File rolling, retention count, and debug mode are internal defaults in the image. Increase verbosity by setting `Serilog__MinimumLevel__Default=Debug` in `.env`, then restarting.

> [!WARNING]
> **Debug-level logs**
>
> Debug level significantly increases log volume and logs SQL parameters - which may contain sensitive data. Only enable when actively troubleshooting, and revert afterwards.

## Applying Configuration Changes

Any `.env` change requires the container to restart:

```
docker compose up -d
```

Compose detects the env change and recreates the service. The database schema is not touched; all tenant data is preserved. Typical downtime is &lt; 30 seconds once migrations are already applied.
