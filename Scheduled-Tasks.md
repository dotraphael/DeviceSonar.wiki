The DeviceSonar Agent registers Windows scheduled tasks to automate data collection and submission without manual intervention.

## Automatic Scheduling

The agent registers Windows scheduled tasks to run its core operations automatically. These tasks are created (or recreated) by running the `--healthcheck` command.

## Scheduled Tasks

| Task Name | Command | Schedule | Description |
| --- | --- | --- | --- |
| `DeviceSonar-RuleSync` | `DeviceSonar.Agent.exe rulesync` | Once per hour | Downloads inventory rules from the server |
| `DeviceSonar-Collector` | `DeviceSonar.Agent.exe collect` | Once per day | Collects device data using synced rules |
| `DeviceSonar-Sender` | `DeviceSonar.Agent.exe send` | Once per hour | Submits collected data to the server |
| `DeviceSonar-HealthCheck` | `DeviceSonar.Agent.exe healthcheck` | Once per week | Validates setup and re-registers tasks if needed |

All tasks run with **HIGHEST** privileges under the **SYSTEM** account.

## Creating Tasks

Scheduled tasks are created automatically by the MSI installer during agent setup. If tasks need to be recreated (e.g., after manual deletion or corruption), an administrator can run the following command from an elevated Command Prompt or PowerShell:

```
DeviceSonar.Agent.exe --healthcheck
```

This deletes any existing DeviceSonar scheduled tasks and recreates them with the default configuration. The agent executable path is determined automatically from the current working directory.

## Verifying Tasks

Open Task Scheduler (`taskschd.msc`) and look for tasks prefixed with **DeviceSonar-**. For each task, verify:

- **Last Run Result** - should show `0x0` (success).
- **Next Run Time** - confirms the task is scheduled and will execute.
- **Run As** - should show `SYSTEM`.

## Modifying Schedules

Modifying scheduled task schedules is **not supported**. The weekly health check automatically validates and resets all scheduled tasks to their default configurations. Any custom schedule modifications made in Task Scheduler will be overwritten the next time the health check runs.

> [!WARNING]
> **Do Not Modify Schedules**
>
> The health check task runs weekly and will reset all DeviceSonar scheduled tasks to their default schedules. Custom modifications will be lost. If you need different scheduling behaviour, contact DeviceSonar support.

## Task Execution Order

The three operational tasks (RuleSync, Collector, Sender) run independently of each other. For optimal results, stagger their execution times:

1. **RuleSync** runs first to download the latest collection rules.
2. **Collector** runs 15 minutes later to collect data using the freshly synced rules.
3. **Sender** runs 30 minutes later to submit the newly collected data.

Adjust the trigger times in Task Scheduler if you want to enforce this staggered order. By default, all tasks are triggered on the same daily interval.

## Mass Deployment

Scheduled tasks are automatically created by the MSI installer during agent deployment. No additional configuration is required after installation. To validate the health of scheduled tasks on remote machines, you can trigger the health check command remotely via your enterprise deployment tool (SCCM/MECM, Intune, Group Policy, etc.):

```
DeviceSonar.Agent.exe --healthcheck
```

The health check validates and recreates any missing or misconfigured scheduled tasks.
