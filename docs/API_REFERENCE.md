# GroupChat AI API Reference

Base prefix: `/api/v1`

## Authentication

Use bearer token returned by `POST /login/access-token`.

Header format:

```http
Authorization: Bearer <token>
```

## REST Endpoints

### Login and Password

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| POST | `/login/access-token` | No | Exchange email/password for JWT |
| POST | `/login/test-token` | Yes | Validate current token |
| POST | `/password-recovery/{email}` | No | Generic response to avoid user enumeration |
| POST | `/reset-password/` | No | Reset password using token |
| POST | `/password-recovery-html-content/{email}` | Superuser | Debug/helper endpoint for email template preview |

### Users

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| GET | `/users/` | Superuser | List users |
| POST | `/users/` | Superuser | Create user |
| PATCH | `/users/me` | Yes | Update own profile |
| PATCH | `/users/me/password` | Yes | Change own password |
| GET | `/users/me` | Yes | Current user profile |
| GET | `/users/me/byok` | Yes | BYOK status only |
| PUT | `/users/me/byok` | Yes | Save/replace encrypted BYOK key |
| DELETE | `/users/me/byok` | Yes | Delete BYOK key |
| DELETE | `/users/me` | Yes (non-superuser) | Delete own account |
| POST | `/users/signup` | No | Public signup |
| GET | `/users/{user_id}` | Yes | Self or superuser access |
| PATCH | `/users/{user_id}` | Superuser | Update any user |
| DELETE | `/users/{user_id}` | Superuser | Delete user |

### Items

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| GET | `/items/` | Yes | List items (scoped for normal users) |
| GET | `/items/{id}` | Yes | Read single item |
| POST | `/items/` | Yes | Create item |
| PUT | `/items/{id}` | Yes | Update item |
| DELETE | `/items/{id}` | Yes | Delete item |

### Rooms

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| GET | `/rooms/` | Yes | List rooms (membership aware) |
| GET | `/rooms/{id}` | Yes | Room detail (member or superuser) |
| GET | `/rooms/{id}/messages` | Yes | Message history |
| POST | `/rooms/` | Yes | Create room; creator auto-added as owner-member |
| PUT | `/rooms/{id}` | Owner/Superuser | Update room |
| DELETE | `/rooms/{id}` | Owner/Superuser | Delete room |

### Agents

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| GET | `/agents/` | Yes | List agents |
| GET | `/agents/{id}` | Yes | Read agent |
| POST | `/agents/` | Superuser | Create agent |
| PUT | `/agents/{id}` | Superuser | Update agent |
| DELETE | `/agents/{id}` | Superuser | Delete agent |

### Utils

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| GET | `/utils/health-check/` | No | Liveness endpoint |
| POST | `/utils/test-email/` | Superuser | Sends test email |

### Private (Local Environment)

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| POST | `/private/users/` | No (local route) | Local/test bootstrap helper |

## WebSocket Chat Protocol

### Connect

`GET /api/v1/chat/ws/{room_id}?token=<jwt>`

Connection is rejected with policy violation (`1008`) when:

- JWT is invalid.
- Room does not exist.
- User is not a room member (unless superuser).

### Client -> Server payload

```json
{
  "content": "@helper summarize the incident timeline"
}
```

### Server -> Client message payload

```json
{
  "type": "message",
  "id": "uuid",
  "content": "...",
  "role": "user | agent",
  "user_id": "uuid or null",
  "agent_id": "uuid or null",
  "created_at": "ISO-8601 timestamp"
}
```

### Server -> Client error payload

```json
{
  "type": "error",
  "detail": "Message content cannot be empty"
}
```

## Behavior Constraints

- Max message length: `CHAT_MAX_MESSAGE_LENGTH` (default `4000`).
- Max mentions parsed per message: `CHAT_MAX_MENTIONS_PER_MESSAGE` (default `5`).
- Pagination limit for rooms/agents/messages: `ROOMS_MAX_PAGE_SIZE` (default `200`).

## OpenAPI Docs

Interactive docs are available at:

- Swagger: `/docs`
- ReDoc: `/redoc`
