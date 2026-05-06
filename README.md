# 🌸 FemmeFlow

> An AI-powered period & hormonal health companion — built with Gen AI at its core.

FemmeFlow transforms period tracking from a passive calendar into an intelligent health platform. It combines a RAG-grounded conversational AI companion, longitudinal symptom analysis, and personalised cycle-phase coaching — all in a privacy-first web app.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the App](#running-the-app)
- [AI Architecture](#ai-architecture)
- [Key Features](#key-features)
- [Safety & Compliance](#safety--compliance)
- [Contributing](#contributing)
- [Roadmap](#roadmap)

---

## Overview

FemmeFlow is a **React** web application backed by a **FastAPI** Python server. The Gen AI layer is built in Python, using the **Claude API** for the conversational companion, **Pinecone** for medical knowledge retrieval (RAG), and **Celery** for async background jobs like nightly symptom flag scans.

The project is structured as a **Turborepo monorepo** — one repo, shared types, independent deployable services.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Web app | React + TypeScript + Vite |
| Styling | Tailwind CSS |
| Backend API | FastAPI (Python 3.11+) |
| AI / LLM | Anthropic Claude API (`claude-sonnet-4-6`) |
| Vector store | Pinecone (RAG knowledge retrieval) |
| Database | PostgreSQL (user data, cycle logs) |
| Cache | Redis |
| Async jobs | Celery + Redis broker |
| Monorepo tooling | Turborepo |
| Infra | Terraform + Kubernetes + GitHub Actions |
| PDF generation | WeasyPrint |

---

## Project Structure

```
femmeflow/
├── apps/
│   └── web/                          # React + Vite web app
│       └── src/
│           ├── pages/                # Home, Chat, CycleLog, Insights, Profile, DoctorReport
│           ├── components/           # ChatBubble, HeadsUpCard, PhaseIndicator, CycleCalendar
│           ├── hooks/                # useCompanion, useCycleData, useUserProfile
│           ├── router/               # React Router v6 routes + protected route wrapper
│           ├── store/                # Zustand state slices (auth, cycle, chat, profile)
│           ├── services/             # API client wrappers (companionAPI, cycleAPI, reportAPI)
│           ├── styles/               # Global CSS, Tailwind config
│           └── main.tsx
│
├── services/
│   ├── api/                      # FastAPI backend
│   │   ├── routers/              # companion.py, cycle.py, reports.py, users.py
│   │   ├── models/               # Pydantic + SQLAlchemy models
│   │   ├── middleware/           # Auth, rate limiter, PII redaction
│   │   └── main.py
│   │
│   ├── ai/                       # Gen AI core (Python)
│   │   ├── companion/            # Chat orchestrator, prompt builder, streamer
│   │   ├── rag/                  # Retriever, reranker, ingestion scripts
│   │   ├── memory/               # Health profile store + semantic memory
│   │   ├── safety/               # Guardrails, escalation, content filter
│   │   ├── flagging/             # Symptom pattern detection (PCOS, endo, etc.)
│   │   ├── reports/              # Doctor-ready PDF report generator
│   │   └── prompts/              # Versioned prompt templates (.jinja2)
│   │
│   └── worker/                   # Celery async jobs (nightly flag scan, etc.)
│
├── packages/
│   ├── shared-types/             # TypeScript types shared across apps
│   └── knowledge-base/           # Medical source PDFs + ingestion scripts
│
├── infrastructure/
│   ├── terraform/
│   ├── k8s/
│   ├── docker/
│   └── ci/                       # GitHub Actions workflows
│
├── tests/
│   ├── ai/                       # Unit tests: RAG, guardrails, flag engine
│   ├── api/                      # Integration tests
│   └── e2e/                          # Playwright web E2E tests
│
├── docs/
│   ├── architecture.md
│   ├── ai-safety-guidelines.md
│   └── medical-review-log.md
│
├── docker-compose.yml
├── turbo.json
└── README.md                     # ← you are here
```

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- **Node.js** v20+
- **Python** 3.11+
- **Docker & Docker Compose**
- **Poetry** (Python dependency manager) — `pip install poetry`

### Clone the repo

```bash
git clone https://github.com/your-org/femmeflow.git
cd femmeflow
```

### Install dependencies

```bash
# Install all JS/TS dependencies (monorepo root + all packages)
npm install

# Install Python dependencies for the API
cd services/api && poetry install

# Install Python dependencies for the AI layer
cd ../ai && poetry install
```

---

## Environment Variables

Copy the example env file and fill in your keys:

```bash
cp .env.example .env
```

## Running the App

### Full stack with Docker (recommended for first run)

```bash
docker-compose up --build
```

This starts: PostgreSQL, Redis, FastAPI server (port `8000`), and the Celery worker.

### Web app

```bash
cd apps/web
npm run dev
```

App available at `http://localhost:5173`.

### Backend API only

```bash
cd services/api
poetry run uvicorn main:app --reload --port 8000
```

API docs available at `http://localhost:8000/docs` (Swagger UI).

### Run tests

```bash
# Python tests (AI unit + API integration)
cd services/ai && poetry run pytest ../tests/ai/
cd services/api && poetry run pytest ../tests/api/

# Web E2E (Playwright)
cd apps/web && npx playwright test
```

---

## AI Architecture

The AI Health Companion is built on a three-layer pipeline that runs on every chat turn:

```
User message
     │
     ▼
 1. Memory injection
    └─ Fetch relevant health profile + past conversation summaries
     │
     ▼
 2. RAG retrieval
    └─ Hybrid search (dense + BM25) against medical knowledge base (Pinecone)
    └─ Rerank top-10 → top-5 chunks
     │
     ▼
 3. Prompt assembly
    └─ System prompt + user profile + retrieved context + conversation history
     │
     ▼
 4. LLM call (Claude)
    └─ Streamed response via Server-Sent Events
     │
     ▼
 5. Safety guardrails
    └─ No-diagnosis check, emergency escalation, mental health detection
     │
     ▼
 6. Memory update
    └─ Summarise and embed turn into semantic memory store
     │
     ▼
Streamed response → web app
```

### Knowledge base ingestion

Medical guidelines (ACOG, NHS, WHO) are chunked, embedded, and upserted into Pinecone:

```bash
cd packages/knowledge-base
python scripts/ingest.py --source sources/acog_guidelines.pdf
```

Run this script whenever the knowledge base is updated (quarterly, or after medical board review).

---

## Key Features

| Feature | Status | Description |
|---|---|---|
| AI Health Companion | 🚧 In progress | RAG-grounded conversational chat with cycle context |
| Cycle logging | 🚧 In progress | Log flow, symptoms, mood, energy |
| Predictive insights | 📋 Planned | PMS window, fertile day, energy dip forecasts |
| Symptom flagging | 📋 Planned | PCOS, endometriosis, thyroid pattern detection |
| Doctor-ready reports | 📋 Planned | AI-generated PDF health summaries |
| Voice input | 📋 Planned (v1.1) | Speech-to-text symptom logging via Web Speech API |
| PWA support | 📋 Planned (v1.2) | Installable progressive web app for offline access |

---

## Safety & Compliance

FemmeFlow is a health-adjacent product. The AI layer is built with the following non-negotiable rules — enforced in `services/ai/safety/guardrails.py`:

1. **No diagnosis** — the companion never says "you have X". It observes, flags, and refers.
2. **Emergency escalation** — acute symptom patterns (severe pain, haemorrhage signals) trigger immediate emergency resource display.
3. **Mental health handoff** — distress signals are caught and handed off to crisis resources; the AI does not continue the conversation as normal.
4. **Source grounding** — clinical responses must trace to a retrieved document. Base LLM generalisation is blocked for medical claims.
5. **Medical review** — all guardrail rules and flag criteria reviewed quarterly by a medical advisory board.
6. **Data privacy** — sensitive health data encrypted at rest and in transit. Minimal PII in cloud. DPDP Act (India) compliant.

> This app is **not a medical device** and does not provide medical advice. All outputs should be discussed with a qualified healthcare provider.

---

## Contributing

1. Fork the repo and create your branch: `git checkout -b feature/your-feature`
2. Make your changes and write tests
3. Run linting: `npm run lint` and `poetry run ruff check .`
4. Open a pull request with a clear description

For AI/clinical changes, tag a reviewer from the medical advisory team. All changes to `services/ai/safety/` and `packages/knowledge-base/` require clinical sign-off before merge.

---

<p align="center">
  Built with ❤️ for women's health &nbsp;·&nbsp; <a href="docs/architecture.md">Architecture docs</a> &nbsp;·&nbsp; <a href="docs/ai-safety-guidelines.md">AI safety guidelines</a>
</p>
