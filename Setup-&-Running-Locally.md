# Setup & Running Locally

This guide details how to set up the WatchTower server with Supabase and execute database changes safely without drifting from production. 

The WatchTower server is a Node.js service that receives frontend tracker events and serves the monitoring dashboard. Data lives in a Supabase instance; the server communicates with it via `@supabase/supabase-js`. Switching between **local** and **remote** environments is handled strictly via `.env` flags—no code changes are required.

---

## 1. Environment Setup

### 1.1 Prerequisites
* **Node.js 20+**
* **Docker Desktop** — Installed and running (required to host local Supabase containers). [Download here](https://docs.docker.com/desktop/setup/install).
* **Supabase CLI** — Managed as a repository developer dependency. You do not need to install it globally; interface with it using `npx supabase ...`.

### 1.2 Install Dependencies
Execute the initial installations from your terminal:
```bash
# Run from the repository root to install the Supabase CLI
npm install                              

# Navigate to the server directory and install runtime engines (supabase-js, dotenv, ws)
cd src/prototype/server && npm install