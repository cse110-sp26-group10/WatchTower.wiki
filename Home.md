<html><head></head><body><h1>WatchTower Developer Wiki</h1>
<p>Welcome to the internal developer documentation for <strong>WatchTower</strong>, a centralized observability system for tracking errors, performance degradation, and user signals.
This project was built for <strong>CSE 110 Spring 2026 at UC San Diego</strong> by Team 10x Devs.</p>
<hr>
<h2>Project Overview</h2>
<p>WatchTower is a self-hosted observability dashboard that collects and displays real-time application telemetry:</p>
<ul>
<li><strong>Errors:</strong> Uncaught JavaScript exceptions captured with severity tiers and stack trace contexts.</li>
<li><strong>Page Loads:</strong> Navigation timing data and front-end load performance metrics.</li>
<li><strong>Clicks:</strong> User interaction signals tracked alongside input delay (responsiveness).</li>
<li><strong>Surveys:</strong> In-app Net Promoter Score (NPS) and star-rating feedback mechanisms.</li>
<li><strong>Uptime:</strong> Periodic, automated HTTP health checks for monitored external systems.</li>
</ul>
<h3>System Architecture At a Glance</h3>
<p>The ecosystem is split into three core moving parts:</p>
<ol>
<li><strong>The Server:</strong> A lightweight Node.js engine running on port <code>8080</code> that handles data ingestion, ingestion validation, and communication with the cloud layer.</li>
<li><strong>The Database:</strong> Managed via Supabase (PostgreSQL), utilizing Row Level Security (RLS) to enforce data integrity.</li>
<li><strong>The Dashboard:</strong> A lean, vanilla JavaScript single-page application (SPA) optimized to render telemetry streams with zero framework overhead.</li>
</ol>
<h3>Data Flow</h3>
<p>The Dashboard SPA communicates exclusively with the Node.js server — it does <strong>not</strong> interact with Supabase directly. The Node.js server is solely responsible for all Supabase PostgreSQL operations (reads and writes). If reviewing the data flow chart, note that any appearance of the Dashboard SPA fetching data directly from Supabase is a misrepresentation; all database access is proxied through the server.</p>
<hr>
<h2>Team</h2>

Name | GitHub
-- | --
Nicole Sutedja | @nicolesutedja
Evan Marriott | @evangmarriott
Aron Wu | @arw008-droid
Bethany Miyamoto | @b3-m0
Jensen Guo | @jguo55
Kaley Chung | @chungkaley
Xuanye Wang | @KeeevinW
Benedict Luis | @bluis1
Han Yang-Lin | @hyanglin0
Prakhar Shah | @prs-016

</body></html># WatchTower Developer Wiki
Welcome to the internal developer documentation for **WatchTower**, a centralized observability system for tracking errors, performance degradation, and user signals.
This project was built for **CSE 110 Spring 2026 at UC San Diego** by Team 10x Devs.

---

## Project Overview
WatchTower is a self-hosted observability dashboard that collects and displays real-time application telemetry:
* **Errors:** Uncaught JavaScript exceptions captured with severity tiers and stack trace contexts.
* **Page Loads:** Navigation timing data and front-end load performance metrics.
* **Clicks:** User interaction signals tracked alongside input delay (responsiveness).
* **Surveys:** In-app Net Promoter Score (NPS) and star-rating feedback mechanisms.
* **Uptime:** Periodic, automated HTTP health checks for monitored external systems.

### System Architecture At a Glance
The ecosystem is split into three core moving parts:

1. **The Server:** A lightweight Node.js engine running on port `8080` that handles data ingestion, ingestion validation, and communication with the cloud layer.
2. **The Database:** Managed via Supabase (PostgreSQL), utilizing Row Level Security (RLS) to enforce data integrity.
3. **The Dashboard:** A lean, vanilla JavaScript single-page application (SPA) optimized to render telemetry streams with zero framework overhead.

### Data Flow
The Dashboard SPA communicates exclusively with the Node.js server — it does **not** interact with Supabase directly. The Node.js server is solely responsible for all Supabase PostgreSQL operations (reads and writes). If reviewing the data flow chart, note that any appearance of the Dashboard SPA fetching data directly from Supabase is a misrepresentation; all database access is proxied through the server.

---

## Team

| Name | GitHub |
|------|--------|
| Nicole Sutedja | [[@nicolesutedja](https://github.com/nicolesutedja)](https://github.com/nicolesutedja) |
| Evan Marriott | [[@evangmarriott](https://github.com/evangmarriott)](https://github.com/evangmarriott) |
| Aron Wu | [[@arw008-droid](https://github.com/arw008-droid)](https://github.com/arw008-droid) |
| Bethany Miyamoto | [[@b3-m0](https://github.com/b3-m0)](https://github.com/b3-m0) |
| Jensen Guo | [[@jguo55](https://github.com/jguo55)](https://github.com/jguo55) |
| Kaley Chung | [[@chungkaley](https://github.com/chungkaley)](https://github.com/chungkaley) |
| Xuanye Wang | [[@KeeevinW](https://github.com/KeeevinW)](https://github.com/KeeevinW) |
| Benedict Luis | [[@bluis1](https://github.com/bluis1)](https://github.com/bluis1) |
| Han Yang-Lin | [[@hyanglin0](https://github.com/hyanglin0)](https://github.com/hyanglin0) |
| Prakhar Shah | [[@prs-016](https://github.com/prs-016)](https://github.com/prs-016) |

---

## Key Documentation

| Document | Description |
|----------|-------------|
| [[MVP Definition](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/MVP_DEFINITION.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/MVP_DEFINITION.md) | Scope and feature boundaries for the minimum viable product |
| [[Technical Spec](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/TECHNICAL_SPEC.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/TECHNICAL_SPEC.md) | Full stack, architecture, and process requirements |
| [[Changelog](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/CHANGELOG.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/CHANGELOG.md) | Version history using Semantic Versioning |
| [[GenAI Disclosure Log](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/GENAI.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/GENAI.md) | All AI-assisted code and content disclosed here |
| [[ADRs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/docs/adr)](https://github.com/cse110-sp26-group10/WatchTower/tree/main/docs/adr) | Architecture Decision Records in MADR format |
| [[Sprint Docs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/admin/sprints)](https://github.com/cse110-sp26-group10/WatchTower/tree/main/admin/sprints) | Sprint planning, stand-ups, reviews, and retrospectives |
| [[Tracker Integration Guide](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/user/tracker-integration.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/user/tracker-integration.md) | How to embed the WatchTower tracker in a web app |
| [[Testing Plan](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/testing/testing-plan.md)](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/testing/testing-plan.md) | Unit and E2E testing strategy |

---

## Environment Configuration
The `.env` file requires the following variables for email notification support:

| Variable | Description |
|----------|-------------|
| `SMTP_USER` | The Gmail address used to send email notifications |
| `SMTP_PASS` | The 16-digit app password generated for the account |
| `SMTP_FROM` | The sender address shown in outgoing notification emails (often the same as `SMTP_USER`) |

### Setting Up a Gmail Account for SMTP
To obtain these credentials:
1. **Create a Google Account** (or use an existing one designated for WatchTower notifications).
2. **Enable 2-Step Verification** on the account via [[Google Account Security Settings](https://myaccount.google.com/security)](https://myaccount.google.com/security).
3. **Generate an App Password:** Navigate to your Google Account → Security → App Passwords. Name the app (e.g., "WatchTower") and copy the generated 16-digit password — this becomes your `SMTP_PASS`. Note that App Passwords are only available once 2FA is enabled.

---

## Design Resources
The WatchTower design artifacts, including lo-fi wireframes, high-fi wireframes, user personas, research infographics, and style guides, are maintained in Figma.

Figma Workspace: https://tinyurl.com/4hcp36yr

Contents:
* Lo-Fi Wireframes
* High-Fi Wireframes
* User Personas Infographics
* Research Infographics
* Style Guide

---

## Notifications
WatchTower uses [[ntfy](https://ntfy.sh/)](https://ntfy.sh) for push notifications. The topic prefix is `WatchTower_` (underscore, not a forward slash). The full topic name follows the format `WatchTower_<uuid>`, where the UUID is unique to each user's account in the system.

Example topic: `WatchTower_550e8400-e29b-41d4-a716-446655440000`

---

## Project Permissions & Sharing
> ⚠️ **Extra Feature — Limited UI Support**

Project sharing/permissions is implemented as an extra feature but is **not currently accessible through the dashboard UI**. Sharing can only be performed by sending HTTP requests manually (e.g., via the browser console or a tool like `curl`/Postman). There is no in-dashboard sharing workflow at this time.

---

## Active Branches

| Branch | Description |
|--------|-------------|
| `main` | Stable, production-ready code |