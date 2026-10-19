Managing the DeviceSonar server through the web portal administration area.

## Dashboard

The Admin Dashboard (`/admin/dashboard`) provides an at-a-glance overview of your DeviceSonar deployment:

- Total device count across all tenants
- Active vs. disabled devices
- Recent inventory submissions
- Processing queue status
- System health indicators

## System Settings

Navigate to **Admin > Settings** to configure system-wide options. Settings are organized into categories.

### Password Policy

| Setting | Default | Range |
| --- | --- | --- |
| Minimum Password Length | 12 | 4 – 128 |
| Require Uppercase Letter | Yes | - |
| Require Lowercase Letter | Yes | - |
| Require Digit | Yes | - |
| Require Special Character | Yes | - |
| Password History Count | 5 | 0 – 50 |

### Security Settings

| Setting | Default | Description |
| --- | --- | --- |
| Require MFA | On (production), Off (Development) | Force all users to enable Multi-Factor Authentication. Seeded as on by default in production; off in Development so local demos don't require a second factor. |
| Account Lockout Threshold | 10 attempts | Failed login attempts before lockout |
| Lockout Duration | 15 minutes | How long locked accounts remain locked |
| Failed Attempt Reset Window | 15 minutes | Time before the failed-attempt counter resets |

### CPE / CVE Sync

Background service that keeps the local CVE cache up to date from the NVD feed. Runs daily at the configured time; the scanner reads from this local cache only, never the internet.

| Setting | Default | Description |
| --- | --- | --- |
| Enabled | On | Whether the daily CPE/CVE sync runs automatically. |
| Sync Time | 02:00 UTC | When the daily sync runs. |
| NVD API Key | - | Optional NVD API key for higher request limits. Leave blank to use the public rate limit. |
| Vulnerability Analysis Sync Time | 01:00 UTC | When the daily vulnerability-analysis pass runs over the refreshed CVE cache. |
| Vulnerability Analysis Enabled | Off | Whether the scheduled vulnerability analysis runs automatically. Can be run on demand from the Maintenance page regardless. |

### Maintenance Schedule

| Setting | Default | Description |
| --- | --- | --- |
| Processing Interval | 5 minutes | How often submitted inventory data is processed |
| Max Rules Per Cycle | 1000 | Cumulative pending-record budget per processing cycle (0 = unlimited). Applied as a device budget - devices are added largest-first until the budget is reached, then all of each selected device's pending records are processed. |
| Daily Maintenance Time | 00:00 UTC | When daily cleanup tasks run |
| Weekly Maintenance | Sunday 03:00 UTC | When weekly optimization tasks run |
| Audit Log Retention | 365 days | How long audit logs are kept (maximum 1825 days) |

### Inventory Processing Parallelism

The scheduled processing cycle, the **Process All Now** button on Admin > Processing, and **Bulk Device Delete** on Admin > Devices all dispatch one worker per device, capped by the `Processing:Threads` setting in `appsettings.json` (or the `Processing__Threads` environment variable). Each worker takes one device end-to-end before picking up the next, so a single device's records always process in order while different devices process in parallel.

| Value | Behaviour |
| --- | --- |
| `0` (default) | Use `Environment.ProcessorCount` - one worker per logical CPU. |
| `N > 0` | Cap at exactly `N` simultaneous devices. Additionally capped at the number of pending devices, so small batches don't spawn idle workers. |

Raise the value if processing cycles consistently run longer than the configured **Processing Interval** and the database has spare capacity. Lower it if the database CPU or connection pool is under pressure during cycles - each worker holds one connection for the duration of its device.

### Session Management

| Setting | Default |
| --- | --- |
| Session Timeout | 24 hours |
| Stay Logged In Duration | 30 days |

### Display Settings

| Setting | Default | Options |
| --- | --- | --- |
| Default Page Size | 20 | 10, 20, 50, 100, 200 |
| Date/Time Format | System default | 6 format options |
| Language | English (en-GB) | - |

### Monitoring & Observability

| Setting | Default | Description |
| --- | --- | --- |
| Monitoring & Observability | Enabled | Master switch for all monitoring collection (APM, errors, business metrics, usage). |
| Flush Interval | 60 seconds | How often in-memory metrics are written to the database; also the time-bucket size. |
| Slow Query Threshold | 500 ms | Database commands slower than this are recorded in the APM slow-query log. |
| APM Retention | 30 days | How long APM buckets are kept. |
| Error Retention | 90 days | How long error groups are kept after their **last** occurrence (recurring errors never expire while active). |
| Business Metrics Retention | 365 days | How long business-metric buckets are kept. |
| Usage Analytics Retention | 90 days | How long anonymized usage buckets are kept. |

## Database Maintenance

Automatic maintenance runs on the configured schedule:

- **Daily**: Data retention enforcement - deletes collected data older than the tenant's retention period
- **Daily**: Audit log cleanup based on configured retention
- **Weekly**: Database optimization and statistics update

> [!NOTE]
> **Info**
>
> Maintenance tasks run in the background and do not interrupt normal operations. Monitor the processing queue on the dashboard to ensure tasks complete successfully.

## Monitoring & Observability

DeviceSonar includes a fully self-hosted monitoring suite - collection, storage, and dashboards all live inside the product. Nothing is sent to external services, and the charting library is bundled with the portal, so everything works offline. Four SuperAdmin pages live under the **Monitoring** section of the sidebar.

### Application Performance (`/admin/monitoring`)

- **HTTP requests** - every request is timed and grouped by route template (IDs in URLs are masked). Per route: request count, error count (status ≥ 400), average/max latency, and p50/p95/p99 percentiles.
- **Background service cycles** - duration and error counts for the inventory processing, alerting, and vulnerability analysis cycles.
- **Slow queries** - database commands slower than the configured threshold, grouped by a normalized SQL fingerprint (literals masked). Covers both MariaDB and SQL Server.
- Metrics accumulate in memory and flush to the database as time buckets (default every 60 seconds) - no per-request rows are ever written, so collection overhead stays negligible at any traffic level.

### Error Tracking (`/admin/monitoring/errors`)

Unhandled errors from HTTP requests and background services are persisted on occurrence and grouped by **fingerprint** - a hash of the exception type plus its top stack frames with file paths and line numbers stripped, so the same bug groups together across builds. Each group shows occurrence count, first/last seen, source, and a sample stack trace. **Resolve** marks a group as handled; if the same error recurs, the group automatically reopens.

### Business Metrics (`/admin/monitoring/business`)

Time-bucketed counters with an optional tenant filter: devices registered, inventory submissions, records processed, alerts raised, vulnerabilities detected, and user logins.

### Usage Analytics (`/admin/monitoring/usage`)

Anonymized portal usage: page views per masked route, role, and tenant, plus session counts and average duration.

> [!NOTE]
> **Privacy**
>
> Usage tracking stores **no user identifiers of any kind** - the schema has no user column. Only aggregate counts per page/role/tenant are recorded.

### Data & Retention

Monitoring data lives in four tables (`ApmMetricBuckets`, `ErrorGroups`, `BusinessMetricBuckets`, `UsageBuckets`), created automatically on install and upgrade. Retention cleanup runs as part of the daily maintenance pass, per the retention settings in the System Settings > Monitoring & Observability table above. Setting changes (including the slow-query threshold) take effect within one flush interval - no restart needed.

## Portal UX & Accessibility

The portal is built for large fleets and for keyboard and screen-reader users alike.

### Large datasets

- **Server-side paging** - list pages (Devices, Software, Users, Groups, CVE Database, CVE Overrides, Alert Rules, Raised Alerts, Vulnerability Dashboard) fetch one page at a time from the database. Search, column sorting, and paging execute in SQL across the whole result set, so a 100k-row CVE database behaves the same as a 100-row one.
- **Skeleton loading** - tables show shimmer placeholder rows while a page loads, with a polite screen-reader announcement. Animation is disabled automatically for users who prefer reduced motion.
- **On-demand charting** - the bundled Chart.js library loads only on pages that render charts, keeping list pages light. Responses are Brotli/Gzip compressed and static assets are long-cached.

### Accessibility (WCAG 2.1 AA)

- **Keyboard** - a skip-to-content link is the first Tab stop on every page; sortable column headers, the user menu, and all dialogs are fully keyboard-operable. Open dialogs trap focus, close on Escape, and return focus to the control that opened them.
- **Screen readers** - pages set real titles, the active sidebar item is announced (`aria-current`), tables declare header scope and sort state (`aria-sort`), status and error messages are announced via live regions, and searchable dropdowns implement the standard combobox pattern.
- **Visual** - both light and dark themes meet AA contrast; keyboard focus is always visible via a high-contrast outline.
- **Language** - the page language (`<html lang>`) follows the language selected in the user menu.
