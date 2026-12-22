# Architecture

A high-level overview of how UaqytAI is built. This document describes the design at a
conceptual level and intentionally omits private implementation details.

![System architecture](../diagrams/system-architecture.png)

## Overview

UaqytAI is a monolithic **Python / FastAPI** application that serves two clients — a web app
and a mobile app — behind Cloudflare. The backend orchestrates AI providers, a document
generation engine, a database and a payment provider.

The guiding principle is **"a teacher's input in, a ready-to-use file out"**: most requests
turn a short description (subject, grade, topic) into a finished document, presentation,
assessment, game or video.

## Layers

### 1. Clients

- **Web app** — plain HTML, CSS and vanilla JavaScript, with no build step. Chosen for fast
  iteration and simple deployment.
- **Mobile app** — Flutter / Dart, one codebase for iOS and Android.

Both clients talk to the same REST API.

### 2. Edge

- **Cloudflare** provides HTTPS, CDN caching and a secure tunnel to the origin server, so the
  origin is never exposed directly.

### 3. Application — FastAPI backend

The core of the system. Responsibilities include:

- **Authentication & accounts** — sign-in, sessions and profiles.
- **Token billing** — a usage-based token balance; each AI action has a measured cost.
- **Content generation** — the endpoints that build lesson plans, assessments, worksheets,
  presentations, games, videos and spreadsheets.
- **Internationalization** — every response and document is available in Kazakh, Russian and English.
- **Background jobs** — long-running generation tasks (e.g. videos, long documents) run
  asynchronously so requests never time out.

### 4. Services & data

- **AI layer** — Anthropic Claude for the main generation tasks and Google Gemini for a subset
  of tasks. Each call's cost is measured and reflected in the user's token balance.
- **Document engine** — `python-docx`, `python-pptx` and `openpyxl` build Word, PowerPoint and
  Excel files; LibreOffice converts them to PDF server-side.
- **Database** — SQLite, keeping the deployment simple and portable.
- **Payments** — TipTop Pay for card payments and subscriptions.

## Canonical output

A core design rule: the same input must produce the **same result** on web, Android and iOS.
Visual content (presentations, games, videos) is rendered by a **shared renderer that runs on
the device**, with a server-side fallback when the device cannot render it. This keeps the
output identical across platforms rather than re-implementing it three times.

## Request lifecycle (example: a lesson plan)

1. The teacher submits a topic, subject and grade from the web or mobile client.
2. The request reaches the FastAPI backend through Cloudflare.
3. The backend checks the account and token balance, then builds a structured prompt.
4. The AI layer (Claude) returns structured lesson content.
5. The document engine renders it into a Word file on the official form; a PDF can be produced on demand.
6. The result is returned to the client and saved to the user's history.

## Design goals

- **Low time-to-value** — a finished artifact in a couple of minutes.
- **Cost transparency** — pay-per-use tokens, with real measured costs.
- **Consistency** — identical output across platforms.
- **Simplicity** — a small, maintainable stack suited to a solo-founder pace.
