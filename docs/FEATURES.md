# GroupChat AI Feature Catalog

This document lists implemented features and current behavior guarantees.

## 1) Authentication and Account Security

- JWT bearer authentication (`/login/access-token`).
- Password recovery + reset flow with generic recovery response to avoid email enumeration.
- Password hash migration support (bcrypt to argon2 on successful login).
- User self-service:
  - View profile (`/users/me`)
  - Update profile (`/users/me` patch)
  - Change password (`/users/me/password`)
  - Delete own account (non-superuser only)
- Superuser user-management APIs (`/users/*`).

## 2) Room-Based Collaboration

- Room CRUD with ownership checks.
- Room list is permission-aware:
  - Superuser sees all rooms.
  - Regular user sees only joined rooms.
- Room message history endpoint (`/rooms/{id}/messages`) with pagination.
- Automatic owner membership insertion at room creation.

## 3) Real-Time Chat

- WebSocket endpoint: `/api/v1/chat/ws/{room_id}?token=<jwt>`.
- Enforced access control:
  - Invalid token: rejected.
  - Missing room: rejected.
  - Non-member user: rejected.
  - Superuser: bypasses membership requirement.
- Message validation:
  - Payload must be JSON object.
  - `content` must be string.
  - Trimmed message must be non-empty.
  - Max length enforced (`CHAT_MAX_MESSAGE_LENGTH`, default 4000).
- Persisted user and agent messages in `chatmessage` table.
- Broadcasts to all active connections in the room.

## 4) AI Agent Orchestration

- Agents are first-class entities with:
  - `name`
  - `system_prompt`
  - `llm_config` (JSON string)
  - `enabled_tools` (JSON string)
- Mention-based trigger model:
  - `@agentName` in user message invokes matching agent.
- Mention extraction safeguards:
  - Deduped mentions per message.
  - Max mention count (`CHAT_MAX_MENTIONS_PER_MESSAGE`, default 5).
- Agent runs tracked in `agentrun` table (`trigger_event`, router decision payload).
- Agent response generation via LiteLLM, with graceful mock fallback when provider/key unavailable.

## 5) BYOK (Bring Your Own Key)

- Users can manage personal OpenAI API keys:
  - `GET /users/me/byok`
  - `PUT /users/me/byok`
  - `DELETE /users/me/byok`
- Key requirements:
  - Provider currently `openai`
  - Key must start with `sk-`
- Keys are encrypted at rest (`cryptography.Fernet` derived from secret material).
- API only exposes status metadata (`has_api_key`, `provider`, last4, timestamp).

## 6) Memory and Semantic Retrieval

- Memory ingestion on user messages (best effort).
- Embedding generation with fastembed (default `BAAI/bge-small-en-v1.5`).
- Vector storage in pgvector column (`Vector(384)`).
- Semantic search for relevant memories during agent response generation.
- Room-scoped memory retrieval supported.

## 7) Items (Knowledge Objects)

- CRUD for user-owned items (`title`, `description`).
- Permission model:
  - Superusers can view/manage all items.
  - Regular users can only manage own items.

## 8) Admin Experience

- Superuser-only user management UI/API.
- Create/edit/delete users and assign superuser status.
- Guardrail: superuser cannot delete self.

## 9) Frontend UX

- Auth-protected app shell.
- Dashboard + quick links.
- Dedicated pages for Rooms, Agents, Items, Admin, Settings.
- Live chat UI with connection status pills and error feedback.
- BYOK management panel in settings.
- OpenAPI-generated typed client for API calls.

## 10) Quality and Delivery

- Backend Pytest suite with route-level behavior checks.
- Playwright E2E coverage for auth, admin, items, signup/reset flows.
- CI workflows for backend tests, compose smoke checks, Playwright, formatting, and deployment.

## 11) Runtime Configuration Knobs

Key environment-driven constraints:

- `ROOMS_MAX_PAGE_SIZE` (default 200)
- `CHAT_MAX_MESSAGE_LENGTH` (default 4000)
- `CHAT_MAX_MENTIONS_PER_MESSAGE` (default 5)
- `BYOK_ENCRYPTION_KEY` (optional dedicated key material)

## 12) Current Scope Notes

- `RoomAgent` model exists, but room-to-agent assignment is not yet exposed through dedicated API routes.
- Agent model invocation currently defaults to `gpt-3.5-turbo` in chat route implementation.
