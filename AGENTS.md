# AGENTS.md

## Cursor Cloud specific instructions

### Repository Overview

CareIQ is an AI Nurse Copilot case study repo for Apollo Healthcare. As of the initial commit, the repo contains **only documentation** (README + docs/). The `prototype/`, `server/`, and `samples/` directories described in the README are planned but not yet implemented.

### Tech Stack (planned, per README)

- **Prototype frontend:** Static HTML/JS/CSS served via `python3 -m http.server 8000` from `prototype/`
- **Backend:** Python, FastAPI, Uvicorn (in `server/`)
- **AI/LLM:** Anthropic Claude API (requires `ANTHROPIC_API_KEY` env var)
- **Dependencies:** `pip install -r server/requirements.txt` (once `server/` exists)

### Running the Application

See the README "How to Run the Prototype" section for exact commands. Summary:

- **Prototype (offline mode):** `cd prototype && python3 -m http.server 8000` — works without API key
- **Backend (live API):** `cd server && pip install -r requirements.txt && uvicorn main:app --reload --port 8080` — requires `ANTHROPIC_API_KEY`

### Environment Notes

- Python 3.12 and pip are available system-wide; no virtual environment is required by the repo (create one if `server/requirements.txt` is added).
- No linter, test framework, or build tool is configured yet. When added, update this section.
- No `package.json`, `Makefile`, or CI config exists. The repo has no automated tests or lint checks.
- If `server/requirements.txt` is added in the future, the update script should be updated to install those dependencies.
