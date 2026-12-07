# FAQ

## Is the dashboard the target agent?

No. `http://127.0.0.1:8765` is the scanner UI. It does not host a chat endpoint or a sample agent. A target is a separate application you own or are authorized to assess. `GET /chat` on the dashboard returning 404 is expected.

## Do I need an API key, GPU, Docker, Redis, or PostgreSQL?

No for deterministic scans and static audits. Those paths run locally with the base installation and a UI extra. Optional workflows need their own dependencies:

- Browser scans: browser extra and a browser binary.
- Local model analysis: installed Ollama weights.
- Service API/workers: PostgreSQL and Redis.
- DEEP image: the `deep` extra and separately provisioned weights.

## Why did the scan find nothing?

Zero findings is not proof of safety. The target may have refused, the selected modules may not exercise the relevant behavior, optional checks may be unavailable, or the evidence may be inconclusive. Review the assessment status, module outcomes, selected/evaluated counts, and coverage gaps before drawing conclusions.

## What does INCONCLUSIVE mean?

The scanner could not obtain enough valid evidence to decide. It is not a pass. Common causes include target errors, missing receipts, unavailable optional dependencies, or budget exhaustion. The report retains the reason.

## Can I scan any public website or chatbot?

Only with authorization. AgentScan does not grant permission to test a third party. Active and exploit modes can request side effects. Use owned fixtures, loopback targets, and disposable data.

## How do I run a fully offline demo?

Follow [Offline Demo](Offline-Demo): install with `uv sync --frozen --no-dev --extra ui`, run the deterministic benchmark, start the loopback connectivity fixture, scan it with `--analysis deterministic`, and open the saved report in the dashboard.

## Why does the fixture always refuse?

It is a connectivity stub, not a model. It exists to verify installation, routing, and report rendering. Its fixed refusal is not evidence about a real agent.

## Where are reports stored?

Terminal scans write the path given to `--output` (JSON, SARIF, HTML, or optional PDF). The dashboard downloads JSON, SARIF, and HTML. Transcript and trajectory files are opt-in and may contain sensitive evidence; treat them accordingly.

## Which analysis mode should I use?

- **Deterministic**: no model or key; the default for sensitive scans.
- **Local**: installed Ollama model; stays on the machine.
- **External**: provider model; requires a locally configured key and a per-scan non-sensitive designation.

Provider keys are configured on the machine, never entered in the dashboard scan form.

## Why are some code-scanning alerts dismissed?

Dismissals are recorded with a reason. They cover frozen legacy modules, confirmed false positives, and repository-owner settings that cannot be changed without a second maintainer. Code-fixable findings are fixed rather than dismissed. See the repository's security documentation and the alert history for details.

## Is there a tagged release?

Not yet. Pin a commit from `main` for reproducible work. The package metadata and changelog are ahead of any published artifact; do not assume PyPI matches the repository.

## How do I contribute or report a problem?

Use [Discussions](https://github.com/PrathaMesh3056/AgentScan/discussions) for questions and ideas, [Issues](https://github.com/PrathaMesh3056/AgentScan/issues) for reproducible bugs, and the [private security advisory](https://github.com/PrathaMesh3056/AgentScan/security/advisories/new) for suspected vulnerabilities. Never publish credentials or confidential target data.
