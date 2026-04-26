## Images and services

The repo includes a docker-compose file that runs two services:

- Backend: `ghcr.io/kittendevv/invio-backend:main`
- Frontend: `ghcr.io/kittendevv/invio-frontend:main`


### Reverse Proxy Configuration

When running Invio behind a reverse proxy, set `RATE_LIMIT_TRUST_PROXY=true` and configure your proxy to forward the client IP:

<details>
<summary><b>nginx</b></summary>

```nginx
location / {
    proxy_pass http://localhost:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
</details>

<details>
<summary><b>Apache</b></summary>

```apache
<VirtualHost *:443>
    ProxyPreserveHost On
    ProxyPass / http://localhost:3000/
    ProxyPassReverse / http://localhost:3000/

    RequestHeader set X-Real-IP "%{REMOTE_ADDR}s"
    RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"
    RequestHeader set X-Forwarded-Proto "https"
</VirtualHost>
```

Requires: `mod_proxy`, `mod_proxy_http`, `mod_headers`
</details>

<details>
<summary><b>Caddy</b></summary>

```caddyfile
invio.example.com {
    reverse_proxy localhost:3000 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
}
```

Note: Caddy automatically sets `X-Forwarded-For` by default.
</details>

## Demo mode

Set `DEMO_MODE=true` to enable demo mode, this resets the database of the app every set time period to a clean copy

- `DEMO_DB_PATH` — path to a pristine database file mounted into the container
- `DATABASE_PATH` — active DB file (default `/app/data/invio.db`)
- `DEMO_RESET_HOURS` — interval (default 3)
- `DEMO_RESET_ON_START` — perform a reset at startup (default true)

To mount a DEMO_DB into the container add a new volume to your compose file

```yaml
volumes:
  - ./path/to/your.db:/app/data/invio-demo.db
```
