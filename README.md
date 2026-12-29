# ECHO

## Goal

A private, single-user personal web assistant that reads from Notion to organize tasks and daily schedules deterministically, answer questions with RAG over personal notes, and run active-recall study rounds with spaced repetition.

## Tech Stack

- **Backend:** Python 3.12 · FastAPI · `psycopg` (raw SQL, no ORM)
- **Database:** PostgreSQL 16 + `pgvector`
- **AI (text & embeddings):** Google Gemini API
- **Frontend:** React · TypeScript · Tailwind CSS
- **Infrastructure & networking:** Docker Compose (`127.0.0.1`) · Tailscale (`tailscale serve`)

## Architecture

Modular monolith using a lean **Hexagonal Architecture (Ports & Adapters)** on the backend and a **`features/`** layout on the frontend:

```text
backend/app/
  domain/          # Entities, value objects, pure rules, and ports (Protocol)
  application/     # Use cases (sync, tasks, chat/RAG, tutor)
  infrastructure/  # Adapters: Postgres (raw SQL), Notion (read-only), Gemini, security
  api/             # FastAPI routers, Pydantic DTOs, and dependency wiring
  main.py          # Composition root

frontend/src/
  features/        # chat, study, routine, sync
  shared/          # Base UI and HTTP client
```
