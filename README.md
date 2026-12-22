# UaqytAI — AI-Powered Educational Platform

> Helping teachers in Kazakhstan spend less time on paperwork and more time with students.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/Anthropic%20Claude-D97757?logo=anthropic&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Status](https://img.shields.io/badge/status-live-2E9E4F)

**🌐 Live product:** [uaqyt.online](https://uaqyt.online)

![UaqytAI landing](screenshots/landing.png)

---

## Overview

**UaqytAI** is an AI-powered educational platform built for schoolteachers and college
instructors in Kazakhstan. It automates lesson preparation and helps educators create
learning materials aligned with the national curriculum — in **Kazakh, Russian and English**.

A teacher describes a topic, and the platform generates ready-to-use documents, presentations,
assessments, games and video lessons in minutes instead of hours.

> This repository is a **public showcase**. It documents the product and its architecture —
> it does **not** contain the private application source code, credentials, user data or
> confidential business information. See [Privacy & Security](#privacy--security).

---

## Key Features

- 📝 **AI-generated lesson plans and assessments** on the official national forms.
- 📄 **Automated document generation** — Word, PowerPoint and Excel, with server-side PDF export.
- 🎞️ **AI presentations and video lessons** with ready-made designs and voice-over.
- 🎮 **15+ interactive educational games** — quizzes, duels, crosswords and more, with live play by QR code.
- 🧪 **3D models and interactive simulations** for science lessons.
- 🤖 **A built-in AI assistant** that explains topics, drafts tests and suggests lesson ideas.
- 🌍 **Multilingual** — Kazakh, Russian and English, with proper school terminology.

A full breakdown is in [`docs/features.md`](docs/features.md).

---

## Screenshots

### Inside the app

**AI assistant & workspace** — one place for every lesson material:

![Workspace](screenshots/app-overview.png)

**Lesson generator** — a topic in, a ready Word lesson plan out:

![Lesson generator](screenshots/lesson-generator.png)

| Educational games | Presentation designs |
|---|---|
| ![Games](screenshots/educational-games.png) | ![Presentations](screenshots/presentations.png) |

### Public website

| Features | Pricing |
|---|---|
| ![Features](screenshots/features.png) | ![Pricing](screenshots/pricing.png) |

*In-app screenshots are from a local demo instance with a demo account and contain no real user data. Website screenshots are from the live public site.*

---

## System Architecture

![System architecture](diagrams/system-architecture.png)

The platform is a **Python / FastAPI** backend serving a vanilla-JS web app and a Flutter
mobile app through Cloudflare. It integrates multiple AI providers, a document-generation
engine and card payments. A detailed write-up is in [`docs/architecture.md`](docs/architecture.md).

### Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python · FastAPI · Uvicorn · SQLite |
| **AI Integration** | Anthropic Claude API · Google Gemini API |
| **Frontend** | HTML · CSS · Vanilla JavaScript |
| **Mobile** | Flutter · Dart (iOS & Android) |
| **Document Processing** | python-docx · python-pptx · openpyxl · LibreOffice |
| **Infrastructure** | Netcup VPS · Cloudflare Tunnel · TipTop Pay |
| **Tooling** | Git · GitHub |

---

## My Role

As **Founder & AI Developer**, I work end to end on the product:

- Technical architecture and product development.
- Backend services and REST API design.
- LLM integration and AI-powered content workflows.
- Document generation and automation.
- Application deployment and infrastructure.
- AI-assisted development — using LLMs to speed up prototyping, code review, debugging and
  integration, while owning the architecture and engineering decisions myself.

Key engineering decisions are documented in [`docs/technical-decisions.md`](docs/technical-decisions.md).

---

## Project Impact

- 👥 **130 users** during the first two months.
- 💳 **6 paying subscribers** during the first two months.
- 🏫 Built for educators across Kazakhstan.

---

## Technology Highlights

`Python` · `FastAPI` · `LLM APIs` · `Claude` · `Gemini` · `SQLite` · `Flutter` · `Cloudflare`

---

## Privacy & Security

This repository is a **public project showcase**. It intentionally does **not** contain:

- the private application source code,
- production credentials, API keys or environment files,
- user data or any personal information,
- confidential business or infrastructure details.

All screenshots are taken from publicly accessible pages of the live website.

---

## Links

- 🌐 **Website:** [uaqyt.online](https://uaqyt.online)
- 👤 **Developer:** Serik Kurmashev
- 💻 **GitHub:** [github.com/skb014](https://github.com/skb014)
