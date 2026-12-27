# Zigbee2MQTT Utilities

This directory contains Python scripts for monitoring and managing Zigbee devices via Zigbee2MQTT and MQTT.

## Scripts

### z2m-get-devices.py

Collects and displays Zigbee device information from all configured Zigbee2MQTT bridges via MQTT, including which devices are offline.

**Features:**

- Shows each device's friendly name, type, model, manufacturer and availability
- Supports multiple output formats: table, CSV, JSON
- Device name filtering (case insensitive)
- `--offline` shows only offline devices and exits 1 if there are any; `--email` sends a notification when any device is offline
- `--stranded` finds retained MQTT messages for removed devices. `--remove-stranded` also deletes them from the broker, so run `--stranded` first and check the list

**Usage:**

```bash
python3 z2m-get-devices.py [--format table|csv|json] [--filter NAME] [--offline] [--email] [--stranded] [--remove-stranded]
```

### z2m-device-count-check.py

Verifies that each running Zigbee2MQTT bridge has loaded every device in its
configuration, and reports the result to an Uptime Kuma Push monitor.

**Features:**

- Compares `<bridge>/bridge/info` → `config.devices` (configured) against
  `<bridge>/bridge/devices` (live, Coordinator excluded), both retained topics
- Matches by IEEE address and names any device missing from either side
- `--push` sends `status=up|down`, a summary `msg`, and the live device count as
  `ping` to the bridge's Push monitor, so Uptime Kuma graphs the count over time
- Missing bridge topics (Zigbee2MQTT down) report as a mismatch
- Exits 1 on any mismatch

**Setup:** create one Uptime Kuma monitor of type **Push** per bridge. Set
`UPTIME_KUMA_URL` to the Uptime Kuma base URL and
`UPTIME_KUMA_PUSH_TOKEN_<BRIDGE>` (e.g. `UPTIME_KUMA_PUSH_TOKEN_ZIGBEE15`) to
each monitor's push token (the last segment of its push URL). Run the script on
a schedule shorter than the monitor's heartbeat interval.

**Usage:**

```bash
python3 z2m-device-count-check.py [--bridge zigbee15] [--push] [--json] [--timeout SECONDS]
```

### z2m-monitor-device.py

Watches one device and prints what changed between its state messages.

**Usage:**

```bash
python3 z2m-monitor-device.py "FRIENDLY NAME" [--bridge zigbee11] [--all]
```

### z2m-request-attribute.py

Finds MQTT-discovered entities (any domain — climate, sensor, etc.) whose HA
discovery template references a given JSON key, then publishes a Zigbee2MQTT
`get` request so the device reports it. Built to close out the recurring
`'dict object' has no attribute 'X'` / `Template variable warning` log spam
that shows up when a device stops including an attribute (e.g. `system_mode`)
in its state payload — the log itself never names the device.

**Features:**

- Extracts the attribute key straight from a pasted log line/dump (`--log-line`
  or stdin), or takes it directly via `--key`
- Subscribes to all `homeassistant/.../config` discovery topics and matches
  the key against every `*_template` field via `value_json["key"]` / `value_json.key`
- Resolves the matching topic (e.g. `mode_state_template` → `mode_state_topic`)
  and publishes `{"<key>": ""}` to `<topic>/get`, deduped per device
- `--dry-run` to preview without publishing

**Usage:**

```bash
# Direct
python3 z2m-request-attribute.py --key system_mode

# From a copied log line
python3 z2m-request-attribute.py --log-line "... 'dict object' has no attribute 'system_mode' when rendering ..."

# Piped from HA logs
tail -n 200 home-assistant.log | python3 z2m-request-attribute.py --dry-run
```

### mqtt-test.py

Bare-bones MQTT connectivity test — connects to the broker, subscribes to
`#` (every topic), and prints each message as it arrives. Useful for
verifying broker credentials/connectivity or eyeballing raw traffic when
debugging a specific script, independent of Zigbee2MQTT.

**Usage:**

```bash
python3 mqtt-test.py
```

### z2m-get-color-mode.py

Lists the color mode (xy coordinates or color temperature) of each Zigbee device, read from the Zigbee2MQTT state files.

**Features:**

- Reads `state.json` and `configuration.yaml` from each instance directory under `Z2M_BASE_PATH`, or a single state file with `--file`
- Supports multiple output formats: table, CSV, JSON
- Filters by device ID or friendly name (case insensitive)

**Usage:**

```bash
python3 z2m-get-color-mode.py [--file PATH] [--base-path PATH] [--instances 11 15] [--format table|csv|json] [--filter NAME]
```

## Configuration

All scripts use shared configuration from `config.py` which loads environment variables from `.env`.

### Required Environment Variables

```bash
# MQTT Configuration
MQTT_HOST=your_mqtt_host
MQTT_PORT=1883
MQTT_USERNAME=your_mqtt_username
MQTT_PASSWORD=your_mqtt_password

# Email Configuration (for z2m-get-devices.py --email)
SMTP_HOST=your_smtp_host
SMTP_PORT=587
FROM_EMAIL=sender@example.com
TO_EMAIL=recipient@example.com

# Zigbee2MQTT data (optional; instances also set the bridge names)
Z2M_BASE_PATH=/path/to/zigbee2mqtt
Z2M_INSTANCES=11,15
```

Copy `.env.example` to `.env` and fill in your values.

## Dependencies

- `paho-mqtt`: MQTT client library
- `python-dotenv`: Environment variable loading
- Standard library: `json`, `argparse`, `smtplib`, `email`
