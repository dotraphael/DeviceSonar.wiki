Manage the full lifecycle of devices in DeviceSonar, from initial registration through active monitoring to decommissioning.

## Device Registration

When an agent connects to the server for the first time, it automatically registers the device. During registration, the agent generates a unique Hardware ID derived from the machine's motherboard, BIOS serial number and system UUID. The server then assigns a Device ID and generates a device-specific encryption key for secure communication.

## Device Lifecycle

Each device in DeviceSonar follows a defined lifecycle from first connection through active operation:

<img width="1408" height="768" alt="Device lifecycle: First Connection to Registration to Active, with optional paths to Disabled or Re-registration on hardware change" src="https://github.com/user-attachments/assets/b31d35fa-53d0-480d-8143-70aca3dcede6" />
*Figure 1: Device lifecycle from initial connection through active monitoring and optional decommissioning*

## Hardware ID

The Hardware ID uniquely identifies a physical machine within DeviceSonar. It is a SHA-256 hash of the motherboard serial number, manufacturer and model, the BIOS serial number and manufacturer, and the system UUID. This identifier persists across operating system reinstalls and BIOS/firmware updates as long as the underlying hardware remains unchanged, allowing the server to detect when a previously known device re-enrolls after a rebuild. Agents registered under the earlier Hardware ID format, which also included the BIOS version, are matched to their existing device record automatically when they re-register.

## Agent Version

Every agent request reports the agent's version, and the server keeps the latest one for each device. It appears in the **Agent Version** column of the device lists in **Administration > Devices** and **Customer > Devices**, where you can sort by it or search for a version to find devices that still need an upgrade. It is also included in the device PDF export, the device API responses (`agentVersion`) and, as `AgentVersion`, in custom reports on the Devices table. Devices running an agent that predates version reporting show a dash until the agent is upgraded.

## Device Groups

Organise devices into logical groups to simplify management, reporting, and policy application. Groups can represent departments, physical locations, device roles, or any other classification meaningful to your organisation.

To manage groups, navigate to **Administration > Groups**. You can assign devices to groups manually or based on criteria that match device attributes.

## Viewing Device Details

Click any device in **Customer > Devices** to view its full detail page. The device detail view provides:

- **Hardware information** - CPU, RAM, disk, and network adapter details.
- **Installed software list** - all detected applications with version numbers.
- **Warranty status** - manufacturer warranty information including expiration date (when configured).
- **Collected inventory data** - raw and processed data from all active inventory rules.
- **Last sync timestamp** - when the agent last successfully submitted data.
- **Device health status** - current health indicators and any detected issues.
- **Alert history** - past alerts triggered for this specific device.

## Hardware Warranty Tracking

DeviceSonar can automatically retrieve warranty information from device manufacturers when the appropriate API credentials are configured in **System Settings**. Supported manufacturers include Dell, HP, Lenovo, and Fujitsu. Once configured, the warranty collection service periodically queries manufacturer APIs using device serial numbers and populates warranty status, start date, and expiration date for each device.

Warranty information is visible on the device detail page and can be included in inventory reports, helping IT administrators plan hardware refresh cycles and identify devices nearing end of warranty.

## Enabling and Disabling Devices

Devices can be disabled to exclude them from inventory processing. When a device is disabled:

- Its agent can still submit data to the server, but the data will not be processed.
- The device is excluded from reports, alert evaluations, and vulnerability analysis.
- All historical data for the device is preserved.

Disabling is useful for decommissioning devices without deleting their historical records. You can re-enable a disabled device at any time to resume processing.

## Per-Device Encryption

Each device in DeviceSonar has a unique encryption key generated during registration. This key is used to encrypt all inventory data before it leaves the device. The encryption model uses three layers:

| Layer | Key | Purpose |
| --- | --- | --- |
| 1 | Device key | Encrypts inventory data submitted by the agent |
| 2 | Tenant key | Encrypts the device key, isolating tenants from each other |
| 3 | Master key | Encrypts the tenant key, protecting the entire key hierarchy |

This three-layer model ensures that even if one layer is compromised, the remaining layers continue to protect the data.
