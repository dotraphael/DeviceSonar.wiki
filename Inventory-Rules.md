Inventory rules are templates that tell agents what data to collect from managed devices. Each rule defines a collection method, a target, and the properties to gather.

## What are Inventory Rules?

Inventory rules are the core building blocks of data collection in DeviceSonar. Each rule instructs agents on exactly what information to gather from a device and how to gather it. Rules specify a collection method (WMI, Registry, or PowerShell), identify a target to query, and list the specific properties or values to collect.

When agents synchronise with the server, they download the latest set of active rules and execute them during each collection cycle. The results are encrypted and submitted back to the server for processing.

## Collection Methods

DeviceSonar supports three collection methods, each suited to different types of data:

### WMI (Windows Management Instrumentation)

WMI queries allow agents to retrieve structured data from Windows system classes. Each WMI rule specifies:

- **Namespace** - the WMI namespace to query (e.g., `root\CIMv2`).
- **Class** - the WMI class to query (e.g., `Win32_OperatingSystem`).
- **Properties to collect** - the specific properties to retrieve (e.g., `Caption`, `Version`, `BuildNumber`).

For example, querying the `Win32_Processor` class returns detailed CPU information including name, core count, clock speed, and architecture for each processor in the device.

### Registry

Registry rules read specific values from the Windows Registry. Each rule specifies:

- **Hive** - the registry hive to access (e.g., `HKLM`, `HKCU`).
- **Key path** - the full path to the registry key.
- **Value names** - the specific values to read from the key.

For example, reading installed software entries from `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` provides application names, versions, publishers, and install dates for each registered program.

### PowerShell

PowerShell rules execute scripts directly on the managed device. Each rule contains:

- **Script content** - the PowerShell script to execute on the device.
- **Signature verification** - an optional signature check to ensure only authorized scripts are run.

PowerShell is the most flexible collection method. It can be used for tasks that WMI and Registry rules cannot handle, such as checking service status, parsing log files, or querying custom data sources.

> [!WARNING]
> **PowerShell Security**
>
> PowerShell rules execute code on managed devices. Use signature verification in production to prevent unauthorised scripts from running on your fleet. Unsigned scripts should only be used in test environments.

## Global vs Tenant Rules

DeviceSonar distinguishes between two scopes of inventory rules:

- **Global rules** - defined by the SuperAdmin and synced automatically from `github.com/dotraphael/DeviceSonar` (no licence or support contract required). Global rules apply to all tenants and provide a baseline set of inventory data collection across the entire deployment.
- **Tenant rules** - created by TenantAdmins and scoped to a single tenant. These rules apply only to devices belonging to that tenant. Tenant rules can supplement global rules with additional data collection or override global rules when tenant-specific behaviour is needed.

## Rule Sync Process

Agents download the latest set of active rules from the server on a daily basis by default. The server can also push updated global rules received from the update server. Rules are cached locally in a LiteDB database on each agent, ensuring that collection can continue even if the server is temporarily unreachable.

## Managing Rules in the Portal

Rules are managed through **Administration > Inventory Rules**.

Each rule has a category for organisational purposes, making it easy to group related rules (e.g., hardware, software, security, configuration). Rules can be enabled or disabled individually without deleting them.

## Rule Processing on the Server

When agents submit collected data, the server processes it against the configured rules. The processing pipeline runs every 5 minutes by default (configurable in server settings). A maximum of 1000 rules can be processed per cycle (also configurable), which is sufficient for most deployments.

| Setting | Default | Description |
| --- | --- | --- |
| Processing interval | 5 minutes | How often the server processes incoming inventory data |
| Max rules per cycle | 1000 | Maximum number of rules evaluated in a single processing cycle |
| Agent sync interval | 1 hour | How often agents download updated rules from the server |
