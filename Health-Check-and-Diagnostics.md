Use the health check command to validate your agent installation, maintain the local database, and diagnose common issues using agent logs.

## Overview

The `--healthcheck` command validates the agent installation, verifies scheduled tasks, and performs database maintenance. It is designed to be run periodically (the default scheduled task runs weekly) and can also be triggered manually for troubleshooting.

## What It Checks

### Scheduled Tasks Validation

Verifies that all four required scheduled tasks exist with the correct executable paths and arguments. For each task, the health check reports **OK** or **MISSING**. Missing tasks are recreated automatically.

### Database Health

- Verifies the local LiteDB file exists and is accessible. Any agent task that finds the file unreadable (corrupt, or encrypted with a different Hardware ID) deletes and recreates it automatically - rules are re-synced from the server and inventory is re-collected on the next run.
- Lists all collections and their document counts.
- Performs automatic compaction to reclaim disk space.
- Reports file size before and after compaction.
- Cleans up backup files created during compaction.

### Configuration Validation

- Confirms `config.json` exists and is readable.
- Validates that required fields are present: `ApiBaseUrl`, `WriteKey`, `TenantName`.

## Running Health Check

```
DeviceSonar.Agent.exe --healthcheck
```

Must be run from an elevated (Administrator) Command Prompt or PowerShell.

## Exit Codes

- **0** - all checks passed successfully.
- **Non-zero** - one or more checks failed. Review the console output and log file for details.

## Log Output

All health check results are logged to `C:\ProgramData\DeviceSonar\Logs\agent.log`. Check the log file for detailed error messages if the health check reports failures.

## Agent Logs

| Property | Details |
| --- | --- |
| **Location** | `C:\ProgramData\DeviceSonar\Logs\agent.log` |
| **Format** | Timestamp, level, message |
| **Rolling files** | A new file is created when the current file reaches the maximum size (`MaxLogSizeMB`) |
| **Retention** | Configured via `LogRetentionDays` (default: 5 days) |
| **Troubleshooting** | Increase log level to `Debug` or `Verbose` for more detailed output |

## Reading Logs

Common log entries and what they mean:

| Log Entry | Meaning |
| --- | --- |
| `Rule sync completed` | Rules were successfully downloaded from the server. |
| `Collected X data items` | Data collection completed successfully with X items gathered. |
| `Data submitted successfully` | The server accepted the submitted inventory data. |
| `Connection refused` | The server is unreachable. Verify the server URL, port, and network connectivity. |
| `Unauthorized` | Invalid write key or tenant name. Verify the credentials in `config.json`. |
| `Certificate error` | SSL certificate issue. If using a self-signed certificate, consider enabling `BypassUntrustedCertificate` in test environments. |

## Database Compaction

The local LiteDB database file grows over time as data is written and deleted. The health check automatically compacts the database to reclaim unused space. Typical reduction is 20–50% in file size. Compaction is safe to run while the agent is not actively collecting data.
