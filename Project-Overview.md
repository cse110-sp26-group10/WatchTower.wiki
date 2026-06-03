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