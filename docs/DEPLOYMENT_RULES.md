# Tafi Deployment Rules

Governance for production deploys to the shared webloom droplet (165.245.251.183).

## A. Infrastructure

- Server: webloom@165.245.251.183 (alphaone-prod-01)
- Server checkout path: /opt/webloom/tafi/
- Images: tafi-api:prod, tafi-web:prod — built off-host, loaded on server via `docker load`
- Volumes: tafi_tafi_db_data, tafi_tafi_redis_data
- Shared Caddyfile: /opt/webloom/rental-management-system/Caddyfile (AlphaOne owns it; Tafi read-only)
- Public URL: http://165.245.251.183 (IP-only, shared Caddy)
- Server compose file: /opt/webloom/tafi/docker-compose.server.yml (copy of repo's deploy/docker-compose.server.yml)

## B. Authorization boundaries

- Only Herman or Anne runs production commands.
- The agent (Kilo) does not push, merge, or deploy to production.
- The Caddyfile blocks for `alphaone.africa` and `api.alphaone.africa` are immutable — never edit.
- The shared Caddy container (`rental_caddy`) is never restarted (reload only).

## C. Deploy flow (image-based)

Build images locally → `docker save` to tar → push `deploy/deployment` branch → `git bundle create` → `scp` both tar and bundle to server → `docker load` → `git reset --hard` to bundle commit → `docker compose up -d` → verify. Exact commands in `docs/DEPLOYMENT.md`.

## D. Migrations

- Migrations run inside the API container at startup (baked into the image via Alembic).
- Verify after deploy: `docker compose exec api alembic current`
- If a migration breaks: roll the image tar back to the previous build and re-deploy.

## E. Pre-deploy backup

- Always take a fresh `pg_dump` before any deploy that includes a migration.

## F. Rollback

- Code only: `git reset --hard <previous-sha> && docker compose up -d`
- Images: `docker load -i <previous tar> && docker compose up -d`
- Both together if migrations were involved.

## G. Never

- `docker compose down -v` on any project (would delete volumes)
- `docker restart rental_caddy` (reload only)
- Edit `alphaone.africa` or `api.alphaone.africa` Caddyfile blocks
- Restart `rental_backend`, `rental_frontend`, `rental_postgres`, `rental_redis` (they serve AlphaOne and must stay up)
- Restart the shared Caddy container

## H. Remotes

- `origin` → https://github.com/annewaithaka/Tafi.git (Anne's repo)
- `herman` → https://github.com/Herman-Gathege/Tafi.git (Herman's fork)
- Push target is chosen by whoever runs the deploy. Bundle transfer to the server is unchanged regardless of push target.

## I. Relationship to docs/architecture/deployment.md

- That document is the conceptual foundation, written when deployment was future work ("do not build this yet").
- This runbook (`docs/DEPLOYMENT.md`) supersedes its "do not build" state for the parts that now exist.
- Do not edit the architecture doc — it's a decision record. Cross-reference from here.