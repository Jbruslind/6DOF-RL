# AGENTS.md

## Cursor Cloud specific instructions

This is a Python project using Python 3.12. The virtual environment lives at `.venv/`.

### Quick reference

| Action | Command |
|--------|---------|
| Activate venv | `source .venv/bin/activate` |
| Lint | `ruff check .` |
| Format | `ruff format .` |
| Test | `pytest -v` |
| Run app | `python -m app.main` |
| Run via entry point | `hello-app` |

### Caveats

- The system Python on this VM does **not** ship `python3.12-venv` by default. The update script installs it automatically, but if the venv is missing run: `sudo apt-get install -y python3.12-venv && python3 -m venv .venv`.
- Always activate the venv (`source .venv/bin/activate`) before running any Python commands.
- The package is installed in editable mode (`pip install -e .`), so code changes in `app/` are picked up immediately.
