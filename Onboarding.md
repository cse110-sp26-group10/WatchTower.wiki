# Developer Onboarding

Everything a new developer needs to know to get up and running on WatchTower and start contributing.

---

## 1. Prerequisites

Before cloning the repo, make sure you have the following installed:

- **Node.js 20+** — the server and all tooling require it
- **Docker Desktop** — required for running Supabase locally ([install here](https://docs.docker.com/desktop/setup/install))
- **VS Code** with the **Live Server** extension — for serving the dashboard locally
- **Git**

---

## 2. Clone and Install

```bash
git clone https://github.com/cse110-sp26-group10/WatchTower.git
cd WatchTower
npm install                        # installs Supabase CLI and dev tooling at repo root
cd src/app/server && npm install   # installs server dependencies (supabase-js, dotenv, etc.)
cd ../../..                        # back to repo root
```

---

## 3. Set Up Supabase Locally

WatchTower uses Supabase as its database and auth provider. You can run it locally with Docker.

```bash
npx supabase start       # first run pulls Docker images — takes a few minutes
npx supabase status      # prints local URLs and API keys once running
```

Key local URLs once running:
- **Studio (DB dashboard UI):** http://127.0.0.1:54323
- **API endpoint:** http://127.0.0.1:54321
- **Mailpit (test emails):** http://127.0.0.1:54324

### Configure `.env`

Copy `.env.example` to `.env` inside `src/app/server/`:

```
# Local (values from `npx supabase status`)
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_SERVICE_ROLE_KEY=<the service_role / "Secret" key from supabase status>

# Remote (comment out local above, uncomment these for remote)
# SUPABASE_URL=https://ghlddzvbhbztilheeuai.supabase.co
# SUPABASE_SERVICE_ROLE_KEY=<service_role key from Supabase dashboard → Settings → API>

# Email notifications (Gmail SMTP via NodeMailer)
# Without these, email alerts are skipped and push notifications still work.
SMTP_USER=your.alerts@gmail.com
SMTP_PASS=your16charapppassword
SMTP_FROM=WatchTower <your.alerts@gmail.com>
```

> Use the **service_role** key, not the anon key — all tables have RLS enabled so the anon key gets blocked.

#### Getting a Gmail App Password for SMTP

The server sends email alerts over Gmail SMTP. Gmail requires an **App Password** (not your regular password) when 2FA is enabled:

1. Create (or designate) a Google account for WatchTower alerts.
2. Enable **2-Step Verification** — Google account → Security → 2-Step Verification.
3. Generate an App Password — Google account → Security → 2-Step Verification → **App passwords** → create one named "WatchTower".
4. Copy the 16-character password (no spaces) into `SMTP_PASS`.
5. Set `SMTP_USER` and `SMTP_FROM` to the Gmail address of that account.

---

## 4. Run the Server

```bash
cd src/app/server
npm start               # server starts on port 8080
```

Quick sanity check:
```bash
curl http://localhost:8080/api/events   # should return [] until events exist
```

---

## 5. Run the Dashboard

The dashboard is a vanilla JS SPA — it needs to be served (not opened as a file).

1. Open the repo in VS Code
2. Right-click `src/app/dashboard/index.html` → **Open with Live Server**
3. Navigate to `http://127.0.0.1:5500/src/app/dashboard/index.html`
4. Log in with the seeded test user (credentials in `supabase/seed.sql`)

The dashboard polls the server every 5 seconds once logged in.

---

## 6. Run the Test App

The test app is a fake clothing store used to generate tracker events for development.

1. Right-click `src/test-app/index.html` → **Open with Live Server** (use a different port than the dashboard)
2. Browse around, trigger errors using the error buttons on each page
3. Watch events appear in Studio (`http://127.0.0.1:54323`) or on the dashboard

---

## 7. Run Tests

```bash
# Unit tests (Vitest)
npm test

# E2E tests (Playwright) — requires server + dashboard to be running
npm run test:e2e
```

CI runs both automatically on every push to `main` and on all PRs targeting `main`.

---

## 8. How the Codebase is Organized

```
src/
├── app/
│   ├── dashboard/              # Frontend SPA
│   │   └── assets/scripts/
│   │       ├── main.js         # App entry point — auth gate, shell, router
│   │       ├── core/
│   │       │   └── data-store.js   # All data access + server calls
│   │       ├── pages/          # One JS file per route (home, errors, feedback, etc.)
│   │       └── components/     # Reusable web components (sidebar, topbar, cards, etc.)
│   ├── server/
│   │   ├── server.js           # Main Node.js request handler — all API routes
│   │   └── assets/
│   │       ├── db.js           # Supabase dbHelper — all DB read/write operations
│   │       └── notify.js       # Email (NodeMailer) and ntfy notification logic
│   └── tracker/
│       └── assets/tracker.js   # Lightweight client-side script embedded in monitored sites
├── test-app/                   # Fake storefront for generating test events
└── filters.js                  # Shared event filter utilities
```

---

## 9. Key Concepts

### Data Flow
```
Monitored site (tracker.js)
        ↓  POST /api/log  (Bearer API key)
  Node.js server (server.js)
        ↓  supabase-js
  Supabase PostgreSQL

  Dashboard SPA (data-store.js polls every 5s)
        ↓  GET /api/events, /api/uptime, etc.
  Node.js server (server.js)
        ↓  supabase-js
  Supabase PostgreSQL
```

### Authentication
- Users log in via **Supabase Auth** (email + password)
- Sessions are managed via HttpOnly cookies handled by the Supabase client
- Each project has an **API key** (UUID) that the tracker uses to send events — separate from user auth

### Projects and Permissions
- A user can own or be shared into multiple projects
- Permission levels: **Owner**, **Co-Owner**, **Viewer**
- The project filter in the top bar scopes all dashboard cards to the selected project
- **Note:** Project sharing is not yet exposed in the dashboard UI — it must be performed by sending HTTP requests manually (e.g. via the browser console or a tool like curl/Postman)

### Notifications
- When a monitored site goes down or error thresholds are exceeded, the server sends:
  - An **email** via NodeMailer (Gmail SMTP) with a full HTML incident report
  - A **push notification** via ntfy (topic prefixed with `WatchTower_`, followed by a UUID associated with the user's account)

---

## 10. Development Workflow

### Branching
- Branch off `main` for all new work: `git checkout -b feat/your-feature`
- Open a PR into `main` when ready
- PRs with more than 300 lines of code require a human code review

### Commits
Follow [Conventional Commits](https://www.conventionalcommits.org/) format:
```
feat: add project sharing with permission levels
fix: UUID regex to comply with Supabase format
docs: update sprint 4 stand-up notes
```

### CI Pipeline
Every push runs:
1. **ESLint** — JS linting
2. **HTML Validate** — HTML linting
3. **Stylelint** — CSS linting
4. **Vitest** — unit tests
5. **Playwright** — E2E tests
6. **npm audit** — dependency security check
7. **Prettier** — formatting check

All checks must pass before merging.

### Making Database Changes
Always work locally, then capture changes as a migration:
```bash
# 1. Make changes in Studio (http://127.0.0.1:54323)
# 2. Export to a migration file
npx supabase db diff -f your_migration_name
# 3. Verify from a cold start
npx supabase db reset
# 4. Commit the file under supabase/migrations/ and open a PR
```

**Never edit the remote Supabase database directly.**

---

## 11. Core Documentation

| Document | What it covers |
|----------|----------------|
| [MVP Definition](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/MVP_DEFINITION.md) | Feature scope and what's in/out of the MVP |
| [Technical Spec](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/TECHNICAL_SPEC.md) | Full stack, architecture, and process requirements |
| [Changelog](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/CHANGELOG.md) | Full version history (SemVer) |
| [GenAI Disclosure Log](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/GENAI.md) | All AI-assisted code and content |
| [ADR 001 — Vanilla JS](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/adr/001-use-vanilla-html-css-js.md) | Why no frameworks |
| [ADR 004 — PostgreSQL](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/adr/004-use-postgre-sql-for-database.md) | Original DB decision |
| [ADR 006 — Supabase](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/adr/006-use-supabase-for-database.md) | Why Supabase over raw PostgreSQL |
| [ADR 007 — Notifications](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/adr/007-use-email-and-ntfy-for-notifications.md) | Why NodeMailer + ntfy |
| [ADR 008 — Supabase Auth](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/adr/008-use-supabase-for-user-auth.md) | Why Supabase Auth over custom JWT |
| [All ADRs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/docs/adr) | Full list of architecture decisions |
| [Tracker Integration Guide](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/user/tracker-integration.md) | How to embed the tracker in a monitored site |
| [Testing Plan](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/testing/testing-plan.md) | Unit and E2E testing strategy |
| [CI Plan](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/process/ci-plan.md) | CI/CD pipeline documentation |
| [Sprint Docs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/admin/sprints) | All sprint planning, stand-ups, reviews, retros |
| [Design Brief](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/ucd/design-brief.md) | UX/design intent and direction |
| [User Personas](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/ucd/personas.md) | Target user profiles |
| [User Stories](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/ucd/user-stories.md) | Feature requirements from a user perspective |
