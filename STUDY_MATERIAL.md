# Full-Stack Study Material & Command Reference

> **Purpose:** A quick-reference handbook stored outside the `TODOAPP/` codebase. It focuses on **commands**, **where to run them**, **why & how tools are used**, **folder/file roles**, and **tiny syntax patterns**—never full app code dumps. Updated after each phase.

---

## 1. Terminal & Windows PowerShell Essentials

| Command | Where to Run | What It Does & Why Used |
|---|---|---|
| `pwd` | Any folder | Prints the **current working directory** (where you are right now). |
| `cd <folder>` | Parent folder | **Change Directory** — moves into a subfolder (e.g., `cd frontend`). |
| `cd ..` | Any subfolder | Moves **one folder up** to the parent folder. |
| `mkdir <name>` | Parent folder | Creates a new folder (e.g., `mkdir src\components`). |
| `Get-Service *mysql*` | Anywhere (PowerShell) | Checks whether background Windows services matching `mysql` (like `MySQL80`) are `Running` or `Stopped`. |
| `Ctrl + C` | Running terminal process | Stops a running dev server or backend server cleanly. |
| `Ctrl + ~` | VS Code | Toggles VS Code's built-in terminal open/closed. |

---

## 2. Environment Verification Commands (Phase 0)

| Command | What It Checks | Important Gotcha |
|---|---|---|
| `node -v` | Node.js runtime version | Needed to run Vite (frontend tooling) and Express (backend server). |
| `npm -v` | Node Package Manager version | Installs third-party libraries from `package.json`. |
| `mysql --version` | MySQL CLI & server version | **Gotcha:** Do **not** use `mysql -v`! In MySQL, `-v` means *verbose* and tries to log in, causing `ERROR 1045`. Always use `--version` (or `-V`). |
| `git --version` | Git version control | Used for tracking snapshots of code. |

---

## 3. Git Basics Used So Far

| Command | Where to Run | Why & How Used |
|---|---|---|
| `git init` | `TODOAPP/` (app root) | Initializes version control by creating a hidden `.git/` folder. Run once at the root of the code you want tracked. |
| `git status` | Inside a Git repo | Shows which files are new (untracked), modified, or staged for saving. |

---

## 4. Project Folder Architecture (`my_todo_project/` vs `TODOAPP/`)

```text
my_todo_project/                 <-- Learning workspace & study docs (outside app)
├── STUDY_MATERIAL.md            <-- This command & concept reference
├── LEARNING_TRACKER.md          <-- Progress checklist, commands, and errors solved
├── LEARNING_NOTES.md            <-- Plain-English concept explanations
├── PROJECT_ARCHITECTURE.md      <-- System design & diagrams
├── API_DOCUMENTATION.md         <-- Backend endpoints (starting Phase 4)
└── TODOAPP/                     <-- Runnable code root (+ .git repository)
    ├── frontend/                <-- React + Vite + Tailwind CSS app (Browser UI)
    └── backend/                 <-- Node.js + Express + MySQL API (Phase 4+)
```

---

## 5. React + Vite Commands & File Map (Phase 1)

### Commands
| Command | Where to Run | What It Does |
|---|---|---|
| `npm create vite@latest frontend -- --template react --no-immediate --no-interactive` | `TODOAPP/` | Generates a fresh React (JavaScript) + Vite starter inside `TODOAPP/frontend/`. The `--` forwards flags from `npm` to `create-vite`. |
| `npm install` | `TODOAPP/frontend/` | Reads `package.json` and downloads all listed packages into `node_modules/`. Always run after cloning or creating a project. |
| `npm run dev` | `TODOAPP/frontend/` | Starts Vite's local development server (default `http://localhost:5173/`) with instant live updates (**HMR**). |
| `npm run build` | `TODOAPP/frontend/` | Compiles and minifies React + CSS into static files inside `dist/` for production hosting. |

### Key Files Inside `TODOAPP/frontend/`
- **`package.json`**: Lists project name, scripts (`dev`, `build`, `lint`), and dependencies (`react`, `tailwindcss`, etc.).
- **`node_modules/`**: Downloaded third-party libraries (never edit manually; always excluded from Git).
- **`index.html`**: The single HTML page loaded by the browser; contains `<div id="root"></div>`.
- **`src/main.jsx`**: Entry script that grabs `#root` from `index.html` and mounts `<App />`.
- **`src/App.jsx`**: Root React component where the application UI begins.
- **`src/components/`**: Folder for reusable UI pieces (e.g., `Navbar.jsx`, `TaskItem.jsx`).
- **`vite.config.js`**: Build configuration where Vite plugins (`react()`, `tailwindcss()`) are registered.

### Tiny React Syntax Patterns
- **State (`useState`):**
  ```jsx
  const [tasks, setTasks] = useState([])
  // Always create a NEW array when updating (never tasks.push):
  setTasks([...tasks, newTask])
  ```
- **Props (Parent → Child):**
  ```jsx
  // Parent passes prop:
  <TaskItem key={task.id} task={task} />
  // Child receives prop (destructured):
  function TaskItem({ task }) { return <li>{task.title}</li> }
  ```
- **Form Submit Without Page Reload:**
  ```jsx
  function handleSubmit(e) { e.preventDefault() }
  ```

---

## 6. Tailwind CSS v4 Setup & Core Utility Classes (Phase 2)

### Installation & Setup (Current Vite Method)
| Step | Where | Command / Line |
|---|---|---|
| 1. Install packages | `TODOAPP/frontend/` | `npm install tailwindcss @tailwindcss/vite` |
| 2. Register plugin | `vite.config.js` | Add `import tailwindcss from '@tailwindcss/vite'` and `tailwindcss()` inside `plugins: [...]` |
| 3. Load Tailwind CSS | `src/index.css` | `@import "tailwindcss";` *(replaces old v3 `@tailwind` directives; no `tailwind.config.js` needed)* |

### Core Utility Classes Cheat Sheet
| Category | Common Classes | Meaning |
|---|---|---|
| **Flexbox** | `flex`, `items-center`, `justify-between`, `flex-1`, `gap-3` | Row layout, vertical centering, push left/right apart, fill remaining space, spacing between items |
| **CSS Grid** | `grid`, `grid-cols-1`, `sm:grid-cols-3`, `gap-4` | 1 column on small phones, 3 columns from `640px` (`sm:`) upward |
| **Spacing** | `p-4`, `px-4`, `py-2`, `m-auto`, `mb-6`, `mt-4` | Padding (`p`), horizontal/vertical padding (`px`/`py`), Margin (`m`), bottom/top margin (`mb`/`mt`) (`1` unit = `4px`, so `p-4` = `16px`) |
| **Sizing & Layout** | `min-h-screen`, `max-w-3xl`, `mx-auto`, `w-full` | Full viewport height, cap width (`768px`), center horizontally |
| **Colors** | `bg-slate-50`, `bg-white`, `bg-blue-600`, `text-slate-800`, `text-white` | Background (`bg-*`) and text (`text-*`) colors with shade scale `50` (lightest) to `950` (darkest) |
| **Borders & Shadows** | `border`, `border-slate-200`, `rounded-lg`, `rounded-xl`, `shadow-sm` | Thin border, border color, rounded corners, subtle shadow |
| **Interactive States** | `hover:bg-blue-700`, `focus:outline-none`, `focus:ring-2`, `focus:ring-blue-500`, `transition` | Color change on mouse hover, clean highlight ring when typing/tabbing, smooth animation |

---

## 7. React CRUD & Hooks Reference (Phase 3)

### Immutable Array Patterns (Used with `useState`)
| Operation | Array Method | Small Pattern |
|---|---|---|
| **Add** | Spread `...` | `setTasks([...tasks, newTask])` |
| **Update / Toggle** | `.map()` | `setTasks(tasks.map((t) => (t.id === id ? { ...t, status: next } : t)))` |
| **Delete** | `.filter()` | `setTasks(tasks.filter((t) => t.id !== id))` |
| **Filter for View** | `.filter()` | `tasks.filter((t) => t.status === 'pending')` |

### `useRef` & `useEffect` Cheat Sheet
| Hook | Purpose | Syntax & Rule |
|---|---|---|
| **`useRef`** | Reference a DOM element (e.g. `.focus()`) without causing re-renders | `const ref = useRef(null)` → `<input ref={ref} />` → `ref.current?.focus()` |
| **`useEffect`** | Run side effects (API calls, `document.title`) after render | `useEffect(() => { ... }, [deps])` (`[]` = run once; `[x]` = run when `x` changes) |
| **`useContext`** | Share global state (like `user`, `logout`) without prop-drilling | `const Ctx = createContext()` → `<Ctx.Provider value={...}>` → `useContext(Ctx)` |

### React Router DOM (`react-router-dom`)
| Command / Piece | Where | Purpose |
|---|---|---|
| `npm install react-router-dom` | `TODOAPP/frontend/` | Installs client-side routing for React |
| `<BrowserRouter>` | `App.jsx` | Enables URL-based routing without page reloads |
| `<Routes>` / `<Route>` | `App.jsx` | Maps a path (`/login`) to a page component (`<LoginPage />`) |
| `<Link to="/login">` | `Navbar.jsx`, forms | Navigates smoothly like a button/link without refreshing browser state |
| `useNavigate()` | `LoginPage.jsx` | Programmatically redirects user (e.g., `navigate('/')` after login) |

---

## 8. Node.js & Express Backend Commands & Patterns (Phase 4)

### Commands
| Command | Where to Run | What It Does |
|---|---|---|
| `mkdir backend` | `TODOAPP/` | Creates the backend folder beside `frontend/` |
| `npm init -y` | `TODOAPP/backend/` | Creates a default `package.json` (`-y` accepts all defaults) |
| `npm install express cors dotenv` | `TODOAPP/backend/` | Installs Express server, CORS permission handler, and `.env` loader |
| `node --watch server.js` | `TODOAPP/backend/` | Starts the server and auto-restarts whenever you save a backend file |

### Package Files & Middleware Quick Notes
- **`package.json` vs `package-lock.json`:** `package.json` lists what your app needs (`^5.3.0`); `package-lock.json` locks exact installed sub-versions so everyone gets the exact same install.
- **`cors()`:** Needed because Frontend (`http://localhost:5173`) and Backend (`http://localhost:5000`) run on different ports (different "origins"). Without `cors()`, browsers block API calls.
- **`express.json()`:** Parses incoming JSON request bodies so `req.body` works on `POST`/`PATCH` requests.
- **`.env`:** Never commit `.env` to Git! Store `PORT`, database credentials, and `JWT_SECRET` here.

### Express Architecture (`routes/`, `controllers/`, `middleware/`)
| Folder / File | Role | CommonJS Export / Import |
|---|---|---|
| `middleware/` | Functions `(req, res, next)` running before routes (e.g., logger, auth guard). Must call `next()`! | `module.exports = requestLogger` |
| `controllers/` | Business logic + validation + DB queries + `res.status(...).json(...)` | `module.exports = { getAllTasks, ... }` |
| `routes/` | Maps HTTP method + path (`router.get('/', fn)`) to controllers | `app.use('/api/tasks', taskRoutes)` |

### Must-Know HTTP Status Codes (Developer Reference)
Status codes are grouped by their first digit: **`2xx` = Success**, **`3xx` = Redirect**, **`4xx` = Client/User Mistake**, **`5xx` = Server Bug/Failure**.

| Code | Name | What It Means & When You See/Send It |
|---|---|---|
| `200` | OK | Request succeeded (e.g., `GET` returned tasks, `PATCH` updated task, login worked) |
| `201` | Created | A brand-new item was created on the server (e.g., `POST /api/tasks`, user registered) |
| `204` | No Content | Action succeeded, and intentionally nothing is sent back in the body (common on `DELETE`) |
| `301` | Moved Permanently | URL moved forever to a new address (browsers & search engines cache it) |
| `302` | Found (Temporary Redirect) | Temporarily redirected to another URL (common after OAuth/login flows) |
| `304` | Not Modified | Browser's cached copy is still fresh—no need to re-download |
| `400` | Bad Request | Client sent missing or malformed input (e.g., blank task title, invalid JSON) |
| `401` | Unauthorized | **Not logged in** — missing, invalid, or expired auth token / wrong password |
| `403` | Forbidden | **Logged in, but not allowed** — e.g., trying to delete another user's task |
| `404` | Not Found | The URL route or database ID (`task #999`) does not exist |
| `409` | Conflict | Data conflicts with existing record (e.g., registering with an email that already exists) |
| `422` | Unprocessable Entity | JSON syntax is valid, but field values fail business validation rules |
| `429` | Too Many Requests | Rate-limited—client sent too many requests too quickly |
| `500` | Internal Server Error | Unexpected bug, crash, or failed database query on the backend |
| `502` | Bad Gateway | Proxy/load-balancer (like Nginx) got a bad response from the backend server |
| `503` | Service Unavailable | Server is overloaded or temporarily down for maintenance |

---

## 9. MySQL & SQL Reference (Phase 5)

### Where to Run SQL Queries
- **Visual Tool:** Open **MySQL Workbench** → click your `Local instance MySQL80` connection → enter password → paste queries in the Query Editor tab → click the **⚡ (Execute)** icon (or `Ctrl + Shift + Enter`).
- **Command Line Alternative:** `mysql -u root -p` in PowerShell, then type SQL ending with `;`.

### Key Data Types & Constraints
| Keyword | Meaning & Usage |
|---|---|
| `INT AUTO_INCREMENT PRIMARY KEY` | Auto-generated unique numeric ID for every row (`1, 2, 3...`) |
| `VARCHAR(150)` | Variable-length text up to 150 chars (names, emails, titles) |
| `TEXT` | Longer free-form text (task descriptions) |
| `ENUM('pending', 'completed')` | Restricts a column to specific allowed text values |
| `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | Automatically records creation/update times |
| `NOT NULL` / `UNIQUE` | Disallows empty values / disallows duplicate values (like duplicate emails) |
| `FOREIGN KEY (user_id) REFERENCES users(id)` | Links each task to a valid user in `users` (`ON DELETE CASCADE` deletes child tasks if user is deleted) |

### Essential SQL Query Patterns
| Action | SQL Pattern | Critical Safety Rule |
|---|---|---|
| Select database | `USE todo_app;` | Run before creating/querying tables |
| Read rows | `SELECT * FROM tasks WHERE user_id = 1;` | Always filter by `WHERE` for user-specific data |
| Insert row | `INSERT INTO tasks (user_id, title) VALUES (1, 'Read docs');` | Columns and values must match order |
| Update row | `UPDATE tasks SET status = 'completed' WHERE id = 1;` | **NEVER** forget `WHERE` (without it, ALL rows update!) |
| Delete row | `DELETE FROM tasks WHERE id = 1;` | **NEVER** forget `WHERE` (without it, ALL rows delete!) |
| Join tables | `SELECT u.name, t.title FROM tasks t INNER JOIN users u ON t.user_id = u.id;` | Combines linked rows across `users` and `tasks` |
| Group & Count | `SELECT status, COUNT(*) AS total FROM tasks GROUP BY status;` | Counts rows per status group |

### Connecting Node.js to MySQL (`mysql2/promise`)
| Concept / Command | Where | Why & How Used |
|---|---|---|
| `npm install mysql2` | `TODOAPP/backend/` | Installs the modern Node.js MySQL driver supporting Promises & MySQL 8 auth |
| `mysql.createPool({...})` | `config/db.js` | Reuses a pool of open DB connections instead of opening & closing one per request. For local MySQL 8 (`caching_sha2_password`) without SSL, set `allowPublicKeyRetrieval: true` in dev (use real SSL in production) |
| `await pool.execute(sql, [val1, val2])` | `controllers/*.js` | Sends SQL and user data separately via `?` placeholders (**prevents SQL injection**) |
| `[rows]` vs `[result]` | Controller query output | `SELECT` returns an array of row objects (`rows`); `INSERT`/`UPDATE`/`DELETE` returns metadata (`result.insertId`, `result.affectedRows`) |

> **Debugging Tip:** Whenever the browser console shows `500 (Internal Server Error)`, always check your **backend terminal**—that is where `console.error(...)` prints the real database or server exception!

---

## 10. Frontend-to-Backend Integration (`fetch` API) (Phase 6)

### Full End-to-End Request Flow
1. User clicks **Add Task** in React (`DashboardPage.jsx`).
2. `handleAddTask` calls `createTaskApi(...)` in `src/services/api.js`.
3. `fetch('http://localhost:5000/api/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(...) })` sends HTTP JSON across ports `5173 → 5000`.
4. Express runs `cors()` → `express.json()` → `requestLogger` → `taskRoutes` → `createTask` controller.
5. `pool.execute('INSERT INTO tasks ...', [...])` saves the row in MySQL and reads it back.
6. Express sends `201 Created` + JSON task object back to the browser.
7. React checks `if (!response.ok)` → parses JSON → calls `setTasks([created, ...tasks])` → UI updates instantly!

### `fetch()` Rules to Remember
- **Always pass `Content-Type: application/json`** when sending a JSON `body`.
- **Always convert JS objects with `JSON.stringify(data)`** before sending.
- **Always check `if (!response.ok)`** because `fetch()` does not throw automatically on HTTP `400`/`404`/`500` responses!
- **Keep URLs in one service file** (`src/services/api.js`) rather than scattering `fetch('http://localhost:5000/...')` across every component.

---

## 11. Authentication & Security Reference (`bcrypt` + `JWT`) (Phase 7)

### Packages & Commands
| Command / Env | Where | Purpose |
|---|---|---|
| `npm install bcrypt jsonwebtoken` | `TODOAPP/backend/` | Installs password hashing (`bcrypt`) and token signing/verification (`jsonwebtoken`) |
| `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"` | Any terminal | Generates a strong, cryptographically random 128-char `JWT_SECRET` (no website needed!) |
| `JWT_SECRET=<long_random_text>` | `TODOAPP/backend/.env` | Secret key used by Express to sign and verify JWTs—never share or commit it |

### Key Auth Patterns
- **Hash Password (Register):** `const hashed = await bcrypt.hash(password, 10)` (`10` = salt rounds).
- **Check Password (Login):** `const isMatch = await bcrypt.compare(password, user.password)`.
- **Create Token:** `jwt.sign({ id: user.id, name: user.name, email: user.email }, process.env.JWT_SECRET, { expiresIn: '7d' })`.
- **Send Token from Frontend / Postman:** HTTP header `Authorization: Bearer <token>`.
- **Verify Token in Middleware:** `const decoded = jwt.verify(token, process.env.JWT_SECRET)` → `req.user = decoded`.
- **Token Storage Trade-off:** Storing JWTs in `localStorage` is simple for beginner SPAs across separate localhost ports, **but** any JavaScript on the page (including an XSS attack) can read `localStorage`. Production apps often store JWTs in `HttpOnly` cookies (which JS cannot read) for stronger XSS protection.

### Frontend Auth Flow (`ProtectedRoute` & `AuthContext`)
| Piece | Where | Role |
|---|---|---|
| `getToken()` / `setToken()` / `clearToken()` | `src/services/api.js` | Reads/writes `taskflow_token` and attaches `Authorization: Bearer ...` automatically |
| `authLoading` in `AuthContext` | `src/context/AuthContext.jsx` | Waits for `GET /api/auth/me` check on refresh before deciding whether to redirect |
| `<ProtectedRoute>` | `src/components/ProtectedRoute.jsx` | Redirects unauthenticated visitors to `/login` (`<Navigate to="/login" replace />`) |

---

## 12. Git Workflow, Production Build & Deployment Checklist (Phases 8 & 9)

### Git Commands (Run Inside `TODOAPP/`)

#### 1) One-Time Setup (Per Computer)
| Command | What It Does |
|---|---|
| `git config --global user.name "Your Name"` | Sets your author name shown on every commit |
| `git config --global user.email "you@example.com"` | Sets your author email (match your GitHub account email!) |
| `git config --list` | Shows your active Git configuration |

#### 2) Everyday Local Workflow
| Command | What It Does | Critical Check |
|---|---|---|
| `git init` | Initializes a new repo (`.git/`) at the project root | Run once inside `TODOAPP/` |
| `git status` | Lists untracked, modified, and staged files | Make sure `.env` and `node_modules/` are **NOT** listed! |
| `git add <file>` / `git add .` | Stages one file or all non-ignored files for the next snapshot | Always ensure `.gitignore` exists before `git add .` |
| `git reset` | Unstages files out of the staging area (**never** deletes files!) | Use if you accidentally ran `git add .` before `.gitignore` |
| `git diff` | Shows exact line-by-line unstaged changes before staging | Great habit to catch leftover debug logs or typos |
| `git restore <file>` | Discards unsaved local edits in a file back to last commit | **Careful:** un-committed edits in that file are lost |
| `git commit -m "message"` | Saves a permanent local snapshot with a clear message | Example: `git commit -m "Build full-stack To-Do app"` |
| `git log --oneline` | Shows compact commit history (short ID + message) | Verify your commit was saved |

#### 3) Branching & Merging (Working Safely on New Features)
| Command | What It Does |
|---|---|
| `git branch` | Lists all local branches (`*` shows the active branch) |
| `git switch -c feat/dark-mode` | Creates and switches to a new feature branch (older alias: `git checkout -b ...`) |
| `git switch main` | Switches back to `main` branch |
| `git merge feat/dark-mode` | Merges finished branch changes into your current branch (`main`) |

#### 4) GitHub Remote Commands (Syncing Online)
| Command | What It Does | When Used |
|---|---|---|
| `git branch -M main` | Renames default branch (`master`) to `main` | Before first push to GitHub |
| `git remote add origin <url>` | Connects local repo to your empty GitHub repo URL | Run once per repo |
| `git remote -v` | Prints linked GitHub URLs (`origin`) | Verify which remote repo is connected |
| `git push -u origin main` | Uploads local commits to GitHub (`-u` remembers `origin main`) | First push; later just run `git push` |
| `git pull` | Downloads and merges latest teammates' commits from GitHub | Before starting work on shared repos |
| `git clone <url>` | Downloads an entire GitHub repository onto a new computer | Remember to run `npm install` + create `.env` after cloning! |

### VS Code Git Badges Cheat Sheet
- **`U` (Untracked):** Brand-new file not added to Git staging yet.
- **`A` (Added / Staged):** File staged with `git add` and waiting for `git commit`.
- **`M` (Modified):** Tracked file edited since the last commit.
*(Note: If you stage thousands of files at once, VS Code's sidebar can lag behind—`git status` in the terminal always shows the exact truth.)*

### Production Build & Environment Differences
| Layer | Local Development | Production |
|---|---|---|
| **Frontend** | `npm run dev` (`http://localhost:5173`) | `npm run build` → Vercel/Netlify auto-builds `dist/`; set `VITE_API_URL` |
| **Backend** | `node --watch server.js` (`http://localhost:5000`), `cors()` | Vercel Serverless (`module.exports = app`) OR Render (`node server.js`); `cors({ origin: ... })` |
| **Secrets** | Local `.env` file (ignored by Git) | Platform Environment Variables dashboard + `.env.example` template in Git |
| **MySQL** | Local `MySQL80` with `allowPublicKeyRetrieval: true` | Cloud MySQL (e.g., Railway MySQL `MYSQL_PUBLIC_URL` + SSL) |

---

## 13. Real-World Deployment Guide (Files Changed, Created & Why)

### Important Big-Picture Rule
When deploying a full-stack app (`frontend` + `backend` + `MySQL`):
1. **Do NOT manually upload `dist/` or `node_modules/`.** Both stay in `.gitignore`. Hosting platforms run `npm install` and `npm run build` on their own servers from your GitHub repo.
2. **Cloud servers CANNOT reach `localhost` or local `MySQL80`.** Your database must move to a cloud DB (like Railway MySQL), and your frontend's API URL must change from `http://localhost:5000/api` to your live backend URL via `VITE_API_URL`.
3. **Vite bakes `VITE_*` variables at build time.** Whenever you add or change `VITE_API_URL` (or any backend env var on Vercel), you must **Redeploy** for changes to take effect.

---

### Option 1: What We Used — Frontend + Backend on Vercel & MySQL on Railway

Because `TODOAPP/` holds two separate Node projects (`frontend/` and `backend/`), we imported the **same GitHub repository twice** on Vercel:
- **Vercel Project #1 (`todoapp-backend`):** `Root Directory = backend` (Express Serverless Function)
- **Vercel Project #2 (`todoapp`):** `Root Directory = frontend` (Vite Static SPA)
- **Railway MySQL:** Cloud MySQL database accessed over Railway's Public TCP Proxy

#### Every File Changed or Created & Why

| File | Action | Exact Change | Why It Is Needed |
|---|---|---|---|
| `TODOAPP/backend/package.json` | **Edited** | `"main": "server.js"`, added `"start": "node server.js"`, swapped `bcrypt` → `bcryptjs` | Native `bcrypt` compiles C++ binaries for Windows, which can break on Vercel's Linux runtime. Pure-JS `bcryptjs` works identically on Windows & Linux. |
| `TODOAPP/backend/controllers/authController.js` | **Edited** | `require('bcrypt')` → `require('bcryptjs')` | Uses the pure-JS `bcryptjs` package (`hash` and `compare` syntax stays 100% identical). |
| `TODOAPP/backend/config/db.js` | **Edited** | Added `process.env.MYSQL_PUBLIC_URL` branch with `ssl: { rejectUnauthorized: false }` & `connectionLimit: 5`, keeping `DB_HOST` + `DB_PORT` fallback | Cloud Vercel cannot reach `localhost`. Railway uses a dynamic TCP proxy host/port (`*.proxy.rlwy.net:PORT`) and TLS/SSL; `connectionLimit: 5` avoids exhausting DB connections across serverless instances. |
| `TODOAPP/backend/server.js` | **Edited** | Wrapped `app.listen(...)` inside `if (require.main === module)`, added `module.exports = app`, and added `FRONTEND_URL` CORS allowlist | Vercel Serverless imports `app` (`module.exports = app`) instead of keeping a port open with `app.listen()`. Guarding with `require.main === module` lets `node server.js` still work locally. `FRONTEND_URL` restricts browser API access to your live site. |
| `TODOAPP/frontend/vercel.json` | **Created** | `rewrites` sending `/(.*)` → `/index.html` | Your app uses React Router `<BrowserRouter>`. Without this rewrite, refreshing `/login` or `/register` makes Vercel look for a file on disk and return **404**. |

#### Platform Setup Checklist (Vercel + Railway)
1. **Railway MySQL:**
   - Create MySQL → **Settings → Networking** → enable **Public Networking / TCP Proxy** → click **Deploy** for staged changes.
   - Open **Database** tab → run `CREATE TABLE` for `users`, then `tasks` **one SQL statement at a time** (Railway's web query box rejects multi-statement scripts).
   - Open **Variables** tab → copy **`MYSQL_PUBLIC_URL`** (`mysql://root:...@something.proxy.rlwy.net:PORT/railway`).
2. **Vercel Backend (`todoapp-backend`, `Root Directory: backend`):**
   - Env vars:
     - `MYSQL_PUBLIC_URL` = Railway's `*.proxy.rlwy.net:PORT` URL (**never** `mysql.railway.internal`!)
     - `JWT_SECRET` = strong random hex string (`node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`)
     - `NODE_ENV` = `production`
     - `FRONTEND_URL` = `https://<your-frontend>.vercel.app` *(no trailing `/`)*
   - Verify `https://<your-backend>.vercel.app/api/health` returns `200 OK`.
   - **Gotcha:** Use the main production domain, **not** `-git-master-` preview URLs (Vercel **Deployment Protection** blocks unauthenticated API requests to preview URLs).
3. **Vercel Frontend (`todoapp`, `Root Directory: frontend`, Framework: Vite):**
   - Env var: `VITE_API_URL` = `https://<your-backend>.vercel.app/api` *(must include `/api`, no trailing `/`)* → **Deploy / Redeploy**.

#### Real Errors We Hit & What They Taught Us
| Error Message | Real Cause | Fix |
|---|---|---|
| `ENOENT ... TODOAPP\package.json` | Ran `npm run lint` in `TODOAPP/` instead of `TODOAPP/frontend/` | Always check terminal prompt folder (`cd frontend` first). |
| Railway `You have an error in your SQL syntax... near 'CREATE TABLE IF NOT EXISTS users'` | Railway's Database web query box runs only **1 SQL statement at a time** | Run `CREATE TABLE users...`, then `CREATE TABLE tasks...`, then `SHOW TABLES;` separately. |
| `Failed to register user.` (`500` in browser) | Backend hit an error inside `catch` — browser only shows generic `500` | Always check **Vercel → `todoapp-backend` → Logs** to see the real server exception. |
| `Error: getaddrinfo ENOTFOUND mysql.railway.internal` | Vercel's `MYSQL_PUBLIC_URL` held Railway's **private** host (`mysql.railway.internal`) instead of the **public** proxy | Copy **`MYSQL_PUBLIC_URL`** (`*.proxy.rlwy.net:PORT`) from Railway → edit in Vercel → **Redeploy** backend. |

---

### Option 2: Alternative Stack — Netlify (Frontend) + Render (Backend) + Railway Cloud MySQL

If instead you deployed the **Frontend on Netlify** and the **Backend on Render** (still using **Railway MySQL**):

#### How the Hosting Model Differs
- **Render Web Service** runs a **traditional always-on Node server** (`node server.js` listening on `process.env.PORT`), whereas **Vercel Backend** runs **Serverless Functions** (`module.exports = app`).
- **Netlify** serves static React builds (`dist/`) just like Vercel Frontend, **but uses different config files** for SPA routing (`_redirects` or `netlify.toml` instead of `vercel.json`).

#### Files Needed / Changed for Netlify + Render + Railway

| File | Action | What You Need for Netlify + Render | Why It Is Needed |
|---|---|---|---|
| `TODOAPP/backend/package.json` | **Edited** | Add `"start": "node server.js"` in `"scripts"` (`bcryptjs` is optional here, though still recommended over native `bcrypt` for clean installs) | Render runs `npm start` by default to boot your Express server. |
| `TODOAPP/backend/server.js` | **Edited** | `app.listen(PORT, ...)` **must run** (our `if (require.main === module)` pattern works on **both** Render and Vercel!); set `FRONTEND_URL` CORS allowlist to `https://<your-site>.netlify.app` | Render routes HTTP traffic to the `PORT` your Express app listens on (`process.env.PORT` is injected automatically by Render). |
| `TODOAPP/backend/config/db.js` | **Edited** | Same as Option 1 (`MYSQL_PUBLIC_URL` + `ssl: { rejectUnauthorized: false }` + `DB_PORT`) | Render is also outside Railway's private network, so it also requires Railway's public TCP proxy (`*.proxy.rlwy.net:PORT`). |
| `TODOAPP/frontend/public/_redirects` *(or `netlify.toml`)* | **Created** *(replaces `vercel.json`)* | Put **`/* /index.html 200`** inside `frontend/public/_redirects` *(Vite copies `public/` files straight into `dist/` during `npm run build`!)* | Netlify **ignores `vercel.json`**. Without `_redirects` (or `[[redirects]]` in `netlify.toml`), refreshing `/login` on Netlify gives **404**. |

#### Platform Setup Checklist (Netlify + Render)
1. **Render (Backend Web Service):**
   - Connect `smalok/todoapp` → **Root Directory:** `backend` → **Build Command:** `npm install` → **Start Command:** `node server.js` (or `npm start`).
   - Add env vars: `MYSQL_PUBLIC_URL`, `JWT_SECRET`, `NODE_ENV=production`, `FRONTEND_URL=https://<your-site>.netlify.app`.
   - **Trade-off on Render Free tier:** Idle services sleep after ~15 minutes of no traffic, causing a ~30–60s delay on the first wake-up request.
2. **Netlify (Frontend Site):**
   - Connect `smalok/todoapp` → **Base directory:** `frontend` → **Build command:** `npm run build` → **Publish directory:** `dist`.
   - Add env var: `VITE_API_URL=https://<your-render-service>.onrender.com/api`.

---

### Side-by-Side Comparison Summary

| Piece | Vercel + Vercel + Railway *(What We Built)* | Netlify + Render + Railway *(Alternative)* |
|---|---|---|
| **Frontend Host** | Vercel (`Root Directory: frontend`) | Netlify (`Base directory: frontend`) |
| **SPA Refresh Fix** | `frontend/vercel.json` (`rewrites`) | `frontend/public/_redirects` (`/* /index.html 200`) or `netlify.toml` |
| **Frontend Env Var** | `VITE_API_URL=https://<backend>.vercel.app/api` | `VITE_API_URL=https://<backend>.onrender.com/api` |
| **Backend Host** | Vercel Serverless (`Root Directory: backend`) | Render Web Service (`Root Directory: backend`) |
| **Backend Entry** | Exports `module.exports = app` (`server.js`) | Runs `node server.js` (`app.listen(PORT)`) |
| **Password Package** | `bcryptjs` *(pure JS — avoids Linux native binary crashes)* | `bcryptjs` or `bcrypt` |
| **Database** | Railway MySQL (`MYSQL_PUBLIC_URL` + SSL) | Railway MySQL (`MYSQL_PUBLIC_URL` + SSL) |
| **Key Watch-out** | Preview URLs have Deployment Protection; check Vercel **Logs** for `500`s | Free tier sleeps after inactivity (~30–60s cold wake) |
