# WatchTower Developer Wiki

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
1.  **The Server:** A lightweight Node.js engine running on port `8080` that handles data ingestion, ingestion validation, and communication with the cloud layer.
2.  **The Database:** Managed via Supabase (PostgreSQL), utilizing Row Level Security (RLS) to enforce data integrity.
3.  **The Dashboard:** A lean, vanilla JavaScript single-page application (SPA) optimized to render telemetry streams with zero framework overhead.

---

## Team

| Name | GitHub |
|------|--------|
| Nicole Sutedja | [@nicolesutedja](https://github.com/nicolesutedja) |
| Evan Marriott | [@evangmarriott](https://github.com/evangmarriott) |
| Aron Wu | [@arw008-droid](https://github.com/arw008-droid) |
| Bethany Miyamoto | [@b3-m0](https://github.com/b3-m0) |
| Jensen Guo | [@jguo55](https://github.com/jguo55) |
| Kaley Chung | [@chungkaley](https://github.com/chungkaley) |
| Xuanye Wang | [@KeeevinW](https://github.com/KeeevinW) |
| Benedict Luis | [@bluis1](https://github.com/bluis1) |
| Han Yang-Lin | [@hyanglin0](https://github.com/hyanglin0) |
| Prakhar Shah | [@prs-016](https://github.com/prs-016) |

---

## Key Documentation

| Document | Description |
|----------|-------------|
| [MVP Definition](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/MVP_DEFINITION.md) | Scope and feature boundaries for the minimum viable product |
| [Technical Spec](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/TECHNICAL_SPEC.md) | Full stack, architecture, and process requirements |
| [Changelog](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/CHANGELOG.md) | Version history using Semantic Versioning |
| [GenAI Disclosure Log](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/specs/GENAI.md) | All AI-assisted code and content disclosed here |
| [ADRs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/docs/adr) | Architecture Decision Records in MADR format |
| [Sprint Docs](https://github.com/cse110-sp26-group10/WatchTower/tree/main/admin/sprints) | Sprint planning, stand-ups, reviews, and retrospectives |
| [Tracker Integration Guide](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/user/tracker-integration.md) | How to embed the WatchTower tracker in a web app |
| [Testing Plan](https://github.com/cse110-sp26-group10/WatchTower/blob/main/docs/testing/testing-plan.md) | Unit and E2E testing strategy |

---

## Design Resources

The WatchTower design artifacts, including lo-fi wireframes, high-fi wireframes, user personas, research infographics, and style guides, are maintained in Figma.

Figma Workspace: https://www.figma.com/design/rFF9NQnwunN9XZw9jF6BNm/WatchTower-Product---Design?node-id=102-2&p=f&t=iDh4jg6S2oQpA3v6-0

Contents:

Lo-Fi Wireframes
High-Fi Wireframes
User Personas
Research Infographics
Style Guide & Design System

---

## Active Branches

| Branch | Description |
|--------|-------------|
| `main` | Stable, production-ready code |
| `feat/new-dash-prototype` | Dashboard SPA development (actively merging into main) |
| `feat/ui-polish` | UI polish and visual refinements |