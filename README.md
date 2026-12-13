# AzerothCore Traefik Reverse Proxy

Central [Traefik](https://traefik.io) reverse proxy setup to run **AoWoW**, **AzerothCore Armory**, and **phpMyAdmin** cleanly on `*.localhost` (or public HTTPS domains via Let's Encrypt) without host port conflicts.

## Quick Start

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
3. In your service's `docker-compose.override.yml`, switch `entrypoints=web` to `entrypoints=websecure` and uncomment `tls.certresolver=letsencrypt`.
