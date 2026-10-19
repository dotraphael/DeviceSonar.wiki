Track installed software across your fleet, maintain a global software catalogue, and identify known vulnerabilities through automated CVE mapping.

## Software List

DeviceSonar maintains a comprehensive global software catalogueue that is regularly updated with new applications, version releases, and metadata changes. The catalogue is synchronised from `github.com/dotraphael/DeviceSonar` and provides standardised software identification, categorisation, and version tracking for thousands of commonly deployed Windows applications.

## Software Detection

Agents collect installed software information from managed devices using WMI queries and Windows Registry reads. When this data reaches the server, it is matched against the global software catalogue to provide:

- **Standardised naming** - software entries are normalised to consistent names regardless of how the installer registered them.
- **Version tracking** - the currently installed version is compared against the latest available version in the catalogue.
- **Update availability** - devices running outdated versions are flagged so administrators can prioritise updates.

## Software Categorisation

All software in the catalogueue is classified using an industry-aligned taxonomy. Categories such as "Productivity", "Security", "Development Tools", "Communication", and "System Utilities" help organise software for reporting and compliance purposes. Categorisation makes it straightforward to answer questions like "How many devices have security software installed?" or "What development tools are deployed across the organisation?"

## Vulnerability Management

DeviceSonar provides automated vulnerability detection by mapping installed software to known security issues:

- **CPE (Common Platform Enumeration)** - each software entry in the catalogueue is mapped to a CPE identifier, providing a standardised way to reference specific software products and versions.
- **CVE (Common Vulnerabilities and Exposures)** - CPE identifiers are cross-referenced against CVE databases to identify known vulnerabilities affecting installed software.
- **Severity tracking** - each vulnerability is classified by severity: Critical, High, Medium, or Low.
- **Automated analysis** - a background vulnerability analysis service runs on a configurable schedule, continuously updating the vulnerability status of all managed devices.

## Vulnerability Dashboard

The vulnerability dashboard provides a centralised view of your organisation's security posture:

- View all affected devices grouped by vulnerability.
- See which software versions are vulnerable and which versions resolve the issue.
- Review severity distribution across the fleet (Critical, High, Medium, Low).
- Prioritise patching based on severity level and the number of affected devices.

## Tenant Software Mappings

Tenant administrators can create custom software mappings to extend or override the global catalogue for their tenant:

- **Map non-standard names** - link software that uses non-standard installer names to the correct catalogue entry.
- **Override categorisation** - reclassify software into categories that better fit the tenant's organisational structure.
- **Track internal applications** - add custom entries for in-house or line-of-business applications that do not appear in public repositories.

Navigate to **Administration > Software Overrides** to manage tenant-specific software mappings.

## CVE Overrides

Per-tenant overrides for individual CVE entries, managed at **Administration > CVE Overrides**. Overrides take precedence over the base CVE record during vulnerability scanning, letting you adjust how a known issue is reported for your tenant without losing the underlying NVD data.

Available override fields:

- **Severity** - reclassify the CVE as `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `NONE`.
- **CVSS score** - replace the numeric score.
- **Affected version range** - override `versionStartIncluding` and `versionEndExcluding`, e.g. to exclude a CVE that does not apply to your installed version.
- **Fixed version** - record the patched version, e.g. to mark a CVE as resolved once you have applied the fix.

Common use cases include downgrading severity when a deployment-specific control mitigates the risk, suppressing a CVE that does not apply to the installed version, or marking a CVE as fixed once patched.

## Baseline Setting Overrides

Per-tenant overrides for individual Microsoft Security Baseline settings, managed at **Administration > Baseline Setting Overrides**. Use them to reclassify a setting's severity or set an explicit weight when the default does not match your environment's risk profile.

- **Severity override** - promote or demote the severity tier for a baseline setting (Critical / High / Medium / Low).
- **Weight override** - set an explicit numeric weight for the setting in posture scoring, bypassing the default tenant severity-weight mapping.

Either field may be set; any field left absent falls back to the rule's default and the tenant's severity weights. Overrides feed directly into the posture scoring service that drives the Security Baseline executive report.
