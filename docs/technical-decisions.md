# Technical Decisions

A few of the engineering decisions behind UaqytAI and the reasoning for each.

## FastAPI + SQLite, no heavy infrastructure

As a solo founder, I optimized for speed of iteration and low operational overhead. FastAPI
gives async request handling and clean typed endpoints, and SQLite removes the need to run and
maintain a separate database server. The whole product runs on a single VPS behind Cloudflare.

**Trade-off:** SQLite fits the current scale well; the data layer is kept isolated so it can be
swapped for a client/server database if write concurrency ever requires it.

## Vanilla JavaScript on the web, no build step

The web client is plain HTML/CSS/JS. This keeps the frontend trivial to deploy (no bundler, no
build pipeline) and fast to change. Shared logic that must match across platforms is written
once and reused rather than duplicated per framework.

## Canonical output across web, Android and iOS

A hard rule: the same input produces the same result everywhere. Visual artifacts
(presentations, games, videos) are drawn by a **shared renderer that runs on the device**, with
a server-side fallback. This avoids three diverging implementations and guarantees a consistent
experience.

## Usage-based tokens priced on real cost

Instead of charging the theoretical worst case, each action's token cost is based on its
**measured** real cost. This matters for fairness and for the free tier: pricing on the worst
case made the assistant far too expensive and blocked new users, so costs were re-based on
actual measured usage.

## Long tasks run as background jobs

Some generation tasks (videos, long college documents) take longer than an edge-proxy request
timeout allows. These run as asynchronous **background jobs**: the request returns a job id and
the client polls for completion, so nothing is cut off mid-generation.

## Multiple AI providers

The main generation work runs on Anthropic Claude; a subset of tasks run on Google Gemini. Each
task is routed to the provider that fits it best, and every call's cost is tracked.

## Security basics

Standard hardening is applied at the application layer — HTTPS only (enforced at the edge),
secure session cookies with the `__Host-` prefix, security response headers, and strict
separation between public and privileged areas of the product. Secrets live only in the server
environment and never in the codebase.

## AI-assisted development

I use LLMs as part of my own workflow — to prototype quickly, review and debug code, and wire
components together. The architecture, the engineering decisions and the final quality are mine;
the AI is a tool that speeds up the work.
