Understand the three core operations the DeviceSonar Agent performs: rule synchronisation, data collection, and data submission.

## How the Agent Works

The DeviceSonar Agent performs three core operations on a recurring schedule. Each operation can also be triggered manually for testing or troubleshooting.

## Operation 1 - Rule Sync

The agent downloads inventory rules from the DeviceSonar server. Rules define what data to collect, including WMI queries, registry paths, and PowerShell scripts. Downloaded rules are stored in the local LiteDB database for use during data collection. Runs once per hour by default.

## Operation 2 - Data Collection

The agent executes the synced rules against the local system to gather device inventory data. Three collection methods are supported:

- **WMI** - queries Windows Management Instrumentation classes (e.g., `Win32_OperatingSystem`, `Win32_Processor`) to collect hardware and OS information.
- **Registry** - reads specific registry keys and values to gather software installation details, system settings, and configuration data.
- **PowerShell** - executes PowerShell scripts for advanced data collection scenarios, with optional signature verification for security.

Collected data is stored locally in the LiteDB database. Runs once a day by default.

## Operation 3 - Data Submission

The agent encrypts collected data with its device-specific encryption key, compresses the payload, and sends it via HTTPS POST to the server API. The server queues and processes submissions asynchronously. Runs once per hour by default.

## Full Run Cycle

The `--run` or `--fullrun` command executes all three operations in sequence: sync, collect, then send. This is useful for initial setup verification and troubleshooting.

## CLI Command Reference

| Command | Aliases | Description |
| --- | --- | --- |
| `(no args)` | - | Open GUI settings window |
| `--run` | `--fullrun` | Full cycle: sync, collect, send |
| `--sync` | `--rulesync` | Sync rules from server |
| `--collect` | `--collectdata` | Collect local device data |
| `--send` | `--submit`, `--submitdata` | Send data to server |
| `--healthcheck` | - | Validate setup, register scheduled tasks |
| `--configure` | - | Configure agent (with additional options) |
| `--version` | - | Show the agent version (no elevated prompt needed) |

The agent also sends its version to the server with every request; it appears in the **Agent Version** column of the device lists. The agent window shows it in the **Device** section, below the Hardware ID.

## Running Manually

Manual execution is useful for testing and verifying agent behaviour. Open an elevated Command Prompt or PowerShell window, navigate to the agent directory, and run the desired command. Check the console output and log files for results.

## Execution Flow

<img width="1408" height="768" alt="Agent execution flow: Start, check admin privileges, load config, then branch into sync, collect, or send operations before logging results and exiting]" src="https://github.com/user-attachments/assets/d296c710-2e36-482f-b489-7b1a0d19d11e" />
*Figure 1: Agent execution flow showing the three independent operation paths*
