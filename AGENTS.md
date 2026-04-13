# AGENTS.md

Guidance for coding agents working in this repository.

## Project snapshot

- **Project:** Agent Zero
- **Primary language:** Python
- **UI:** Web UI served by `run_ui.py`
- **Core areas:**
  - `python/` - runtime logic, helpers, tools, API internals
  - `prompts/` - system and behavior prompts
  - `webui/` - frontend assets and UI code
  - `docs/` - user and developer documentation
  - `tests/` - test scripts and utilities

## Quick setup (development)

Use an isolated Python environment, then install dependencies:

```bash
pip install -r requirements.txt
pip install -r requirements.dev.txt
playwright install chromium
```

Run the app locally:

```bash
python run_ui.py
```

Default local URL is usually `http://127.0.0.1:50001`.

## Test guidance

Run tests with `pytest`.

```bash
pytest -q
```

Notes:

- Some tests are utility/manual/integration-oriented and may require a running local server or extra setup.
- `tests/test_fasta2a_client.py` includes connectivity checks against a local Agent Zero instance.
- Prefer focused test execution for touched areas before running broad suites.

## Editing guidance

- Follow existing style and patterns (PEP 8 for Python).
- Keep changes minimal and task-scoped; avoid broad refactors unless required.
- Update documentation when behavior, settings, or developer workflows change.
- Do not modify vendored/minified assets in `webui/vendor/` unless the task explicitly requires it.
- Preserve backward compatibility for settings keys and public API behavior when possible.

## High-signal files for common work

- Entry points: `run_ui.py`, `initialize.py`, `preload.py`
- Configuration/helpers: `python/helpers/settings.py`
- Architecture and workflows: `docs/architecture.md`, `docs/development.md`
- Contribution conventions: `docs/contribution.md`

## PR hygiene checklist (for agents)

Before opening or updating a PR:

1. Run relevant tests for changed code.
2. Ensure docs are updated if needed.
3. Keep commit messages clear and descriptive.
4. Summarize behavior changes and any known limitations in the PR description.
