# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **HACS** custom integration for **Home Assistant** (circa Jan 2020,
HACS `master`). It is a Python package under `custom_components/hacs`, developed/validated with
`pytest` and Home Assistant's `check_config` script (see `.github/workflows/BackendTest.yml`).

### Environment (already provisioned by the update script)

- The pinned 2020-era dependencies require **Python 3.8** — they do **not** build/run on the
  system Python 3.12. Python 3.8 is provided via [`uv`](https://docs.astral.sh/uv/) and a
  virtualenv lives at `.venv/` (gitignored). Activate it with `source .venv/bin/activate`, or
  call tools directly as `.venv/bin/<tool>`.
- Home Assistant is pinned to **0.104.3** (the release matching this code's era). Newer HA
  requires Python 3.11+ and has incompatible APIs (e.g. tests call `HomeAssistant()` with no args).

### Running things

- Tests: `.venv/bin/python -m pytest` (24 tests, run from repo root; `pytest.ini` sets `testpaths`).
- Coverage (matches CodeCov CI): `.venv/bin/python -m pytest --cov=./ --cov-report=term-missing`.
- Lint/format check (per `.devcontainer/devcontainer.json`): `.venv/bin/black --check custom_components tests`
  and `.venv/bin/pylint custom_components`. Note: the committed 2020 code is **not** formatted to
  modern `black`, so `black --check` reports many diffs — that is expected; do not reformat unless asked.
- Load the integration inside Home Assistant (the "run the app" check):
  `.venv/bin/hass --script check_config --config . --info hacs`. It must be run from the **repo root**
  because HA discovers `hacs` from `<config_dir>/custom_components`. Use a minimal `configuration.yaml`
  containing `frontend:` and a `hacs:` block with a dummy `token:` (see below). Do **not** commit
  `configuration.yaml`.

### Non-obvious gotchas (why the setup is the way it is)

- `ruamel.yaml==0.15.100` (an HA 0.104 pin) fails to compile its C extension on modern gcc. Install
  it with `CC=nonexistent CXX=nonexistent` first — its `setup.py` then falls back to pure Python.
- HA 0.104 pins `importlib-metadata==1.3.0`, which breaks the modern `setuptools` in the venv when
  building sdists. Install HA first, then upgrade to `importlib-metadata==4.13.0` in a **separate**
  pip call (a strict resolver refuses to do both at once; the resulting version warning is harmless).
- HA pins only `jinja2>=2.10.3`, so pip pulls Jinja2 3.x which lacks `contextfilter`. Pin
  `jinja2==2.11.3` + `markupsafe==1.1.1`.
- `home-assistant-frontend==20200108.2` only ships an sdist (~33 MB); it builds fine once the
  `importlib-metadata` fix above is in place.
- A full `default_config:` HA config drags in many unbuildable 2020 packages (e.g. `hass-nabucasa`
  → `warrant` conflict). Keep the validation config minimal (`frontend:` + `hacs:`); `colorlog==4.0.2`
  and `aiohttp_cors==0.7.0` are pre-installed so `check_config` runs offline.
- Fully starting HA (`hass -c .`) with HACS additionally needs a real GitHub token + network to
  github.com (HACS fetches `hacs/integration` on startup), so `check_config` + `pytest` are the
  reliable local end-to-end checks.

Minimal `configuration.yaml` for the config check:

```yaml
frontend:
hacs:
  token: 0123456789abcdef0123456789abcdef01234567
  appdaemon: true
  options:
    experimental: true
    country: "NO"
    release_limit: 10
```
