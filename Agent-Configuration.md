Complete reference for the DeviceSonar Agent configuration file, including all settings, defaults, and guidance for SSL and logging options.

## Configuration Reference

The agent stores its configuration in `C:\ProgramData\DeviceSonar\config.json`. The following table documents all available settings:

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `ApiBaseUrl` | string | (empty) | Server API URL (e.g., `https://server:5003`). Required. |
| `WriteKey` | string | - | Tenant API write key for authentication. Required. |
| `TenantName` | string | - | Tenant identifier. Required. |
| `LocalDatabasePath` | string | `C:\ProgramData\DeviceSonar\DeviceSonar.db` | Path to the local LiteDB file used for caching rules and collected data. |
| `LogPath` | string | `C:\ProgramData\DeviceSonar\Logs` | Log file directory. |
| `LogRetentionDays` | int | 5 | Number of days to keep log files before automatic cleanup. |
| `MaxLogSizeMB` | int | 5 | Maximum size of an individual log file in megabytes. A new file is created when this limit is reached. |
| `LogLevel` | string | Information | Minimum log level: Trace, Debug, Information, Warning, Error, Fatal. |
| `HardwareId` | string | auto | Auto-generated identifier derived from the motherboard, BIOS serial number and system UUID. |
| `DeviceId` | string | auto | Server-assigned device identifier, populated after the first successful registration. |
| `EncryptionKey` | string | auto | Per-device encryption key, generated automatically on first run. |
| `BypassUntrustedCertificate` | bool | false | Skip SSL certificate validation for self-signed certificates. |
| `ThemePreference` | string | system | Agent UI theme: `light`, `dark`, or `system`. |
| `Language` | string | en | ISO 639-1 language code for the agent UI. |

## Modifying Configuration

Configuration can be changed in two ways:

- **Edit config.json directly** - open the file in a text editor and modify the desired values.
- **Re-run `--configure`** - use the CLI configure command to update specific settings.

The agent must be restarted for changes to take effect. If scheduled tasks are running, they will pick up the new configuration on their next execution cycle.

## SSL Certificate Bypass

> [!WARNING]
> **Self-Signed Certificates**
>
> Only use `BypassUntrustedCertificate` in test environments. In production, always use a trusted certificate issued by a recognised Certificate Authority. Bypassing SSL validation exposes agent-to-server communication to potential man-in-the-middle attacks.

## Log Levels Explained

The `LogLevel` setting controls the verbosity of the agent log output. Use a more verbose level when troubleshooting issues, and a less verbose level in production to conserve disk space.

| Level | Description |
| --- | --- |
| `Trace` | Most verbose. Logs all internal details including method entry/exit, variable values, and low-level operations. |
| `Debug` | Diagnostic information useful for troubleshooting. Includes detailed processing steps and intermediate results. |
| `Information` | Normal operational events such as sync completion, collection counts, and successful submissions. |
| `Warning` | Potential issues that do not prevent operation but may require attention, such as retried connections or deprecated settings. |
| `Error` | Failures in specific operations such as a failed WMI query or a rejected submission. The agent continues running. |
| `Fatal` | Critical crashes that prevent the agent from continuing. The process will exit after logging the error. |
