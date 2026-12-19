# OpsMemory — AI Incident Response and Knowledge Agent

**Tagline:** Every incident teaches. Every solution becomes experience.

OpsMemory is a Flask-based incident workspace with log pattern analysis, human-verified solutions, and an adapter for persistent Hindsight agent memory. Its central workflow is: capture an incident → analyze evidence → recall prior experience → investigate → verify a solution → retain the validated experience.

## Current implementation

- Flask application factory and modular Blueprints
- Registration/login with password hashing and role assignment
- SQLite + SQLAlchemy models for users, incidents, solutions, troubleshooting and memory operation history
- Log text/file input (`.txt`, `.log`, `.json`) with size/type checks
- Deterministic log pattern analysis with evidence excerpts and explicitly labeled hypotheses
- Incident status updates and solution verification
- Hindsight adapter that reports unconfigured/failed operations instead of fabricating success
- Light responsive SaaS dashboard, incident register, detail view, memory status and category analytics
- Pytest smoke tests

## Requirements

Python 3.10+ (Python 3.11 recommended).

## Run locally (Windows PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python run.py
```

Open http://127.0.0.1:5000. The first registered account becomes Admin. Use a unique password.

## Run locally (macOS/Linux)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python run.py
```

## Hindsight integration

This version uses the documented Hindsight REST API routes:

- Health: `GET /health/ready`
- Retain: `POST /v1/default/banks/{bank_id}/memories` with `{"items":[{"content":"..."}],"async":false}`
- Recall: `POST /v1/default/banks/{bank_id}/memories/recall` with a natural-language query

For Hindsight Cloud, set these values in `.env`:

```env
HINDSIGHT_BASE_URL=https://api.hindsight.ai
HINDSIGHT_API_KEY=your_hsk_api_key
HINDSIGHT_BANK_ID=opsmemory
```

The API key is required for external Hindsight operations. Keep it secret and never commit `.env`. Restart Flask after changing `.env`. For dedicated/self-hosted deployments, change the base URL and optionally override routes shown in `.env.example`.

### Two-layer incident memory

- **Local OpsMemory recall:** Searches earlier incidents in the app database and displays prior human-verified root causes and resolutions. This works without an external Hindsight key.
- **Hindsight recall/retain:** Calls the real Hindsight API. The UI reports `not_configured` or `failed` honestly; it never labels an external operation successful unless the API responds successfully.

Test: create incident A, record a solution and verify it; then submit incident B with the same symptoms. The detail page should show incident A under **Previous incident matches**. If Hindsight is configured, Memory Activity also records the external recall response.

## Demo workflow

1. Register an account and sign in.
2. Create an incident with a title such as `Checkout database connection timeout`.
3. Paste log evidence such as:
   `ERROR: database connection pool exhausted; connection timeout after 30s`
4. Inspect the category, extracted evidence and possible causes.
5. Record the actual fix in the resolution form.
6. Verify the solution and confirm the root cause. This triggers a Hindsight retain request if configured.
7. Create a second incident with similar symptoms. Inspect the recall operation and retrieved response in Memory Activity.
8. Use only genuinely returned Hindsight memories as evidence in the demonstration.

## Updated interface and reliability notes

- Refreshed the complete interface to a clean light theme with responsive layouts, accessible contrast, and consistent form/table styling.
- Logout now uses POST rather than a state-changing GET request.
- Registration validates the email shape and password length; incident severity is checked server-side.
- Reopening an incident clears its previous resolved timestamp, and malformed stored analysis no longer breaks the detail page.
- The Hindsight bank ID is now passed from application configuration into the adapter.
- The application factory accepts an optional test configuration.

## Tests

```bash
pytest -q
```

## Security notes

- Change `SECRET_KEY` before deployment.
- Keep `.env` out of Git.
- Do not upload secrets or sensitive production logs.
- The app does not execute remediation commands or modify production systems.
- AI/heuristic cause suggestions are hypotheses and require engineer verification.

## Known limitations / next steps

- Configure the exact Hindsight API routes and payloads for the chosen Hindsight deployment.
- Add production-grade CSRF enforcement, role/tenant isolation, rate limiting, and audit views before public deployment.
- Add an LLM provider integration if desired; current log analysis is deterministic and rule-based.
- Add service management, assignment UI, notifications and richer analytics.
- Add migrations and PostgreSQL deployment configuration for production.
