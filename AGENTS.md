# Working on Print Handy for Home Assistant (for coding agents)

This is a Home Assistant custom integration, installed through HACS. It polls the Print Handy Web UI API and shows every printer as a device. It never talks to a printer directly.

## Where things are recorded

- Features, requirements, entities and services: [README.md](README.md)
- API contract, design decisions and their reasons: [DESIGN.md](DESIGN.md)
- Exact CI steps: [.github/workflows](.github/workflows)
- Version numbering: [VERSIONING.md](https://github.com/catduckgnaf/.github/blob/main/VERSIONING.md)
- Bugs and planned work: GitHub issues

Keep task lists, status updates and roadmaps out of this file.

## Where code goes

All paths are under `custom_components/print_handy/`.

- `api.py`: HTTP client and error types
- `model.py`: parsing of server replies; keep it free of Home Assistant and aiohttp imports
- `coordinator.py`: polling schedule and command calls
- `entity.py` and the platform files: entities only
- `__init__.py`, `services.yaml`: setup, migration and services
- `config_flow.py`: setup, reauth, reconfigure and options
- `diagnostics.py`, `repairs.py`: redacted downloads and Repairs issues
- `strings.json`, `translations/en.json`: keep these two identical

## Rules that must hold

- Shipped entity IDs, unique IDs and suffixes never change. Dashboards depend on them. A necessary change needs a registry migration and a test.
- Commands go only to the printer they name. An unknown or ambiguous printer is an error, never a fallback to a default.
- Print Handy decides whether a command is allowed. Do not bypass its controls gate or retry a refusal. Raise the server's reason as a `HomeAssistantError`.
- Cancel, Emergency stop and both restart buttons stay disabled by default.
- Polling is read-only. Respect `Retry-After`, and do not add requests per tick without a reason; `/api/status` runs the server's whole self-check.
- Missing data is unknown or unavailable, never a guess. Fields absent on older servers must not break setup or create dead entities.
- Every POST sends a JSON body, `{}` when there is nothing to send. The multipart file upload is the exception.
- Redact new addresses, account names, tokens and URLs in `diagnostics.py`.

When changing any of these behaviors, include a regression test that fails without the change.

## Checks

CI uses Python 3.14. In a virtual environment:

```bash
python -m pip install -r requirements-test.txt
python -m ruff check .
python -m pytest tests/ -q
```

Without the Home Assistant test harness, many tests skip themselves. A run with those skips does not verify entities, services or the config flow. HACS validation and hassfest run in CI.

Tests use fake clients and sessions. Do not point them at a real Print Handy or Home Assistant, and do not press buttons or call services on a live install to verify a change: `send_gcode` and the control buttons reach real printers.

Report only the checks you ran and say whether you loaded the integration in Home Assistant.

## Pull requests and releases

- Keep each pull request into `main` to one topic. Require green checks, an approving review on the current commit and all conversations resolved.
- Update the README when entities, services, options or the required Print Handy version change, and DESIGN.md when the API contract or a recorded decision changes.
- Do not bump the version or run Version bump unless the task is a release: it tags and publishes. A release PR sets the same version in `manifest.json` and in `VERSION` in `const.py`. The workflow knows only `manifest.json`.

## Related repositories

- catduckgnaf/print-handy: the server and the owner of the API. Add a missing endpoint or field there first; do not work around it here by contacting Moonraker, Spoolman or a printer.
- catduckgnaf/print-handy-haos-addon: runs the Print Handy server on Home Assistant OS. It does not contain this integration.
- catduckgnaf/.github: version rule and reusable Version bump workflow
