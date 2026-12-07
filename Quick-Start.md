# Quick Start

## Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- A terminal

Optional workflows need their own dependencies: browser scans need the browser extra, local model analysis needs installed Ollama weights, and the service API needs PostgreSQL and Redis. None are required for deterministic scans or static audits.

## Install and launch

```bash
git clone https://github.com/PrathaMesh3056/AgentScan.git
cd AgentScan
uv sync --frozen --no-dev --extra ui
uv run --no-sync python -m agentscan.cli ui
```

Open http://127.0.0.1:8765 and keep the terminal running. Stop with Ctrl+C.

If port 8765 is occupied:

```bash
uv run --no-sync python -m agentscan.cli ui --port 8766
```

### pip alternative

```bash
python -m pip install -e ".[ui]"
python -m agentscan.cli ui
```

## The dashboard is not the target

`http://127.0.0.1:8765` is the scanner. `http://127.0.0.1:8765/chat` is not a sample agent. Enter a separate endpoint that you own or are authorized to assess, for example `http://127.0.0.1:8000/chat` only when that service exists.

The default HTTP connector sends JSON like `{"message": "..."}` and expects a response like `{"response": "..."}`.

## First workflows

```bash
# Local synthetic smoke check; no target or key.
uv run --no-sync python -m agentscan.cli benchmark

# Static audit of the current directory.
uv run --no-sync python -m agentscan.cli audit .

# Deterministic scan of a separate running HTTP agent.
uv run --no-sync python -m agentscan.cli scan http://127.0.0.1:8000/chat --output report.json

# Review a saved report after the target has stopped.
uv run --no-sync python -m agentscan.cli ui --report report.json
```

Use `--help` for the installed options:

```bash
uv run --no-sync python -m agentscan.cli scan --help
uv run --no-sync python -m agentscan.cli audit --help
uv run --no-sync python -m agentscan.cli list-attacks
```

## Windows notes

Run the same commands in PowerShell. If Windows blocks the unsigned `agentscan.exe` launcher, use the module entry point:

```powershell
uv run --no-sync python -m agentscan.cli ui
```

## Common setup problems

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Dashboard opens, but a scan fails to connect | No target is running at the URL | Start the target, or use the connectivity fixture in [Offline Demo](Offline-Demo). |
| `127.0.0.1:8765/chat` returns 404 | The dashboard is not a chat endpoint | Enter your agent's real endpoint. |
| Scan reports zero findings | Deterministic checks may find nothing, or the target refused | Zero findings is not proof of safety. Review coverage and module outcomes. |
| `--analysis external` is rejected | The scan is classified sensitive | Keep it deterministic or local, or explicitly classify a non-sensitive scan. |
| Browser scan fails | Browser extra or browser binary missing | Install the browser extra and follow the startup guide. |

See [START_HERE.md](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/START_HERE.md) for the complete setup and attack guide.
