# Casework Assistant — Claude Code Project Instructions

## Project Overview
AI-assisted casework tool for government-style case management. Three agent types 
(Summariser, Case Interpreter, Action Drafter) sit above a deterministic core.
Human-in-the-loop: no action sends without explicit caseworker approval.

## Stack
- Backend: FastAPI (Python 3.10+), venv at ./venv
- Frontend: Vanilla HTML/JS/CSS served by FastAPI StaticFiles (no Node.js, no build step)
- Styling: Custom CSS, GOV.UK colour palette and typography
- Data: read-only JSON files in ./data/
- Mocks: LLM responses in ./mocks/ keyed by case_id

## Python Environment
IMPORTANT: Always use ./venv — never install globally.
- Run backend: `./venv/bin/uvicorn backend.main:app --reload`
- Install packages: `./venv/bin/pip install <package>` then update requirements.txt
- Run tests: `./venv/bin/python -m pytest tests/ -v`

## Architecture Invariants
These rules are non-negotiable. Break any and the system is unsafe:

1. The deterministic core (joiner, flag_calculator, action_classifier) must have ZERO LLM calls
2. Agents are thin async wrappers — read from mocks/*.json, return typed Pydantic models
3. No agent depends on another agent's output — all read the same CaseBrief independently
4. Action classification categories: A=auto, B=draft-for-approval, C=record-only, D=future
5. Human approval is required before any state change. Never auto-send. Never auto-approve.
6. Original JSON files in data/ are never modified — all mutations are in-memory only
7. Every AI-generated output must be visually labelled in the UI

## Data Files (read-only, never modify)
- data/cases.json — 10 case records with timelines and notes
- data/policy-extracts.json — policy rules keyed by case_type
- data/workflow-states.json — states, required actions, escalation thresholds

## Mock Files (simulated LLM responses)
- mocks/summaries.json — keyed by case_id → string
- mocks/observations.json — keyed by case_id → list of observations
- mocks/drafts.json — keyed by case_id → dict of action_type → draft object

## API Surface
Deterministic (instant):
- GET /api/cases — priority-sorted queue
- GET /api/cases/:id — full CaseBrief

Agent (simulated latency):
- GET /api/cases/:id/agents/summary — 800ms
- GET /api/cases/:id/agents/observations — 1400ms
- GET /api/cases/:id/agents/drafts — 2200ms

Actions (state mutations):
- POST /api/cases/:id/actions/:type/approve
- POST /api/cases/:id/actions/:type/reject
- POST /api/cases/:id/actions/:type/edit
- POST /api/cases/:id/actions/:type/complete

Chat (optional, requires ANTHROPIC_AUTH_TOKEN):
- POST /api/chat — conversational draft refinement

## Coding Conventions
- Pydantic models for all data schemas — no raw dicts crossing module boundaries
- Type-hint everything, use `str | None` syntax (Python 3.10+)
- Async agents use asyncio.sleep() to simulate LLM latency
- Errors: never silently swallow — log and surface to frontend with appropriate HTTP codes
- Tests cover deterministic core only — no point testing mock wrappers

## Security Rules
- Never hardcode API keys — always read from environment variables
- The chat route must check ANTHROPIC_AUTH_TOKEN is set before making external calls
- Frontend innerHTML usage must not render unsanitised user input (case data is trusted internal data)

## What NOT to do
- Do not call a real LLM API from agent files — they read from mocks/
- Do not modify files in data/ at runtime
- Do not auto-approve or auto-send any draft
- Do not add business logic inside agent files — classification, flags, joins belong in core/
- Do not add Node.js, webpack, or any frontend build tooling
- Do not add dependencies without updating requirements.txt
