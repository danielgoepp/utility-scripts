# Zigbee2MQTT Utilities

This directory contains Python scripts for monitoring and managing Zigbee devices via Zigbee2MQTT and MQTT.

## Scripts

### z2m-get-devices.py

`--stranded` finds retained MQTT messages for removed devices. `--remove-stranded` also deletes them from the broker, so run `--stranded` first and check the list.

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
