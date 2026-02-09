# GroupChat AI

GroupChat AI is a full-stack multi-agent chat workspace built with FastAPI + React.
It gives teams a shared room model, real-time chat over WebSockets, `@agent` mentions,
BYOK (Bring Your Own Key), and semantic memory retrieval with pgvector.

![Dashboard](img/dashboard.png)

## Why this project

Most chat products separate team conversation from AI assistants. GroupChat AI keeps both in one workspace:

- Real-time room chat for humans and agents.
- Agent invocation with natural `@agent-name` mentions.
- Memory-backed context retrieval for better responses.
- Secure per-user API key management (BYOK).
- Admin + user management for multi-user deployments.

## Showcase Features

- Multi-room chat with JWT-authenticated WebSocket sessions.
- Mention-driven AI responses (`@helper`) with audit-friendly persistence.
- Semantic memory storage and retrieval using embeddings + pgvector.
- Encrypted BYOK key storage with masked key status (`****last4`).
- Admin panel for user lifecycle management.
- Modern frontend with TanStack Router/Query + generated OpenAPI client.
- End-to-end tests (Playwright) and backend API tests (Pytest).

## Screens

![Login](img/login.png)
![Admin](img/dashboard-items.png)
![Docs](img/docs.png)

## Architecture at a Glance

```mermaid
flowchart LR
    Browser["React Frontend (Vite)"]
    API["FastAPI API"]
    WS["WebSocket Chat Gateway"]
    DB["PostgreSQL + pgvector"]
    LLM["LLM Provider (BYOK/OpenAI)"]
    EMB["Embedding Model (fastembed)"]

    Browser -->|REST /api/v1| API
    Browser -->|WS /api/v1/chat/ws| WS
    API --> DB
    WS --> DB
    WS --> LLM
    WS --> EMB
    EMB --> DB
```

Detailed architecture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend API | FastAPI, SQLModel, Alembic, Pydantic |
| Auth/Security | JWT, Argon2/Bcrypt migration support, encrypted BYOK keys |
| AI | LiteLLM, fastembed, pgvector |
| Database | PostgreSQL (pgvector image) |
| Frontend | React 19, TypeScript, TanStack Router/Query, Tailwind, shadcn/ui |
| Testing | Pytest, Playwright |
| DevOps | Docker Compose, Traefik, GitHub Actions |

## Quick Start (Docker)

### 1) Prerequisites

- Docker + Docker Compose
- Bun (for local frontend tasks)
- uv (for local backend tasks)

### 2) Configure environment

The project includes a root `.env` file. Before deploying publicly, update at minimum:

- `SECRET_KEY`
- `POSTGRES_PASSWORD`
- `FIRST_SUPERUSER_PASSWORD`

### 3) Start the full stack

```bash
docker compose watch
```

### 4) Open services

- Frontend: <http://localhost:5173>
- Backend API: <http://localhost:8000>
- Swagger docs: <http://localhost:8000/docs>
- Adminer: <http://localhost:8082>
- Mailcatcher: <http://localhost:1080>
- Traefik dashboard: <http://localhost:8090>

## First Product Walkthrough

1. Log in with the configured superuser.
2. Create an AI agent in `Agents` (for example: `helper`).
3. Create a room in `Rooms` and enter it.
4. Send a message like `@helper summarize this plan`.
5. Configure BYOK in `Settings -> AI key (BYOK)` for real model responses.

If no API key is configured, the backend returns a mock fallback response instead of failing chat flow.

## Local Development Workflows

### Backend only

```bash
cd backend
uv sync
uv run fastapi dev app/main.py
```

### Frontend only

```bash
cd frontend
bun install
bun run dev
```

### Regenerate frontend API client after backend schema changes

```bash
bash scripts/generate-client.sh
```

## Testing and Quality

### Full Docker-based integration test run

```bash
bash scripts/test.sh
```

### Focused room/agent/chat checks + live verifier

```bash
bash scripts/dev-checks.sh
```

### Backend tests directly

```bash
cd backend
uv run bash scripts/tests-start.sh
```

### Frontend Playwright tests

```bash
docker compose up -d backend mailcatcher
cd frontend
bunx playwright test
```

## Repository Map

- `backend/app/api/routes/` REST + WebSocket endpoints
- `backend/app/services/` AI, BYOK, memory, embedding services
- `backend/app/models.py` SQLModel domain models
- `frontend/src/routes/` route-level pages
- `frontend/src/components/` UI and feature components
- `backend/tests/` backend test suite
- `frontend/tests/` Playwright E2E tests

## Documentation Index

- Features catalog: [`docs/FEATURES.md`](docs/FEATURES.md)
- Architecture and data flow: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- API and WebSocket reference: [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md)
- AI contributor guide: [`docs/AI_AGENT_GUIDE.md`](docs/AI_AGENT_GUIDE.md)
- Agent quick-onboarding: [`AGENTS.md`](AGENTS.md)
- Development guide: [`development.md`](development.md)
- Deployment guide: [`deployment.md`](deployment.md)

## Deploying

Production deployment instructions (Traefik + Docker Compose) are documented in [`deployment.md`](deployment.md).

## License

MIT. See [`LICENSE`](LICENSE).
