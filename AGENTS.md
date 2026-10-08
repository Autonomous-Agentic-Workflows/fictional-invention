# AGENTS — vertex_orchestrator

This file provides compact, high-signal guidance for future OpenCode sessions working in this repo.

## Commands

| Action | Command |
|--------|---------|
| Run all tests (44 tests) | `pytest tests/ -q` |
| Run tests with Python path set | `python -m pytest tests/ -q` |
| Start the REST API server | `PYTHONPATH=src python -m vertex_orchestrator.server` |
| Start server with API key (recommended) | `ORCHESTRATOR_API_KEY="<key>" PYTHONPATH=src python -m vertex_orchestrator.server` |
| Start server via PowerShell (from repo root) | `cd C:\Users\jayla\StudioProjects\fictional-invention; $env:ORCHESTRATOR_API_KEY="***"; .venv\Scripts\python.exe -m vertex_orchestrator.server` |

## Project structure

- **Source**: `src/vertex_orchestrator/` — 8 Python modules (`aider_runner.py`, `autogen_runner.py`, `crewai_runner.py`, `config.py`, `orchestrator.py`, `paths.py`, `recovery.py`, `server.py`)
- **Tests**: `tests/` — 6 test files covering config, path resolution, orchestrator routing, and all 3 runners (CrewAI, AutoGen, Aider)
- **Config**: `pyproject.toml` sets `pythonpath = ["src"]` and `testpaths = ["tests"]`
- **Key entrypoint**: `Orchestrator` class at `src/vertex_orchestrator/orchestrator.py:58` routes `TaskType.ANALYSIS→CrewAI`, `TaskType.CONVERSATION→AutoGen`, `TaskType.EDIT→Aider`

## Environment

| Variable | Required? | Default | Meaning |
|----------|-----------|---------|---------|
| `GOOGLE_CLOUD_PROJECT` | Yes (for server) | — | GCP project ID for Vertex AI |
| `VERTEXAI_LOCATION` | No | `us-central1` | Vertex AI region |
| `ORCHESTRATOR_API_KEY` | No | *empty* | If set, auth required on POST endpoints (`Authorization: Bearer <key>`) |
| `ORCHESTRATOR_ALLOWED_BASE` | No | first existing dev base | Base dir for EDIT `file_path` restriction |
| `ORCHESTRATOR_DEVELOPMENT_BASE` | No | see `paths.py` | Replaces the default roots searched for sibling repos |
| `ORCHESTRATOR_RECOVERY_REPO` | No | first existing candidate | Explicit recovery repository path |
| `VERTEXAI_PROJECT` / `VERTEXAI_LOCATION` | No | from config | Used by AiderRunner default backend |

## Task routing

- `TaskType.ANALYSIS` → CrewAI (structured analysis, auditing) — `orchestrator.py:52`
- `TaskType.CONVERSATION` → AutoGen (multi-agent dialogue) — `orchestrator.py:53`
- `TaskType.EDIT` → Aider (direct file editing) — `orchestrator.py:54`

## Path resolution

All filesystem boundaries resolve through `src/vertex_orchestrator/paths.py`.
Do not hardcode machine-specific locations elsewhere.

| Function | Purpose |
|----------|---------|
| `paths.user_home()` | Home dir; blank env vars treated as unset, falls back to `HOMEDRIVE`/`HOMEPATH` |
| `paths.normalize(p)` | Absolute, symlink-free, `..`-collapsed; strips Windows `\\?\` prefix |
| `paths.is_within(base, target)` | Safe containment check for EDIT confinement |
| `paths.allowed_base()` | Root that EDIT `file_path` values are confined to |
| `paths.recovery_repo()` | Recovery repository to operate on |
| `paths.development_bases()` | Ordered roots searched for sibling repositories |

**EDIT security**: `file_path` must satisfy `paths.is_within(paths.allowed_base(), file_path)`.
Uses `os.path.commonpath`, so sibling directories sharing a name prefix
(`.../base-evil`) and `..` traversal are rejected. Paths outside get 403. See `server.py:126-135`.

## Recovery module

- `src/vertex_orchestrator/recovery.py:39` — `RecoveryIntegration` class
- Sanitizes all sensitive data (seeds, WIF keys, passphrases) before sending to AI
- Recovery endpoints: `/recovery/status`, `/recovery/analyze-seeds`, `/recovery/passphrases`, `/recovery/analyze-log`
- The recovery repo path comes from `paths.recovery_repo()`; it never returns `.`, since that
  would depend on the process working directory. Set `ORCHESTRATOR_RECOVERY_REPO` to override.

## Testing quirks

- 44 tests across 6 files: `test_config.py`, `test_paths.py`, `test_orchestrator.py`, `test_crewai_runner.py`, `test_autogen_runner.py`, `test_aider_runner.py`
- All tests use `backend=lambda` doubles — real runner execution requires installed libraries (crewai, pyautogen, aider-chat) and Vertex AI credentials
- Tests verify: config validation, task routing, model strings, backend failure handling, batch execution, path resolution and EDIT confinement
- Run: `pytest tests/ -q` — expects 44 passed

## Auth

- `GET /health` and `GET /providers`: no auth check
- All other POST endpoints: require `Authorization: Bearer <key>` if `ORCHESTRATOR_API_KEY` is set
- If `ORCHESTRATOR_API_KEY` is not set, endpoints run open (local dev only)
- Server startup prints auth status: `"ENABLED (ORCHESTRATOR_API_KEY set)"` or `"OPEN (no key set — local dev only)"`

## Recovery integration flow

1. Server receives POST to `/recovery/*` endpoints
2. Resolves the recovery repo via `paths.recovery_repo()` (honours `ORCHESTRATOR_RECOVERY_REPO`, else the first existing candidate under the development bases)
3. Creates `RecoveryIntegration` with the resolved path
4. Calls appropriate method: `full_status_report()`, `analyze_seed_paths()`, `generate_passphrase_variants()`, or `analyze_scanner_log()`
5. Returns sanitized report to client