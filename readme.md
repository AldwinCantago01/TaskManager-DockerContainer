# Task Manager Docker Deployment

This repository contains Docker Compose setup for running a Task Manager application with:

- `frontend` (served on port `8080`)
    - https://github.com/AldwinCantago01/TaskManager-Frontend
- `api` (Node/Backend service)
    - https://github.com/AldwinCantago01/TaskManager-Frontend
- `db` (PostgreSQL 16)

## Architecture

Services defined in `docker-compose.yaml`:

- **frontend**
	- Built from `./frontend/Dockerfile`
	- Injects `VITE_API_URL=http://api:3000` at build time
	- Exposes `8080:80`
	- Depends on `api`

- **api**
	- Built from `./backend/Dockerfile`
	- Loads environment variables from `./backend/.env.docker`
	- Depends on `db` healthcheck

- **db**
	- Uses `postgres:16-alpine`
	- Database: `taskmanager`
	- User: `postgres`
	- Password: `password`
	- Persists data using named volume `postgres_data`

All services run on the shared network: `taskmanager_network`.

## Prerequisites

- Docker Desktop (or Docker Engine + Compose plugin)
- Ports `8080` and `5432` available on your machine
    - Changing values might require adjustments

## Project Structure

Expected structure:

```text
.
├─ docker-compose.yaml
├─ frontend/
│  └─ Dockerfile
└─ backend/
	 ├─ Dockerfile
	 └─ .env.docker
```

> Note: In this workspace, only `backend/.env.docker` is currently present. Add `frontend` and `backend` application code (and Dockerfiles) before running the stack.

## Environment Variables

Current `backend/.env.docker`:

```env
PORT=3000
JWT_SECRET="<your-secret>"
DATABASE_URL="postgresql://postgres:password@db:5432/taskmanager"
```

For security, replace `JWT_SECRET` with your own strong secret before production use.

## Run with Docker Compose

From the project root:

```bash
docker compose up --build
```

Run in detached mode:

```bash
docker compose up -d --build
```

Stop services:

```bash
docker compose down
```

Stop and remove volume data:

```bash
docker compose down -v
```

## Access

- Frontend: `http://localhost:8080`
- API internal host (inside Docker network): `http://api:3000`
- PostgreSQL mapped internally as service `db:5432`

## Troubleshooting

- If `api` does not start, check DB health:
	- `docker compose logs db`
- If frontend cannot call API, verify build arg:
	- `VITE_API_URL=http://api:3000`
- If containers fail due to missing files, ensure both the frontend and backend repositories exist.

