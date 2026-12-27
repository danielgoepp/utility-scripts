# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Architecture Overview

This repository contains a collection of Python utility scripts for managing and maintaining various infrastructure and home automation services. The codebase is organized into service-specific directories:

- **1password/**: 1Password item management via the Python SDK (desktop app auth), e.g. URL autofill behavior
- **alertmanager/**: Prometheus AlertManager silence and maintenance window management
- **cloudflare/**: Cloudflare DNS and certificate management
- **google/**: Google Calendar management (OAuth-based)
- **grafana/**: Grafana datasource management
- **graylog/**: Graylog maintenance mode management
- **homeassistant/**: Home Assistant entity, device, and automation management
- **kopia/**: Backup health monitoring for Kopia instances
- **macos/**: macOS utilities — Contacts CSV export, installed-applications and scheduled-jobs note generator, and SMB mount AppleScript
- **network/**: Network scanning and host analysis tools
- **opensearch/**: OpenSearch index management
- **opnsense/**: OPNsense firewall/router API management (DHCP leases, etc.)
- **python-maintenance/**: Upgrade outdated packages across the system Python and project venvs
- **todoist/**: Todoist backup download with OAuth setup
- **unifi/**: UniFi network controller device management
- **uptime-kuma/**: Uptime Kuma monitor import/export, maintenance, and notifications
- **zigbee2mqtt/**: Zigbee device monitoring and management via MQTT

Most service directories follow this pattern (`network/`, `opensearch/` and `todoist/` have no `config.py`):

- `config.py`: Centralized configuration management using environment variables loaded via `python-dotenv`
- `.env`: Environment variables file (gitignored)
- `.env.example`: Template showing required environment variables

## Configuration Pattern

Scripts that need configuration use this approach (the `todoist/` scripts load `.env` themselves):

- Environment variables stored in `.env` files for sensitive data (API tokens, URLs, credentials)
- Centralized `config.py` files that load environment variables using `python-dotenv`
- Scripts import configuration values from their respective `config.py` files
- `.env.example` files provided as templates showing all required environment variables
- No hardcoded credentials or URLs in the scripts

Example `config.py` structure:

```python
import os
from dotenv import load_dotenv

load_dotenv()

SERVICE_URL = os.getenv("SERVICE_URL")
SERVICE_TOKEN = os.getenv("SERVICE_TOKEN")
```

## Script Execution

All Python scripts are designed to be run directly. **Always activate the virtual environment first:**

```bash
source .venv/bin/activate
python3 <service>/<script-name>.py
```

Most scripts include command-line argument parsing and can be run with `-h` for help.

## Dependencies

Install dependencies into the virtual environment:

```bash
source .venv/bin/activate
pip3 install -r requirements.txt
```

Scripts use external Python libraries:

- `requests` for HTTP API calls
- `uptime-kuma-api` for Uptime Kuma integration
- `pandas` for data processing
- `python-dotenv` for environment variable loading
- `paho-mqtt` for MQTT client operations
- `scapy` for network packet manipulation and analysis
- `pyobjc-framework-Contacts` for macOS Contacts access
- `onepassword-sdk` for 1Password item access (the `op` CLI cannot set URL autofill behavior)
- `google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib` for Google API access
- Standard library modules: `os`, `json`, `argparse`, `datetime`

## File Naming Convention

All Python scripts follow dash-separated naming for consistency:

- `device-management.py` (not `device_management.py`)
- `get-entities.py` (not `get_entities.py`)
- `unifi-delete-offline-clients.py` (not `unifi_delete_offline_clients.py`)

## Common Operations

- **API Integration**: All scripts interact with their respective service APIs
- **Device Management**: Monitor and manage IoT devices, network equipment, and smart home systems
- **Data Export**: Export configuration and entity data for backup or analysis
- **Network Operations**: Network scanning, device discovery, and packet analysis
