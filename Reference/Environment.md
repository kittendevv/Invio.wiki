Backend
- `ADMIN_USER` / `ADMIN_PASS` — Basic Auth credentials
- `JWT_SECRET` — token signing secret (currently not used but present for future compatibality)
- `DATABASE_PATH` — SQLite file path (default `./invio.db` inside container)
- `BACKEND_PORT` or `PORT` — listen port (default 3000)
- `BASE_URL` — used to build share URLs when publishing invoices
- `DEMO_MODE` — when `true`, enables periodic DB resets
- `DEMO_DB_PATH` — path to pristine DB used for resets
- `DEMO_RESET_HOURS` — interval hours (default 0.5)
- `DEMO_RESET_ON_START` — perform a reset on startup (default true)

Frontend
- `PORT` — UI listen port (default 8000 in compose)
- `BACKEND_URL` — base URL for backend API (e.g., `http://backend:3000` in compose)

Docker Compose
- Named volume `invio_data` stores persistent data under `/app/data` in the backend container.
