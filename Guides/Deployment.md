## Images and services

The repo includes a docker-compose file that runs two services:

- Backend: `ghcr.io/kittendevv/invio-backend:main`
- Frontend: `ghcr.io/kittendevv/invio-frontend:main`


## Reverse proxy

Put any reverse proxy (Caddy, Nginx, Traefik) in front of the frontend container. Example headers to pass through:

- X-Forwarded-Proto, X-Forwarded-For
- Set appropriate timeouts for PDF generation on larger docs

Caddy example (pseudocode):

```
invio.example.com {
  reverse_proxy / http://frontend:8000
}
```

If you want API-only access, you can also expose the backend at another hostname.


## Demo mode

Set `DEMO_MODE=true` to enable a writable sandbox that resets on a schedule. Required variables:

- `DEMO_DB_PATH` — path to a pristine database file mounted into the container
- `DATABASE_PATH` — active DB file (default `/app/data/invio.db`)
- `DEMO_RESET_HOURS` — interval (default 3)
- `DEMO_RESET_ON_START` — perform a reset at startup (default true)

The server keeps serving while it resets and reinitializes; writes between resets are allowed but not persistent.