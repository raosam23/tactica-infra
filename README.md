# Tactica Infra

Docker Compose setup to run the Tactica **backend** and **frontend** together.

This folder does not contain application code. It builds images from the sibling `backend/` and `frontend/` repos and wires them for local Docker use.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + Compose v2)
- Sibling folders next to this repo:
  - `../backend` — FastAPI + AutoGen API
  - `../frontend` — Next.js app
- A populated `../backend/.env` (same file you use for local non-Docker runs)
- Neon Postgres — **not** started by Compose. `DATABASE_URL` in `backend/.env` points at Neon.

Expected layout:

```text
Tactica/
├── backend/          # has Dockerfile + .env
├── frontend/         # has Dockerfile
└── infra/            # this repo (docker-compose.yml)
```

## What Compose runs

| Service    | Host URL                 | Notes                                                       |
|------------|--------------------------|-------------------------------------------------------------|
| `backend`  | http://localhost:8000    | Runs Alembic migrations, then Uvicorn                       |
| `frontend` | http://localhost:3000    | Built with `NEXT_PUBLIC_API_URL=http://localhost:8000/api` |

No Postgres container. Database is Neon.

## Backend env

Compose loads secrets from:

```text
../backend/.env
```

You do **not** need a separate `infra/.env` for the default setup.

Required variables are whatever the backend already expects (`DATABASE_URL`, `SECRET_KEY`, `OPENAI_API_KEY`, `TAVILY_API_KEY`, `ALLOWED_ORIGINS`, etc.). For browser access to the Dockerized frontend, keep:

```text
ALLOWED_ORIGINS=["http://localhost:3000"]
```

## Start

From this directory:

```bash
cd infra
docker compose up --build
```

Detach (background):

```bash
docker compose up --build -d
```

## Stop

Foreground (same terminal as `up`): `Ctrl+C`

Or:

```bash
docker compose down
```

## Useful commands

```bash
# Logs
docker compose logs -f
docker compose logs -f backend
docker compose logs -f frontend

# Rebuild one service
docker compose up --build backend
docker compose up --build frontend

# Shell into a running container
docker compose exec backend sh
docker compose exec frontend sh
```

## Notes

- Frontend `NEXT_PUBLIC_API_URL` is a **build arg**. It must be the URL the **browser** uses (`http://localhost:8000/api`), not the Docker service name `backend`.
- Migrations run on every backend container start (`alembic upgrade head` then Uvicorn).
- Changing `NEXT_PUBLIC_API_URL` requires rebuilding the frontend image (`--build`).

## Files in this repo

| File                 | Purpose                                      |
|----------------------|----------------------------------------------|
| `docker-compose.yml` | Orchestrates backend + frontend              |
| `.gitignore`         | Ignores local `.env` overrides and OS junk   |
| `README.md`          | This file                                    |

No `Dockerfile` or `.dockerignore` here — images are built from `backend/` and `frontend/`.
