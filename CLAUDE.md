# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Conventions

- Most service directories have a `config.py` that loads environment variables via `python-dotenv`, a gitignored `.env`, and a `.env.example` template listing every required variable. Scripts import their settings from `config.py`. Exceptions: `network/` and `todoist/` have no `config.py`; the `todoist/` scripts load `.env` themselves.
- No hardcoded credentials or local service URLs in the scripts. Public API URLs are fine.
- Python script names are dash-separated: `device-management.py`, not `device_management.py`.
- `1password/` uses `onepassword-sdk` because the `op` CLI cannot set URL autofill behavior.

## Script Execution

**Always activate the virtual environment first:**

```bash
source .venv/bin/activate
python3 <service>/<script-name>.py
```
