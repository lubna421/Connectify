# Connectify

A full-stack, real-time video conferencing and collaboration platform built with **React 19**, **Node.js / Express**, **Socket.IO**, **WebRTC**, and **MongoDB**. Connectify supports peer-to-peer video and audio calling, screen sharing, in-call chat, synchronized whiteboard drawing, Google OAuth 2.0 authentication, meeting scheduling with automated email reminders, and an integrated AI assistant for Q&A and meeting summarization.

---

## Problem Statement

Remote teams and students often switch between separate tools for video calls, chat, whiteboarding, meeting scheduling, and post-meeting note-taking. Connectify consolidates real-time peer-to-peer video conferencing, room-scoped chat and whiteboarding, meeting scheduling with email reminders, and AI-assisted transcription/summarization into a single web application.

---

## Key Features

- **Real-Time Video & Audio Calling**: Peer-to-peer WebRTC mesh connections (`RTCPeerConnection`) with a dynamic video grid layout, pre-call lobby preview, and audio/video controls.
- **Screen Sharing**: Share your screen with connected participants during an active call.
- **In-Call Chat & Collaborative Whiteboard**: Room-scoped real-time messaging (with history replay on join) and synchronized canvas drawing via Socket.IO.
- **Authentication & Google OAuth 2.0**: Username/password registration and login (`bcrypt` hashing + token auth) alongside Google Sign-In (`google-auth-library`).
- **Meeting Management & Scheduling**: Instant meeting creation with 6-character codes, public meeting code validation, future meeting scheduling, recent meeting history, and monthly usage statistics.
- **Automated Email Invites & Reminders**: Transactional meeting invites and background `node-cron` reminder emails dispatched 9–11 minutes before scheduled start times via Brevo.
- **AI Assistant & Meeting Summarization**: Rate-limited REST endpoints and in-call wake-word voice/transcription assistant supporting **Google Gemini** (`gemini-2.5-flash`) and **OpenAI** (`gpt-3.5-turbo`).

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 7, React Router 7, Material-UI 7, Tailwind CSS 3, Radix UI, Framer Motion, Axios, Socket.IO Client 4.8 |
| **Backend** | Node.js (ESM), Express 4.19, Socket.IO 4.8, Mongoose 8, `bcrypt`, `express-rate-limit`, `node-cron` |
| **Database** | MongoDB |
| **Real-Time Media & Signaling** | WebRTC (direct P2P media + STUN) & Socket.IO (WebSocket / polling fallback) |
| **AI & External Services** | Google Gemini (`@google/generative-ai`), OpenAI (`openai`), Google OAuth (`google-auth-library`), Brevo (`@getbrevo/brevo`) |

---

## Architecture Overview

Connectify uses a **client-server + P2P mesh** architecture. The React SPA communicates with the Express REST API for authentication, meeting management, and AI requests, while Socket.IO coordinates WebRTC signaling (`join-call`, `user-joined`, `signal`), chat, whiteboard events, and live transcriptions. Video, audio, and screen-share streams travel directly between peers over WebRTC.

```mermaid
flowchart TD
    subgraph Client["Frontend (React 19 + Vite + MUI + Tailwind)"]
        UI["Pages: Landing, Auth, Home, History, VideoMeet"]
        AuthCtx["AuthContext & Axios Client"]
        RTC["WebRTC PeerConnections (P2P Media)"]
        SIO_C["Socket.IO Client"]
    end

    subgraph Server["Backend (Node.js + Express + Socket.IO)"]
        API["REST API (/api/v1/users, /meetings, /ai)"]
        AuthMW["Auth Middleware & Rate Limiter"]
        SIO_S["Socket.IO Signaling & Room Manager"]
        Cron["Reminder Cron Jobs (node-cron)"]
        AISvc["AI Service (Gemini / OpenAI)"]
        EmailSvc["Email Service (Brevo)"]
    end

    subgraph External["Database & External Services"]
        DB[("MongoDB (Mongoose: User, Meeting)")]
        Google["Google OAuth 2.0"]
        LLM["Google Gemini / OpenAI APIs"]
        Brevo["Brevo Email API"]
        STUN["STUN Servers (NAT Traversal)"]
    end

    UI --> AuthCtx
    UI --> RTC
    UI --> SIO_C

    AuthCtx -->|"HTTPS REST"| API
    SIO_C <-->|"WebSocket / Polling"| SIO_S
    RTC <-->|"Direct P2P Audio/Video/Screen"| RTC
    RTC -.->|"ICE Candidates"| STUN

    API --> AuthMW
    AuthMW --> DB
    API --> Google
    API --> AISvc
    AISvc --> LLM

    SIO_S -->|"Deactivate on Empty Room"| API
    SIO_S --> AISvc
    Cron --> DB
    Cron --> EmailSvc
    EmailSvc --> Brevo
```

### WebRTC Signaling & Call Flow

```mermaid
sequenceDiagram
    participant A as Participant A (Browser)
    participant S as Socket.IO Server
    participant B as Participant B (Browser)

    A->>S: emit("join-call", roomUrl)
    S-->>A: emit("user-joined", A.id, [A.id])
    B->>S: emit("join-call", roomUrl)
    S-->>A: emit("user-joined", B.id, [A.id, B.id])
    S-->>B: emit("user-joined", B.id, [A.id, B.id])
    S-->>B: replay previous "chat-message" history

    B->>S: emit("signal", A.id, SDP Offer)
    S-->>A: emit("signal", B.id, SDP Offer)
    A->>S: emit("signal", B.id, SDP Answer)
    S-->>B: emit("signal", A.id, SDP Answer)

    A<<-->>B: Exchange ICE candidates via "signal"
    A<<->>B: Direct WebRTC P2P Media (Video, Audio, Screen Share)
```

For a deeper technical breakdown, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/CODE_QUALITY_REVIEW.md](docs/CODE_QUALITY_REVIEW.md).

---

## Frontend and Backend Structure

```text
Connectify/
├── backend/
│   ├── src/
│   │   ├── app.js                      # Express app, CORS, HTTP server, Socket.IO & cron init
│   │   ├── controllers/
│   │   │   ├── aiController.js         # AI chat & meeting summary handlers
│   │   │   ├── googleAuth.controller.js # Google OAuth verification & user upsert
│   │   │   ├── meeting.controller.js   # Start, validate, schedule, stats & recent meetings
│   │   │   ├── socketManager.js        # Socket.IO rooms, WebRTC signaling, chat & transcripts
│   │   │   └── user.controller.js      # Register, login, user meeting history
│   │   ├── middleware/
│   │   │   └── auth.js                 # Token authentication middleware
│   │   ├── models/
│   │   │   ├── meeting.model.js        # Meeting schema
│   │   │   └── user.model.js           # User schema
│   │   ├── routes/
│   │   │   ├── aiRoutes.js             # /api/v1/ai/*
│   │   │   ├── meetingRoutes.js        # /api/v1/meetings/*
│   │   │   └── usersRoutes.js          # /api/v1/users/*
│   │   └── services/
│   │       ├── aiService.js            # Unified Gemini / OpenAI client with retries
│   │       ├── cronJobs.js             # Scheduled meeting reminder cron job
│   │       └── emailService.js         # Brevo transactional email templates & delivery
│   ├── .env.example
│   ├── render.yaml
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx                     # React Router routes (/, /auth, /home, /history, /:url)
│   │   ├── environment.js              # Backend API URL selection
│   │   ├── contexts/AuthContext.jsx    # Auth state, user & meeting API helpers
│   │   ├── pages/                      # landing.jsx, authentication.jsx, home.jsx, history.jsx, videoMeet.jsx
│   │   ├── components/                 # Lobby, VideoLayout, VideoCard, Whiteboard, AISidebar, ScheduleMeetingModal, ui/*
│   │   └── utils/withAuth.jsx          # Client-side auth route wrapper
│   ├── .env.example
│   ├── vercel.json
│   └── package.json
└── docs/
    ├── ARCHITECTURE.md
    ├── API_DOCUMENTATION.md
    ├── CODE_QUALITY_REVIEW.md
    └── SETUP_AND_INSTALLATION.md
```

---

## Database Models

### `User` (`backend/src/models/user.model.js`)
- `name` (`String`, required)
- `username` (`String`, required, unique)
- `email` (`String`, sparse, unique)
- `password` (`String`, required when `authMethod === 'local'`, hashed with `bcrypt`)
- `token` (`String`, session token issued on login/Google auth)
- `googleId` (`String`, sparse)
- `authMethod` (`'local' | 'google'`, default `'local'`)

### `Meeting` (`backend/src/models/meeting.model.js`)
- `meetingCode` (`String`, required, unique, indexed)
- `hostId` (`ObjectId` ref `User`), `user_id` (`String`, legacy compatibility field)
- `title` (`String`, default `'Untitled Meeting'`)
- `startTime` (`Date`), `endTime` (`Date`), `createdAt` (`Date`), `date` (`Date`)
- `status` (`'scheduled' | 'active' | 'completed'`, default `'active'`)
- `isActive` (`Boolean`, default `true`)
- `participantCount` (`Number`, default `0`)
- `participants` (`[String]`, invitee email addresses)
- `reminderSent` (`Boolean`, default `false`)
- Compound indexes on `{ meetingCode: 1, isActive: 1 }`, `{ hostId: 1, startTime: -1 }`, and `{ hostId: 1, status: 1 }`.

---

## API Overview

| Group | Base Path | Key Endpoints |
| --- | --- | --- |
| **Health** | `/health` | `GET /health` |
| **Users & Auth** | `/api/v1/users` | `POST /register`, `POST /login`, `POST /auth/google`, `GET /get_all_activity` *(auth)*, `POST /add_to_activity` *(auth)* |
| **Meetings** | `/api/v1/meetings` | `POST /start` *(auth)*, `GET /validate/:meetingCode`, `POST /schedule` *(auth)*, `GET /recent` *(auth)*, `GET /stats` *(auth)* |
| **AI Assistant** | `/api/v1/ai` | `POST /chat` *(rate-limited)*, `POST /summarize` *(rate-limited)* |

See [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) for full request/response schemas, authentication headers, and Socket.IO event contracts.

---

## Installation and Setup Instructions

1. **Clone the repository** and install dependencies in both `backend/` and `frontend/`.
2. **Configure environment variables** in `backend/.env` and `frontend/.env` using the provided `.env.example` templates.
3. **Start the backend and frontend servers** for local development.

For step-by-step instructions, see [docs/SETUP_AND_INSTALLATION.md](docs/SETUP_AND_INSTALLATION.md).

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
| --- | --- |
| `PORT` | HTTP/Socket.IO server port (defaults to `8000`) |
| `NODE_ENV` | Runtime environment (`development` or `production`) |
| `MONGODB_URI` | MongoDB connection string (required at startup) |
| `ALLOWED_ORIGINS` | Comma-separated CORS origin allowlist |
| `JWT_SECRET` | Secret key placeholder defined in `.env.example` |
| `AI_PROVIDER` | Active AI backend (`gemini` or `openai`, defaults to `gemini`) |
| `GEMINI_API_KEY` | Google Gemini API key (required if `AI_PROVIDER=gemini`) |
| `OPENAI_API_KEY` | OpenAI API key (required if `AI_PROVIDER=openai`) |
| `GOOGLE_CLIENT_ID` | Google OAuth 2.0 Client ID for ID token verification |
| `BREVO_API_KEY` | Brevo transactional email API key (optional; emails skipped if unset) |
| `SENDER_EMAIL` | Verified sender email address for Brevo |
| `SENDER_NAME` | Sender display name for outgoing meeting emails |
| `FRONTEND_URL` | Frontend base URL used in email join links |

### Frontend (`frontend/.env`)

| Variable | Description |
| --- | --- |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth 2.0 Client ID (matching backend `GOOGLE_CLIENT_ID`) |
| `VITE_API_URL` | Backend API base URL (configured for production builds in `vercel.json`) |
| `VITE_DEV_API_URL` | Backend API base URL for development |

---

## Local Development Commands

> **Note**: Running the application locally requires appropriate `.env` configuration (at minimum `MONGODB_URI` for the backend).

```bash
# Backend (from backend/)
npm install
npm run dev        # Starts Express + Socket.IO server with nodemon on PORT (default 8000)

# Frontend (from frontend/)
npm install
npm run dev        # Starts Vite dev server (default http://localhost:5173)
```

Other scripts defined in `package.json`:
- Backend: `npm start` (`node src/app.js`)
- Frontend: `npm run build` (`vite build`), `npm run lint` (`eslint .`), `npm run preview` (`vite preview`)

---

## Existing Deployment Information

Based on the repository's deployment configuration files:
- **Backend (Render)**: Configured via `backend/render.yaml` as a Node web service (`npm install` / `npm start`, `NODE_ENV=production`, `PORT=10000`). The production API URL referenced in `frontend/src/environment.js` and `frontend/vercel.json` is `https://connectify3.onrender.com`.
- **Frontend (Vercel)**: Configured via `frontend/vercel.json` with SPA rewrites (`/(.*) -> /index.html`). Allowed production origins in `backend/src/app.js` include `https://connectify-frontend-iota.vercel.app` and `https://connectify2-web.vercel.app`.

---

## Screenshots

- **Landing Page (`/`)**: Public entry page (`frontend/src/pages/landing.jsx`) with hero section (`ConnectifyHero.jsx`) and navigation to authentication or meeting join.
- **Authentication (`/auth`)**: Sign-in / Sign-up and Google OAuth interface (`frontend/src/pages/authentication.jsx`).
- **Dashboard (`/home`)**: Instant meeting launcher, join-by-code input, meeting scheduler modal (`ScheduleMeetingModal.jsx`), monthly stats, and recent meetings (`frontend/src/pages/home.jsx`).
- **Video Meeting Room (`/:url`)**: Pre-call lobby (`Lobby.jsx`), multi-peer WebRTC video grid (`VideoLayout.jsx`), in-call chat, synchronized whiteboard (`Whiteboard.jsx`), and AI sidebar (`AISidebar.jsx`).

*(No static screenshot image captures are stored in the repository; add captured UI screenshots under `docs/screenshots/` if desired.)*

---

## Known Limitations

- **Single-Instance In-Memory Room State**: `socketManager.js` stores active `connections`, `messages`, `timeOnline`, and `roomTranscripts` in process memory, which limits horizontal scaling across multiple server instances.
- **WebRTC Mesh Topology**: Direct peer-to-peer mesh connections scale well for small-to-medium calls but increase client bandwidth/CPU usage as participant count grows, and only STUN (no TURN server) is configured.
- **Session Token Lifecycle**: Authentication tokens are random hex strings stored on `User.token` without server-side expiration, and `addToHistory` can hit a duplicate key error on `Meeting.meetingCode` (`unique: true`) if called for an already-created meeting.
- **AI Endpoints**: `/api/v1/ai/chat` and `/api/v1/ai/summarize` are rate-limited per IP (15 req/min) without `authMiddleware`.

See [docs/CODE_QUALITY_REVIEW.md](docs/CODE_QUALITY_REVIEW.md) for a full prioritized breakdown.

---

## Attribution & License

- **License**: This project is licensed under the **ISC License** (as declared in `backend/package.json`).
- **Author / Maintainer**: `Mohammed Lubna Firdous` (repository: `https://github.com/lubna421/Connectify`).
