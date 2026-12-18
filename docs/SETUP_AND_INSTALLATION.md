# Setup and Installation Guide

This guide explains how to configure and run **Connectify** locally based on the repository's `package.json` scripts and `.env.example` files.

> **Note**: Running the application requires valid external service configuration (at minimum a MongoDB connection string in `backend/.env`). Do not commit `.env` files to version control.

---

## Prerequisites

- **Node.js** v18+ (ES modules are enabled in both `backend/` and `frontend/`)
- **npm**
- **MongoDB** database (local instance or MongoDB Atlas cluster)
- Optional integrations:
  - Google Cloud OAuth 2.0 Client ID (for Google Sign-In)
  - Google Gemini API key or OpenAI API key (for AI assistant & summarization)
  - Brevo API key & verified sender email (for meeting invite and reminder emails)

---

## 1. Backend Setup (`backend/`)

1. Install dependencies:
   ```bash
   cd backend
   npm install
   ```

2. Create `backend/.env` from `backend/.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Configure environment variables in `backend/.env`:
   - `PORT=8000` — Server port (defaults to `8000` in `app.js`).
   - `NODE_ENV=development` — Set to `development` for local CORS flexibility, or `production` in production.
   - `MONGODB_URI=` — Required MongoDB connection string; `app.js` exits on startup if missing.
   - `ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000` — Comma-separated CORS allowlist reference.
   - `JWT_SECRET=` — Placeholder secret defined in `.env.example`.
   - `AI_PROVIDER=gemini` — `'gemini'` or `'openai'` (defaults to `'gemini'`).
   - `GEMINI_API_KEY=` — Required when `AI_PROVIDER=gemini`.
   - `OPENAI_API_KEY=` — Required when `AI_PROVIDER=openai`.
   - `GOOGLE_CLIENT_ID=` — Google OAuth 2.0 Client ID used by `googleAuth.controller.js`.
   - `BREVO_API_KEY=`, `SENDER_EMAIL=`, `SENDER_NAME=`, `FRONTEND_URL=` — Optional email service settings used by `emailService.js`.

4. Start the backend (requires configured `MONGODB_URI`):
   ```bash
   npm run dev      # Development with nodemon (src/app.js)
   # or
   npm start        # Production start (node src/app.js)
   ```

---

## 2. Frontend Setup (`frontend/`)

1. Install dependencies:
   ```bash
   cd frontend
   npm install
   ```

2. Create `frontend/.env` from `frontend/.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Configure environment variables in `frontend/.env`:
   - `VITE_GOOGLE_CLIENT_ID=` — Google OAuth 2.0 Client ID matching the backend.
   - `VITE_DEV_API_URL=http://localhost:8000` — Local backend URL (note: `frontend/src/environment.js` defaults to `http://localhost:8000` when `import.meta.env.PROD` is `false`).
   - `VITE_API_URL=` — Production backend URL (configured in `frontend/vercel.json` as `https://connectify3.onrender.com`).

4. Start the frontend (requires backend running for API/Socket.IO calls):
   ```bash
   npm run dev      # Starts Vite dev server on http://localhost:5173
   ```

---

## 3. Additional Scripts

- **Frontend production build**: `cd frontend && npm run build`
- **Frontend preview**: `cd frontend && npm run preview`
- **Frontend lint**: `cd frontend && npm run lint`
