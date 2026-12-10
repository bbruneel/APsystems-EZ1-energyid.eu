# APsystems EZ1 2 EnergyID.eu monitor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[![Release](https://github.com/bbruneel/APsystems-EZ1-energyid.eu/actions/workflows/release.yml/badge.svg)](https://github.com/bbruneel/APsystems-EZ1-energyid.eu/actions/workflows/release.yml)

Python application that reads solar inverter data from APsystems EZ1 microinverters every 5 minutes and sends it to the EnergyID platform every 15 minutes.

This requires
- An APsystems EZ1 microinverter running in local mode. To set your inverter to local mode you can refer to the instructions here: https://github.com/SonnenladenGmbH/APsystems-EZ1-API#setup-your-inverter You might want to logout from the app on your smartphone when doing so. (this GitHub repo provides the dependency to access the microinverter)
- An account on https://www.energyid.eu/en
  - check you account type to see if you are elegible to use webhooks and at which frequency
  - an incoming webhook configured on the energyid.eu platform as described here: https://help.energyid.eu/en/developer/incoming-webhooks/
- A linux runtime in your local network with internet access. Something like a Raspberry Pi is fine.


## Quick Start

Follow these steps to get you up and running.

### Deploy latest release

Download the latest release from [GitHub Releases](https://github.com/bbruneel/APsystems-EZ1-energyid.eu/releases/latest) and extract the distribution package.

```bash
# This will create a folder called 'energyid-monitor' with all files inside
tar -xzf energyid-monitor-v1.0.0.tar.gz
cd energyid-monitor

# Use default directories
./scripts/deploy.sh

# Or specify custom directories
./scripts/deploy.sh --install-dir /opt/energyid --log-dir /var/log/app

# View all options
./scripts/deploy.sh --help
```

Then configure your credentials in the appropriate `.env` file. See [env.example](env.example) (default: `/var/lib/energyid-monitor/.env`) and set up scheduled runs.

---

### EnergyID webhook Setup

As mentioned above, you need an incoming webhook configured on the energyid.eu platform as described here: https://help.energyid.eu/en/developer/incoming-webhooks/

Step by step instructions are also described here: https://app.energyid.eu/integrations/Webhook-In

Update your `.env` file with the information obtained by setting up a webhook.

Two ready-to-run example curl commands for EnergyID integration.

#### Hello endpoint
- Use this to verify provisioning keys and **Device provisioning** and opening the URL in the *Claim* response in a browser.
- Use it again, after confirming the URL in a browser, to get the webhook `authorization` header (Azure **SharedAccessSignature** / SAS), `x-twin-id`, and `webhookUrl`.

```bash
curl -X POST "https://hooks.energyid.eu/hello" \
  -H "Content-Type: application/json" \
  -H "X-Provisioning-Key: ENERGYID_KEY" \
  -H "X-Provisioning-Secret: ENERGYID_SECRET" \
  -d '{
    "deviceId": "ENERGYID_YOUR_DEVICE_ID",
    "deviceName": "ENERGYID_YOUR_DEVICE_NAME"
  }'
```

#### Webhook ingestion

Do a test and send measurements to the webhook with the headers from the response of the above. Put real data in the payload where `ts` is a https://www.unixtimestamp.com/ and 'pv' is the current total in kWh of your EZ1 microinverter.

```bash
curl -w "%{response_code}" -X POST "https://hooks.energyid.eu/webhook-in" \
  -H "Content-Type: application/json" \
  -H "authorization: SharedAccessSignature sr=..." \
  -H "x-twin-id: ENERGYID_TWIN_ID" \
  -d '{
    "ts": "1764950877",
    "pv": 67.67
  }'
```

Pass `authorization` and `x-twin-id` **exactly** as `/hello` returned them (do not re-encode). EnergyID documents SAS tokens as valid for about 48 hours.

### Run the application

Once everything is properly set up, and depending on on your chosen installation folder, you can use the `run.sh` script to test the app.

```bash
/var/lib/energyid-monitor/run.sh
```

### Troubleshooting

In case of Corporate SSL intercepts: use `curl -k` (disables SSL checks) and point Python/uv to your coorporate self signed CA bundle before running commands.

- (PowerShell example)

  ```powershell
  $env:SSL_CERT_FILE = 'C:\PathTo\cacert.pem'
  ```

- Bash example:

  ```bash
  export SSL_CERT_FILE="/PathTo/cacert.pem"
  ```

### Configure scheduled runs
Either use crontab as described in **[CRONTAB-SETUP.md](CRONTAB-SETUP.md)** or consider using **systemd timers** instead explained in **[DEPLOYMENT.md](DEPLOYMENT.md#alternative-using-systemd-timer-recommended-for-better-control)**. Match the interval to your EnergyID plan (`uploadInterval` from `/hello`: 24 h free, 15 min Premium, 60 s real-time add-on). You can also set `ENERGYID_UPLOAD_INTERVAL_SECONDS` (see offline queue below); the app enforces the stricter of that value and the last hello `uploadInterval` unless `ENERGYID_UPLOAD_INTERVAL_OVERRIDE=true`.

## Other guides

See the guides for more detailed instructions in case the quick start didn't work:
- **[DEPLOYMENT.md](DEPLOYMENT.md)** - Full deployment guide for Linux systems
- **[CRONTAB-SETUP.md](CRONTAB-SETUP.md)** - Quick guide for crontab configuration
- **[DISTRIBUTION.md](DISTRIBUTION.md)** - How to package and distribute this application


# Other information

## Token Caching and Offline Reading Queue

The application uses SQLite (`data/token.db`) for EnergyID tokens and an offline reading queue.

**Tokens**

- Schema migrations in `dbscripts/` run automatically on first use
- `/hello` returns an Azure SharedAccessSignature in `headers.authorization` (EnergyID no longer uses JWT bearer tokens for this webhook). Expiry is taken from the SAS `se` parameter
- The `webhookUrl` from `/hello` is stored with the token and reused on cache hits (env `ENERGYID_WEBHOOK_URL` is only a fallback for older cache rows)
- Cached tokens are reused until they are within 1 hour of that expiry
- HTTP 401 or 5xx from the webhook triggers an immediate `/hello` refresh and one retry

**Offline queue / batch catch-up**

Each successful inverter read is stored locally before upload. If EnergyID is unreachable (ISP outage, etc.), readings stay pending (`sent_at` NULL). On the next successful run the app POSTs **all pending readings as one JSON array** in a single webhook call (EnergyID batch upload), then sets `sent_at` on those rows. Rows are kept until they exceed retention (not deleted on success). Inverter read failures do not enqueue a reading.

| Variable | Default | Meaning |
| --- | --- | --- |
| `ENERGYID_UPLOAD_INTERVAL_SECONDS` | `900` | Local minimum seconds between successful POSTs |
| `ENERGYID_UPLOAD_INTERVAL_OVERRIDE` | `false` | If `true`, ignore hello's `uploadInterval` |
| `ENERGYID_READING_RETENTION_SECONDS` | `604800` | Drop readings whose `ts` is older than now − this |

Effective upload interval (when override is false): `max(ENERGYID_UPLOAD_INTERVAL_SECONDS, last hello uploadInterval)`. Hello's interval is cached in `sync_state` whenever `/hello` runs. If that cache is empty and override is false, the app calls `/hello` once before rate-limit gating; if that call fails it falls back to the env interval (which may be stricter than the plan and can yield HTTP 429 until hello succeeds).

View tokens / pending readings:

```bash
sqlite3 data/token.db "SELECT twin_id, datetime(exp, 'unixepoch') as expires_at FROM tokens ORDER BY exp DESC LIMIT 5;"
sqlite3 data/token.db "SELECT id, ts, sent_at IS NULL as pending FROM readings ORDER BY ts DESC LIMIT 20;"
sqlite3 data/token.db "SELECT * FROM sync_state;"
```

Clear cache (tokens and queued readings):

```bash
rm data/token.db
```

## Logging

The application uses loguru for structured logging with automatic rotation, compression, and retention.

### Log Features

- **Automatic rotation**: Logs rotate daily at midnight
- **Compression**: Rotated logs are automatically compressed with gzip
- **Retention**: Old logs are automatically deleted after 30 days
- **Structured format**: Logs include timestamps, log levels, module/function names, and line numbers
- **Security**: Authorization / SAS tokens are masked for intentional debug logs; provisioning key/secret values are scrubbed from log messages; exception diagnostics (`diagnose`) are off so frame locals (including credentials) are never written to the log file

### Configuring Logging

You can configure logging via environment variables or `.env` file:

```bash
# Log level (default: INFO)
ENERGYID_LOG_LEVEL=DEBUG  # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL

# Log file path (default: /var/log/energyid/energyid.log)
ENERGYID_LOG_FILE=/path/to/your/logs/energyid.log

# Enable console logging to stdout (default: false)
ENERGYID_CONSOLE_LOGGING=true  # Set to true to enable console output
```

**Note**: If the application doesn't have permission to create the log directory at the specified location, it will automatically fallback to `~/.local/log/energyid/energyid.log`. This allows the application to run during development without requiring elevated permissions.

### Log Levels

- `DEBUG` - Detailed information for debugging (includes full token details, response bodies)
- `INFO` - General informational messages (default)
- `WARNING` - Warning messages (connection issues, missing data)
- `ERROR` - Error messages (exceptions, failures)
- `CRITICAL` - Critical errors only

### Viewing Logs

```bash
# View recent log entries
tail -f /var/log/energyid/energyid.log

# Search for errors
grep "ERROR" /var/log/energyid/energyid.log

# View with debug level (set in .env or environment)
ENERGYID_LOG_LEVEL=DEBUG python -m energyid_monitor
```

For more detailed logging configuration, see [DEPLOYMENT.md](DEPLOYMENT.md#logging-configuration).

## Releases and Versioning

This project uses semantic versioning (e.g., `1.0.0`, `2.1.3`). Releases are automatically created via GitHub Actions when git tags are pushed.

### Downloading Releases

You can download pre-built distribution packages from the [GitHub Releases page](https://github.com/bbruneel/APsystems-EZ1-energyid.eu/actions/workflows/release.yml). Each release includes:
- Distribution package (`energyid-monitor-vX.Y.Z.tar.gz`)
- Changelog with commits since the previous release
- Release notes

### Creating a Release

Releases are created automatically when you push a git tag:

```bash
# Create and push a version tag
git tag v1.0.0
git push origin v1.0.0
```

The GitHub Actions workflow will:
1. Run tests to ensure code quality
2. Update version in project files
3. Generate changelog from git commits
4. Create distribution package
5. Create a draft GitHub release for review

See [DISTRIBUTION.md](DISTRIBUTION.md) for more details about the release process and packaging.
