# Repository Guidelines

## Project layout

- `app.py` defines the FastAPI application and its `GET /` route.
- `requirements.txt` contains the Python dependencies.
- `README.md` explains how to run the app locally.
- There is currently no frontend or test suite. Put focused tests in `tests/test_*.py` when adding behavior.

## Local development

- Install dependencies: `python -m pip install -r requirements.txt`
- Start the development server: `fastapi dev app.py`
- Check syntax: `python -m compileall -q app.py`
- Check `http://127.0.0.1:8000/` for the JSON response and `/docs` for the generated API docs.

No formatter, linter, or test runner is configured yet. If adding one, commit its configuration and document the command here.

## Code changes

- Use four-space indentation and PEP 8 names in Python.
- Keep route handlers small. Split routes into modules when `app.py` becomes difficult to navigate.
- Add response models for endpoints returning structured application data.
- For new routes, test the expected response and relevant error behavior. Add test dependencies to `requirements.txt` before relying on them.
- Keep generated files, virtual environments, secrets, and machine-specific settings out of new commits.

## Change descriptions

Use short, descriptive commit subjects. For API changes, describe the request and response, and state how the behavior was checked.
