DeviceSonar ships with built-in inventory rules and a global software list that are automatically kept up to date from the update server.

## Default Inventory Rules

DeviceSonar ships with a set of built-in (global) inventory rules that cover common Windows data sources. These rules are automatically synced from the update server.

Global rules are read-only at the tenant level - only the **IsReported** flag can be toggled to control whether collected data appears in reports.

Rules have no edition tag - every rule is available to every tenant.

### Common Default Rules

The following are examples of built-in inventory rules included with DeviceSonar:

| Rule | Method | Description |
| --- | --- | --- |
| `Win32_ComputerSystem` | WMI | General computer system information (manufacturer, model, domain) |
| `Win32_OperatingSystem` | WMI | OS name, version, build number, and install date |
| `Win32_Processor` | WMI | CPU details including name, cores, clock speed, and architecture |
| `Win32_PhysicalMemory` | WMI | Installed RAM modules with capacity, speed, and manufacturer |
| `Win32_DiskDrive` | WMI | Physical disk information including model, size, and interface type |
| `Win32_NetworkAdapterConfiguration` | WMI | Network adapter settings including IP addresses and MAC addresses |
| `Win32_BIOS` | WMI | BIOS version, serial number, and manufacturer |
| `Win32_BaseBoard` | WMI | Motherboard manufacturer, product, and serial number |
| Installed Software | Registry | Applications registered in the Windows Uninstall registry keys |
| Windows Updates | WMI/PowerShell | Installed Windows updates and hotfixes |

## Global Rule Updates

Global rule updates provide your DeviceSonar server with the latest inventory collection rules, software catalogue entries, and CVE mappings from the DeviceSonar update service.

- Available on every installation - no licence or support contract is required.
- Rules are synced automatically from `github.com/dotraphael/DeviceSonar` (the `Sync__BaseUrl` setting).

> [!NOTE]
> **Offline Environments**
>
> If your server cannot reach `github.com/dotraphael/DeviceSonar`, DeviceSonar will continue to function with its existing rules. No data is lost. Updates will resume automatically once connectivity is restored.

## Software List

The global software list is synced automatically from the DeviceSonar update server. It aggregates software entries from multiple public sources:

- **winget repository** - the Windows Package Manager community repository
- **Chocolatey community repository** - the Chocolatey public package feed
- **SCUP catalogues** - System Center Updates Publisher catalogues

Each software entry includes: name, publisher, version, and source.

### Software Matching

When matching detected software against the catalogue, DeviceSonar uses an exact name match first. If no exact match is found, wildcard conditions are evaluated via **SoftwareMapping** rules to identify the correct catalogue entry.

Manual entries can be added for software not found in public repositories. CSV export is available for unsynced (manual) entries.

## Software Overrides

Navigate to **Administration > Software Overrides** to configure per-tenant customisation of how software names are displayed and categorised.

Software overrides allow you to:

- Override the display name for specific software entries matched by your tenant's devices
- Change the category assigned to a software entry
- Correct or replace the vendor/publisher name

Overrides apply only to the tenant where they are configured and do not affect other tenants.

### Use Cases

- **Standardise naming conventions** - ensure consistent software names across reports regardless of how installers register them
- **Correct publisher names** - fix inaccurate or outdated publisher information from the global catalogue
- **Assign internal categories** - classify software using your organisation's own taxonomy
- **Hide irrelevant software from reports** - recategorise or rename entries to reduce noise in compliance and inventory reports
