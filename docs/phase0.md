Nice, let’s lock in Phase 0 properly so you have a **clear product + architecture spec** before writing any code 💪

I’ll give you:

1. A concise **one-pager** (problem, users, solution, features, metrics).
2. A clear **v1 feature scope** (what’s in / out).
3. A **high-level architecture** you can literally paste into your README.

You can copy-paste all of this into a `docs/phase0.md` file in your repo.

---

## 1. Product One-Pager

### 📛 Working Name

**PairPrep** – Real-Time Coding Interview Practice

*(You can rename later, but it helps to have a working name.)*

### 🎯 Elevator Pitch (1–2 sentences)

PairPrep is a real-time collaborative coding platform where developers can practice interview-style coding questions together, share a live code editor, run tests, and track their progress over time. It feels like a lightweight version of a coding interview tool, built for students and junior devs to practice with friends or study groups.

---

### 👥 Target Users

1. **Students / Junior Devs**

   * Preparing for technical interviews (internships, junior roles).
   * Want to practice with friends instead of alone.

2. **Bootcamp / CS Study Groups**

   * Need a simple way to host live problem-solving sessions.
   * Want a shared editor + test feedback.

3. **Mentors / Coaches** (stretch target)

   * People who help others prep and want to host mock interviews.

---

### 🧩 Problems It Solves

* Practicing coding interviews alone is **demotivating** and doesn’t simulate real interviews.
* Most existing platforms are designed for **solo practice** or formal interviews, not casual pair sessions.
* Tools like Google Docs / VSCode Live Share are **not tailored** to algorithm practice (no built-in test suites, no progress tracking).

**In short:** It’s hard for junior devs to practice interviews **together** in a focused, structured way.

---

### ✅ Proposed Solution (V1)

A web app where:

1. Users log in and view a list of coding problems (with description, difficulty, and starter code).
2. One user creates a **session** for a selected problem and shares a link with a friend.
3. Both join a shared **real-time code editor**, see each other’s presence, and work on the solution jointly.
4. They click **Run**, and the platform executes their code against predefined tests, returning pass/fail and output.
5. Sessions and submissions are **stored** so users can review what they did later.

---

### 🧱 Key V1 Features

* **Authentication**: Sign up / login, persistent user sessions.
* **Problem Browser**: List + detail view of coding problems.
* **Session Creation & Join via Link**:

  * Owner creates a session for a given problem.
  * Others join with a unique session URL.
* **Real-Time Collaborative Editor**:

  * Monaco Editor embedded in the browser.
  * Live updates shared via WebSockets (Socket.io).
  * Presence / “who’s in the room”.
* **Code Execution**:

  * Users can run their code.
  * Backend executes code (single language at first, e.g. Node/JS or Python).
  * Returns test results (pass/fail per test + overall status).
* **Basic Session History**:

  * User can see a list of past sessions and final solutions.

---

### 🔜 Stretch / Future Features (V2+)

*Not in v1, but good to mention in docs or interviews:*

* Support multiple languages (JS, Python, Java…).
* “Interview mode” with timer and role selection (interviewer/interviewee).
* Voice or text chat integration.
* Session replay (timeline of edits).
* Advanced analytics (success rate over time, per difficulty, etc.).
* Integrated video (e.g. WebRTC) for full mock interview experience.

---

### 📏 Success Metrics (for your own story + interviews)

You’re not a real startup, but you can still speak like one:

* **Technical metrics**:

  * Real-time latency for editor updates (e.g. under 200ms for typical usage).
  * 100% uptime of basic workflows in your own tests.
* **User/product metrics**:

  * “I simulated usage with X test users / friends and they successfully completed Y sessions.”
  * “Average session length” (e.g. 25–40 minutes).
  * “Number of problems solved across all sessions”.

Even if these are small numbers, mentioning them shows **product thinking**.

---

## 2. V1 Scope – What’s In / Out

### In Scope (You Must Implement for V1)

**Core UX Flow:**

1. User signs up / logs in.
2. User browses list of problems.
3. User selects a problem and clicks “Start collaborative session”.
4. User gets a session link.
5. Another user opens the link, joins the session.
6. Both type in the same editor, see code updates in real time.
7. They press “Run”, see test results.
8. Session + final code solution saved.

**Technical Features:**

* **Auth & Users**

  * Email + password (JWT or session cookies).
  * Basic profile (name, maybe avatar placeholder).

* **Problems Management (read-only in UI)**

  * Stored in DB or as seed data.
  * Fields: `title`, `slug`, `description`, `difficulty`, `starterCode`, `tests` (input/expected pairs or small test harness).

* **Sessions**

  * `Session` entity linking `hostUserId` and `problemId`.
  * Unique join URL (e.g. `/sessions/:sessionId`).
  * Track participants (simple: array of userIds in memory + DB field).

* **Real-Time Collaboration**

  * Shared editor content per session.
  * Broadcast `code_change` to all connected clients.
  * Presence (e.g. list of usernames in the session sidebar).

* **Code Execution**

  * Single supported language at first.
  * Backend endpoint executes code with the tests for that problem.
  * Timeouts and simple safety checks.
  * Returns per-test results.

* **History (Minimal)**

  * List of sessions for the logged-in user.
  * For each: problem, date, status, link to view final code.

### Out of Scope (Explicitly Not in V1)

Keep this in your doc so you don’t get lost:

* No problem creation UI (you can seed problems from the backend or admin script).
* No multi-language support (v1 = 1 language).
* No fancy OT/CRDT algorithm – basic “last edit wins” is ok for now.
* No voice/video chat.
* No complex role system (interviewer vs candidate).
* No advanced RBAC / multi-tenant team management.
* No advanced analytics dashboard (just basic history).

---

## 3. High-Level Architecture

You can drop this into your README as “Architecture Overview”.

### 🧱 Main Components

1. **Frontend (React + TypeScript)**

   * Pages:

     * Landing / Home
     * Login / Register
     * Problems list / Problem detail
     * Session room (editor + problem statement + participants)
     * My sessions (history)
   * Integrations:

     * REST API (auth, problems, sessions, submissions)
     * WebSocket (real-time collaboration events)
   * Libraries:

     * React Router (or Next.js routing)
     * Monaco Editor
     * Socket.io client
     * UI framework (Tailwind, MUI, etc.)

2. **Backend API (Node.js + Express or NestJS)**

   * REST endpoints:

     * `/auth/*` – login, register, profile
     * `/problems` – list & read
     * `/sessions` – create/read
     * `/submissions` – create/read
     * `/execute` – POST code to run
   * Auth:

     * JWT middleware (verify token on protected routes).
   * DB access:

     * Prisma or TypeORM talking to PostgreSQL.

3. **Real-Time Collaboration Service (WebSockets)**

   * Could be in the same backend server to start.
   * Uses Socket.io server.
   * Responsibilities:

     * Managing session rooms (join/leave).
     * Receiving `code_change`, broadcasting to other clients.
     * Tracking presence per session (in memory or Redis).

4. **Code Execution Service**

   * Simple version: part of the backend API, using `child_process` to run code with timeouts.
   * More advanced version: separate module or microservice.
   * Key responsibilities:

     * Receive code + tests.
     * Run them safely (ideally inside Docker).
     * Return structured result: passedTests, failedTests, stdout, stderr, runtime.

5. **Datastores**

   * **PostgreSQL**

     * Tables: `users`, `problems`, `sessions`, `submissions` (maybe `session_participants`).
   * **Redis** (optional in V1, but good to plan for):

     * Real-time state: session presence, temporary code snapshot, pub/sub for multiple WebSocket servers (scaling).

---

### 🗂 Rough Data Model (simplified)

You don’t have to make it perfect now, just a baseline:

* `User`

  * `id` (UUID)
  * `email`
  * `passwordHash`
  * `name`
  * `createdAt`

* `Problem`

  * `id`
  * `slug`
  * `title`
  * `description` (text/markdown)
  * `difficulty` (enum: EASY/MEDIUM/HARD)
  * `starterCode` (text)
  * `tests` (JSON field: array of `{ input, expectedOutput }` or maybe a test script)

* `Session`

  * `id`
  * `hostUserId` (FK → `User`)
  * `problemId` (FK → `Problem`)
  * `status` (ACTIVE/FINISHED)
  * `createdAt`
  * `endedAt` (nullable)

* `Submission`

  * `id`
  * `sessionId` (FK → `Session`)
  * `userId` (FK → `User`)
  * `code` (text)
  * `passedCount`
  * `failedCount`
  * `runtimeMs`
  * `createdAt`

*(You can refine with Prisma later.)*

---

### 🔄 Typical User Flow (Sequence)

**Flow: “Practice a problem with a friend”**

1. User A logs in.
2. User A goes to Problems list → selects a problem.
3. User A clicks “Start Session”:

   * Frontend sends `POST /sessions { problemId }`.
   * Backend creates `Session`, returns `{ sessionId }`.
4. Frontend redirects to `/sessions/:sessionId` and opens WebSocket connection to room `sessionId`.
5. User A shares the URL with User B.
6. User B logs in, opens the link:

   * Frontend fetches session + problem details via REST.
   * Opens WebSocket connection to room `sessionId`.
7. Both see the Monaco editor initialized with `starterCode`.
8. When either types:

   * Frontend emits `code_change` over WebSocket.
   * Server broadcasts to others in the room.
   * Other clients update editor content.
9. When they click “Run”:

   * Frontend sends `POST /execute` with `{ sessionId, code }`.
   * Backend runs code with tests.
   * Backend returns results.
   * Frontend displays pass/fail for each test.
   * Backend also creates a `Submission` row.
10. When they’re done:

    * Session can be marked FINISHED or just considered ended when inactive.

---

