# Project Architecture

> This document grows with our project. Right now it shows the high-level blueprint we are working toward. We will fill in real folder trees, schemas, endpoints, and diagrams as we build each layer.

## 1. System Overview (The Big Picture)

Our To-Do application has **three main parts** that work together:

```text
+-------------------+         HTTP / JSON (REST API)         +--------------------+         SQL Queries          +------------------+
|     Frontend      |  <---------------------------------->  |      Backend       |  <------------------------>  |     Database     |
|  React + Vite +   |     Requests (GET, POST, etc.) &       | Node.js + Express  |     Reads & Writes rows      |   Local MySQL    |
|   Tailwind CSS    |     JSON Responses (200, 201, 401...)  |   (API + Auth)     |     via `mysql2` package     | (users & tasks)  |
+-------------------+                                        +--------------------+                              +------------------+
  Runs in Browser                                              Runs on Your PC                                     Runs on Your PC
```

- **Frontend (Browser):** What the user sees and clicks. Built with React + Tailwind CSS. It never talks directly to MySQL for security reasons.
- **Backend (Server):** The "middleman" and security guard. Built with Node.js + Express. It checks who the user is, validates data, talks to MySQL, and sends clean JSON back to React.
- **Database (MySQL):** Permanent storage on your computer's hard drive so users and tasks survive page refreshes and server restarts.

---

## 2. Planned Folder Structure
*(Will be updated as we create `frontend/` in Phase 1 and `backend/` in Phase 4.)*

```text
my_todo_project/
├── LEARNING_TRACKER.md
├── PROJECT_ARCHITECTURE.md
├── LEARNING_NOTES.md
├── API_DOCUMENTATION.md
└── TODOAPP/               (Runnable app root + .git)
    ├── frontend/          (Created in Phase 1)
    └── backend/           (Created in Phase 4)
```

## 3. Frontend Architecture
- **Stack:** React 19 + Vite 8 + Tailwind CSS v4 + React Router DOM 7
- **Structure (`TODOAPP/frontend/src/`):**
  - `context/AuthContext.jsx` — Global auth state (`user`, `logout`) via `useContext` + custom hook `useAuth()`
  - `components/Navbar.jsx`, `components/TaskItem.jsx` — Reusable UI components with props
  - `pages/DashboardPage.jsx`, `LoginPage.jsx`, `RegisterPage.jsx` — Routed screens

## 4. Backend Architecture
- **Stack:** Node.js + Express 5 + `cors` + `dotenv`
- **Structure (`TODOAPP/backend/`):**
  - `server.js` — Entry point, middleware (`cors`, `express.json`, `requestLogger`), mounts `/api/tasks`
  - `middleware/requestLogger.js` — Logs incoming HTTP requests
  - `routes/taskRoutes.js` — Express Router mapping REST URLs to controller handlers
  - `controllers/taskController.js` — CRUD business logic & validation (in-memory in Phase 4; MySQL in Phase 5)
  - `config/db.js` — *(Added in Phase 5 Step 2: `mysql2` connection pool)*

## 5. Database Structure (MySQL)
- **Database:** `todo_app` (Local MySQL 8.0)
- **`users` table:** `id` (PK, `AUTO_INCREMENT`), `name`, `email` (`UNIQUE`), `password` (hashed in Phase 7), `created_at`
- **`tasks` table:** `id` (PK, `AUTO_INCREMENT`), `user_id` (FK → `users.id ON DELETE CASCADE`), `title`, `description`, `status` (`ENUM('pending','completed')`), `created_at`, `updated_at`

## 6. Frontend-to-Backend Communication
```text
React Event (onSubmit / useEffect)
   -> src/services/api.js (fetch + JSON + headers)
   -> HTTP Request (http://localhost:5000/api/tasks)
   -> Express Middleware (cors -> express.json -> requestLogger)
   -> Express Router (routes/taskRoutes.js)
   -> Controller (controllers/taskController.js)
   -> MySQL Pool (config/db.js -> pool.execute SQL)
   -> MySQL rows/result -> res.status(...).json(...)
   -> React state (setTasks / setLoading / setError) -> UI Re-render
```

## 7. Authentication Flow
1. **Register (`POST /api/auth/register`):** Backend validates input, checks duplicate email (`409`), hashes password with `bcrypt.hash(password, 10)`, inserts user into MySQL `users`, and signs a JWT (`7d`).
2. **Login (`POST /api/auth/login`):** Backend looks up user by email, verifies password with `bcrypt.compare(password, user.password)`, and returns a signed JWT + safe user info (never the password hash!).
3. **Protected Requests:** Frontend attaches `Authorization: Bearer <token>` header; `authMiddleware` runs `jwt.verify(token, process.env.JWT_SECRET)` and sets `req.user = { id, name, email }`.
4. **User Isolation:** Every `/api/tasks` SQL query filters by `user_id = req.user.id`, guaranteeing users can only read, edit, or delete their own tasks.
5. **Token Storage Trade-off:** `localStorage` is used here for beginner simplicity across local ports (`5173`/`5000`), noting that production apps often prefer `HttpOnly` cookies to protect tokens from XSS scripts.
