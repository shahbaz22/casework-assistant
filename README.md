# Casework Assistant

A prototype AI-assisted case management tool built for the **"Supporting Casework Decisions"** hackathon challenge.

Caseworkers managing 20–40 active cases spend significant time on information gathering — reading scattered notes, looking up policies, checking deadlines — rather than on the human judgement that only they can provide. This tool surfaces the right information at the right moment so caseworkers can focus on decisions, not admin.

## What it does

**For the caseworker:** Open a case and immediately see what matters — which policy applies, what flags are overdue, what action is needed next, and AI-drafted correspondence ready for review.

**For the team leader:** A priority-sorted queue showing which cases are at risk of breaching deadlines, which need escalating, and where action is overdue.

**For the applicant:** Faster processing. When a caseworker can understand a case in 30 seconds instead of 15 minutes, cases move.

## Screenshots

### Priority queue
Cases sorted by urgency. Red = overdue escalation, orange = approaching deadline. Caseworkers see immediately where to focus.

![Queue view showing priority-sorted cases with severity indicators](docs/screenshots/queue.png)

### Case detail
One page gives the caseworker everything: timeline, case notes, matched policies, AI observations, and overdue flags — no switching between systems.

![Case detail showing timeline, policies, flags and AI observations](docs/screenshots/case-detail.png)

### AI-drafted actions with human approval
Category B actions get AI-drafted correspondence. The caseworker can chat with AI to refine, edit manually, or reject. Nothing sends without explicit approval.

![AI draft card with approve, reject, edit and chat controls](docs/screenshots/ai-draft.png)

## Architecture

```
Browser (Queue / Case Detail)
    │
    ▼ HTTP
FastAPI Backend
    ├── Deterministic Core (instant, no LLM)
    │   ├── joiner         — matches cases → policies + workflow states
    │   ├── flag_calculator — computes overdue flags from timeline vs thresholds
    │   └── action_classifier — classifies required actions as A/B/C/D
    │
    └── AI Agents (async, progressive loading)
        ├── Summariser       (800ms)  — narrative summary of case history
        ├── Case Interpreter (1400ms) — risk observations from notes/timeline
        └── Action Drafter   (2200ms) — draft letters, reminders, escalations
```

### Design principles

1. **Deterministic first.** Policy matching, deadline arithmetic, and action classification are pure code — no LLM ambiguity in the critical path. These are testable and auditable.

2. **AI as proposer, human as decider.** Every AI-generated output is labelled. No action sends without explicit caseworker approval. No state change without a click.

3. **Parallel agents, independent inputs.** The three agents all read the same CaseBrief. No agent depends on another's output. Any agent failing doesn't block the others.

4. **Progressive rendering.** Deterministic content renders instantly. AI sections show loading states, then fill independently as each agent returns.

### Action classification

Each required action from the workflow is classified:
- **A** — Deterministic/auto (identity checks, verification steps)
- **B** — Needs AI draft + human approval (letters, escalation briefings, decisions)
- **C** — Record-only (log dates, archive documents)
- **D** — Not yet applicable (conditional on future thresholds)

Only Category B actions get AI drafts. Only approved drafts trigger state changes.

## Running locally

Requires Python 3.10+.

```bash
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
./venv/bin/uvicorn backend.main:app --reload
```

Open http://localhost:8000

### AI Chat (optional)

The "Chat with AI" feature lets caseworkers refine drafts conversationally. To enable:

```bash
cp .env.example .env
# Add your API credentials
```

All other features work without this — agent responses are mocked with realistic pre-written outputs, as permitted by the challenge brief.

## Tests

```bash
./venv/bin/python -m pytest tests/ -v
```

20 tests cover the deterministic core: classification rules, flag threshold calculations, and policy/workflow joins.

## Project structure

```
backend/
├── core/               # Deterministic business logic (zero LLM calls)
│   ├── action_classifier.py   — A/B/C/D categorisation with conditional logic
│   ├── flag_calculator.py     — deadline/overdue flag computation
│   ├── case_brief.py          — assembles complete case view
│   ├── joiner.py              — policy + workflow state matching
│   └── loader.py              — data loading + in-memory session state
├── agents/             # Async wrappers (mock or real LLM)
├── routes/             # FastAPI endpoints
└── schemas/            # Pydantic models (CaseBrief, Flag, Draft, etc.)
frontend/               # Vanilla HTML/JS/CSS — no build step
data/                   # 10 cases, policy extracts, workflow state definitions
mocks/                  # Pre-written agent responses keyed by case_id
tests/                  # pytest suite for deterministic core
docs/                   # Architecture diagram + agent contracts
CLAUDE.md              # Claude Code project instructions — shows AI-assisted development workflow
```

## Tech stack

- **Backend:** Python, FastAPI, Pydantic
- **Frontend:** Vanilla HTML/JS/CSS with GOV.UK-inspired design system
- **Data:** Static JSON (10 realistic cases across benefit review, licence application, compliance check)
- **AI:** Mocked responses for the prototype; optional live Claude API for chat refinement
