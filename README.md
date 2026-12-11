# vertex_orchestrator

Unified orchestration of CrewAI, AutoGen, and Aider via Google Vertex AI.

Routes tasks to the appropriate agent framework:
- **ANALYSIS** → CrewAI (structured analysis, auditing)
- **CONVERSATION** → AutoGen (multi-agent dialogue)
- **EDIT** → Aider (direct file editing)

All backed by Google Cloud Vertex AI with enterprise IP protection.

## Install

Python 3.11 or newer (`requires-python = ">=3.11"` in `pyproject.toml`; CI tests 3.11 and 3.12).

```bash
pip install -e ".[dev]"
```

The framework runners are optional extras: `.[crewai]`, `.[autogen]`, `.[aider]`. Real runs also need Vertex AI credentials.

## Usage

```python
from vertex_orchestrator.config import VertexAIConfig
from vertex_orchestrator.orchestrator import Orchestrator, TaskType

config = VertexAIConfig(project_id="your-project", location="us-central1")
orch = Orchestrator(config=config)

result = orch.execute(task_type=TaskType.ANALYSIS, task="Audit code for IP leakage")
```

## Backend Server

```bash
PYTHONPATH=src python -m vertex_orchestrator.server
```

Serves REST API on port 8000 for the DevGate Android app bridge.

## Testing

```bash
pip install -e ".[dev]"
pytest tests/ -q
```

49 tests across config, path handling, all three runners, and the unified orchestrator (count from `AGENTS.md`; not re-run while writing this README). Tests use stub backends, so they need no Vertex AI credentials. The `Pytest` and `App Pipeline` workflows run the same commands in CI.

Server auth (`ORCHESTRATOR_API_KEY`) is described in `AGENTS.md`. `ORCHESTRATOR_ALLOWED_BASE` overrides the root that EDIT tasks are confined to (`src/vertex_orchestrator/paths.py`); a blank value is treated as unset.

## License

MIT
