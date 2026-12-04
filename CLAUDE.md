# CLAUDE.md

ResuBoost AI: resume/job-search toolkit. FastAPI backend (`backend/`, Python 3.11+, uv)
plus Next.js 15 frontend (`frontend/`, Bun). Not deployed; runs locally.

## How we work

`.claude/settings.json` loads four plugins from the `lorenzos-claude-code`
marketplace (gr8monk3ys/skills), in every clone and every cloud session. Use
them every time, not only when one happens to trigger:

- **Matt Pocock's skills** (`mattpocock-skills`) for the engineering process:
  `grilling` before building something new, `tdd` for any behaviour change,
  `diagnosing-bugs` for bugs, `code-review` before calling work done and `pr`
  for the PR body. Prefer them over overlapping skills from other plugins.
- **Impeccable** for any UI, layout, styling or on-screen copy: run
  `/impeccable critique` or `/impeccable audit` on it before you're done.
- **Ponytail** is always on: the simplest code that works, no unrequested
  abstractions or dependencies. Run `ponytail-review` on the diff before
  opening a PR and cut what the task didn't need.
- **Plan first:** anything bigger than a quick fix starts as a one-page plan
  in `docs/plans/` (skill `plan-first`), then a fresh context builds from it.
- **Prove it:** a failing test first, `./scripts/verify` green, and the change
  seen running, with desktop and phone screenshots for UI (skill `prove-it`).
  Set up what is missing yourself; stop only for a credential, API key or device.
- **Merging:** a green PR merges itself through the merge gate once
  `./scripts/verify` is green and the Claude review passed its head. Register
  the repo in orchestrator's `repos.yml` with `allow_reviewed: true`. Never arm
  GitHub's own auto-merge.
- **Secrets:** `.claude/settings.json` denies reading `.env` files and keys
  (examples and templates stay readable). Ask for a value; never work around
  the rule with a shell command.
- **Personal notes** go in `CLAUDE.local.md` (gitignored).
- **Tests:** `./scripts/verify` is the fast gate (`make check` minus the
  frontend build: Black, isort, Pylint, mypy and pytest on the mock provider,
  then ESLint, typecheck, depcruise and vitest). A hook runs it before a
  session can finish and won't let it end while it fails. Still run
  `make check` before a PR, as "Run / test" says. Never skip, weaken or delete
  a test to get it green.

## Run / test

```bash
make setup && make dev            # .env with LLM_PROVIDER=mock, backend :8000 + frontend :3000
cd backend && uv sync --group dev
  uv run pytest tests/ -q          # LLM_PROVIDER=mock TESTING=true DATABASE_URL=sqlite:///:memory:
  uv run black --check app tests && uv run isort --check-only app tests
  uv run mypy app --ignore-missing-imports && uv run pylint app --fail-under=8.0
cd frontend && bun install --frozen-lockfile
  bun run lint && bun run typecheck && bun run test:ci && bun run build
```

`make check` runs lint, typecheck, backend and frontend tests, dependency-cruiser (`bun run depcruise`) and the frontend build.
CI (`.github/workflows/ci.yml`) runs the same steps; coverage gate is 63%.

## Where things live

- `backend/app/services/llm_service.py`: provider adapters (OpenAI, Anthropic, Google, Ollama,
  Mock), typed `LLMError` hierarchy, tenacity retry, per-user TTL cache.
- `backend/app/services/ats_analyzer.py`: keyword/format scoring, algorithmic, no LLM.
- `backend/app/routers/`: one file per API area; `ai.py` is the LLM + ATS surface.
- `backend/alembic/`: migrations. `backend/tests/conftest.py`: fixtures (SQLite in-memory).
- `frontend/src/`: App Router pages, `components/`, `lib/api.ts` client.
- `extension/`: Chrome extension that captures job posts into the app (unpackaged).
- `test_files/`: small sample uploads; the oversized-file case is a generated fixture.

## Gotchas

- Frontend lockfile is `bun.lock` only; do not add `package-lock.json`.
- `LLM_PROVIDER` defaults to `mock`; real providers need a key in `.env`.
- `frontend/e2e/` (Playwright) is not in CI; run with `bun run test:e2e`.
- Root `pyproject.toml` only holds lint tooling; app deps are in `backend/pyproject.toml`.

## Agent skills

### Issue tracker

GitHub Issues on `gr8monk3ys/resume-AI`, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical roles, label string equal to role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
