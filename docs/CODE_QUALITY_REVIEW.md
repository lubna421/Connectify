# Connectify Code Quality Review

This review evaluates the current `backend/` and `frontend/` codebases across architecture, maintainability, reliability, and security. All findings are grounded in direct inspection of the source files; no runtime execution or external service calls were performed.

---

## 1. Evaluation Summary by Dimension

| Dimension | Assessment |
| --- | --- |
| **Separation of Concerns** | **Moderate.** Backend separates `routes/`, `controllers/`, `models/`, `middleware/`, and `services/`, though `socketManager.js` mixes Socket.IO transport, room state, wake-word parsing, and AI prompt construction. Frontend mixes API calls, WebRTC peer management, and UI rendering inside large page components (`videoMeet.jsx` at 1,133 lines; `home.jsx` at 467 lines). |
| **Component & Module Organization** | **Needs Cleanup.** Unused/duplicate template files exist alongside active code: `frontend/src/sign-in-side/` and `frontend/src/shared-theme/` contain parallel `.jsx` and `.tsx` copies of every file, and multiple AI UI components (`AIAssistant.jsx`, `AIAssistantPanel.jsx`, `AISidebar.jsx`, `VoiceAssistant.jsx`) coexist. |
| **API Design** | **Inconsistent.** `/api/v1/meetings/*` returns `{ success, ... }` envelopes, while `/api/v1/users/*` returns raw arrays (`getUserHistory`) or `{ message }` / `{ token, user }`. `addToHistory` and `getUserHistory` use legacy `user_id` while `meeting.controller.js` uses `hostId`. |
| **Database Model Design** | **Mixed Legacy & Current Fields.** `Meeting` maintains both `hostId` and `user_id`, and both `startTime`/`createdAt` and `date`. `meetingCode` has `unique: true`, which conflicts with `user.controller.js:addToHistory` attempting to insert a new `Meeting` document for an existing `meetingCode`. |
| **Reusability** | **Low-to-Moderate.** `AuthContext.jsx` repeats token extraction and error handling across methods, and `home.jsx` bypasses `AuthContext` to call `axios.get` directly. `aiController.js` duplicates HTTP status error mapping between `askAI` and `summarizeMeeting`. |
| **Naming Conventions** | **Inconsistent.** Mixed camelCase (`aiController.js`, `aiRoutes.js`, `videoMeet.jsx`) and dot-separated (`user.controller.js`, `meeting.model.js`) filenames; mixed `meetingCode` and `meeting_code` payload keys. |
| **Error-Handling Consistency** | **Inconsistent.** `user.controller.js` interpolates raw error objects into 500 responses (`Something went wrong ${e}`), while `meeting.controller.js` returns `{ success: false, message, error: error.message }`, and `aiController.js` returns `{ success: false, error, code }`. |
| **Code Duplication** | **Moderate-to-High.** Repeated `User.findOne({ username })` lookups in `meeting.controller.js` despite `authMiddleware` already loading `req.user`; duplicate `.jsx`/`.tsx` files in `sign-in-side/` and `shared-theme/`; duplicated CORS `allowedOrigins` lists in `app.js` and `socketManager.js`. |
| **Dependency Management** | **Moderate.** `backend/package.json` includes `nodemailer` and `googleapis` while `emailService.js` uses `@getbrevo/brevo`. `frontend/package.json` includes both Material-UI (`@mui/material`) and Tailwind + Radix UI. |
| **Scalability** | **Single-Instance Bound.** `socketManager.js` stores `connections`, `messages`, `timeOnline`, and `roomTranscripts` in process memory, preventing horizontal scaling without an external store/adapter and risking unbounded memory growth if rooms do not clean up `messages`. |
| **Maintainability** | **Moderate.** `videoMeet.jsx` (1,133 lines) with module-level `let connections = {}` is difficult to test and reason about. Verbose debug `console.log` statements are scattered across production paths. |
| **Security Considerations** | **Several High-Priority Gaps.** Unauthenticated AI endpoints, token acceptance in query strings, missing `withAuth` on `/history`, non-expiring opaque tokens, and raw error details returned to clients. |

---

## 2. Prioritized Findings & Safe Improvement Proposals

### P0 – Critical Issues

1. **Bug in `startMeeting` collision fallback (`backend/src/controllers/meeting.controller.js:48-56`)**
   - **Finding**: If the generated `meetingCode` already exists, `startMeeting` generates `newCode` and immediately returns `201 Created` **without saving** the new `Meeting` document to MongoDB. Subsequent `validateMeeting` calls for `newCode` will fail with `404`.
   - **Safe Fix**: Use a uniqueness loop (matching `scheduleMeeting` lines 306–312) before creating and saving `newMeeting`.

2. **Duplicate key failure in `addToHistory` (`backend/src/controllers/user.controller.js:87-103`)**
   - **Finding**: `Meeting.meetingCode` has `unique: true`, so calling `POST /api/v1/users/add_to_activity` for any meeting already created via `startMeeting` or `scheduleMeeting` fails with MongoDB duplicate key error `E11000`.
   - **Safe Fix**: Either upsert/update the existing meeting or check if a `Meeting` with `meetingCode` exists before inserting, returning `200`/`201` cleanly without breaking callers.

3. **Registration redirects to `/home` without a session token (`frontend/src/contexts/AuthContext.jsx:57-60`)**
   - **Finding**: `handleRegister` navigates to `/home` on `201 Created`, even though `POST /api/v1/users/register` does not issue or return a `token`. `withAuth` on `/home` immediately redirects the user to `/auth` (or leaves them unauthenticated).
   - **Safe Fix**: Either navigate to `/auth` after registration (with a success message) or have the caller switch to the login state; requires confirming expected UX.

---

### P1 – High-Priority Issues

4. **Unauthenticated AI endpoints (`backend/src/routes/aiRoutes.js:17-20`)**
   - **Finding**: `POST /api/v1/ai/chat` and `POST /api/v1/ai/summarize` apply `aiLimiter` but do **not** apply `authMiddleware`, allowing anonymous callers to consume Gemini/OpenAI API quota.
   - **Safe Fix**: Confirm whether in-call guests (who may not be logged in) use `/api/v1/ai/*`. If only authenticated users should call them, add `authMiddleware`; otherwise tighten per-IP/payload-size limits (`transcript` length validation).

5. **Token accepted via URL query parameter (`backend/src/middleware/auth.js:5-7`)**
   - **Finding**: `authMiddleware` reads `req.query.token`, which can leak session tokens in server access logs, browser history, and `Referer` headers.
   - **Safe Fix**: Remove `req.query.token` after verifying no frontend code passes tokens in query strings (all inspected frontend calls use `Authorization: Bearer <token>`).

6. **`/history` route lacks `withAuth` guard (`frontend/src/App.jsx:18`, `frontend/src/pages/history.jsx`)**
   - **Finding**: `/home` is wrapped with `withAuth`, but `/history` is not. Unauthenticated visitors to `/history` briefly render the page and hit an error state from `getHistoryOfUser`.
   - **Safe Fix**: Wrap `History` with `withAuth` (or a shared `ProtectedRoute` wrapper).

7. **Redundant DB queries & `req.user` shape inconsistency (`backend/src/controllers/meeting.controller.js`)**
   - **Finding**: `authMiddleware` already fetches and attaches the full `User` document to `req.user`, yet `startMeeting`, `getMeetingStats`, `scheduleMeeting`, and `getRecentMeetings` each execute another `User.findOne({ username })`.
   - **Safe Fix**: Use `req.user` directly when `req.user._id` is present, falling back to `User.findOne` only if needed.

8. **Sensitive/raw error details leaked in 500 responses (`backend/src/controllers/user.controller.js:43,71,83,101`)**
   - **Finding**: Catch blocks return `` `Something went wrong ${e}` `` to clients.
   - **Safe Fix**: Log the full error server-side and return a generic error message to the client.

---

### P2 – Medium-Priority Improvements

9. **Centralize Axios client & auth headers on the frontend (`frontend/src/contexts/AuthContext.jsx`, `frontend/src/pages/home.jsx`)**
   - **Finding**: `AuthContext` configures an `axios.create` instance for `/api/v1/users` but uses raw `axios` for `/api/v1/meetings/*`, and `home.jsx` also calls raw `axios.get` for `/stats` and `/recent`.
   - **Safe Fix**: Create a shared `apiClient` (`axios.create({ baseURL: server })`) with a request interceptor that attaches `Authorization: Bearer <token>` when present.

10. **Read `VITE_API_URL` in `frontend/src/environment.js`**
    - **Finding**: `environment.js` hardcodes `"https://connectify3.onrender.com"` when `import.meta.env.PROD` is true, ignoring `VITE_API_URL` documented in `README.md`.
    - **Safe Fix**: Use `import.meta.env.VITE_API_URL || "https://connectify3.onrender.com"` in production and `import.meta.env.VITE_DEV_API_URL || "http://localhost:8000"` in development.

11. **Deduplicate CORS `allowedOrigins` and AI error mapping (`backend/src/app.js`, `socketManager.js`, `aiController.js`)**
    - **Finding**: `allowedOrigins` is defined separately in `app.js` and `socketManager.js` (with slightly different URLs). `aiController.js` repeats the `429`/`503`/`400`/`500` error mapping in both `askAI` and `summarizeMeeting`.
    - **Safe Fix**: Extract `allowedOrigins` (or `corsOptions`) into a shared config module and extract `handleAIError(res, error)` in `aiController.js`.

12. **Clean up memory leaks in `socketManager.js` (`backend/src/controllers/socketManager.js:8,330-336`)**
    - **Finding**: When a room becomes empty, `roomTranscripts[key]` and `connections[key]` are deleted, but `messages[key]` is never deleted. Over time, chat history for ended meetings accumulates in memory.
    - **Safe Fix**: Delete `messages[key]` alongside `roomTranscripts[key]` and `connections[key]` when `connections[key].length === 0`.

13. **Decompose `videoMeet.jsx` (1,133 lines)**
    - **Finding**: `videoMeet.jsx` manages Socket.IO lifecycle, WebRTC `RTCPeerConnection` map (at module scope `let connections = {}`), media devices, chat UI, and remote video rendering in one file.
    - **Safe Fix**: Extract `RemoteVideo` into `components/RemoteVideo.jsx` and move WebRTC/Socket signaling into custom hooks (`useWebRTC`, `useRoomSocket`) without changing UI behavior.

---

### P3 – Optional Improvements

14. **Remove unused/duplicate template files (`frontend/src/sign-in-side/`, `frontend/src/shared-theme/`)**
    - **Finding**: Both directories contain parallel `.jsx` and `.tsx` files from an unused MUI template, while `authentication.jsx` renders `TravelConnectSignIn`.
    - **Safe Fix**: Verify zero imports reference `sign-in-side/` or `shared-theme/` and remove them to reduce bundle/repo clutter.

15. **Prune unused backend dependencies (`backend/package.json`)**
    - **Finding**: `nodemailer` and `googleapis` are listed in `dependencies` while email delivery uses `@getbrevo/brevo` and Google auth uses `google-auth-library`.
    - **Safe Fix**: Confirm no scripts or future handlers import them before removing.

16. **Add input validation & security headers (`backend/`)**
    - **Finding**: `register` does not validate non-empty `name`/`username`/`password`; `helmet` is not configured for standard HTTP security headers.
    - **Safe Fix**: Add explicit field validation in `user.controller.js` and `helmet()` middleware in `app.js`.
