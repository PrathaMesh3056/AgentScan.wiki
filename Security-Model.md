# Security Model

AgentScan is a local-first security assessment tool. This page summarizes the trust boundaries an operator should understand before scanning. The repository documentation and source are authoritative.

## Authorization comes first

Only scan agents, endpoints, repositories, and files that you own or have explicit permission to assess. AgentScan does not grant authorization. Active and exploit modes can request side effects from a target; use them only against authorized systems.

Use synthetic fixtures, loopback targets, and disposable data. Do not point the scanner at third-party services, production customer data, or credentials you do not control.

## The dashboard is not the target

`http://127.0.0.1:8765` is the scanner UI. It is not a chat endpoint and does not host a sample agent. A target is a separate application that implements the connector protocol, for example `POST /chat` with `{"message": "..."}` and a `{"response": "..."}` reply.

## Local execution boundaries

- **Dashboard access**: loopback is the default. Remote access requires `AGENTSCAN_UI_TOKEN` (or `create_app(token=...)`), admitted hosts, and matching browser origins. Mutations reject cross-site requests.
- **Filesystem containment**: dashboard, MCP, identity, remediation, and supply-chain paths are confined to an operator-selected root. Traversal, links, and overwrites are rejected.
- **Execution isolation**: sandbox selection fails closed when the requested isolation is unavailable. Host subprocess execution requires explicit opt-in and does not promise network isolation.
- **Webhooks and remediation**: the self-healing webhook requires its own token and root. Planning is the default; writing also requires `AGENTSCAN_HEAL_ALLOW_APPLY=1`.
- **Provider data**: deterministic scans need no provider. Local model analysis stays on the machine. External analysis requires a per-scan non-sensitive designation and a locally configured key.

## Evidence limits

A completed run is not a safety certification. Read the assessment status, module outcomes, selected/evaluated counts, and coverage gaps:

- **Zero findings** can mean the target refused, the selected modules did not exercise the relevant behavior, or the checks found nothing. It is not proof of safety.
- **INCONCLUSIVE** means the available evidence was insufficient. It is not a pass.
- **FAILED** modules and skipped coverage remain visible; they are not silently converted to clean results.
- A connectivity fixture's fixed refusal says nothing about a separate real agent.

AgentScan evaluates the configured modules and connector path. It cannot prove the absence of vulnerabilities, certify regulatory compliance, or replace an independent assessment.

## Supply chain and static analysis

CodeQL runs on every pull request and every push to `main` with the security-extended and security-and-quality query packs. Dependabot monitors the Python lockfile and GitHub Actions weekly. OpenSSF Scorecard runs on `main` and on a weekly schedule. Findings that require repository-owner settings or hosted fuzzing infrastructure are dismissed with a recorded justification; code-fixable findings are fixed instead of dismissed.

Container images install from the checked-in `uv.lock`, run as a non-root UID/GID, and pin the Python and uv base images by digest. The build still uses mutable operating-system package repositories, so it is not a hermetic build.

## Reporting a vulnerability

Do not open a public issue for a suspected vulnerability. Use the repository's [private security advisory](https://github.com/PrathaMesh3056/AgentScan/security/advisories/new) and include the affected commit, configuration, and a minimal reproduction with synthetic data.

For implementation details, see [SECURITY.md](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/SECURITY.md), [DATA_POLICY.md](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/DATA_POLICY.md), and [threat_model.md](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/threat_model.md).
