Common issues and their solutions, organized by component. Use this guide to diagnose and resolve problems with the DeviceSonar server, agent, and web portal.

> [!CAUTION]
> **Check Logs First**
>
> Always check log files first when troubleshooting. Server logs and agent logs contain detailed error messages that pinpoint the exact issue.

## Server Issues

### Server Won't Start

**Symptoms:** `docker compose ps` shows the `web` service as `Exited`, or it restarts repeatedly.

**First step: read the logs.**

```
docker compose logs --tail 120 web
```

The message at the end of the log tells you which of the following applies.

- **Database unreachable.** See "Cannot Connect to Database" below.
- **Missing or invalid secret.** See the `Encryption:MasterKey` or `Jwt:SigningKey` entries below.
- **Wrong image tag.** If `docker compose up` fails with `pull access denied for devicesonar/web`, `DEVICESONAR_VERSION` in `.env` doesn't match an image you've loaded. Verify with `docker images devicesonar/web`.
- **Port already in use.** If the listener fails to bind, `HOST_PORT` is occupied by another service. Pick a different port or stop the conflicting service.

### Logs are not written to the host `./logs` folder

**Symptoms:** The web container is running and serving requests, but the bind-mounted `./logs` directory on the host stays empty - no `webdevicesonar-*.log` files appear.

**Cause:** The container runs as the non-root `app` user (UID 1654, GID 1654) from the .NET 10 `runtime-deps` base image. If the host-side `./logs` directory is owned by `root` or otherwise not writable by UID 1654, the writability check at startup fails and Serilog silently falls back to `/tmp/DeviceSonar/Logs` **inside** the container - which is not bind-mounted to the host, so nothing surfaces in `./logs`.

**Diagnosis:**

```
docker exec devicesonar-web id
docker exec devicesonar-web ls -la /app/Logs
docker exec devicesonar-web ls -la /tmp/DeviceSonar/Logs
```

If the second command shows the directory owned by `root` with no write bit for `app`, and the third shows log files with the current date, the fallback is in effect.

**Resolution:**

1. On the host, give UID 1654 ownership of the bind-mount target:

   ```
   sudo chown -R 1654:1654 ./logs
   sudo chmod 0775 ./logs
   ```
2. If you cannot change ownership (e.g. NFS, SMB, or a corporate-locked path), open the directory permissions instead:

   ```
   sudo chmod 0777 ./logs
   ```
3. Restart the container so the writability check runs again:

   ```
   docker compose up -d --force-recreate web
   ```
4. Confirm logs land on the host:

   ```
   ls -la ./logs/
   ```

   You should see a `webdevicesonar-YYYYMMDD.log` file with the current date.

The startup log line `Log path: <path>` in `docker compose logs web` shows which directory the app actually chose. If it reads `/tmp/DeviceSonar/Logs`, the fallback is still in effect and the host directory is still unwritable.

### `Encryption:MasterKey is not configured` on startup

**Symptoms:** The web container exits immediately with `InvalidOperationException: Encryption:MasterKey is not configured`.

**Cause:** The `Encryption__MasterKey` value in `.env` is blank, decodes to fewer than 32 bytes, or is the placeholder value.

**Resolution:**

1. Confirm `.env` sits next to `docker-compose.yml` in the working directory you run `docker compose` from.
2. Generate a fresh 32-byte key:
   - Linux/macOS: `openssl rand -base64 32`
   - Windows PowerShell 5+: `$b=[byte[]]::new(32);[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b);[Convert]::ToBase64String($b)`
3. Paste into `.env` under `Encryption__MasterKey=`. Values are passed verbatim - no escaping needed.
4. **Back this value up** - loss is permanent data loss.
5. Apply: `docker compose up -d`.

### `Jwt:SigningKey is not configured` on startup

**Symptoms:** The web container throws `System.InvalidOperationException: Jwt:SigningKey is not configured`, or reports the key is too short (fewer than 32 UTF-8 bytes).

**Cause:** The `Jwt__SigningKey` value in `.env` is blank, too short, or still the example placeholder.

**Resolution:**

1. Generate a fresh 32-byte key with the same command as for `Encryption__MasterKey` above.
2. Paste into `.env` under `Jwt__SigningKey=`.
3. Apply: `docker compose up -d`.

Rotating this key invalidates all outstanding agent tokens - agents will re-authenticate automatically on their next check-in.

### Cannot Connect to Database

**Symptoms:** Startup logs show `MySqlException`, `SqlException`, or `Unable to connect to any of the specified MySQL hosts`.

- Verify the database server is running and reachable from **inside the container**:

  ```
  docker compose exec web getent hosts <dbhost>
  ```

  If this fails, the container can't resolve the hostname - use an IP, set `extra_hosts`, or put both containers on a shared network.
- Test the connection string on the host with `mysql` / `sqlcmd` using the exact credentials. Copy-paste from `.env`; don't retype.
- Check the DB firewall / security group allows traffic from the container host IP on port `3306` (MariaDB) or `1433` (SQL Server).
- Verify the user has the permissions listed in the installation guide (`CREATE`, `ALTER`, `INDEX`, `INSERT`, `UPDATE`, `DELETE`, `SELECT` on the target schema).
- Passwords with shell metacharacters (`$`, `!`, backticks): the deploy bundle's compose uses `env_file: format: raw`, so write them literally. No doubling-up of `$`.

### Container `/health/live` returns Unhealthy

**Symptoms:** `docker compose ps` shows the web container as `unhealthy`; `curl http://<host>:8080/health/live` fails or times out.

**Cause:** The app hasn't finished starting, or startup validation (keys / DB) failed.

**Resolution:**

1. `docker compose logs --tail 100 web` - look for the failure message near the bottom.
2. Startup-validation errors (missing or malformed keys) point at the exact env var or file to fix.
3. On a first-run cold start, migrations may take 30–60 seconds. `/health/live` returns 200 once the HTTP listener is up; `/health/ready` only flips green after the DB connection check passes.

### TLS: `Unable to decrypt certificate`

**Symptoms:** Container exits with an error about decrypting the PFX file.

**Cause:** `DeviceSonar__Network__TlsCertPassword` doesn't match the PFX's actual password, or the PFX was exported with no password but the env var is set anyway.

**Resolution:**

- If the PFX has a password: set `DeviceSonar__Network__TlsCertPassword` to the correct value.
- If the PFX was exported password-less: leave `DeviceSonar__Network__TlsCertPassword` blank.
- If the issue only happens with "complex" passwords (non-ASCII characters, long length): re-export the PFX with openssl to normalise encoding, or use an ASCII-only password.

### Port Already in Use

**Symptoms:** `docker compose up` fails with `bind: address already in use`.

- Identify what's using the port:

  ```
  # Linux/macOS
  sudo lsof -i :8080

  # Windows PowerShell
  Get-NetTCPConnection -LocalPort 8080
  ```
- Either stop the conflicting service, or change `HOST_PORT` in `.env` and run `docker compose up -d`.

### SMTP/Email Not Working

- Verify SMTP settings in **Customer > Tenant Information > SMTP Configuration**.
- Check credentials and port: `587` for TLS, `465` for SSL, `25` for unencrypted.
- Test with a simple email client first to confirm SMTP server connectivity.
- Confirm the container can reach the SMTP host:

  ```
  docker compose exec web getent hosts <smtp-host>
  ```
- Check server logs for SMTP error details: `docker compose logs web | grep -i smtp`.

## Agent Issues

### Agent Submission Rejected with HTTP 413 (Payload Too Large)

**Symptoms:** Agent logs show submission failures with HTTP 413 / `Payload Too Large` against `POST /api/v1/devices/inventory`. Server logs show `BadHttpRequestException` with status 413.

**Cause:** The agent's inventory payload exceeds `Inventory:MaxSubmissionSizeMB` (default `5` MB). The server rejects the request before reading the full body to avoid buffering a runaway payload into memory.

**Resolution:**

1. Confirm the typical submission size by checking the `Content-Length` header in the agent log or the actual JSON file size on the agent (under `C:\ProgramData\DeviceSonar\Logs`).
2. If a one-off device is producing a much larger payload than the rest of the fleet, investigate that device's inventory rules - a single rule returning many thousands of rows is the usual cause. Disable the offending rule or narrow its target.
3. If the entire fleet legitimately produces larger payloads, raise the limit in `.env` (Compose) or your platform's env-var injection (ECS / Container Apps / AKS):

   ```
   Inventory__MaxSubmissionSizeMB=10
   ```

   Then run `docker compose up -d` (or update the service revision). The new limit is logged at startup as `Inventory submission cap: <N> MB`.

### Agent Cannot Connect to Server

- Verify the server URL in `config.json` is correct and reachable.
- Test connectivity: `curl https://server:5003/api/v1/auth` (or use a browser).
- Check firewall rules between the agent and server.
- Verify DNS resolution if using a hostname.

### SSL/Certificate Errors

- For self-signed certificates: set `BypassUntrustedCertificate` to `true` in `config.json` (testing only!).
- For production: install a trusted certificate on the server.
- Check certificate expiration.
- Verify the certificate matches the server hostname.

> [!WARNING]
> **Self-Signed Certificates**
>
> Setting `BypassUntrustedCertificate` to `true` disables certificate validation entirely. This should only be used in test environments. In production, always use a trusted certificate from a recognised Certificate Authority.

### Data Collection Failures

- Run the agent manually with `--collect` and check the output for errors.
- Increase the log level to `Debug` for detailed error information.
- Verify the WMI service is running:

  ```
  Get-Service winmgmt
  ```
- Check if specific WMI classes exist:

  ```
  Get-WmiObject -List | Where { $_.Name -eq "Win32_OperatingSystem" }
  ```

### PowerShell Scripts Return Corrupted/Garbled Characters

**Symptoms:** Collected data contains characters like `ƒ?`, `?`, or `Ã©` instead of proper Unicode characters (e.g. en-dash "–", accented letters).

**Cause:** Windows PowerShell 5.x defaults to the OEM code page (e.g. CP437 or CP850) for console output, not UTF-8. Even if the .NET process sets `StandardOutputEncoding = UTF8`, PowerShell's internal `[Console]::OutputEncoding` still writes bytes in the OEM code page.

**Resolution:**

1. The agent now prepends `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` to every PowerShell script before execution.
2. Script files are written with a UTF-8 BOM so PowerShell reads them correctly.
3. `StandardOutputEncoding` and `StandardErrorEncoding` are set to `Encoding.UTF8` on all `ProcessStartInfo` instances.

**If the issue persists:**

- Check that the PowerShell script itself outputs UTF-8 data. If the script calls external tools (e.g. `cmd.exe`, `wmic`), those tools may use their own encoding.
- On systems with PowerShell 7+, `pwsh.exe` defaults to UTF-8 and is less likely to have encoding issues.

### PowerShell Rule Returns Invalid JSON

- If you see an error similar to: `PowerShell rule 'AddRemovePrograms' output is not valid JSON, treating as raw text`, it means the JSON output from the script contains unescaped non-ASCII characters (e.g. em-dashes, accented letters).
- **Resolution:** Add `-EscapeHandling EscapeNonAscii` to the `ConvertTo-Json` cmdlet in your PowerShell rule script. This escapes all non-ASCII characters as `\uXXXX` sequences.
- Example:

  ```
  # Before (may produce invalid JSON with non-ASCII characters)
  $results | ConvertTo-Json -Depth 5 -Compress

  # After (safe for all character sets)
  $results | ConvertTo-Json -Depth 5 -Compress -EscapeHandling EscapeNonAscii
  ```
- **Note:** `-EscapeHandling` requires PowerShell 7+ (`pwsh.exe`). If the rule must run under Windows PowerShell 5.x, ensure the script sets `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` before writing output.

### Scheduled Tasks Not Running

- Open Task Scheduler and check the task status.
- Verify the task executable path points to the correct location.
- Run `--healthcheck` to recreate tasks.
- Check Task Scheduler history for errors.

### PowerShell Certificate / Module Loading Errors

- If you see errors similar to:

  ```
  The following error occurred while loading the extended type data file:
  C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules\Dism\Dism.Types.ps1xml:
  The file was skipped because of the following validation exception:
  AuthorizationManager check failed..
  For more information, run 'Import-Module Dism'..
  ```
- This indicates that Microsoft code signing certificates are not imported into the Trusted Publishers store on the device.
- The agent installer normally imports these certificates automatically during installation. If the certificates are missing, reinstall the agent or manually import the Microsoft signing certificates.
- Verify by running `Get-ChildItem Cert:\LocalMachine\TrustedPublisher` in PowerShell and checking for Microsoft Corporation certificates.

### Signed PowerShell Script Hash Mismatch

- If you see errors similar to:

  ```
  SecurityError: File C:\Users\...\AppData\Local\Temp\ds_xxxx.ps1 cannot be loaded.
  The contents of file ... might have been changed by an unauthorized user or process,
  because the hash of the file does not match the hash stored in the digital signature.
  The script cannot run on the specified system.
  For more information, run Get-Help about_Signing.
  ```
- This occurs when a signed PowerShell script has incorrect line endings or encoding. The digital signature hash was computed against the original file content, and any change (including line ending conversion) invalidates the signature.
- **Resolution:**
  1. Open the original `.ps1` script file in an editor such as Notepad++.
  2. Set the encoding to **UTF-8** (without BOM).
  3. Convert line endings from **LF** (`\n`) to **CRLF** (`\r\n`). In Notepad++: **Edit > EOL Conversion > Windows (CR LF)**.
  4. Re-sign the script using `Set-AuthenticodeSignature`.
  5. Upload the corrected script to DeviceSonar.

### Agent Requires Administrator

- This is by design. WMI and Registry access require elevation.
- Ensure the scheduled tasks run as `SYSTEM` or an admin account.
- For testing: run from an elevated Command Prompt.

## Web Server Issues

### Vulnerability Scan Shows No Results

**Symptoms:** Running the vulnerability scan completes but finds zero vulnerabilities.

**Possible causes and resolution:**

1. **No CPE names configured.** Go to the Software List and verify that CPE names are assigned to software entries. The scan matches installed software against CPE/CVE data using these names.
2. **CVE database not synced.** Run "CPE CVE Sync" from the Maintenance page, or import a `cvedatabase.upd` file. The scan uses locally cached CVE data.
3. **Software category table empty.** Run "Software Update Check" first. The vulnerability scan reads from `ID_CURR_SoftwareCategory` to find which installed software has been matched to the Software List.
4. **No active devices.** Ensure devices are active and assigned to a tenant.

## Web Portal Issues

### Cannot Log In

- Verify the username and password.
- Check if the account is locked (wait for the lockout duration or ask an admin to unlock).
- Clear browser cache and cookies.
- Check if MFA is required but not configured.
- If every SuperAdmin is locked out, run the emergency `resetpwd` command - see [Server Installation](Server-Installation) (Emergency SuperAdmin Password Reset).

### MFA Setup Fails with "Invalid code. Please try again."

**Symptoms:** After resetting MFA (or during first-time setup), scanning the QR code with an authenticator app and entering the 6-digit code returns `Invalid code. Please try again.` Server logs show `MFA confirmation failed for user <userId>`.

**Cause:** TOTP codes are time-based. The server validates by recomputing the expected code for `currentTimeStep` plus or minus 1 step - a tolerance window of roughly 30 to 60 seconds. If the server's UTC clock is more than ~30 seconds off real-world UTC, every code the phone generates will be rejected. Containers inherit the host's wall clock; when NTP is disabled on the host the clock drifts unbounded.

**Diagnosis:**

On the container host:

```
timedatectl
```

If the output reads `System clock synchronized: no` and `NTP service: inactive`, the server clock is unmanaged and drift is the most likely cause. Compare the container's UTC against a trusted reference (your phone with automatic/network time, or any public world-clock site):

```
docker exec devicesonar-web date -u
```

If the two values differ by more than ~30 seconds, that is the cause.

**Resolution:**

1. Enable NTP sync on the **host**. The container shares the host kernel clock; you cannot NTP-sync from inside the container:

   ```
   sudo apt install -y systemd-timesyncd
   sudo timedatectl set-ntp true
   timedatectl                          # should now read "System clock synchronized: yes"
   ```
2. In the authenticator app on your phone, **delete every existing `DeviceSonar` entry**. Each click of "Setup Authenticator" generates a brand-new secret server-side, so older entries no longer match the stored value and will produce "Invalid code" even after the clock is fixed.
3. On the web portal, click **Setup Authenticator** once more, scan the freshly displayed QR, and immediately enter the code shown for the just-added entry.

If the host genuinely cannot reach NTP servers (air-gapped, locked-down corporate network), set the clock manually and check it periodically against an external reference:

```
sudo date -u --set "2026-05-01 15:32:30"
```

The TOTP tolerance is intentionally tight (one 30-second step in either direction) to limit the replay window of a leaked code. Widening it requires a code change to `src/DeviceSonar.Infrastructure/Services/Auth/TotpService.cs` (`AllowedDrift`); RFC 6238 §5.2 advises against going beyond 1, so prefer fixing the clock.

### Session Timeouts

- The default session duration is 24 hours.
- Adjust in **Admin > Settings > Session Management**.
- "Stay logged in" extends the session to 30 days (configurable).

### Slow Performance

- Check database server resources (CPU, RAM, disk I/O).
- Review data retention settings - shorter retention means a smaller database.
- Run database maintenance manually if needed.
- Check the number of concurrent users vs. server resources.

## Installation Issues

### Agent Installer Connection Test Fails

**Symptoms:** The agent installer cannot validate the server URL during installation.

**Resolution:**

1. Verify the server URL is correct and reachable from the agent machine.
2. If using HTTPS with a self-signed certificate, accept the certificate warning when prompted.
3. Ensure the API Write Key is valid - generate a new one from the web portal if needed.
4. Check firewall rules allow outbound traffic to the server port.

## Database Issues

### MariaDB Connection Timeout During Processing

**Symptoms:** Processing or vulnerability scan fails with timeout errors.

**Resolution:**

1. Increase `wait_timeout` and `interactive_timeout` in MariaDB configuration.
2. Increase `max_allowed_packet` if large inventory payloads are being submitted.
3. Check that `connect_timeout` in the connection string is sufficient.

### MariaDB: `Too many connections`

**Symptoms:** One of the following appears in `docker compose logs web` (or in failed processing-cycle log entries):

- `MySqlException: Too many connections`
- `MySqlException: User 'devicesonar' has exceeded the 'max_user_connections' resource (current value: N)`
- New requests intermittently fail while existing requests keep working - the server runs out of connection slots, then drains and recovers.

**Cause:** The web container holds one DB connection per active processing thread (default `Processing:Threads=25`) plus a small overhead for background services and the admin UI. Under heavy concurrent inventory processing, large fleets, or PerfSim load, the per-server pool exceeds MariaDB's default `max_connections=151`. See the official MariaDB tuning guide for context: [Handling Too Many Connections](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/handling-too-many-connections).

**Diagnosis:** check the high-water mark since the last database restart:

```
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Max_used_connections';
SHOW STATUS LIKE 'Threads_connected';
```

If `Max_used_connections` is at or near `max_connections`, you're hitting the cap.

**Resolution:** raise `max_connections` in `my.cnf` / `my.ini` under `[mysqld]` and restart the database. Suggested values by fleet size:

| Fleet size | `max_connections` |
| --- | --- |
| Up to 500 devices | 151 (default) |
| 500-2,000 devices | 300 |
| 2,000-5,000 devices | 500 |
| 5,000+ devices | 1000+ |

```
[mysqld]
max_connections = 300
```

If you've also set a per-user limit (`max_user_connections` on the database user), make sure it's at least as high as the values above. Restart the database to apply: `systemctl restart mariadb` (or the equivalent for your deployment).

### MariaDB: `access denied` or `unknown database` with seemingly correct credentials

**Symptoms:** The container fails to connect with one of:

- `Access denied for user 'DeviceSonar'@'<ip>' (using password: YES)`
- `Unknown database 'devicesonar'`

**Cause:** MariaDB identifiers (database name, username, and the host portion of a grant) are **case sensitive** on the Linux hosts where the DeviceSonar container runs. `DeviceSonar`, `devicesonar`, and `DEVICESONAR` are three different databases; `'devicesonar'@'192.168.%'` is a different grant than `'DeviceSonar'@'192.168.%'`. A single mismatched character produces these errors even when the password is correct.

**Resolution:** Align the case in all three places.

1. Confirm the database name and user as MariaDB sees them:

   ```
   SHOW DATABASES;
   SELECT User, Host FROM mysql.user WHERE User LIKE '%devicesonar%';
   ```
2. Compare against the `Database=` and `User=` values in `ConnectionStrings__DeviceSonar` inside `.env`. They must match the casing reported above exactly.
3. Either fix the connection string to match what already exists, or recreate the database and user with the casing you want:

   ```
   CREATE DATABASE DeviceSonar CHARACTER SET utf8mb4;
   CREATE USER 'devicesonar'@'192.168.%' IDENTIFIED BY '<password>';
   GRANT CREATE, ALTER, INDEX, INSERT, UPDATE, DELETE, SELECT
     ON DeviceSonar.* TO 'devicesonar'@'192.168.%';
   FLUSH PRIVILEGES;
   ```
4. Restart the container: `docker compose up -d`.

### SQL Server: Collation Mismatch Errors

**Symptoms:** Queries fail with collation conflict errors when joining tables.

**Cause:** Dynamic inventory tables created by the application may use a different collation than the database default.

**Resolution:** Ensure the database uses `Latin1_General_CI_AS` or a compatible collation. The application explicitly uses `utf8mb4_general_ci` collation hints for MariaDB joins.
