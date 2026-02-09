# GroupChat AI Agent Context

This file is for autonomous and AI coding agents working in this repository.

## Project Intent

GroupChat AI is a multi-user, multi-room chat workspace where humans and AI agents collaborate in real time.

Core experience:

- User joins room.
- User sends chat message.
- Mentioned agents (`@agent`) respond.
- Conversation context is stored and semantically retrievable.

## Stack Summary

- Backend: FastAPI + SQLModel + PostgreSQL/pgvector
- Frontend: React + TanStack Router/Query + generated OpenAPI client
- AI: LiteLLM, fastembed embeddings, mention-triggered orchestration
- Auth: JWT bearer tokens

## Fast Start Commands

```bash
# full stack
docker compose watch

# focused functionality checks
bash scripts/dev-checks.sh
```

## High-Value Files

- `backend/app/api/routes/chat.py` WebSocket chat pipeline and mention handling
- `backend/app/services/memory.py` semantic memory persistence/search
- `backend/app/services/byok.py` encrypted BYOK key lifecycle
- `backend/app/models.py` authoritative domain model
- `backend/app/api/routes/*.py` REST API surface
- `frontend/src/routes/` route-level UI
- `frontend/src/components/` feature components

## Critical Invariants

- WebSocket route `/api/v1/chat/ws/{room_id}` must reject unauthorized users.
- Only room members (or superusers) can access room chat and history.
- User BYOK keys must never be returned in plaintext via API.
- Agent create/update/delete is superuser-only.
- Keep frontend generated client in sync with backend schema changes.

## Extension Playbooks

### Add a new REST endpoint

1. Implement route in `backend/app/api/routes/...`.
2. Add/adjust schemas in `backend/app/models.py`.
3. Add tests in `backend/tests/api/routes/`.
4. Regenerate client with `bash scripts/generate-client.sh`.
5. Integrate UI if needed.

### Change chat behavior

1. Update `backend/app/api/routes/chat.py`.
2. Preserve membership/auth checks and error payload format.
3. Add tests in `backend/tests/api/routes/test_chat.py`.
4. Validate with `bash scripts/dev-checks.sh`.

### Add new persisted model

1. Add SQLModel in `backend/app/models.py`.
2. Create Alembic migration.
3. Update CRUD/route logic.
4. Add route and model tests.

### Add new frontend screen

1. Create route under `frontend/src/routes/`.
2. Add sidebar entry if needed (`frontend/src/components/Sidebar/AppSidebar.tsx`).
3. Use generated client from `frontend/src/client/`.
4. Add/adjust Playwright tests.

## Safety Rules

- Prefer minimal, focused diffs.
- Do not edit generated client files manually.
- Do not bypass permission checks to make tests pass.
- When changing API contracts, update docs in `docs/API_REFERENCE.md`.

## Deep Documentation

For deeper context, read:

- `docs/AI_AGENT_GUIDE.md`
- `docs/ARCHITECTURE.md`
- `docs/FEATURES.md`
- `docs/API_REFERENCE.md`
