# my-awesome-project

A small Python environment/API smoke-test script. It loads local environment variables, reports whether `API_KEY` is configured without printing its value, and makes a basic request to the GitHub API.

## Setup

Requires Python 3.14 or newer per `pyproject.toml`, plus `uv`.

```bash
uv sync
cp .env.example .env
uv run python main.py
```

The GitHub API request does not currently use `API_KEY`; the variable is only checked as an environment-configuration example. Never put a real credential in source control.

## Current scope and limitations

This repository is a small setup experiment, not a complete application. `pyproject.toml` still contains starter-project packaging metadata and dependencies that are not needed by `main.py`; the configured console-script target is not implemented. No tests or license file are present.

## Security

`.env` is ignored and should remain local. If any value previously committed in `.env` was a real credential, revoke or rotate it with its provider; removing the file from a future revision does not erase it from prior Git history.