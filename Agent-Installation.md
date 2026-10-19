Install the DeviceSonar Agent using the MSI installer with full wizard or silent mode for mass deployment.

## Prerequisites

- **Windows 11 24H2** or newer (build 26100+)
- **64-bit** operating system
- **Administrator privileges**
- **PowerShell 7** - required for PowerShell-based inventory rules. Download from the official [PowerShell GitHub releases page](https://github.com/PowerShell/PowerShell/releases).
- **DeviceSonar server** must be running and accessible
- An **API Write Key** generated from the DeviceSonar web portal (under **Customer > Keys**)

> [!NOTE]
> **Microsoft Certificate Import**
>
> During installation, the agent installer imports Microsoft code signing certificates used by PowerShell modules into the Trusted Publishers certificate store. This is required for PowerShell modules that are signed by Microsoft. The import is limited to certificates matching the following subjects:
>
> - `CN=Microsoft Windows, O=Microsoft Corporation, L=Redmond, S=Washington, C=US`
> - `CN=Microsoft Corporation, O=Microsoft Corporation, L=Redmond, S=Washington, C=US`

## Download the Installer

Download `DeviceSonar.Installer.Agent.msi` directly from your DeviceSonar server - every deployment serves the matching installer version at:

```
http(s)://<server>:<port>/DeviceSonar.Installer.Agent.msi
```

## Interactive MSI Install

Run the installer as administrator:

```
msiexec /i DeviceSonar.Installer.Agent.msi
```

The wizard guides you through the following steps:

### Configuration

Enter the connection details to the DeviceSonar server:

- **Server URL** - the full URL of your DeviceSonar server (e.g., `https://devicesonar.company.com`)
- **API Write Key** - starts with `dson_w_` (generated from the web portal)
- **Tenant Name** - the tenant to associate this agent with

The installer validates the connection by calling the server health endpoint before proceeding. If the server uses a self-signed or untrusted SSL certificate, a warning dialog allows you to accept it.

### Install Directory

Choose the installation folder (default: `C:\Program Files\DeviceSonar`).

### Installation

The installer automatically:

- Imports Root CA and Code Signing CA certificates to the Local Machine certificate store
- Creates configuration and log directories under `C:\ProgramData\DeviceSonar`
- Generates `config.json` with the provided server credentials
- Creates scheduled tasks for automated inventory collection
- Runs an initial sync to download inventory rules
- Creates desktop and Start Menu shortcuts

## Silent MSI Install

```
msiexec /i DeviceSonar.Installer.Agent.msi /qn ^
  APIURL="https://devicesonar.company.com" ^
  APIKEY="dson_w_<key-value>" ^
  TENANTNAME="MyTenant"
```

For servers with self-signed certificates, add `BYPASSCERT="1"`:

```
msiexec /i DeviceSonar.Installer.Agent.msi /qn ^
  APIURL="https://devicesonar.company.com" ^
  APIKEY="dson_w_<key-value>" ^
  TENANTNAME="MyTenant" ^
  BYPASSCERT="1"
```

> [!NOTE]
> **Mass Deployment**
>
> For mass deployment, use Group Policy, SCCM/MECM, or Intune to deploy the MSI silently with the properties above. No manual file copying or configuration is needed.

### Silent Install Properties

| Property | Default | Description |
| --- | --- | --- |
| `INSTALLDIR` | `C:\Program Files\DeviceSonar` | Installation directory |
| `APIURL` |  | DeviceSonar server URL (required) |
| `APIKEY` |  | API Write Key starting with `dson_w_` (required) |
| `TENANTNAME` |  | Tenant name (required) |
| `BYPASSCERT` | `0` | Set to `1` to accept untrusted SSL certificates |

## Uninstall

```
msiexec /x DeviceSonar.Installer.Agent.msi /qn
```

Removes scheduled tasks and data directories.

## Rollback

If any error occurs during installation, all changes are automatically rolled back including installed files, scheduled tasks, configuration files, data directories, and imported certificates.

## Upgrade

The MSI supports major upgrades. Installing a newer version automatically removes the previous version. The server URL and tenant name are preserved from the registry during upgrades.

## File Locations

| Path | Purpose |
| --- | --- |
| `C:\Program Files\DeviceSonar\` | Agent binaries and certificates |
| `C:\ProgramData\DeviceSonar\config.json` | Agent configuration |
| `C:\ProgramData\DeviceSonar\DeviceSonar.db` | Local LiteDB database |
| `C:\ProgramData\DeviceSonar\Logs\` | Agent log files |
