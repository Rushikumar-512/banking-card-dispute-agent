# Banking Card Dispute Agent

An end-to-end, production-oriented Agentic AI system that automates retail banking card transaction disputes using **Python**, **LangGraph-style state machine orchestration**, **FastAPI**, **Streamlit**, and **Model Context Protocol (MCP)**.

> **Note:** Nilgiri Bank is a fictional entity. All customers, cards, and transactions in `data/` are synthetic, and the policy rules in `data/policy/` are simplified for development and testing purposes (they do not reflect official Reserve Bank of India guidelines).

---

## What It Does

When a customer reports an issue with a card transaction, the agent runs through a deterministic, policy-grounded workflow:

1. Authenticates the customer from the active logged-in session.
2. Fetches recent masked transactions and isolates the disputed charge.
3. Classifies the dispute as **fraud**, **merchant dispute**, or **processing error**.
4. Retrieves relevant policy clauses and evaluates eligibility.
5. Recommends the right action (e.g., card blocking is triggered strictly for fraud).
6. Pauses execution to wait for **OTP verification** from the customer.
7. Escalates to a **bank officer approval** gate for disputes of ₹25,000 or more.
8. Files the dispute idempotently, records a full audit trail, and returns a case reference number.
9. Hands off to a human agent with a concise summary whenever confidence is low or a downstream service fails.

---

## Key Engineering Highlights

* **Explicit State Machine (`agent/graph.py`):** Deterministic Python controls the workflow. The LLM is invoked in only two places—`understand` (structured intent/triage extraction) and `respond` (user-facing phrasing). All account-mutating steps are plain code.
* **Propose-and-Verify Triage (`check_triage`):** Model classifications are cross-checked against actual bank records (for example, a duplicate-charge claim requires a matching second transaction; a fraud claim is blocked if the customer confirms making the purchase).
* **Tool-Level Authorization (`bank_tools/tools.py`):** Tools accept a session token rather than a raw customer ID. Write operations enforce verified OTP state and officer approval above the threshold, preventing prompt-injection bypasses.
* **Prompt-Injection Defense:** External merchant descriptors are truncated, scanned, flagged, and isolated in a dedicated data block so untrusted text cannot steer control flow.
* **Idempotent Writes (`bank/services.py`):** Every write generates a deterministic key from the conversation and transaction IDs, ensuring retries after timeouts or lost responses never create duplicate cases.
* **Outcome-Based Evaluations (`evals/run_evals.py`):** Automated golden-case evaluations verify actual system state—card status, case count, applied policy clauses, and audit logs—rather than brittle text matching.
* **Cost & Loop Guardrails (`agent/config.py`):** Configurable token/step budgets prevent runaway agent loops.

---

## Repository Structure

```text
agent/          State machine (graph.py), LLM wrappers (llm.py), toolbox.py, config.py
bank/           Mock banking backend: SQLite store.py & services.py (cards, cases, OTP, faults)
bank_tools/     Six policy-gated banking tools with authorization checks
mcp_server/     The same six tools exposed over Model Context Protocol (MCP)
app/            Application layer: service.py (gateway), ui.py (Streamlit), api.py (FastAPI)
naive/          Unguarded v0 agent for side-by-side comparison and failure testing
evals/          Golden evaluation dataset (golden.jsonl) and release-gate runner
demos/          Demo script and runaway loop prevention example
tests/          End-to-end test suite (MCP transport, API, UI, LLM fallbacks)
data/           Synthetic customers, transactions, and dispute policy configuration

```

---

## Quick Start (No API Key Required)

By default, the project runs with `MODEL=offline`, using lightweight rule-based stubs so you can exercise the full state machine and tests locally without an API key.

### Using `uv` (recommended)
```bash
uv sync
uv run pytest                          # Run all 23 tests
uv run python -m evals.run_evals       # Run 17 golden evaluation cases
uv run streamlit run app/ui.py         # Launch UI at http://localhost:8501
```

### Using `pip` / `venv`
```bash
python -m venv .venv
.venv\Scripts\activate                 # Windows (use `source .venv/bin/activate` on Linux/macOS)
pip install -r requirements.txt
pytest
python -m evals.run_evals
streamlit run app/ui.py
```

### Connecting a Live LLM
```bash
copy .env.example .env                 # Add your MODEL and API key in .env
uv run python scripts/smoke_llm.py     # Verify connectivity with two lightweight calls
```

---

## Additional Run Modes

* **FastAPI Server:** `uv run uvicorn app.api:app` (interactive docs at `/docs`)
* **MCP Transport:** Set `TOOL_TRANSPORT=mcp` to route tool calls through `mcp_server/server.py` over `stdio`.
* **Failure-Gate Demo:** Run `NAIVE_PLAN=1 uv run python -m evals.run_evals` to see the evaluation suite block an unsafe change.
* **Fault Injection:** Use the **"Break the bank"** toggle in the Streamlit sidebar to simulate downstream write failures and verify retries/idempotency.

---

## Deployment

`render.yaml` is included for one-click deployment of the Streamlit app on Render. Note that the free tier uses an ephemeral filesystem, so the SQLite database resets on service restart.

---

## Author

**Mekala Rushi Kumar**  
* GitHub: [Rushikumar-512](https://github.com/Rushikumar-512)
* LinkedIn: [rushi-kumar-mekala](https://www.linkedin.com/in/rushi-kumar-mekala-4042a83a2)
* Email: `rushimekala123@gmail.com`
