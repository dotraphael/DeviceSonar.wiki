Define alert rules to monitor inventory data for specific conditions, track compliance across your device fleet, and maintain a complete audit trail of system activity.

## Alert Rules

Alert rules define conditions on inventory data that trigger notifications when met. Use alerts to proactively detect configuration drift, security issues, or policy violations across your managed devices. Navigate to **Monitoring > Alerts Rules** to manage alert rules.

## Creating Alert Rules

Each alert rule is composed of the following elements:

| Element | Description |
| --- | --- |
| **Name and description** | A human-readable identifier and explanation of what the rule monitors |
| **Inventory field(s)** | The specific inventory data fields to evaluate (e.g., antivirus definition date, software version) |
| **Condition** | The comparison operator: equals, not equals, contains, greater than, less than, and others |
| **Logic** | Combine multiple conditions using AND or OR operators for complex rules |
| **Schedule** | When to evaluate the rule: daily, weekly, or monthly |
| **Action** | The notification method when the condition is met (email notification) |

For example, you can create an alert that triggers when any device has antivirus definitions older than 7 days, or when a specific software version known to be vulnerable is detected on any device in the fleet.

## Alert Processing

A background service evaluates alert rules according to their configured schedules. During each evaluation cycle, the service:

1. Retrieves the current inventory data for all active devices.
2. Evaluates each alert rule's conditions against the inventory data.
3. Generates an alert record when conditions are met.
4. Sends an email notification if the rule has email notification configured.

## Alert History

View past alerts at **Monitoring > Raised Alerts**. The alert history provides a complete record of every alert that has been triggered, including:

- When the alert was triggered (timestamp).
- Which devices matched the alert condition.
- The specific condition details and values that triggered the alert.

Filter the alert history by date range, severity, or status to quickly find the alerts relevant to your investigation.

## Compliance Tracking

Use alerts and reports together for comprehensive compliance monitoring across your device fleet:

- **Create alert rules** for each compliance requirement your organisation must meet (e.g., antivirus installed, encryption enabled, specific software versions).
- **Generate regular compliance reports** to document the current state of compliance across all devices.
- **Track changes over time** with change reports to identify when devices fall in or out of compliance.
- **Audit log** provides a full trail of all system activity for compliance auditing purposes.

## Audit Logging

All significant actions in DeviceSonar are logged to the audit trail. Each audit log entry records:

- **Timestamp** - when the action occurred.
- **User** - who performed the action.
- **Action type** - the category of action (login, configuration change, data access, report generation, etc.).
- **Details and context** - additional information about what was changed or accessed.

Audit logs are retained for **365 days** by default. The retention period can be raised to a maximum of **1825 days**.

> [!NOTE]
> **Automated Compliance Workflows**
>
> Combine alert rules with report subscriptions for automated compliance monitoring workflows. For example, create an alert rule that checks for compliance conditions daily, and schedule a weekly compliance report subscription to be delivered to your security team via email.
