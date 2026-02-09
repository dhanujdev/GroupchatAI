# GroupChat AI Architecture

## System Overview

```mermaid
flowchart TD
    FE["Frontend (React + TanStack)"]
    API["FastAPI REST API"]
    WS["FastAPI WebSocket Chat"]
    DB["PostgreSQL + pgvector"]
    EMB["fastembed Embedding Service"]
    LLM["LiteLLM -> Provider (OpenAI/BYOK)"]

    FE -->|HTTP /api/v1| API
    FE -->|WS /api/v1/chat/ws/{room_id}| WS
    API --> DB
    WS --> DB
    WS --> EMB
    EMB --> DB
    WS --> LLM
```

## Backend Modules

- `backend/app/main.py`: FastAPI app wiring and middleware.
- `backend/app/api/main.py`: router composition.
- `backend/app/api/routes/`: route handlers (`users`, `rooms`, `chat`, `agents`, etc.).
- `backend/app/services/byok.py`: encryption/decryption for user API keys.
- `backend/app/services/memory.py`: memory ingestion + vector similarity queries.
- `backend/app/services/embedding.py`: embedding model bootstrap and inference.
- `backend/app/models.py`: SQLModel entities and API schemas.

## Frontend Modules

- `frontend/src/routes/`: route pages and layout shell.
- `frontend/src/components/`: feature and shared UI components.
- `frontend/src/client/`: generated OpenAPI client.
- `frontend/src/hooks/`: auth, UX, utility hooks.

## Data Model (Core Entities)

```mermaid
erDiagram
    USER ||--o{ ITEM : owns
    USER ||--o{ ROOMMEMBER : joins
    ROOM ||--o{ ROOMMEMBER : has
    ROOM ||--o{ CHATMESSAGE : contains
    AGENT ||--o{ CHATMESSAGE : responds
    USER ||--o{ CHATMESSAGE : sends
    AGENT ||--o{ AGENTRUN : executes
    ROOM ||--o{ AGENTRUN : triggers
    ROOM ||--o{ MEMORY : accumulates
    USER ||--o{ MEMORY : contributes
```

Main persistence tables:

- `user`
- `item`
- `room`
- `roommember`
- `agent`
- `chatmessage`
- `agentrun`
- `memory`
- `roomagent` (scaffolded relation model)

## Chat and Agent Flow

```mermaid
sequenceDiagram
    participant U as User Client
    participant WS as Chat WebSocket
    participant DB as Database
    participant MEM as Memory Service
    participant LLM as LiteLLM

    U->>WS: Connect with JWT token
    WS->>DB: Validate user + room membership
    U->>WS: Send {"content":"@helper summarize this"}
    WS->>DB: Persist user ChatMessage
    WS->>MEM: add_memory(user message)
    WS->>DB: Lookup mentioned agent
    WS->>MEM: search_memories(query)
    WS->>LLM: completion(system + context + user prompt)
    LLM-->>WS: agent response
    WS->>DB: Persist agent ChatMessage + AgentRun
    WS-->>U: Broadcast user message + agent message
```

## Security Model

- REST routes use OAuth2 bearer token dependency.
- WebSocket auth validates JWT manually and enforces room access policy.
- BYOK secrets are encrypted at rest and never returned from API.
- Superuser gates protect privileged operations (agent creation, user administration).

## Runtime Dependencies

- `db`: PostgreSQL with pgvector extension via container image.
- `backend`: FastAPI service.
- `frontend`: static frontend served via container.
- `mailcatcher`: local-only SMTP capture.
- `proxy`/Traefik: local routing and optional production ingress.

## Extension Guidelines

### Add a new AI provider

1. Extend BYOK provider validation in `backend/app/services/byok.py`.
2. Add provider-specific settings and request construction in chat route/service layer.
3. Update `UserBYOKUpdate` schema in `backend/app/models.py`.
4. Add tests for provider validation and runtime behavior.

### Improve memory quality

1. Adjust embedding model in `backend/app/services/embedding.py`.
2. Tune retrieval strategy in `backend/app/services/memory.py`.
3. Keep vector dimension aligned with model output.

### Add room member management API

1. Add endpoints under `backend/app/api/routes/rooms.py` (or new route module).
2. Reuse `RoomMember` model and permission checks.
3. Add tests for invite/remove/list membership flows.
