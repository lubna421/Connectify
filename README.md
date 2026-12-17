# Connectify

A full-stack, real-time video conferencing and collaboration platform built with **React 19**, **Node.js / Express**, **Socket.IO**, **WebRTC**, and **MongoDB**. Connectify supports peer-to-peer video/audio calling, screen sharing, in-call chat, Google OAuth authentication, meeting scheduling with email reminders, and an integrated AI assistant for Q&A and meeting summarization.

---

## Features

- **Real-Time Video & Audio Calling**: Peer-to-peer WebRTC mesh connections with dynamic grid layout and media controls (mute/unmute, camera toggle).
- **Screen Sharing**: Share your screen seamlessly with connected participants during a call.
- **In-Call Chat & Whiteboard Sync**: Real-time room-scoped messaging and collaboration powered by Socket.IO.
- **Authentication**: Email/password registration & login (`bcrypt` + token auth) and **Google OAuth 2.0** sign-in.
- **Meeting Management & Scheduling**: Start instant meetings, validate meeting codes, schedule future meetings, and track recent meetings & statistics.
- **Automated Email Reminders**: Background cron jobs (`node-cron`) dispatch upcoming meeting reminders via Brevo / Nodemailer.
- **AI Assistant & Summarization**: Rate-limited AI chat and meeting transcript summarization supporting **Google Gemini** or **OpenAI**.

---

## Architecture Diagram

### High-Level System Architecture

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
        EmailSvc["Email Service (Brevo / Nodemailer)"]
    end

    subgraph External["Database & External Services"]
        DB[("MongoDB (Mongoose: User, Meeting)")]
        Google["Google OAuth 2.0"]
        LLM["Google Gemini / OpenAI APIs"]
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

    SIO_S -->|"Deactivate / Transcript"| API
    SIO_S --> AISvc
    Cron --> DB
    Cron --> EmailSvc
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

---

## Project Structure

```text
Connectify/
├── backend/
│   ├── src/
│   │   ├── app.js                     # Express app, CORS, HTTP server, Socket.IO & cron init
│   │   ├── controllers/
│   │   │   ├── aiController.js        # AI chat & meeting summary handlers
│   │   │   ├── googleAuth.controller.js # Google OAuth verification & user upsert
│   │   │   ├── meeting.controller.js  # Start, validate, schedule, stats & recent meetings
│   │   │   ├── socketManager.js       # Socket.IO rooms, WebRTC signaling, chat & transcripts
│   │   │   └── user.controller.js     # Register, login, user meeting history
│   │   ├── middleware/
│   │   │   └── auth.js                # Token authentication middleware
│   │   ├── models/
│   │   │   ├── meeting.model.js       # Meeting schema (code, host, schedule, status)
│   │   │   └── user.model.js          # User schema (credentials, history, Google ID)
│   │   ├── routes/
│   │   │   ├── aiRoutes.js            # /api/v1/ai/* (rate-limited)
│   │   │   ├── meetingRoutes.js       # /api/v1/meetings/*
│   │   │   └── usersRoutes.js         # /api/v1/users/*
│   │   └── services/
│   │       ├── aiService.js           # Unified Gemini / OpenAI client
│   │       ├── cronJobs.js            # Scheduled meeting reminder jobs
│   │       └── emailService.js        # Transactional email delivery
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── src/
    │   ├── App.jsx                    # Route definitions
    │   ├── environment.js             # Backend API base URL resolution
    │   ├── contexts/                  # AuthContext for session state
    │   ├── pages/
    │   │   ├── landing.jsx            # Public landing page (/)
    │   │   ├── authentication.jsx     # Sign in / Sign up & Google OAuth (/auth)
    │   │   ├── home.jsx               # Dashboard, join/create/schedule meetings (/home)
    │   │   ├── history.jsx            # Past meeting history (/history)
    │   │   └── videoMeet.jsx          # WebRTC video room, chat & AI tools (/:url)
    │   ├── components/                # UI & AI prompt components
    │   └── utils/                     # Route protection (withAuth)
    ├── .env.example
    └── package.json
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 7, React Router 7, Material-UI 7, Tailwind CSS 3, Radix UI, Framer Motion, Axios, Socket.IO Client |
| **Backend** | Node.js, Express 4.19, Socket.IO 4.8, Mongoose 8, `bcrypt`, `express-rate-limit`, `node-cron` |
| **Database** | MongoDB |
| **Real-Time** | WebRTC (P2P media), Socket.IO (WebSocket + polling fallback for signaling & chat) |
| **AI & Integrations** | Google Gemini (`@google/generative-ai`), OpenAI (`openai`), Google OAuth (`google-auth-library`), Brevo / Nodemailer |

---

## API Endpoints

### Health
- `GET /health` — Service health check

### Users & Auth (`/api/v1/users`)
- `POST /api/v1/users/register` — Register a new user
- `POST /api/v1/users/login` — Login with username/password
- `POST /api/v1/users/auth/google` — Authenticate via Google OAuth
- `GET /api/v1/users/get_all_activity` *(Protected)* — Fetch user's meeting history
- `POST /api/v1/users/add_to_activity` *(Protected)* — Record a meeting in user history

### Meetings (`/api/v1/meetings`)
- `POST /api/v1/meetings/start` *(Protected)* — Start/create a new meeting
- `GET /api/v1/meetings/validate/:meetingCode` — Validate whether a meeting code is active
- `POST /api/v1/meetings/schedule` *(Protected)* — Schedule a future meeting
- `GET /api/v1/meetings/recent` *(Protected)* — Get recent meetings
- `GET /api/v1/meetings/stats` *(Protected)* — Get meeting statistics

### AI Assistant (`/api/v1/ai`) *(Rate-limited: 15 req/min per IP)*
- `POST /api/v1/ai/chat` — Ask the AI assistant
- `POST /api/v1/ai/summarize` — Generate a summary for a meeting

### Frontend Routes
- `/` — Landing page
- `/auth` — Login / Registration / Google Sign-In
- `/home` — Meeting dashboard
- `/history` — Meeting history
- `/:url` — Active video meeting room

---

## Getting Started

### Prerequisites
- **Node.js** v18+
- **MongoDB** (local instance or MongoDB Atlas)
- Optional: Google OAuth Client ID, Gemini or OpenAI API key, Brevo/SMTP credentials

### 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Configure `backend/.env`:

```env
PORT=8000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
JWT_SECRET=your-super-secret-jwt-key
AI_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key
GOOGLE_CLIENT_ID=your_google_client_id
```

Start the backend:

```bash
npm run dev
```

The backend runs on `http://localhost:8000`.

### 2. Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
```

Configure `frontend/.env`:

```env
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

Start the frontend:

```bash
npm run dev
```

The frontend runs on `http://localhost:5173`.

---

## Production Build & Deployment

- **Backend**: `cd backend && npm start` (includes `render.yaml` for Render deployment)
- **Frontend**: `cd frontend && npm run build` (includes `vercel.json` for Vercel deployment)

---

## License

This project is licensed under the **ISC License**.
