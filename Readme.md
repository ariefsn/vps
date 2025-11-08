# VPS Monitoring — Docker Compose

![Vnstat](https://raw.githubusercontent.com/ariefsn/vps-dashboard/refs/heads/main/assets/vnstat.png)

This folder contains a ready-to-run Docker Compose setup for the VPS monitoring stack:

- Agent (`ariefsn/vps-agent`): Go GraphQL service reading `vnstat` data
- Dashboard (`ariefsn/vps-dashboard`): SvelteKit frontend (Bun runtime)

Important: `SALT` must be identical across the agent and dashboard. The dashboard signs requests using `HMAC-SHA256(timestamp, SALT)`; mismatches cause authentication failures.

## Prerequisites

- Docker and Docker Compose installed
- Linux host with `vnstat` installed and data at `/var/lib/vnstat`
  - Example install: `apt install vnstat` (Debian/Ubuntu) or `yum install vnstat` (RHEL/CentOS)
- Ensure required ports are available:
  - Agent: `3701` (using host network mode)
  - Dashboard: `3702` (mapped to `5173` in the container)

## Compose File

Compose file: `./compose.yaml`

```yaml
name: vps

services:
  agent:
    image: ariefsn/vps-agent:latest
    container_name: vps-agent
    network_mode: host
    environment:
      - MODE=production
      - PLAYGROUND=false
      - SALT=RandomString
      - PORT=3701
    volumes:
      - /usr/bin/vnstat:/usr/bin/vnstat:ro
      - /var/lib/vnstat:/var/lib/vnstat:ro

  dashboard:
    image: ariefsn/vps-dashboard:latest
    container_name: vps-dashboard
    environment:
      - APP_NAME=VPS Dashboard
      - ORIGIN=https://vps-dashboard.yourdomain.com
      - API_URL=https://vps-agent.yourdomain.com
      - SALT=RandomString
    ports:
      - "3702:5173"
```

## Environment Variables

- Agent
  - `MODE`: `production` recommended
  - `PLAYGROUND`: `false` for production
  - `SALT`: shared secret; must match the dashboard `SALT`
  - `PORT`: agent port, e.g. `3701`

- Dashboard
  - `APP_NAME`: display name, e.g. `VPS Dashboard`
  - `ORIGIN`: public URL of the dashboard (e.g., `https://vps-dashboard.yourdomain.com`)
  - `API_URL`: public URL of the agent (e.g., `https://vps-agent.yourdomain.com`)
  - `SALT`: same value as agent `SALT`

## Run

Pull the images and start the stack:

```sh
docker compose pull
docker compose up -d
```

Check logs:

```sh
docker compose logs -f agent
docker compose logs -f dashboard
```

Verify:

- Visit the dashboard: set DNS for `ORIGIN` and browse that URL (or use `http://localhost:3702` in a local test)
- Ensure the agent is reachable at `API_URL` (GraphQL endpoint, typically `/graphql`)

## Upgrade

```sh
docker compose pull
docker compose up -d
```

## References

- Dashboard: `https://github.com/ariefsn/vps-dashboard`
- Agent: `https://github.com/ariefsn/vps-agent`
- Docker images:
  - Dashboard: `ariefsn/vps-dashboard`
  - Agent: `ariefsn/vps-agent`

If you need a Compose-based deployment for the dashboard alone, see `https://github.com/ariefsn/vps`.

## Authentication

The dashboard has no built-in authentication. For production, place it behind a reverse proxy and add access control. A simple option is Caddy with Basic Auth.

### Caddyfile example

Replace `vps-dashboard.yourdomain.com` with your actual domain. Generate a password hash using `caddy hash-password --plaintext 'yourpassword'` and paste the result below.

```caddyfile
vps.yourdomain.com {
    encode gzip

    # Basic Auth for all paths
    basicauth / {
        admin JDJhJDEwJENnc0xVbG9xR2hsd1p2LzZrY2lGTm9MQVdVY1hSa0lVRDJ3bG1adG1ZcUVybzEuakNndjIu  # replace with output of `caddy hash-password`
    }

    # Reverse proxy to the dashboard container exposed on the host
    reverse_proxy localhost:3702
}
```

Notes:
- If you deploy Caddy on the same host, `reverse_proxy localhost:3702` targets the Compose-exposed port. If Caddy runs inside the same Docker network, point to the service name and container port (e.g., `reverse_proxy vps-dashboard:5173`).
- Caddy will automatically provision TLS certificates for public domains if DNS points to your server.