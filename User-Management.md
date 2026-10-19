Managing users, roles, authentication, and security within DeviceSonar.

## User Roles

| Role | Scope | Capabilities |
| --- | --- | --- |
| **SuperAdmin** | Global (all tenants) | Full system access: server settings, tenant management, global rules, all user management |
| **TenantAdmin** | Single tenant | Manage tenant users, devices, rules, reports, keys, and configuration within their tenant |
| **TenantReporting** | Single tenant | View-only access: browse devices, view reports, view alert history |

## Creating Users

- **SuperAdmins**: Created at **Admin > Users**
- **Tenant users**: Created at **Customer > Users** by a TenantAdmin or SuperAdmin

When creating a user, provide:

1. Username (unique within the system)
2. Email address
3. Role assignment
4. Initial password (user must change on first login)

## Password Policies

Enforced system-wide based on the settings in **Admin > Settings > Password Policy**:

- Minimum length (default 8 characters)
- Complexity requirements (uppercase, lowercase, digits, special characters)
- Password history prevents reuse of recent passwords
- New users must change their password on first login

## Multi-Factor Authentication (MFA)

DeviceSonar supports TOTP-based MFA, compatible with:

- Google Authenticator
- Microsoft Authenticator
- Authy
- Any TOTP-compatible app

### Setting Up MFA

1. Navigate to your **Profile** page
2. Click **Enable MFA**
3. Scan the QR code with your authenticator app
4. Enter the verification code to confirm
5. Save recovery codes in a secure location

> [!NOTE]
> **Info**
>
> Administrators can require MFA for all users system-wide by enabling **Require MFA** in Admin > Settings > Security. Users without MFA will be prompted to set it up on next login.

## Account Lockout

After a configurable number of failed login attempts (default: 10), the account is automatically locked for a set duration (default: 15 minutes).

- **Lockout Threshold**: Number of failed attempts before lockout
- **Lockout Duration**: How long the account stays locked
- **Reset Window**: Failed attempt counter resets after this period of no failed attempts

SuperAdmins can manually unlock accounts from the user management page.

## Audit Logging

All significant user actions are recorded in the audit log:

- Login and logout events (successful and failed)
- Configuration changes
- User creation and modification
- Data access and exports
- Tenant and device management actions

Audit logs are retained for 365 days by default (configurable up to 1825 days) and can be viewed by SuperAdmins.
