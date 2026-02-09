# AI Agent Contributor Guide

This guide helps coding agents understand and extend GroupChat AI safely.

## 1) What This Product Does

GroupChat AI is a room-based collaboration platform where:

- users chat in real time,
- AI agents are invoked via mentions,
- responses are context-augmented with semantic memory,
- users can bring their own provider key securely.

## 2) Primary Work Surfaces

### Backend

- `backend/app/models.py`: data model + API schemas
- `backend/app/api/routes/chat.py`: WebSocket event loop and mention handling
- `backend/app/api/routes/rooms.py`: room permissions and message history
- `backend/app/api/routes/agents.py`: agent CRUD and superuser gates
- `backend/app/api/routes/users.py`: account/BYOK endpoints
- `backend/app/services/memory.py`: embedding + vector search lifecycle
- `backend/app/services/byok.py`: key encryption/decryption and validation

### Frontend

- `frontend/src/routes/_layout/chat.$roomId.tsx`: live chat UI + socket protocol
- `frontend/src/routes/_layout/rooms.tsx`: room listing and navigation
- `frontend/src/routes/_layout/agents.tsx`: agent management page
- `frontend/src/routes/_layout/settings.tsx`: BYOK and account settings
- `frontend/src/components/Sidebar/AppSidebar.tsx`: navigation schema

### Tests

- Backend chat behavior: `backend/tests/api/routes/test_chat.py`
- Room permission behavior: `backend/tests/api/routes/test_rooms.py`
- Agent authorization behavior: `backend/tests/api/routes/test_agents.py`
- Full backend route tests: `backend/tests/api/routes/`
- Frontend E2E: `frontend/tests/`

## 3) Non-Negotiable Invariants

- Do not weaken room-level authorization checks.
- Do not expose raw BYOK secret values in API responses or logs.
- Keep WebSocket error payload shape stable (`type`, `detail`).
- Keep generated client synced after API schema changes.
- Preserve superuser-only controls for agent and admin operations.

## 4) Standard Change Recipes

### Recipe A: Add new chat command behavior

1. Add parser/logic in `backend/app/api/routes/chat.py`.
2. Keep validation and persistence order unchanged (validate -> persist -> broadcast).
3. Add or update tests in `backend/tests/api/routes/test_chat.py`.
4. Verify with:

```bash
bash scripts/dev-checks.sh
```

### Recipe B: Add a new backend REST feature

1. Add schema/model updates in `backend/app/models.py`.
2. Implement route(s) in `backend/app/api/routes/`.
3. Add tests in `backend/tests/api/routes/`.
4. Regenerate frontend client:

```bash
bash scripts/generate-client.sh
```

5. Wire UI in `frontend/src/routes/` and `frontend/src/components/`.

### Recipe C: Add a new settings/security feature

1. Extend user schema and route in `backend/app/api/routes/users.py`.
2. If secret-related, keep encrypted-at-rest approach.
3. Add frontend settings tab/component updates.
4. Add backend tests for failure and success paths.

## 5) Validation Matrix Before Merge

Run at least one command per layer:

```bash
# backend functional path
bash scripts/dev-checks.sh

# backend complete tests
bash scripts/test.sh

# frontend e2e (optional for non-UI changes)
cd frontend && bunx playwright test
```

## 6) Known Improvement Areas (Good First Targets)

- Dedicated room membership management APIs/UI.
- Richer agent routing and model selection (currently fixed call shape).
- Better mapping from `agent_id` to human-readable display names in chat feed.
- Structured `llm_config` validation instead of free-form JSON strings.

## 7) Documentation Discipline

If behavior changes, update these files in the same PR:

- `README.md`
- `docs/FEATURES.md`
- `docs/API_REFERENCE.md`
- `docs/ARCHITECTURE.md`
