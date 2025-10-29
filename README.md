## Sidekick App (LangGraph + Gradio)

Sidekick is a lightweight “personal co‑worker” that uses LangGraph to coordinate a tool‑using assistant with an evaluator loop. The app ships with a Gradio UI and a curated toolset: web browsing (Playwright), web search (Serper), Wikipedia, Python REPL, file management (sandboxed), and push notifications (Pushover).

### Features
- Tool‑using worker model (OpenAI) with iterative problem solving
- Evaluator model with structured feedback and stop/continue routing
- Browser automation via Playwright (Chromium)
- File I/O constrained to a local `sandbox/` directory
- Web search (Google Serper), Wikipedia lookup, Python REPL
- Simple Gradio chat UI with success‑criteria input

### Project layout
```
sidekick_app/
  app.py              # Gradio UI and lifecycle
  sidekick.py         # LangGraph agent (worker, tools node, evaluator)
  sidekick_tools.py   # Tool definitions (Playwright, files, Serper, Wikipedia, REPL, Pushover)
  README.md           # This file
  requirements.txt    # Python dependencies
```

### How it works (high‑level)
1) Gradio instantiates `Sidekick` and calls `setup()`.
2) `Sidekick.setup()` loads tools, configures two models (worker and evaluator), and builds a LangGraph:
   - `worker` → may call tools → loops
   - `evaluator` → decides success / need input → END or continue
3) Each UI submit invokes one “superstep” and returns:
   - the assistant’s reply and the evaluator’s feedback.

### Requirements
- Python 3.10+
- Playwright system deps and Chromium browser

### Environment variables
Create a `.env` file in this directory with:
```
OPENAI_API_KEY=...
SERPER_API_KEY=...             # for Google Serper search
PUSHOVER_TOKEN=...             # optional; for push notifications
PUSHOVER_USER=...              # optional; for push notifications
```

### Installation
```bash
cd 4_langgraph/sidekick_app
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt

# Install Playwright browsers (Chromium)
python -m playwright install chromium
```

### Running the app
```bash
cd 4_langgraph/sidekick_app
source .venv/bin/activate
python app.py
```
The Gradio UI will open in your browser. Enter your task and optional success criteria, then click Go.

### Tools included
- Playwright Browser Toolkit (Chromium) — browsing and page interactions
- File Management Toolkit — read/write within `sandbox/`
- Search (Google Serper) — requires `SERPER_API_KEY`
- Wikipedia — quick encyclopedic lookups
- Python REPL — inline computation; use `print()` to return output
- Pushover — `send_push_notification` tool (optional)

### Security and guardrails (defaults)
- File operations are rooted in `sandbox/`.
- Browser launches Chromium (headful by default). Consider headless in production.
- Timeouts and budgets are recommended when extending tool usage.

### Troubleshooting
- Browser fails to launch: ensure `python -m playwright install chromium` has been run and system packages are present.
- 401/403 on search: verify `SERPER_API_KEY`.
- Missing OpenAI key: set `OPENAI_API_KEY` in `.env`.

### License
See repository root `LICENSE`.


