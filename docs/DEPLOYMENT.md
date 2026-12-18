# Tafi Deployment Runbook

Step-by-step commands to bring Tafi up on the shared webloom droplet and keep it running.

## Current state (as of 2026-12-18)

- Code: /opt/webloom/tafi/ on webloom@165.245.251.183
- Compose: /opt/webloom/tafi/docker-compose.server.yml (copy of deploy/docker-compose.server.yml from repo)
- Env: /opt/webloom/tafi/.env.production (for container env_file)
  /opt/webloom/tafi/.env (for compose ${POSTGRES_PASSWORD} interpolation — same file copied to both works)
- Images: tafi-api:prod, tafi-web:prod (cached on server)
- Volumes: tafi_tafi_db_data, tafi_tafi_redis_data
- Public URL: http://165.245.251.183
- Caddy: shared with AlphaOne; must be connected to `tafi_default` network

## Initial bring-up (once — currently not done)

1. Create the checkout directory:
   ```sh
   mkdir -p /opt/webloom/tafi
   ```

2. Copy compose + env from the retirement backup (server-side copies):
   ```sh
   cp /opt/webloom/backups/tafi-retirement/docker-compose.server.yml \
      /opt/webloom/tafi/
   cp /opt/webloom/backups/tafi-retirement/tafi.env.production \
      /opt/webloom/tafi/.env.production
   cp /opt/webloom/backups/tafi-retirement/tafi.env.production \
      /opt/webloom/tafi/.env
   ```
   Note: the second `.env` copy is needed because compose interpolates `${POSTGRES_PASSWORD}` from `.env` at parse time (not from `env_file`).

3. Verify images are cached on the server:
   ```sh
   docker images | grep tafi
   ```
   Expected: `tafi-api:prod`, `tafi-web:prod`
   If missing: `docker load -i <tar>` (see "Update deploy" for tar creation on the laptop).

4. Start the stack:
   ```sh
   cd /opt/webloom/tafi
   docker compose -f docker-compose.server.yml up -d
   ```

5. Verify on internal port (before touching Caddy):
   ```sh
   docker compose -f docker-compose.server.yml ps
   curl -fs http://localhost:18080/ | head -3
   ```
   Expected: HTML from the Tafi frontend.

6. Connect Caddy to Tafi's network (if not already connected):
   ```sh
   docker network connect tafi_default rental_caddy
   ```

7. Snapshot the Caddyfile before any edit:
   ```sh
   cp /opt/webloom/rental-management-system/Caddyfile \
      /opt/webloom/backups/Caddyfile.pre-tafi-$(date +%Y%m%d-%H%M%S)
   ```

8. Edit Caddyfile per "Caddyfile change" below.

9. Validate (mandatory — do not skip):
   ```sh
   docker compose -f /opt/webloom/rental-management-system/docker-compose.yml \
     exec caddy caddy validate --config /etc/caddy/Caddyfile
   ```
   Must print "Valid configuration".

10. Reload Caddy (NEVER restart):
    ```sh
    docker compose -f /opt/webloom/rental-management-system/docker-compose.yml \
      exec caddy caddy reload --config /etc/caddy/Caddyfile
    ```

11. Verify AlphaOne STILL healthy immediately:
    ```sh
    curl -fs https://api.alphaone.africa/health
      # → {"status":"healthy"}
    curl -fsI https://alphaone.africa
      # → HTTP/2 200
    ```

12. Verify Tafi via IP:
    ```sh
    curl -fsI http://165.245.251.183
      # → HTML
    ```

13. Take SME + azani down (only after Tafi is serving and AlphaOne is still healthy):
    ```sh
    docker compose -f /opt/webloom/sme-management-saas/docker-compose.server.yml down
    ```
    (NO `-v` flag — volumes preserved; reversible with `up -d`)

14. Final verify (see Verify checklist).

## Caddyfile change

Show exactly what changes in the shared Caddyfile.

### REMOVE (SME domain route)

The entire `sme.webloomtechkenya.com { ... }` block.

### REMOVE (azani domain route — same SME upstreams)

The entire `azani-smartduka.webloomtechkenya.com { ... }` block.

### REPLACE (the IP-based route — currently points at SME)

BEFORE (SME):
```
http://165.245.251.183 {
    encode gzip
    handle /api/*    { reverse_proxy sme_api:8000 }
    handle /auth/*   { reverse_proxy sme_api:8000 }
    handle /health   { reverse_proxy sme_api:8000 }
    handle           { reverse_proxy sme_web:80 }
}
```

AFTER (Tafi):
```
http://165.245.251.183 {
    encode gzip
    reverse_proxy tafi-web-1:80
}
```

Why this shape: Tafi's own nginx (inside the web container) already proxies `/api/*` and `/health` to the API container. Caddy doesn't need to duplicate that routing — it only needs to send everything to the web container. Use the specific container name `tafi-web-1:80` (not the service alias `web:80`) because Caddy is on multiple networks and `web` could resolve ambiguously against SME's stopped-but-still-registered service name. Verify the container name with:
```sh
docker ps --filter name=tafi-web --format "{{.Names}}"
```
If the name differs from `tafi-web-1`, use whatever it prints.

### UNTOUCHED

- The `alphaone.africa { ... }` block
- The `api.alphaone.africa { ... }` block
These are AlphaOne's routes. Do not modify a single character.

## Update deploy (every time after the first)

### On the laptop (in the Tafi repo)

```sh
# 1. Code change on working branch, test locally
git switch feature/role-dashboards
# ...edit, run tests locally...

# 2. Build the two images locally from the prod compose
docker compose -f docker-compose.prod.yml build api web

# 3. Tag them to the names the server compose expects
docker tag $(docker compose -f docker-compose.prod.yml images -q api | head -1) tafi-api:prod
docker tag $(docker compose -f docker-compose.prod.yml images -q web | head -1) tafi-web:prod

# 4. Save images to a gzipped tar
docker save tafi-api:prod tafi-web:prod | gzip > /tmp/tafi-images.tar.gz

# 5. Commit + push code
git add -A && git commit -m "..."
git push origin feature/role-dashboards

# 6. Advance the production branch
git switch deploy/deployment
git merge --ff-only feature/role-dashboards
git push origin deploy/deployment
git switch feature/role-dashboards

# 7. Bundle the production branch
git bundle create /tmp/tafi-deploy.bundle deploy/deployment
git bundle verify /tmp/tafi-deploy.bundle

# 8. Transfer both artifacts
scp /tmp/tafi-images.tar.gz /tmp/tafi-deploy.bundle \
    webloom@165.245.251.183:/tmp/
```

### On the server (webloom@165.245.251.183)

```sh
cd /opt/webloom/tafi

# 1. Load new images (replaces the old tags in place)
docker load -i /tmp/tafi-images.tar.gz

# 2. Fetch + reset to the production commit
git fetch /tmp/tafi-deploy.bundle \
  "deploy/deployment:refs/remotes/origin/deploy/deployment"
git reset --hard origin/deploy/deployment

# 3. Restart the affected services
docker compose -f docker-compose.server.yml up -d

# 4. Verify
docker compose -f docker-compose.server.yml ps
docker compose -f docker-compose.server.yml exec api alembic current
curl -fsI http://165.245.251.183
```

### Pre-deploy backup (when a migration is involved)

```sh
docker compose -f docker-compose.server.yml \
  exec -T db pg_dump -U tafi -Fc tafi \
  > /opt/webloom/backups/tafi-predeploy-$(date +%Y%m%d-%H%M%S).dump
```

## Verify checklist (post-deploy)

- [ ] `docker compose ps` → `tafi-web`, `tafi-api`, `tafi-worker`, `tafi-db`, `tafi-redis` all Up (healthy)
- [ ] `curl -fsI http://165.245.251.183` → HTML (Tafi frontend)
- [ ] `curl -fsI https://alphaone.africa` → HTTP/2 200 (AlphaOne unaffected)
- [ ] `curl -fs https://api.alphaone.africa/health` → `{"status":"healthy"}`
- [ ] `docker compose exec api alembic current` → expected head
- [ ] Browser loads Tafi at http://165.245.251.183

## Rollback

- Code only (no migration in the deploy):
  ```sh
  git reset --hard <previous-sha>
  docker compose -f docker-compose.server.yml up -d
  ```

- Images (previous tar was saved before deploy):
  ```sh
  docker load -i /opt/webloom/backups/tafi-images-previous.tar.gz
  docker compose -f docker-compose.server.yml up -d
  ```

- Both together if migrations were involved.
- AlphaOne is unaffected by any of these — separate project, separate containers, separate volumes.

## References

- `docs/architecture/deployment.md` — conceptual foundation
- `docs/DEPLOYMENT_RULES.md` — governance
- `/opt/webloom/rental-management-system/` (AlphaOne — the shared Caddyfile lives here, read-only for Tafi)