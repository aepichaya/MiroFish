# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

MiroFish is a multi-agent "swarm intelligence" prediction engine. A user uploads seed material (a report, a novel, news), the system extracts entities into a Zep knowledge graph, generates agent personas, runs a parallel OASIS social-media simulation (Twitter + Reddit) seeded from that graph, then a ReAct-style Report Agent writes a prediction report and lets the user chat with simulated agents. The whole product is a fixed 5-step pipeline mirrored in both the frontend wizard and the backend API blueprints.

## Commands

All commands run from the repo root unless noted. Backend uses `uv`, frontend uses `npm`/Vite.

```bash
npm run setup:all     # install root + frontend (npm) + backend (uv sync) deps
npm run dev           # run backend (:5001) and frontend (:3000) concurrently
npm run backend       # backend only -> cd backend && uv run python run.py
npm run frontend      # frontend only -> cd frontend && npm run dev
npm run build         # build frontend (vite build)
```

Backend single test (pytest is a dev dependency; tests live in `backend/scripts/` and import `app.*`, so run from `backend/`):

```bash
cd backend && uv run pytest scripts/test_profile_format.py
cd backend && uv run python scripts/test_profile_format.py   # also runnable as a script
```

Requires Python **>=3.11,<3.13** and Node **18+**. Config comes from a single `.env` at the repo root (copy `.env.example`); `LLM_API_KEY` and `ZEP_API_KEY` are mandatory and validated at startup in `run.py` — the backend exits if either is missing. LLM access is OpenAI-SDK-format against any provider (default config targets Alibaba Bailian `qwen-plus`).

## Architecture

### Backend (Flask app factory, `backend/app/`)

`run.py` → `app.create_app()` registers three blueprints, all state held in JSON files under `backend/uploads/` (no database):

- `/api/graph` — project CRUD, ontology generation, Zep graph building
- `/api/simulation` — entity reading, profile generation, simulation prepare/start/stop, action/post/comment queries, agent interviews
- `/api/report` — report generation, chat, agent/console log streaming, Zep tool endpoints

The pipeline and the services that implement each step:

1. **Graph build** — `text_processor` (chunking) → `ontology_generator` (LLM defines entity/edge types) → `graph_builder` (pushes episodes into a Zep Cloud standalone graph). Long-running; tracked via `models/task.py` `TaskManager`.
2. **Env setup** — `zep_entity_reader` pulls entities back out of the graph → `oasis_profile_generator` turns them into agent personas (Twitter = CSV, Reddit = JSON, per OASIS format requirements) → `simulation_config_generator` uses the LLM to fill simulation parameters.
3. **Simulation** — `simulation_manager` orchestrates; `simulation_runner` launches a **subprocess** running a preset script from `backend/scripts/` (`run_parallel_simulation.py`, or twitter/reddit-only) which drives the OASIS engine (`camel-oasis`, `camel-ai`). The runner monitors the subprocess in a background thread, reading per-platform `actions.jsonl` logs.
4. **Report** — `report_agent` is a ReAct loop (plan TOC → generate sections with reflection rounds) that calls `zep_tools` (search / InsightForge / Panorama / Interview) against the graph and live simulation.
5. **Interaction** — chat endpoints reuse the Report Agent; agent "interviews" reach into the still-running simulation subprocess.

### Cross-process communication (`simulation_ipc.py`)

The simulation subprocess stays alive after completing rounds so the user can interview agents. Flask ↔ subprocess IPC is **file-system based**: Flask writes command JSON to a `commands/` dir, the script polls and writes results to `responses/` (`SimulationIPCClient` in Flask, `SimulationIPCServer` in the script). There is no socket/HTTP between them. `SimulationRunner.register_cleanup()` (called in `create_app`) kills orphaned subprocesses on shutdown.

### State model (no DB)

Everything persists as files under `backend/uploads/`: `ProjectManager` and `SimulationManager` serialize dataclasses to JSON, simulation run state lives in `run_state.json` per simulation dir, action logs are JSONL. When changing a dataclass that's persisted, keep `to_dict`/`from_dict` in sync — old runs are re-loaded from disk.

### Frontend (Vue 3 + Vite, `frontend/src/`)

Vue 3 + vue-router + vue-i18n + axios + d3 (graph viz). The 5 steps are `components/Step1..Step5*.vue`, wrapped by views (`MainView`, `SimulationView`, `ReportView`, `InteractionView`) routed by id (`/process/:projectId`, `/simulation/:simulationId`, `/report/:reportId`, …). API wrappers in `src/api/{graph,report,simulation}.js`. Vite dev server proxies `/api` → `localhost:5001`, so the frontend always calls relative `/api/...` paths.

### i18n (shared `/locales`)

Translations in root `locales/{en,zh}.json` are shared by **both** sides: the frontend aliases `@locales` to it (vite.config.js), and the backend reads the same files in `app/utils/locale.py`. Backend locale is request-scoped (thread-local, set per request); use `t(key, **kwargs)` for any user-facing string and `get_language_instruction()` to tell the LLM which language to answer in. Add new keys to both `en.json` and `zh.json`.

## Conventions specific to this repo

- **Windows UTF-8**: `run.py` and the simulation scripts reconfigure stdout/stderr to UTF-8 and monkeypatch `open()` before any other import — comments and Chinese log output depend on this. Don't move those blocks below imports.
- Code comments and log messages are predominantly **Chinese**; match the surrounding language when editing a file.
- The OASIS simulation scripts in `backend/scripts/` run in the subprocess with `backend/` on `sys.path`, so they `import app.*` and `from action_logger import ...` directly — they are not importable as a normal package from elsewhere.
- Allowed action sets per platform and key tunables (rounds, report agent tool-call/reflection limits, chunk sizes) are centralized in `app/config.py`, several overridable via env vars.
