# Contributing to GroupChat AI

Thanks for contributing.

This guide is intentionally practical so you can move from clone to high-quality PR quickly.

## Prerequisites

- Docker + Docker Compose
- Bun
- uv
- Python 3.10+

## Development Setup

```bash
# from repository root
docker compose watch
```

Core URLs after startup:

- Frontend: <http://localhost:5173>
- Backend: <http://localhost:8000>
- API docs: <http://localhost:8000/docs>

For split local development, see [`development.md`](development.md).

## Branching and Commits

- Create focused branches for each change.
- Keep PRs scoped to one concern (feature, fix, docs, refactor).
- Use clear commit messages:
  - `feat(chat): add mention rate-limit guard`
  - `fix(rooms): enforce owner check on update`
  - `docs(readme): add architecture and quickstart`

## Code Quality Standards

### Backend

```bash
cd backend
uv run bash scripts/lint.sh
```

### Frontend

```bash
cd frontend
bun run lint
```

### Pre-commit hooks

```bash
cd backend
uv run prek install -f
```

## Testing Before PR

### Full suite in Docker

```bash
bash scripts/test.sh
```

### Focused AI/chat functional checks

```bash
bash scripts/dev-checks.sh
```

### Frontend E2E

```bash
docker compose up -d backend mailcatcher
cd frontend
bunx playwright test
```

## If You Change the Backend API

Regenerate and commit the frontend client:

```bash
bash scripts/generate-client.sh
```

This updates files under `frontend/src/client/`.

## Database and Migrations

- Update models in `backend/app/models.py`.
- Create migration inside backend container or local env.
- Apply migration and verify startup.
- Include migration files in PR.

## Documentation Expectations

For behavior changes, update the relevant docs in:

- `README.md`
- `docs/FEATURES.md`
- `docs/API_REFERENCE.md`
- `docs/ARCHITECTURE.md`

## Pull Request Checklist

- Tests pass locally.
- Lint/type checks pass.
- API client regenerated if schema changed.
- Docs updated for new behavior.
- No unrelated file changes.
- PR description explains user impact and verification steps.
