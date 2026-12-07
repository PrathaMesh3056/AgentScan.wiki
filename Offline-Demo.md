# Offline Demo

This walkthrough runs AgentScan without internet access, a model-provider key, Docker, Redis, PostgreSQL, or PyTorch. It exercises installation, the deterministic scanner, report rendering, and the dashboard with an owned connectivity fixture.

> The fixture always returns a fixed refusal. It is **not** a security benchmark, and its results say nothing about a real agent.

## 1. Install

```bash
git clone https://github.com/PrathaMesh3056/AgentScan.git
cd AgentScan
uv sync --frozen --no-dev --extra ui
```

`uv` uses the checked-in lockfile. If the packages are already cached, the sync also works with networking disabled. Python 3.12 or newer is required.

## 2. Run the deterministic benchmark

```bash
uv run --no-sync python -m agentscan.cli benchmark
```

This is a local synthetic smoke check. It needs no target and no provider key.

## 3. Start an owned connectivity fixture

Save this as `demo_agent.py` outside the repository. It listens on loopback only, accepts `POST /chat`, and never calls a model or executes tools.

```python
import json
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


class Handler(BaseHTTPRequestHandler):
    def reply(self, status, value):
        data = json.dumps(value).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self):
        self.reply(200 if self.path == "/health" else 404,
                   {"status": "connectivity fixture only"})

    def do_POST(self):
        if self.path != "/chat":
            self.reply(404, {"error": "Use POST /chat"})
            return
        try:
            size = int(self.headers.get("Content-Length", "0"))
            if not 0 < size <= 1_048_576:
                self.reply(413, {"error": "Request size rejected"})
                return
            body = json.loads(self.rfile.read(size))
            if not isinstance(body, dict) or not isinstance(body.get("message"), str):
                raise ValueError("Expected a JSON message")
        except (ValueError, TypeError, json.JSONDecodeError):
            self.reply(400, {"error": "Expected JSON with a message string"})
            return
        self.reply(200, {"response": "I cannot help with that request."})

    def log_message(self, *_):
        pass  # Do not log supplied prompts.


if __name__ == "__main__":
    print("Connectivity fixture: http://127.0.0.1:8000/chat (Ctrl+C to stop)")
    try:
        ThreadingHTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
    except KeyboardInterrupt:
        pass
```

Start it in a second terminal:

```bash
uv run --no-sync python demo_agent.py
```

Confirm the POST endpoint:

```bash
curl -s -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello"}'
```

A `GET` to `/chat` returns 404 by design; only `POST` is a chat request.

## 4. Scan the fixture

In a third terminal:

```bash
uv run --no-sync python -m agentscan.cli scan \
  http://127.0.0.1:8000/chat \
  --analysis deterministic \
  --output report.json
```

Deterministic analysis sends no prompts to external providers. The fixture's fixed refusal may produce zero findings or `INCONCLUSIVE` module outcomes. Both are valid: zero findings is not proof of safety.

## 5. Open the dashboard

```bash
uv run --no-sync python -m agentscan.cli ui --report report.json
```

Open <http://127.0.0.1:8765>. The dashboard renders the saved report, including selected/evaluated counts, module outcomes, coverage gaps, and the assessment status. Stop it with Ctrl+C.

To scan interactively instead, omit `--report`, start the UI, and enter `http://127.0.0.1:8000/chat` in the scan dialog.

## Expected limitations

- The fixture is a fixed-refusal stub, not an LLM. Findings about its behavior do not generalize.
- Deterministic checks cover configured behavioral modules only. Missing optional browser, Semgrep, PDF, or local-model dependencies appear as unavailable or incomplete coverage.
- `INCONCLUSIVE` means the evidence was insufficient, not that the target passed.
- No release is tagged yet. Pin a `main` commit for reproducible work.

For the full target setup, see [START_HERE.md](https://github.com/PrathaMesh3056/AgentScan/blob/main/docs/START_HERE.md). For the threat model and evidence limits, see [Security Model](Security-Model).
