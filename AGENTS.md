# Repository Guidelines

## Project Structure & Module Organization

This is a small FastAPI application. `app.py` defines the `FastAPI` instance and the current `GET /` route, which returns JSON. `requirements.txt` lists the Python dependency, and `README.md` documents the local server command. There is no frontend, assets directory, or test suite yet. Put new API routes in `app.py` while the app is small; split them into focused modules if it grows. Add future tests under `tests/`.

## Build, Test, and Development Commands

- `python -m pip install -r requirements.txt` installs FastAPI and its standard extras in the active Python environment.
- `fastapi dev app.py` starts the development server with reload. Open `http://127.0.0.1:8000/` for the JSON response or `/docs` for interactive API documentation.
- `python -m compileall -q app.py` checks Python syntax without starting the server.

There is no build step or configured test command. If tests are added, document their dependencies and command here.

## Coding Style & Naming Conventions

Use four spaces for Python indentation and follow PEP 8 naming: `snake_case` for functions and variables, `PascalCase` for classes. Keep route handlers short, use descriptive path names, and declare response models when an endpoint returns structured application data. Keep imports at the top of each module. No formatter or linter is configured, so avoid introducing tool specific commands as required checks until configuration is committed.

## Testing Guidelines

No test framework or coverage threshold is currently configured. For new routes, add focused tests in files named `tests/test_*.py`; cover the expected response and at least one relevant error case. If using `pytest` and FastAPI's `TestClient`, add the test dependencies to the project before documenting `python -m pytest` as a required check.

## Commit & Pull Request Guidelines

The history contains only `Initial commit` and `Started Repo`, so it does not establish a strict commit format. Use short, descriptive, imperative subjects such as `Add health check endpoint`. Keep pull requests focused; describe the behavior changed, how it was checked, and any related issue. Include example requests and responses for API changes. Screenshots are useful only when a visual interface is added.

## Repository Hygiene

Avoid adding new generated files such as `__pycache__/` or local environment directories. Keep secrets and machine specific settings out of source files; use environment variables for future configuration.
