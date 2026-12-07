# AgentScan Wiki

AgentScan is an open-source security scanner for AI agents: prompt injection, jailbreaks, tool misuse, data exposure, and AI supply-chain risk.

This wiki is a quick-reference companion to the repository documentation. The repository is the source of truth.

## Start here

- **[Quick Start](Quick-Start)** — install, launch the dashboard, run the first scan.
- **[Offline Demo](Offline-Demo)** — run the dashboard and a deterministic scan without internet access.
- **[Security Model](Security-Model)** — authorization, execution boundaries, and evidence limits.
- **[FAQ](FAQ)** — common setup and interpretation questions.

## Two-minute dashboard

```bash
git clone https://github.com/PrathaMesh3056/AgentScan.git
cd AgentScan
uv sync --frozen --no-dev --extra ui
uv run --no-sync python -m agentscan.cli ui
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765). The dashboard is the scanner's interface, not a target agent. To scan, provide a separate running endpoint that you own or are authorized to test.

## Status

- Experimental; interfaces and coverage can change.
- No tagged release yet. Pin a commit from `main` for reproducible work.
- Deterministic scans and static audits need no model-provider key, Redis, Docker, or PyTorch.
- A completed run is not a safety certification. Read [Security Model](Security-Model).

## Project links

- [Repository](https://github.com/PrathaMesh3056/AgentScan)
- [Startup and attack guide](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/START_HERE.md)
- [Discussions](https://github.com/PrathaMesh3056/AgentScan/discussions)
- [Issues](https://github.com/PrathaMesh3056/AgentScan/issues)
- [Private security advisory](https://github.com/PrathaMesh3056/AgentScan/security/advisories/new)