# Contributing

Thanks for helping build Yapster. This guide gets you from clone to green tests.

## Setup

Requires Node.js, Python 3.12 with [uv](https://docs.astral.sh/uv/), and Docker Desktop (for the Postgres + pgvector database in tests).

```bash
git clone https://github.com/UjjwalArote69/Yapster-2.0.git
cd Yapster-2.0
cp .env.example .env
cd api && uv sync
cd ../web && npm install
```

## Branches and commits

- Branch from `main` as `feat/<short-name>` or `fix/<short-name>`.
- Commit messages: `feat(talk): …`, `fix(rag): …` (see CLAUDE.md §10).
- One idea per PR; keep the diff small.

## Checks before opening a PR

```bash
cd api && uv run pytest -q && uv run ruff format --check . && uv run ruff check . && uv run mypy
cd web && npm run lint && npm run typecheck && npx playwright test
```

## Add a test with every change

- API: `api/tests` with the fake LLM (`api/tests/conftest.py`) — never call a real provider.
- Web: `web/tests/mockApi.ts` for mocked API calls, Playwright at 390×844 for mobile-critical flows.

## Design rules (short version)

- One idea per screen; the user is a beginner, not a developer.
- Glass surfaces, pills, no sharp rectangles (see CLAUDE.md §4).
- Every API route has a Pydantic request/response model; every LLM call goes through `app/llm/client.py`.

## Decisions live in CLAUDE.md

`CLAUDE.md` §11 ("Decisions so far") records product and architecture decisions. Read it before proposing a change that contradicts one.

## Pull requests

- Link the issue you fix (`Closes #N`) and say what you verified.
- `uv run pytest`, `ruff`, `mypy`, `npm run lint`, `typecheck` and Playwright must pass.
