This guide walks you trough setting up Invio on your machine, this guide uses docker compose. You might want to check the list of other deployment guides if you are looking for other means of deploying.



## 1) Create a folder and add these two files

Create a folder with the compose file and a .env file.

docker-compose.yml

```yaml
name: invio

services:
  backend:
    image: ghcr.io/kittendevv/invio-backend:latest
    env_file:
      - .env
    environment:
      ADMIN_USER: ${ADMIN_USER}
      ADMIN_PASS: ${ADMIN_PASS}
      JWT_SECRET: ${JWT_SECRET}
      DATABASE_PATH: ${DATABASE_PATH:-/app/data/invio.db}
    volumes:
      - invio_data:/app/data
    ports:
      - "${BACKEND_PORT:-3000}:3000"
    restart: unless-stopped

  frontend:
    image: ghcr.io/kittendevv/invio-frontend:latest
    env_file:
      - .env
    environment:
      PORT: ${FRONTEND_PORT_INTERNAL:-8000}
      BACKEND_URL: ${BACKEND_URL:-http://backend:3000}
    depends_on:
      - backend
    ports:
      - "${FRONTEND_PORT:-8000}:${FRONTEND_PORT_INTERNAL:-8000}"
    restart: unless-stopped

volumes:
  invio_data:
    driver: local
```

.env (you can copy/paste and adjust)

```dotenv
# Copy to .env at the repo root:
# cp .env.example .env

# ======================
# Backend configuration
# ======================
ADMIN_USER=admin
ADMIN_PASS=supersecret
JWT_SECRET=change-me-in-production
# Lifetime (seconds) for issued JWT sessions (min 300, max 43200)
SESSION_TTL_SECONDS=3600
# Set to false in local dev if you need to test without Secure cookies
COOKIE_SECURE=true

# Hardened security headers (set to true to disable during local troubleshooting)
SECURE_HEADERS_DISABLED=false

# ======================
# Rate Limiting (Login)
# ======================
# Enable or disable rate limiting for login endpoint (default: true)
RATE_LIMIT_ENABLED=true
# Maximum failed login attempts before blocking (default: 5)
RATE_LIMIT_MAX_ATTEMPTS=5
# Time window in seconds for rate limiting (default: 900 = 15 minutes)
RATE_LIMIT_WINDOW_SECONDS=900
# Trust X-Forwarded-For header for client IP detection (set to true when behind reverse proxy)
# Set to true if using nginx, Apache, Caddy, or running in Docker with a reverse proxy
RATE_LIMIT_TRUST_PROXY=false

# Emit Strict-Transport-Security when requests arrive via HTTPS
ENABLE_HSTS=false
# Override default CSP for the backend API if custom hosts are needed
# CONTENT_SECURITY_POLICY="default-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; font-src 'self' data:; script-src 'none'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'; connect-src 'self'"

# SQLite database path
# - For Docker (recommended):
DATABASE_PATH=/app/data/invio.db
# - For local dev outside Docker, you could use:
# DATABASE_PATH=./invio.db

# ======================
# Networking / Ports
# ======================
# Host port mappings
BACKEND_PORT=3000
FRONTEND_PORT=8000

# Frontend internal container port (matches the app’s PORT)
FRONTEND_PORT_INTERNAL=8000

# ======================
# Frontend -> Backend URL
# ======================
# For Docker Compose (service name resolves on the network):
BACKEND_URL=http://backend:3000
# For local dev outside Docker, you might use:
# BACKEND_URL=http://localhost:3000

# =====================
# Frontend security headers
# =====================
# Set to true to disable hardened headers (handy for local development)
FRONTEND_SECURE_HEADERS_DISABLED=false
# Emit Strict-Transport-Security when served via HTTPS
ENABLE_HSTS=false
```

## 2) Start Invio

After completing step one you can just start the container.

```bash
docker compose up -d
```

Once started, visit `your-ip:frontend-port` and logging in with your username and password, since you already set up your account in your enviroment file you don't need to sign up.


## Updating to the latest version

```bash
docker compose pull
docker compose up -d
```

## Troubleshooting

- 401/403 at login: use the UI login form (or POST to `/api/v1/auth/login` with JSON credentials) so you receive a JWT. Also confirm ADMIN_USER/ADMIN_PASS in `.env` and that clocks are roughly in sync.
- Have a look at open issues, if your issue is not listed there please open an issue.