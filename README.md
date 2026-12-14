# Docker Traefik Reverse Proxy

Central [Traefik v3](https://traefik.io) reverse proxy setup to run Docker web services (such as **AoWoW**, **AzerothCore Armory**, and **phpMyAdmin**) cleanly on `*.localhost` or public HTTPS domains without host port conflicts.

## Quick Start (Local HTTP)

1. Copy `.env.example` to `.env` and adjust `AC_DOCKER_NETWORK` and `TRAEFIK_BIND_IP` if needed:
   ```sh
   cp .env.example .env
   ```
2. Start Traefik:
   ```sh
   docker compose up -d
   ```
3. Copy the matching template from `examples/` into each service folder as `docker-compose.override.yml` and restart that service.

## Enabling HTTPS (Let's Encrypt)

1. Set `TRAEFIK_BIND_IP=0.0.0.0`, `TRAEFIK_DASHBOARD=false`, and your `ACME_EMAIL` in `.env`.
2. Point your DNS A/AAAA records (e.g. `https://example.com`, `https://example.com`) to your server.
3. In your service's `docker-compose.override.yml`, switch `entrypoints=web` to `entrypoints=websecure`, uncomment `tls=true` and `tls.certresolver=letsencrypt`, and update the service's own site URL env variable to `https://...`.

## Local HTTPS Testing (Self-Signed EC Certificate)

1. Generate a local ECDSA certificate for `*.localhost`:
   ```sh
   mkdir -p certs dynamic
   openssl req -x509 -nodes -days 365 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
     -keyout certs/localhost.key -out certs/localhost.crt \
     -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,DNS:*.localhost"
   ```
2. Create `dynamic/tls.yml` pointing to `/certs/localhost.crt` and `/certs/localhost.key`, then enable `entrypoints=websecure` and `tls=true` (without `certresolver`) in your service override.
