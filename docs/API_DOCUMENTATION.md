# Connectify API Documentation

This document details the REST API endpoints and Socket.IO real-time events implemented in `backend/src/`.

---

## Authentication

Protected endpoints use `authMiddleware` (`backend/src/middleware/auth.js`), which looks up `User` by `token` extracted from:
1. `Authorization: Bearer <token>` header
2. `req.query.token`
3. `req.body.token`

Unauthorized requests return `401 Unauthorized` (`{ "message": "Authentication token required" }` or `{ "message": "Invalid or expired token" }`).

---

## 1. Health Check

### `GET /health`
- **Access**: Public
- **Response (`200 OK`)**:
  ```json
  {
    "message": "Backend is running 🚀",
    "timestamp": "2026-12-18T00:00:00.000Z",
    "status": "healthy"
  }
  ```

---

## 2. Users & Authentication (`/api/v1/users`)

Defined in `backend/src/routes/usersRoutes.js`.

### `POST /api/v1/users/register`
- **Access**: Public
- **Body**: `{ "name": "string", "username": "string", "password": "string" }`
- **Responses**:
  - `201 Created`: `{ "message": "User Registered" }`
  - `409 Conflict`: `{ "message": "User already exists" }`
  - `500 Internal Server Error`

### `POST /api/v1/users/login`
- **Access**: Public
- **Body**: `{ "username": "string", "password": "string" }`
- **Responses**:
  - `200 OK`:
    ```json
    {
      "token": "<40-char hex token>",
      "user": { "name": "string", "username": "string" }
    }
    ```
  - `400 Bad Request`: `{ "message": "Please Provide username and password" }`
  - `401 Unauthorized`: `{ "message": "Invalid Username or password" }`
  - `404 Not Found`: `{ "message": "User Not Found" }`

### `POST /api/v1/users/auth/google`
- **Access**: Public
- **Body**: `{ "credential": "<Google ID token>" }`
- **Behavior**: Verifies the Google ID token via `OAuth2Client.verifyIdToken`, links or creates a `User` (`authMethod: "google"`), and issues a session `token`.
- **Responses**:
  - `200 OK`: `{ "token": "...", "user": { "name", "username", "email", "authMethod", "hasPassword" } }`
  - `400 Bad Request`: Missing credential or missing email in Google payload
  - `401 Unauthorized`: Expired or invalid Google token

### `GET /api/v1/users/get_all_activity`
- **Access**: Protected (`authMiddleware`)
- **Behavior**: Returns `Meeting` documents matching `{ user_id: req.user.username }`.
- **Response (`200 OK`)**: Array of `Meeting` documents.

### `POST /api/v1/users/add_to_activity`
- **Access**: Protected (`authMiddleware`)
- **Body**: `{ "meeting_code": "string" }`
- **Response (`201 Created`)**: `{ "message": "Added code to history" }`

---

## 3. Meetings (`/api/v1/meetings`)

Defined in `backend/src/routes/meetingRoutes.js`.

### `POST /api/v1/meetings/start`
- **Access**: Protected (`authMiddleware`)
- **Behavior**: Generates a 6-character uppercase hex `meetingCode` and creates an active `Meeting` document with `hostId: user._id`.
- **Response (`201 Created`)**:
  ```json
  {
    "success": true,
    "message": "Meeting created successfully",
    "meetingCode": "A1B2C3"
  }
  ```

### `GET /api/v1/meetings/validate/:meetingCode`
- **Access**: Public
- **Behavior**: Checks for a `Meeting` matching `{ meetingCode: meetingCode.toUpperCase(), isActive: true }`.
- **Responses**:
  - `200 OK`: `{ "success": true, "message": "Meeting is valid and active", "meetingCode": "A1B2C3" }`
  - `404 Not Found`: `{ "success": false, "message": "Invalid or expired meeting code" }`

### `POST /api/v1/meetings/schedule`
- **Access**: Protected (`authMiddleware`)
- **Body**: `{ "title": "string", "startTime": "ISO-8601 date string", "participants": ["email@example.com"] }`
- **Validation**: `startTime` is required and must be in the future.
- **Behavior**: Creates a `scheduled` `Meeting` (`isActive: false`, `reminderSent: false`) and calls `sendInviteEmail` if `participants` is non-empty.
- **Response (`201 Created`)**: `{ "success": true, "message": "Meeting scheduled successfully", "meeting": { ... } }`

### `GET /api/v1/meetings/recent`
- **Access**: Protected (`authMiddleware`)
- **Behavior**: Returns the 5 most recent meetings hosted by the user, sorted by `startTime` descending, with computed `duration`.
- **Response (`200 OK`)**: `{ "success": true, "meetings": [ { "meetingCode", "title", "date", "duration", "status", "participantCount" } ] }`

### `GET /api/v1/meetings/stats`
- **Access**: Protected (`authMiddleware`)
- **Behavior**: Aggregates current-month `totalMeetings` and `totalHours`, plus all-time `totalParticipants` for the host.
- **Response (`200 OK`)**: `{ "success": true, "stats": { "totalMeetings": 0, "totalParticipants": 0, "totalHours": 0 } }`

---

## 4. AI Assistant (`/api/v1/ai`)

Defined in `backend/src/routes/aiRoutes.js`. Both endpoints apply `express-rate-limit` (**15 requests per minute per IP**).

### `POST /api/v1/ai/chat`
- **Access**: Public (rate-limited)
- **Body**: `{ "message": "string", "context": [{ "sender": "user" | "assistant", "text": "string" }] }`
- **Responses**:
  - `200 OK`: `{ "success": true, "response": "string", "provider": "gemini|openai", "model": "string" }`
  - `400 Bad Request` / `429 Too Many Requests` / `503 Service Unavailable`

### `POST /api/v1/ai/summarize`
- **Access**: Public (rate-limited)
- **Body**: `{ "transcript": "string" }`
- **Responses**:
  - `200 OK`: `{ "success": true, "summary": "string", "actionItems": "string", "provider": "string", "model": "string" }`
  - `400 Bad Request` / `429 Too Many Requests` / `503 Service Unavailable`

---

## 5. Socket.IO Real-Time Events

Implemented in `backend/src/controllers/socketManager.js` (transports: `["websocket", "polling"]`).

### Client → Server
| Event | Payload | Description |
| --- | --- | --- |
| `join-call` | `(path)` | Joins room `path`, notifies peers with `user-joined`, and replays stored `chat-message` history. |
| `signal` | `(toId, message)` | Forwards WebRTC SDP offer/answer or ICE candidate to socket `toId`. |
| `chat-message` | `(data, sender)` | Stores and broadcasts a chat message to all sockets in the sender's room. |
| `draw-line` | `({ roomId, prevPoint, currentPoint, color, width })` | Broadcasts whiteboard stroke to other participants in `roomId`. |
| `clear-canvas` | `({ roomId })` | Broadcasts whiteboard clear event to other participants in `roomId`. |
| `toggle-whiteboard` | `({ roomId, isOpen })` | Syncs whiteboard open/closed state to other participants in `roomId`. |
| `send-transcription` | `({ roomId, username, text })` | Appends transcript line, emits `live-transcription`, and triggers AI response if a wake word (`hey connectify`, `hey assistant`, `ok connectify`, `connectify`) is detected. |
| `get-meeting-summary` | `({ roomId })` | Summarizes `roomTranscripts[roomId]` and emits `ai-response` to the requesting socket. |

### Server → Client
| Event | Payload | Description |
| --- | --- | --- |
| `user-joined` | `(socketId, roomSocketIds)` | Sent to all sockets in the room when a peer joins. |
| `user-left` | `(socketId)` | Sent to remaining peers when a socket disconnects; empty rooms trigger `deactivateMeeting`. |
| `signal` | `(fromId, message)` | Relayed WebRTC signaling payload. |
| `chat-message` | `(data, sender, senderSocketId)` | Chat or AI message broadcast. |
| `live-transcription` | `({ username, text, timestamp })` | Live caption broadcast to other room participants. |
| `ai-response` | `({ sender, data, isAi, isError?, timestamp })` | AI assistant reply or meeting summary. |
