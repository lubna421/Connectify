# Connectify Architecture

This document describes the implemented architecture of **Connectify** based directly on the current `backend/` and `frontend/` source code.

---

## 1. High-Level System Architecture

Connectify is a client-server web application composed of:
- A **React 19 + Vite** single-page application (`frontend/src/`) handling routing, authentication state, meeting dashboards, and browser-side WebRTC peer connections.
- A **Node.js + Express + Socket.IO** backend (`backend/src/`) serving REST APIs, real-time WebRTC signaling, room chat, collaborative whiteboard events, speech-to-text AI wake-word processing, and scheduled email reminders.
- **MongoDB** (via Mongoose) for persisting `User` and `Meeting` documents.

```mermaid
flowchart TD
    subgraph Client["Frontend (React 19 + Vite)"]
        Pages["Pages: Landing (/), Auth (/auth), Home (/home), History (/history), VideoMeet (/:url)"]
        AuthCtx["AuthContext & Axios Client"]
        Components["Components: VideoLayout, Lobby, Whiteboard, AISidebar, ScheduleMeetingModal"]
        RTC["Browser WebRTC (RTCPeerConnection Mesh)"]
        SIO_C["Socket.IO Client"]
    end

    subgraph Server["Backend (Node.js + Express + Socket.IO)"]
        App["app.js (Express HTTP Server, CORS, Health)"]
        Routes["Routes: /api/v1/users, /api/v1/meetings, /api/v1/ai"]
        AuthMW["authMiddleware (Bearer/Query/Body Token Lookup)"]
        RateLimit["express-rate-limit (15 req/min on /api/v1/ai/*)"]
        Controllers["Controllers: user, googleAuth, meeting, ai"]
        SIO_S["socketManager.js (Rooms, Signaling, Chat, Whiteboard, Transcripts)"]
        AISvc["aiService.js (Gemini / OpenAI Factory + Retries)"]
        EmailSvc["emailService.js (Brevo SDK)"]
        Cron["cronJobs.js (node-cron every minute)"]
    end

    subgraph DataAndExternal["Persistence & External Services"]
        DB[("MongoDB (User, Meeting)")]
        GoogleOAuth["Google OAuth 2.0 (google-auth-library)"]
        LLM["Google Gemini / OpenAI APIs"]
        Brevo["Brevo Transactional Email API"]
        STUN["STUN Servers (ICE NAT Traversal)"]
    end

    Pages --> Components
    Pages --> AuthCtx
    Pages --> RTC
    Pages --> SIO_C

    AuthCtx -->|"HTTPS REST"| App
    App --> Routes
    Routes --> AuthMW
    Routes --> RateLimit
    AuthMW --> Controllers
    RateLimit --> Controllers

    Controllers --> DB
    Controllers --> GoogleOAuth
    Controllers --> AISvc
    Controllers --> EmailSvc

    SIO_C <-->|"WebSocket / Polling"| SIO_S
    SIO_S -->|"deactivateMeeting on empty room"| Controllers
    SIO_S --> AISvc

    AISvc --> LLM
    EmailSvc --> Brevo
    Cron --> DB
    Cron --> EmailSvc

    RTC <-->|"Direct P2P Media (Audio, Video, Screen)"| RTC
    RTC -.->|"ICE Discovery"| STUN
```

---

## 2. Real-Time Communication & Signaling Flow

Connectify uses a **peer-to-peer WebRTC mesh** coordinated by `backend/src/controllers/socketManager.js`. Media streams (camera, microphone, screen share) flow directly between browsers, while Socket.IO handles room membership, SDP/ICE signaling, chat history replay, whiteboard drawing events, and live transcription.

```mermaid
sequenceDiagram
    participant A as Participant A (Browser)
    participant S as Socket.IO Server (socketManager.js)
    participant B as Participant B (Browser)

    A->>S: emit("join-call", roomUrl)
    S-->>A: emit("user-joined", A.id, [A.id])
    B->>S: emit("join-call", roomUrl)
    S-->>A: emit("user-joined", B.id, [A.id, B.id])
    S-->>B: emit("user-joined", B.id, [A.id, B.id])
    S-->>B: replay stored "chat-message" history

    B->>S: emit("signal", A.id, SDP Offer)
    S-->>A: emit("signal", B.id, SDP Offer)
    A->>S: emit("signal", B.id, SDP Answer)
    S-->>B: emit("signal", A.id, SDP Answer)

    A<<-->>B: Exchange ICE candidates via "signal"
    A<<->>B: Direct WebRTC P2P Media (Video, Audio, Screen Share)

    Note over A,S: Optional room features via Socket.IO:
    A->>S: emit("draw-line" / "clear-canvas" / "toggle-whiteboard")
    S-->>B: broadcast whiteboard event to room
    A->>S: emit("send-transcription", { roomId, username, text })
    S-->>B: emit("live-transcription", { username, text, timestamp })
```

When all sockets leave a room (`connections[key].length === 0` in `disconnect`), `socketManager.js` calls `deactivateMeeting(key)` to mark the meeting `isActive: false` and `status: 'completed'`, and deletes the in-memory `roomTranscripts[key]` and `connections[key]` entries.

---

## 3. Backend Module Breakdown

### Entry Point (`backend/src/app.js`)
- Configures Express JSON/URL-encoded body parsers (`50mb` limit) and CORS (`allowedOrigins` allowlist + `NODE_ENV === 'development'` bypass).
- Attaches Socket.IO to the HTTP server via `connectToSocket(server)`.
- Exposes `GET /health` and mounts:
  - `/api/v1/users` (`usersRoutes.js`)
  - `/api/v1/ai` (`aiRoutes.js`)
  - `/api/v1/meetings` (`meetingRoutes.js`)
- Connects to MongoDB via `mongoose.connect(process.env.MONGODB_URI)` and starts `startReminderCron()`.

### Authentication & Middleware
- `backend/src/middleware/auth.js` (`authMiddleware`): Extracts `token` from `Authorization: Bearer <token>`, `req.query.token`, or `req.body.token`, looks up `User.findOne({ token })`, and attaches `req.user`.
- `backend/src/controllers/user.controller.js`: Implements `register` (`bcrypt.hash`), `login` (`bcrypt.compare` + `crypto.randomBytes(20).toString("hex")` stored on `user.token`), `getUserHistory`, and `addToHistory`.
- `backend/src/controllers/googleAuth.controller.js`: Verifies Google ID tokens via `OAuth2Client.verifyIdToken`, links or creates a `User` (`authMethod: 'google'`), and issues the same random hex `user.token`.

### Meetings, Scheduling & Notifications
- `backend/src/controllers/meeting.controller.js`:
  - `startMeeting`: Generates a 6-char uppercase hex `meetingCode` and saves an `active` `Meeting` linked to `hostId`.
  - `validateMeeting`: Public lookup for `{ meetingCode, isActive: true }`.
  - `scheduleMeeting`: Saves a `scheduled` `Meeting` (`isActive: false`) and triggers `sendInviteEmail` when `participants` are provided.
  - `getMeetingStats`: Aggregates current-month meeting count, duration hours, and all-time participant count for `hostId`.
  - `getRecentMeetings`: Returns the 5 most recent meetings for `hostId`.
- `backend/src/services/cronJobs.js`: Runs every minute (`* * * * *`) to find `scheduled` meetings starting in 9–11 minutes with `reminderSent: false`, sends `sendReminderEmail`, and sets `reminderSent: true`.
- `backend/src/services/emailService.js`: Uses `@getbrevo/brevo` `TransactionalEmailsApi` to send HTML invite and reminder emails.

### AI Assistant & Transcription
- `backend/src/routes/aiRoutes.js`: Applies `express-rate-limit` (15 requests/minute per IP) to `POST /api/v1/ai/chat` and `POST /api/v1/ai/summarize`.
- `backend/src/services/aiService.js`: Abstracts over `@google/generative-ai` (`gemini-2.5-flash`) and `openai` (`gpt-3.5-turbo`) based on `AI_PROVIDER`, with retry logic (`maxRetries: 3`, exponential backoff) on `429`, `503`, and `500` responses.
- `backend/src/controllers/socketManager.js`: Listens for `send-transcription`, appends lines to in-memory `roomTranscripts[roomId]`, detects wake words (`hey connectify`, `hey assistant`, `ok connectify`, `connectify`), and emits `ai-response` + `chat-message`. Also handles `get-meeting-summary`.

---

## 4. Database Models (`backend/src/models/`)

- **`User` (`user.model.js`)**:
  - Fields: `name` (required), `username` (required, unique), `email` (sparse, unique), `password` (required when `authMethod === 'local'`), `token` (session token string), `googleId` (sparse), `authMethod` (`'local' | 'google'`).
- **`Meeting` (`meeting.model.js`)**:
  - Fields: `meetingCode` (required, unique, indexed), `hostId` (`ObjectId` ref `User`), `user_id` (legacy string username), `title`, `startTime`, `endTime`, `status` (`'scheduled' | 'active' | 'completed'`), `participantCount`, `participants` (array of email strings), `reminderSent`, `createdAt`, `date`, `isActive`.
  - Compound indexes: `{ meetingCode: 1, isActive: 1 }`, `{ hostId: 1, startTime: -1 }`, `{ hostId: 1, status: 1 }`.

---

## 5. Frontend Module Breakdown (`frontend/src/`)

- **Routing (`App.jsx`)**:
  - `/` → `LandingPage` (`pages/landing.jsx`)
  - `/auth` → `AuthenticationPage` (`pages/authentication.jsx` → `components/ui/travel-connect-signin.jsx`)
  - `/home` → `HomePage` (`pages/home.jsx`, wrapped with `withAuth`)
  - `/history` → `History` (`pages/history.jsx`)
  - `/:url` → `VideoMeet` (`pages/videoMeet.jsx`)
- **State & API Client (`contexts/AuthContext.jsx`, `environment.js`)**:
  - `environment.js` selects `https://connectify3.onrender.com` in production (`import.meta.env.PROD`) or `http://localhost:8000` in development.
  - `AuthContext` manages `userData` in React state and `token` in `localStorage`, exposing `handleRegister`, `handleLogin`, `handleGoogleLogin`, `logout`, `getHistoryOfUser`, `addToUserHistory`, `startMeeting`, and `validateMeeting`.
- **In-Meeting Experience (`pages/videoMeet.jsx` + `components/`)**:
  - `Lobby.jsx`: Pre-call camera/mic preview and display name entry.
  - `VideoLayout.jsx` / `VideoCard.jsx`: Grid rendering of local and remote WebRTC streams.
  - `Whiteboard.jsx`: Synchronized canvas drawing via Socket.IO.
  - `AISidebar.jsx`: In-call AI assistant & meeting summary panel.
