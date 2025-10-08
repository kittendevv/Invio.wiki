# Quick Start

This gets Invio running locally (or on a server) fast using Docker Compose.

## Prereqs

- Docker and docker-compose
- A terminal on Linux/macOS/WSL

## 1) Clone and prepare env

```bash
git clone https://github.com/kittendevv/Invio.git
cd Invio
cp .env.example .env  # if you have one; otherwise create .env as below
```

Create a minimal `.env` (adjust values):

```bash
# Admin credentials for the admin UI and API Basic Auth
ADMIN_USER=admin
ADMIN_PASS=supersecret
JWT_SECRET=change-me-in-prod

# Backend persistence
DATABASE_PATH=/app/data/invio.db

# Ports
BACKEND_PORT=3000
FRONTEND_PORT=8000
BACKEND_URL=http://backend:3000
```

## 2) Start services

```bash
docker compose up -d
```

- Frontend: http://localhost:8000
- Backend API: http://localhost:3000
- Login with your ADMIN_USER/ADMIN_PASS

## 3) First steps

- Go to Settings → Company and fill in your details
- Optionally set a logo URL or data URI in Settings → Branding
- Create a Customer
- Create an Invoice, add items, and save
- Publish the invoice to generate a share link
- Open the public link or download PDF/XML

## 4) Stop and update

```bash
docker compose pull
docker compose up -d
```

Data persists in the named volume `invio_data`.

## Troubleshooting

- 403 at login: ensure the browser isn’t blocking Basic Auth. Use the UI login form; it stores a secure cookie.
- PDFs look basic: the system falls back to pdf-lib if browser rendering fails. Ensure the container image is up-to-date; Puppeteer/Chromium is bundled.
- Database path: the compose file mounts a persistent volume at `/app/data`.
