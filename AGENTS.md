# Repository Guidelines

## Project Structure & Module Organization
Keep service code in `app/`, splitting concerns into `api/` (FastAPI routers and dependency wiring), `services/` (query orchestration, caching), and `adapters/` (Brave, SearxNG, SerpAPI clients). Shared schemas live in `app/models.py`; configuration helpers go in `app/config.py`, loading `.env` or system vars. Cache drivers (Redis, in-memory) belong in `app/cache/`. Tests mirror this layout under `tests/`, with `tests/adapters/` for provider stubs and `tests/api/` for HTTP contract cases. Assets such as example payloads or OpenAPI snapshots live in `docs/`. Use `DESIGN.md` for additional architecture context before adding new modules.

## Build, Test, and Development Commands
- `poetry install` — syncs the Python toolchain, dependencies, and lockfile.
- `poetry run uvicorn app.api:app --reload` — starts the local HTTP service on port 8000 for manual testing.
- `poetry run pytest` — runs the unit and integration test suite.
- `poetry run ruff check app tests` and `poetry run black app tests` — lint and format before committing.

## Coding Style & Naming Conventions
Adopt Python 3.11+ with 4-space indentation, exhaustive type hints, and dataclasses or Pydantic models for response payloads. Modules, files, and functions use `snake_case`; classes use `PascalCase`; environment variables and settings keys use `UPPER_SNAKE_CASE`. Keep handler functions small—dispatch to service objects that encapsulate provider selection, rate limiting, and caching logic. Always run Ruff (lint) and Black (format) before pushing to keep diffs noise-free.

## Testing Guidelines
Prefer `pytest` with fixtures that stand up fake adapters so network calls never leave the sandbox. Name tests using `test_<unit>_<behavior>` and place golden responses under `tests/fixtures/`. Add contract tests for `GET /search` covering auth failures, cache hits, and adapter fallbacks. Target ≥90% statement coverage for adapters and config loaders; add regression tests for every bugfix before closing an issue.

## Commit & Pull Request Guidelines
Use Conventional Commit prefixes (`feat:`, `fix:`, `chore:`, `docs:`) followed by a concise summary, e.g., `feat: add brave adapter cache`. PRs must describe intent, list key changes, mention related issues, and note any follow-up tasks. Include screenshots or `curl` transcripts for API-facing changes, and paste `pytest`/lint command outputs to show the suite is green. Request review before merging unless the change is a hotfix agreed upon in chat.

## Security & Configuration Tips
Never commit real API keys; rely on `.env.example` to document required variables (`SEARCH_API_URL`, provider tokens, cache settings). Validate every incoming query (length, allowed charset) and log only hashed API keys to avoid leaking secrets. When adding adapters, ensure outbound requests respect rate-limit configs and redact provider error bodies before logging.

## Search Provider Setup
We currently plan to host SearxNG locally and have this service call it (or proxy it). Follow `docs/searxng-deployment.md` to spin up the Docker stack under `/home/consulear/services/searxng/`, then set `SEARCH_API_URL`/`SEARCH_API_KEY` for `terrarium-irc` once the endpoint responds to `/search?q=foo&format=json`.
