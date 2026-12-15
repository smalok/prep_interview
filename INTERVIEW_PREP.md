# Lumina — Complete Interview Preparation Guide

> **Purpose:** Everything you need to explain **Lumina** end-to-end in technical interviews (including **React**, **Node.js/Express**, **PostgreSQL/SQL**, **AI/LLM integration**, **architecture trade-offs**, and **deployment**). Every file path, folder address, symbol name, and flow below is mapped directly to this repository (`c:\Users\surya\Desktop\lumina`).

---

## 1. Quick Elevator Pitches (How to Introduce Lumina)

### 30-Second Pitch
> "I built **Lumina**, a full-stack AI-powered multimodal checklist and smart reminder Progressive Web App using **React 19, TypeScript, Node.js/Express, PostgreSQL (Drizzle ORM), Firebase Auth, and the Google Gemini API**. Users can speak a messy voice note, paste text, or drop an image like an exam timetable or handwritten grocery list, and Gemini extracts structured JSON checklists with categories and ISO-8601 deadlines. It runs offline-first in `localStorage` for guest users and syncs atomically to PostgreSQL with scheduled Web Push reminders when signed in."

### 2-Minute Architecture Pitch (Great for System Design / FDE Roles)
> "Most reminder apps force manual typing or spam notifications for every item. Lumina solves both:
> 1. **Multimodal AI Capture:** On the frontend (`src/components/CaptureModal.tsx`), users can capture via browser Web Speech API, drag-and-drop/paste images (normalized client-side via Canvas in `src/utils/imageNormalize.ts`), or text. It posts `multipart/form-data` to Express (`POST /api/ingest/analyze` in `server.ts`).
> 2. **Deterministic LLM Output:** In `src/server/gemini.ts`, I call `@google/genai` (`gemini-4-hydrogen`) with `responseMimeType: 'application/json'` and a strict `responseSchema` so the LLM always outputs validated fields (`title`, `suggestedCategory`, `batchDueAt`, and per-item `itemDueAt`)—never unparsed prose.
> 3. **Human-in-the-Loop + ACID Persistence:** Users review/edit the extracted draft (or toggle Auto-Save), then `POST /api/lists/confirm` executes an atomic PostgreSQL transaction (`confirmAndCreateList` in `src/db/repository.ts`) across `task_lists`, `task_items`, and `reminders`.
> 4. **Smart Batching & Suppression:** A list holds a shared `batchDueAt` reminder (`list_batch`), while specific items can override with `item_sub` reminders (`COALESCE(itemDueAt, batchDueAt)`). Checking off items runs optimistic UI updates with automatic reminder suppression (`applyItemToggleWithSuppression` in `src/utils/smartBatching.ts`), and a `node-cron` worker (`src/server/pushWorker.ts`) dispatches VAPID Web Push notifications via `public/sw.js` while respecting user quiet hours."

---

## 2. Tech Stack & Technical Terms Explained

### Frontend Stack

| Technology / Term | Version / Tool | What It Is (Plain English) & How Lumina Uses It |
| :--- | :--- | :--- |
| **React** | `^19.0.1` | Component-based UI library. Lumina uses functional components and hooks (`useState`, `useEffect`, `useMemo`, `useCallback`, `useRef`) across `src/App.tsx` and `src/components/`. |
| **TypeScript** | `^7.0.2` | Statically typed superset of JavaScript checked via `npm run lint` (`tsc --noEmit`). Shared interfaces in `src/types.ts` (`TaskList`, `TaskItem`, `ReminderRecord`, `AnalyzedCaptureDraft`) catch shape mismatches between UI, API, and DB at compile time. |
| **Vite** | `^8.3.0` | Fast frontend build tool & dev server (`vite.config.ts`). In development, Express mounts Vite in middleware mode (`createViteServer`); in production, `vite build` compiles static assets into `dist/`. |
| **Tailwind CSS v4** | `^4.3.3` | Utility-first CSS framework (`@tailwindcss/vite`, `@import "tailwindcss";` in `src/index.css`) combined with custom `.gloss-*` glass/3D surface utility classes. |
| **Lucide React** | `^0.546.0` | Lightweight SVG icon library used for category badges (`src/components/CategoryIcon.tsx`) and action buttons. |
| **PWA (Progressive Web App)** | Custom SW + Manifest | Makes a web app installable like a native mobile/desktop app (`public/manifest.webmanifest` + `src/hooks/usePWAInstall.ts`) and caches the app shell offline (`public/sw.js`). |
| **Service Worker (`sw.js`)** | Browser Web Worker | Background script (`public/sw.js`) running independently of the React tab. Handles offline shell caching (`fetch` event), receives background `push` payloads, renders OS notifications, and handles `Mark Done` / `Snooze 15m` clicks (`notificationclick` → `client.postMessage`). |
| **Web Speech API** | `SpeechRecognition` / `webkitSpeechRecognition` | Native browser speech-to-text used in `src/components/CaptureModal.tsx` for continuous voice dictation and spoken confirmation commands (`"Confirm"`, `"Save list"` via `isVoiceConfirmCommand`). |
| **HTML5 Canvas Normalization** | `normalizeImageForUpload` | Client-side preprocessing (`src/utils/imageNormalize.ts`): downscales oversized camera photos to max `1800px` on longest side and converts non-standard formats (BMP/AVIF/transparent PNGs onto white background) to JPEG (`0.9` quality) before upload. Reduces payload size and improves OCR legibility. |
| **Optimistic UI** | React state pattern | Updating the UI immediately on click (e.g., checking off a task in `handleToggleItem` inside `src/App.tsx`) before waiting for the `PATCH /api/items/:id/toggle` network response, then rolling back if the API fails. |
| **`localStorage` Fallback** | Browser storage (`lumina_workspace_v1`) | Stores `profile`, `categories`, and `lists` locally for unauthenticated/guest users so the app works immediately without sign-in or database credentials. |

### Backend, AI & Database Stack

| Technology / Term | Version / Tool | What It Is (Plain English) & How Lumina Uses It |
| :--- | :--- | :--- |
| **Node.js** | `v24.14.0` | Server-side JavaScript runtime running Express, Drizzle/Postgres, Gemini SDK, and the `node-cron` reminder worker. |
| **Express 4** | `^4.21.2` | Minimal Node.js web framework (`server.ts`) handling REST API routes (`/api/*`), middleware (`express.json`, CORS, auth), multipart uploads, error handling, and static serving. |
| **`tsx`** | `^4.21.0` | TypeScript execution engine (`tsx server.ts`) allowing Node to execute `.ts` files directly in dev/prod and run native tests (`tsx --test`) without a separate server compilation step. |
| **Multer** | `^2.5.0` | Express middleware for `multipart/form-data` file uploads. Configured with `multer.memoryStorage()` and a `15 MB` limit (`server.ts`), keeping uploaded images in RAM (`req.file.buffer`) instead of writing temporary files to disk. |
| **Google Gemini API (`@google/genai`)** | `^3.9.0` (`gemini-4-hydrogen`) | Multimodal LLM SDK called server-side (`src/server/gemini.ts`) so `GEMINI_API_KEY` stays secret. Accepts text transcripts and/or inline base64 images. |
| **Structured JSON Output (`responseSchema`)** | Gemini config | Forces the LLM to return strict JSON matching an explicit schema (`responseMimeType: 'application/json'`) instead of unpredictable markdown/prose. Guarantees `title`, `suggestedCategory`, `detectedContext`, `batchDueAt`, and `items[]`. |
| **PostgreSQL** | Relational SQL DB | ACID-compliant SQL database storing normalized user data (`users`, `categories`, `task_lists`, `task_items`, `reminders`, `push_subscriptions`), hosted on Supabase in production. |
| **Drizzle ORM & Drizzle Kit** | `0.45.4` / `0.31.11` | TypeScript-first SQL query builder and schema-push tool (`src/db/schema.ts`, `src/db/repository.ts`, `src/db/drizzle.config.ts`). Gives SQL-like control (joins, transactions, partial indexes) with full TypeScript safety. |
| **`pg` Connection Pool** | `^8.23.1` (`Pool`) | Reuses open TCP connections to PostgreSQL (`max: 10`, `idleTimeoutMillis: 30000`, `connectionTimeoutMillis: 15000` in `src/db/index.ts`) instead of opening a costly handshake per request. |
| **ACID Transaction (`db.transaction`)** | PostgreSQL atomicity | Groups multiple `INSERT`/`UPDATE` queries (e.g., creating a list + all items + batch reminder + sub-reminders in `confirmAndCreateList`) so either **all succeed** or **all roll back** together. |
| **Partial Index** | PostgreSQL index | `idx_reminders_pending` on `(status, remind_at) WHERE status = 'pending'`. Keeps the index tiny and fast because completed/dismissed historical reminders are excluded from the worker's scan. |
| **Firebase Auth + Admin SDK** | `13.5.0` / `14.6.0` | Client logs in via Google Sign-In popup (`src/lib/firebase.ts`) and gets a signed JWT (`idToken`). Backend verifies that JWT cryptographically using `adminAuth.verifyIdToken(token)` in `src/middleware/auth.ts`. |
| **Web Push & VAPID Keys** | `web-push` (`^4.0.0`) | Browser push protocol allowing the server to deliver OS notifications even when the tab is closed. **VAPID** (Voluntary Application Server Identification) uses an asymmetric public/private key pair so push services (FCM/Mozilla) verify notifications come from your backend. |
| **`node-cron`** | `^4.6.0` | In-process cron scheduler (`* * * * *` = every 60 seconds in `src/server/pushWorker.ts`) that queries due pending reminders, checks user quiet hours, dispatches pushes, and marks statuses. |
| **CORS (Cross-Origin Resource Sharing)** | Custom Express middleware | Browser security mechanism controlling which frontend domains can call the backend API. Configured via `CORS_ORIGIN` in `server.ts` to allow the Netlify frontend origin and respond `204` to `OPTIONS` preflight requests. |

---

## 3. Complete Folder & File Directory Map (Folder Addresses)

```text
c:\Users\surya\Desktop\lumina\
├── .env.example                     # Template of required/optional env vars (safe to commit)
├── .env.local                       # Local secrets (GEMINI_API_KEY, DATABASE_URL, VAPID) — gitignored
├── .gitignore                       # Blocks .env*, .aistudio/, .agents/, dist/, node_modules/, bun.lock
├── firebase-applet-config.json      # Public Firebase Web SDK config + projectId for Admin SDK
├── index.html                       # Root HTML shell, PWA meta tags, Google Fonts, loads /src/main.tsx
├── netlify.toml                     # Netlify build config (npm run build -> dist/, SPA /* -> /index.html, cache rules)
├── render.yaml                      # Render Blueprint (lumina-api service, npm run start:api, /api/health check)
├── package.json                     # Dependencies and npm scripts (dev, start, start:api, build, lint, test, db:push)
├── tsconfig.json                    # TypeScript compiler config (ES2022, react-jsx, noEmit)
├── vite.config.ts                   # Vite bundler config (React + Tailwind v4 + copies src/assets on build)
├── server.ts                        # Express API server, CORS, Multer, 19 REST endpoints, Vite/dist serving, graceful shutdown
│
├── public\                          # Static files served at web root (/)
│   ├── manifest.webmanifest         # PWA metadata (name, standalone display, theme color, icons)
│   ├── sw.js                        # Service Worker (offline shell cache, push event listener, notificationclick actions)
│   ├── icon.svg                     # Vector app icon
│   ├── apple-touch-icon.png         # iOS home screen icon
│   ├── pwa-192x192.png              # Standard PWA icon (192x192)
│   ├── pwa-512x512.png              # Standard PWA icon (512x512)
│   └── pwa-maskable-512x512.png     # Adaptive Android maskable icon
│
└── src\                             # Application source code (shared TypeScript across client & server)
    ├── main.tsx                     # React entry point: mounts <App /> into #root
    ├── index.css                    # Tailwind CSS v4 entry + custom .gloss-* tactile 3D surface styles
    ├── types.ts                     # Central TypeScript interfaces (TaskList, TaskItem, ReminderRecord, AnalyzedCaptureDraft)
    ├── App.tsx                      # Root React state, Auth listener, localStorage vs API sync, drag-drop, navigation shell
    │
    ├── components\                  # React UI components
    │   ├── CaptureModal.tsx         # 2-step AI capture & Confirmation Summary Card (Voice, Photo, Text, Multimodal + Auto-Save)
    │   ├── CaptureSpeedDial.tsx     # Floating action button speed-dial for choosing capture mode
    │   ├── ChecklistCard.tsx        # Checklist card UI: progress bar, auto-collapse (>3 items), toggle, snooze, reminders
    │   ├── CalendarView.tsx         # Month/Week calendar plotting list batchDueAt and item itemDueAt entries
    │   ├── CategoriesView.tsx       # Category CRUD grid with custom color swatches and icon picker
    │   ├── CategoryIcon.tsx         # Maps icon IDs (shopping-bag, graduation-cap, etc.) + shadeHex glossy tiles
    │   ├── SettingsView.tsx         # Profile preferences (timezone, quiet hours, default snooze), Google auth, Web Push setup
    │   ├── SubReminderModal.tsx     # Modal for scheduling/clearing list batch or per-item sub-reminders with quick offsets
    │   └── PWAInstallButton.tsx     # Install App button (Android/Desktop beforeinstallprompt) + iOS Safari install guide + offline badge
    │
    ├── data\
    │   └── seedData.ts              # Default local profile, 5 seed categories, and sample demo lists for guest mode
    │
    ├── hooks\                       # Custom React hooks
    │   ├── useOnlineStatus.ts       # Tracks navigator.onLine via window online/offline events
    │   └── usePWAInstall.ts         # Captures beforeinstallprompt + detects standalone / iOS Safari state
    │
    ├── lib\                         # Client/Server SDK wrappers & helpers
    │   ├── api.ts                   # apiUrl(path) helper prepending VITE_API_URL for split Netlify -> Render calls
    │   ├── firebase.ts              # Client Firebase Auth init, Google popup login, authFetch() injecting Bearer ID token
    │   └── firebase-admin.ts        # Server Firebase Admin Auth init used by auth middleware to verify ID tokens
    │
    ├── middleware\
    │   └── auth.ts                  # Express middleware: requireAuth (401 on missing/invalid) & optionalAuth (guest-safe)
    │
    ├── db\                          # PostgreSQL database layer (Drizzle ORM)
    │   ├── connection.ts            # Parses DATABASE_URL (including special chars like @/#) or SQL_* vars + SSL rules
    │   ├── index.ts                 # Singleton pg Pool (max 10) + Drizzle db instance + closePool()
    │   ├── schema.ts                # 6 PostgreSQL tables, FKs, cascade rules, partial index, Drizzle relations
    │   ├── repository.ts            # All SQL queries & ACID transactions (bootstrap, confirm, toggle, snooze, push)
    │   └── drizzle.config.ts        # Drizzle Kit CLI config pointing schema -> src/db/schema.ts
    │
    ├── server\                      # Backend-only services
    │   ├── env.ts                   # Loads .env then .env.local without overwriting existing shell environment vars
    │   ├── gemini.ts                # Google Gemini multimodal extraction engine with strict JSON responseSchema
    │   └── pushWorker.ts            # VAPID setup, node-cron 60s worker, quiet hours check, stale subscription cleanup
    │
    └── utils\                       # Pure shared helpers & unit tests
        ├── imageNormalize.ts        # Client-side Canvas downscaling (<=1800px) & JPEG normalization before AI upload
        ├── pushClient.ts            # Registers /sw.js, fetches VAPID public key, subscribes PushManager, posts to server
        ├── smartBatching.ts         # Pure business logic (smart buckets, suppression, calendar map, quiet hours, category matching)
        └── smartBatching.test.ts    # 10 Node unit tests covering all smartBatching.ts rules
```

---

## 4. How the App Works — Detailed End-to-End Flows

### Architecture Overview Diagram

```mermaid
flowchart LR
    U["User Browser / PWA (React 19 + TS)"]
    SW["Service Worker (public/sw.js)"]
    LS["localStorage (Guest Mode)"]
    FB["Firebase Auth (Google Sign-In)"]
    API["Express API Server (server.ts)"]
    AI["Google Gemini API (src/server/gemini.ts)"]
    DB["PostgreSQL / Supabase (src/db/repository.ts)"]
    CRON["node-cron Worker (src/server/pushWorker.ts)"]

    U -->|"Not signed in"| LS
    U -->|"Sign in popup"| FB
    U -->|"HTTPS + Bearer JWT"| API
    U -->|"POST /api/ingest/analyze"| API
    API -->|"Multimodal prompt + JSON Schema"| AI
    API -->|"ACID Transactions (Drizzle ORM)"| DB
    CRON -->|"Every 60s: query pending due"| DB
    CRON -->|"VAPID Web Push"| SW
    SW -->|"Notification click -> postMessage"| U
```

---

### Flow 1: App Boot & Dual-Mode Sync (Local Preview vs Cloud Sync)

1. **Entry (`src/main.tsx` → `src/App.tsx`):**
   - `App` immediately calls `loadLocalWorkspace()` inside `useMemo`, hydrating `profile`, `categories`, and `lists` from `localStorage` key `lumina_workspace_v1` (or `createSeedLists()` from `src/data/seedData.ts` on first visit). This means **zero loading screen** on startup.
   - `useEffect` calls `registerServiceWorker()` (`src/utils/pushClient.ts`) to register `/sw.js`.
2. **Auth State Listener (`src/App.tsx` + `src/lib/firebase.ts`):**
   - `onAuthStateChanged(auth, ...)` fires when Firebase resolves the session.
   - **If `user === null` (Guest / Offline Mode):** All edits (`lists`, `categories`, `profile`) stay in React state and persist automatically to `localStorage` via `saveLocalWorkspace()`.
   - **If `user` is signed in (Cloud Sync Mode):**
     - `authFetch('/api/bootstrap')` grabs the user's Firebase ID token (`await user.getIdToken()`) and attaches `Authorization: Bearer <token>`.
     - Express runs `requireAuth` (`src/middleware/auth.ts`), verifies the JWT via `adminAuth.verifyIdToken(token)`, and calls `getOrCreateUser(uid, email, displayName)` in `src/db/repository.ts` (using `.onConflictDoUpdate` on `users.uid` and seeding the 5 default categories if new).
     - `getCategoriesForUser` and `getListsWithItemsForUser` load the user's PostgreSQL data in parallel (`Promise.all`) and hydrate the React state.

---

### Flow 2: Multimodal AI Capture Pipeline (Voice / Photo / Text → Gemini → PostgreSQL)

This is the **centerpiece AI workflow** to explain in your interview:

1. **Triggering Capture:**
   - User clicks the floating `+` speed dial (`src/components/CaptureSpeedDial.tsx`) choosing `Text`, `Photo`, `Voice`, or `Multimodal`, **OR** drags & drops an image anywhere onto the workspace (`App.tsx` `onDrop`), **OR** presses `Ctrl+V` / `Cmd+V` inside `CaptureModal.tsx`.
2. **Input Preprocessing (Client-side in `src/components/CaptureModal.tsx`):**
   - **Voice:** Browser `SpeechRecognition` streams interim + final transcript text into `rawTranscript`.
   - **Image:** `normalizeImageForUpload(file)` (`src/utils/imageNormalize.ts`) checks if the image is already a server-native format (`jpeg/png/webp/gif`) ≤ 4 MB; otherwise it uses an offscreen `<canvas>` to resize to max `1800px`, fill a white background (preventing transparent PNG text from turning black), and encode as `image/jpeg` at 90% quality. (If browser decode fails, e.g., iPhone `HEIC`, it sends the raw file directly because Gemini handles HEIC natively.)
   - **Upload:** Packages `rawTranscript`, `image` (binary file), `timezone`, and `existingCategories` into `FormData` and sends `POST /api/ingest/analyze` via `apiUrl(...)`.
3. **Server Ingestion & Validation (`server.ts` lines 124–191):**
   - Uses `optionalAuth` (so even guest users can try AI extraction!).
   - `multer` (`memoryStorage`, max `15 MB`) parses the `image` buffer into `req.file.buffer`.
   - Extracts base64 + MIME type, truncates transcript to `6000` chars, caps `existingCategories` to `20`, and calls `analyzeMultimodalCapture(...)`.
4. **LLM Extraction (`src/server/gemini.ts`):**
   - Validates `imageMimeType` against `ALLOWED_IMAGE_MIMES` and initializes `GoogleGenAI` with `GEMINI_API_KEY`.
   - Sends a rich `systemInstruction` + user `promptText` (including `nowIso`, user IANA `timezone`, and `existingCategories`) + optional `inlineData` image part to `ai.models.generateContent({ model: 'gemini-4-hydrogen', ... })`.
   - Enforces **Structured Output** via `responseMimeType: 'application/json'` and `responseSchema`:
     - `title` (auto-inferred if untitled, e.g., `"Grocery Shopping List"` from a fridge note)
     - `suggestedCategory`
     - `detectedContext` (e.g., `"Exam Timetable"`, `"Grocery List"`, `"Event Flyer"`)
     - `automationNotes` (1-line summary of what AI configured)
     - `cleanedSummary` (removes voice stutters like `"uhh"`, `"umm"`)
     - `batchDueAt` (ISO-8601 timestamp for the overall list, or `null`)
     - `items[]` (each with `content` and optional per-item `itemDueAt` ISO-8601 timestamp—critical for multi-date exam timetables!)
   - Normalizes all returned timestamps with `normalizeIso()` so invalid date strings safely degrade to `null`.
5. **Confirmation Summary Card & Save (`src/components/CaptureModal.tsx`):**
   - `resolveSuggestedCategory()` (`src/utils/smartBatching.ts`) matches `suggestedCategory` to the user's categories by exact match or synonym dictionary (`"Groceries & Pantry"` → `"Grocery"`, `"University Timetable"` → `"Exams"`), or proposes auto-creating a new category with a smart color & icon preset.
   - User reviews/edits the title, category, `batchDueAt`, and items (or can say `"Confirm"` / `"Save list"` via voice confirm mode, or skip review if `autoSaveOnScan` is enabled).
   - **Offline Fallback:** If AI fails or user is offline, `"Quick Split"` calls `splitManualChecklistLines()` to parse newline/comma/bullet-separated text deterministically without hiding API errors.
6. **Atomic DB Persistence (`POST /api/lists/confirm` → `confirmAndCreateList` in `src/db/repository.ts`):**
   - Runs inside `db.transaction(async (tx) => { ... })`:
     1. Verifies category ownership (`eq(categories.userId, userId)`).
     2. Inserts row into `task_lists`.
     3. Bulk-inserts items into `task_items` with `position` index.
     4. If `batchDueAt` is valid, inserts a `list_batch` row into `reminders` (`status: 'pending'`).
     5. For every item with `itemDueAt`, inserts an `item_sub` row into `reminders` (`status: 'pending'`).
   - Returns HTTP `201` with the full hydrated `TaskList` to prepend in React state.

---

### Flow 3: Smart Batching, Optimistic UI & Reminder Suppression

- **Inheritance Rule:** Every item's effective deadline is `COALESCE(item.itemDueAt, list.batchDueAt)` (`getEffectiveDueDate` in `src/utils/smartBatching.ts`).
- **Smart Buckets (`classifySmartBucket`):** Lists are automatically sorted into `overdue`, `today`, `upcoming`, or `completed` based on uncompleted item dates and `batchDueAt`.
- **Auto-Collapse (`ChecklistCard.tsx`):** Lists with `> 3` items (`CHECKLIST_AUTO_COLLAPSE_THRESHOLD = 3`) collapse by default with a smart preview summary (`"Avocados, Olive oil +1 more"`) to keep the UI clean.
- **Toggle + Auto-Suppression:** When a user checks a checkbox:
  1. `App.tsx` runs `applyItemToggleWithSuppression()` immediately (optimistic update).
  2. If that item had a pending `item_sub` reminder, it is marked `dismissed`.
  3. If **all** items in the list are now completed, the list's pending `list_batch` reminder is automatically marked `dismissed` (`"All items done — batch reminder auto-silenced"`).
  4. If authenticated, `PATCH /api/items/:id/toggle` runs the exact same suppression inside a PostgreSQL transaction (`toggleTaskItem` in `src/db/repository.ts`). If the API request fails, `App.tsx` rolls the list back to `targetList` and shows an error toast.

---

### Flow 4: Background Web Push & Service Worker Actions

1. **Device Subscription (`src/utils/pushClient.ts`):**
   - Requests browser `Notification.requestPermission()`.
   - Registers `/sw.js`, fetches public VAPID key from `GET /api/push/vapid-public-key`, converts Base64URL → `Uint8Array`, and calls `registration.pushManager.subscribe(...)`.
   - Posts `{ endpoint, keys: { p256dh, auth } }` to `POST /api/push/subscribe`, upserted into `push_subscriptions` (`onConflictDoUpdate` on `endpoint`).
2. **60-Second Cron Dispatcher (`src/server/pushWorker.ts`):**
   - `startReminderWorker()` schedules `* * * * *` via `node-cron` (does not run immediately on boot to avoid eager DB queries).
   - `dispatchDueRemindersOnce()`:
     1. Fetches up to 50 rows where `status = 'pending' AND remind_at <= now` joined with `users`, `task_lists`, and `task_items` (`fetchDuePendingReminders`).
     2. Checks `isWithinQuietHours(now, quietHoursStart, quietHoursEnd, timezone)` — handles overnight windows like `22:00` → `07:00` accurately in the user's IANA timezone via `Intl.DateTimeFormat`. Skips if inside quiet hours.
     3. For `list_batch` reminders, counts uncompleted items (`countRemainingItemsInList`); if `0`, marks reminder `dismissed` instead of notifying!
     4. Sends encrypted Web Push payload via `webpush.sendNotification(...)` to all user devices. If push provider returns HTTP `410` or `404` (expired subscription), automatically deletes the stale row (`deletePushSubscriptionById`).
     5. Marks reminder status `'sent'` (with `sentAt`) or `'failed'`.
3. **Interactive Notification Actions (`public/sw.js`):**
   - The `push` listener displays the notification with action buttons: `Mark Done` (if `itemId` exists) and `Snooze 15m` (if `reminderId` exists).
   - Clicking `Mark Done` or `Snooze 15m` finds open app windows (`self.clients.matchAll`) and sends `{ type: 'SW_COMPLETE_ITEM' }` or `{ type: 'SW_SNOOZE_REMINDER' }` via `client.postMessage(...)` (or opens the app window with query params if closed). `App.tsx` listens for `message` events on `navigator.serviceWorker` and triggers the toggle or snooze API!

---

## 5. PostgreSQL Database Schema (`src/db/schema.ts`)

```mermaid
erDiagram
    users ||--o{ categories : owns
    users ||--o{ task_lists : owns
    categories ||--o{ task_lists : categorizes
    task_lists ||--o{ task_items : contains
    users ||--o{ task_items : owns
    task_lists ||--o{ reminders : triggers
    task_items ||--o{ reminders : triggers
    users ||--o{ push_subscriptions : registers

    users {
        uuid id PK
        text uid UK "Firebase Auth UID"
        varchar email UK
        varchar display_name
        varchar timezone "default Asia/Kolkata"
        varchar quiet_hours_start "default 22:00"
        varchar quiet_hours_end "default 07:00"
        int default_snooze_minutes "default 15"
    }
    categories {
        uuid id PK
        uuid user_id FK
        varchar name "unique per user"
        varchar color_hex
        varchar icon
    }
    task_lists {
        uuid id PK
        uuid user_id FK
        uuid category_id FK "ON DELETE SET NULL"
        varchar title
        varchar source_type "voice|image|multimodal|manual"
        text raw_transcript
        timestamptz batch_due_at
        boolean is_archived
    }
    task_items {
        uuid id PK
        uuid list_id FK "ON DELETE CASCADE"
        uuid user_id FK
        text content
        boolean is_completed
        timestamptz completed_at
        int position
        timestamptz item_due_at
    }
    reminders {
        uuid id PK
        uuid user_id FK
        uuid list_id FK "ON DELETE CASCADE"
        uuid item_id FK "ON DELETE CASCADE"
        timestamptz remind_at
        varchar reminder_scope "list_batch|item_sub"
        varchar status "pending|sent|dismissed|failed"
        timestamptz sent_at
    }
    push_subscriptions {
        uuid id PK
        uuid user_id FK
        text endpoint UK
        text p256dh_key
        text auth_key
        text user_agent
    }
```

**Key SQL Highlights to Mention:**
- **Unique Composite Index:** `uq_categories_user_name` prevents duplicate category names per user while allowing different users to share names like `"Grocery"`.
- **Composite Query Index:** `idx_task_lists_user_cat` on `(user_id, category_id, batch_due_at)` and `idx_task_items_list_pos` on `(list_id, position)` speed up workspace bootstrap.
- **Partial Index:** `idx_reminders_pending` (`WHERE status = 'pending'`) keeps cron polling $O(\text{pending})$ instead of scanning old sent/dismissed rows.
- **Cascades:** Deleting a `task_list` cascades automatically to its `task_items` and `reminders`. Deleting a `category` uses `ON DELETE SET NULL` so checklists are preserved even if their tag is deleted.

---

## 6. Complete REST API Reference (`server.ts`)

| Method & Endpoint | Auth | Purpose & Key Details |
| :--- | :--- | :--- |
| `GET /api/health` | Public | Health check for Render (`healthCheckPath`); reports `aiConfigured`, `dbConfigured`, `vapidConfigured`. |
| `GET /api/push/vapid-public-key` | Public | Returns public VAPID key so the browser can subscribe to PushManager. |
| `POST /api/ingest/analyze` | `optionalAuth` | Accepts `multipart/form-data` (`image` via Multer, `rawTranscript`, `timezone`, `existingCategories`), calls Gemini, returns structured `draft`. |
| `GET /api/bootstrap` | `requireAuth` | Upserts user profile, seeds default categories if new, returns `{ profile, categories, lists }`. |
| `POST /api/lists/confirm` | `requireAuth` | Validates title/items, runs atomic `confirmAndCreateList` DB transaction, returns `201`. |
| `GET /api/lists` | `requireAuth` | Fetches lists with optional `category_id`, `from`, and `to` date-range filters. |
| `PATCH /api/lists/:id/batch-due` | `requireAuth` | Updates `batchDueAt` and replaces pending `list_batch` reminder in a transaction. |
| `POST /api/lists/:id/items` | `requireAuth` | Appends a new manual checklist item at `max(position) + 1`. |
| `DELETE /api/lists/:id` | `requireAuth` | Deletes checklist (owned by `userId`), cascading to items and reminders. |
| `PATCH /api/items/:id/toggle` | `requireAuth` | Toggles `isCompleted`, dismisses pending `item_sub`, and auto-dismisses `list_batch` if all items are done. |
| `DELETE /api/items/:id` | `requireAuth` | Deletes a single checklist item owned by the user. |
| `POST /api/items/:id/reminder` | `requireAuth` | Sets/clears item-level `itemDueAt` and replaces pending `item_sub` reminder. |
| `POST /api/reminders/:id/snooze` | `requireAuth` | Advances `remindAt` by `minutes` (clamped `1..1440`, defaulting to `profile.defaultSnoozeMinutes`) and resets status to `pending`. |
| `POST /api/categories` | `requireAuth` | Creates a user category with `HEX_COLOR_REGEX` (`#RRGGBB`) and icon validation. |
| `PATCH /api/categories/:id` | `requireAuth` | Updates category name, color hex, or icon (scoped to `userId`). |
| `DELETE /api/categories/:id` | `requireAuth` | Deletes a category; associated `task_lists.category_id` becomes `NULL` (`ON DELETE SET NULL`). |
| `PATCH /api/profile` | `requireAuth` | Updates display name, timezone, `HH:MM` quiet hours (`HHMM_REGEX`), and snooze default (`1..240` min). |
| `POST /api/push/subscribe` | `requireAuth` | Validates `https://` Web Push endpoint + `p256dh`/`auth` keys and upserts subscription. |
| `POST /api/push/test` | `requireAuth` | Dispatches a test Web Push payload to all subscribed devices for the user. |

*(Every `:id` parameter is validated with `UUID_REGEX` before querying Postgres, and Multer `LIMIT_FILE_SIZE` errors return HTTP `413`.)*

---

## 7. Architecture & Trade-Offs (Critical for Zolvit / Forward Deployed Engineer)

The Zolvit JD explicitly asks for: *"Good grasp of architecture: frontend, API, database, and the trade-offs between them."* Use these points directly:

1. **Structured JSON Schema (`responseSchema`) vs. Free-Text LLM Prompting**
   - *Choice:* Enforce strict JSON output via Gemini `responseSchema`.
   - *Trade-off:* Slightly less flexible if a document has unexpected extra fields, **but** eliminates brittle regex/JSON parsing failures in production and guarantees the React Confirmation Card renders predictably.
2. **Human-in-the-Loop Confirm Step vs. Immediate Auto-Save**
   - *Choice:* AI extraction (`/api/ingest/analyze`) is stateless and does not touch PostgreSQL; persistence only happens after confirmation (`/api/lists/confirm`), with an optional user-toggled `autoSaveOnScan` shortcut.
   - *Trade-off:* Adds one click by default, **but** prevents AI hallucinations (wrong exam date or misread handwriting) from polluting the database or firing bogus Web Push reminders.
3. **Client-Side Canvas Image Normalization vs. Server-Side Image Processing (`sharp`)**
   - *Choice:* Downscale/re-encode oversized photos in the browser via `<canvas>` (`src/utils/imageNormalize.ts`).
   - *Trade-off:* Uses a bit of client CPU, **but** avoids native C++ binary dependencies (`sharp`) on the server, reduces upload bandwidth over mobile networks, and keeps Express memory usage low under `multer.memoryStorage()`.
4. **In-Process `node-cron` Worker vs. External Job Queue (BullMQ / Cloud Tasks)**
   - *Choice:* Run a 60-second `node-cron` loop inside `server.ts`.
   - *Trade-off:* Zero extra infrastructure (no Redis/broker needed) so it ships fast. **Known limitation:** On Render's free tier, instances spin down after ~15 minutes of inactivity, pausing the in-process worker; in high-scale production, you'd extract `dispatchDueRemindersOnce()` into an external cron trigger or dedicated worker queue.
5. **Dual Storage (`localStorage` Guest Mode + PostgreSQL Cloud Mode)**
   - *Choice:* Mirror the `TaskList` / `TaskItem` model in `localStorage` for unauthenticated visitors and switch to PostgreSQL + Drizzle when signed in with Firebase.
   - *Trade-off:* Slightly duplicated client CRUD branches in `App.tsx`, **but** gives instant zero-friction onboarding (app works even offline or without DB keys) while preserving strict multi-user isolation on the server.
6. **Split-Origin Deployment (`Netlify` + `Render`) vs. Monolith**
   - *Choice:* Single repo supporting both monolith mode (`npm start`) and split mode (`netlify.toml` static CDN + `render.yaml` with `npm run start:api` / `--api-only` + `CORS_ORIGIN` allowlist + `VITE_API_URL`).
   - *Trade-off:* Requires explicit CORS headers and Supabase's IPv4 **Session Pooler** (since Render's outbound network is IPv4-only while Supabase's direct DB host is IPv6-only), **but** gives CDN edge caching for React static assets and independent scaling of the Node API.
7. **Drizzle ORM vs. Prisma / Raw `pg`**
   - *Choice:* Drizzle ORM on top of `pg.Pool`.
   - *Trade-off:* Less magic than Prisma, **but** zero heavy Rust query-engine binary (faster Render cold starts & smaller bundle) and SQL-transparent queries (`db.transaction`, partial indexes, explicit joins).

---

## 8. Likely Interview Questions & Sample Answers

1. **Q: Why did you choose PostgreSQL instead of MongoDB (MERN) for this app?**
   - *Answer:* Checklists, items, categories, and reminders have clear one-to-many relationships and transactional integrity requirements. For instance, toggling a single item must atomically dismiss its sub-reminder and check sibling items to auto-dismiss the parent list's batch reminder (`toggleTaskItem`). PostgreSQL with foreign-key cascades and ACID transactions prevents orphaned items or stale pending reminders cleanly. (I'm equally comfortable modeling this in MongoDB/Mongoose if embedded documents fit the access pattern, e.g., when reminders aren't queried independently across users.)
2. **Q: How do you protect your Gemini API key and user data?**
   - *Answer:* The Gemini SDK runs strictly on the Express backend (`src/server/gemini.ts`), never in browser bundles. Secrets live in `.env.local` (excluded in `.gitignore`) or host env vars (`sync: false` in `render.yaml`). Every user-data endpoint uses `requireAuth` (`src/middleware/auth.ts`) to cryptographically verify Firebase ID tokens and scopes every SQL query with `eq(table.userId, userId)` so users cannot read/delete another user's UUIDs (IDOR protection).
3. **Q: What happens if a user uploads a huge image or bad data?**
   - *Answer:* On the client, `CaptureModal.tsx` rejects files `> 25 MB` and non-image MIME types, and `normalizeImageForUpload` shrinks large images to max `1800px` JPEG before sending. On the server, `multer` enforces a `15 MB` cap (returning HTTP `413`), `gemini.ts` validates against `ALLOWED_IMAGE_MIMES`, and `server.ts` validates UUIDs, `#RRGGBB` hex colors, `HH:MM` quiet hours, and snooze bounds before touching Postgres.
4. **Q: How do you handle offline users or AI failures?**
   - *Answer:* The Service Worker (`public/sw.js`) caches the app shell so the UI loads offline (`useOnlineStatus.ts` shows an offline indicator). Unauthenticated workspaces persist in `localStorage`. If Gemini fails or the user is offline, `CaptureModal.tsx` surfaces the error cleanly without faking AI output and provides a one-click **"Quick Split"** manual fallback (`splitManualChecklistLines`).
5. **Q: Explain one subtle bug/deployment issue you solved in this project.**
   - *Answer:* Three real ones from this repo:
     1. **Password special characters in `DATABASE_URL`:** Standard `new URL(...)` breaks if a DB password contains unencoded `@` or `#`, so `src/db/connection.ts` implements a tolerant regex fallback matching the *last* `@host:port/db`.
     2. **IPv6 vs IPv4 on Render + Supabase:** Render's outbound network is IPv4-only while Supabase's direct DB endpoint is IPv6-only, requiring the IPv4 Session Pooler URI with SSL enabled (`resolveSslConfig`).
     3. **Quiet hours crossing midnight:** Checking `22:00` to `07:00` fails with a naive `start <= now < end` check, so `isWithinQuietHours()` handles overnight windows using `currentMinutes >= startMin || currentMinutes < endMin` in the user's IANA timezone.

---

## 9. Commands & Automated Tests Cheat Sheet

Run these anytime before your interview to verify everything works locally:

```powershell
# 1. Start full-stack dev server (Express + Vite middleware on port 3000)
npm run dev

# 2. Type-check entire TypeScript codebase (frontend + backend)
npm run lint

# 3. Run unit tests (10 tests in src/utils/smartBatching.test.ts)
npm test

# 4. Production frontend build (outputs dist/)
npm run build

# 5. Start API-only production server (Render mode)
npm run start:api

# 6. Push Drizzle schema to PostgreSQL
npm run db:push
```

**What `npm test` verifies (`src/utils/smartBatching.test.ts`):**
- Effective due date inheritance (`getEffectiveDueDate`)
- Item toggle + automatic `item_sub` & `list_batch` suppression (`applyItemToggleWithSuppression`)
- Smart bucket classification (`overdue`, `today`, `upcoming`, `completed`)
- Calendar day map generation (`buildCalendarDayMap`)
- Combined bucket + category + search filtering (`filterLists`)
- Overnight IANA timezone quiet-hours detection (`isWithinQuietHours`)
- Snooze calculation (`computeSnoozedTime`)
- Voice confirm command & manual split parsing (`isVoiceConfirmCommand`, `splitManualChecklistLines`)
- Category synonym matching & preset assignment (`resolveSuggestedCategory`)
- Auto-collapse threshold & preview summary (`shouldAutoCollapseChecklist`, `buildCollapsedPreviewSummary`)
