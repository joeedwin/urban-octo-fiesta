# Deploying SplitLedger

SplitLedger ships as a single container: the Express API also serves the built React app, and SQLite + uploads live on a mounted volume. One small instance comfortably handles hundreds of groups.

The only variable you **must** set in production is `JWT_SECRET`. Generate one:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

All variables are documented in [.env.example](.env.example).

---

## Render (one-click)

The repo includes `render.yaml`.

1. Push the project to a GitHub/GitLab repo.
2. In Render: **New → Blueprint**, pick the repo. Render reads `render.yaml`, generates `JWT_SECRET`, attaches a 1 GB persistent disk at `/app/data`, and wires the health check.
3. Deploy. Done — the URL Render assigns is your app.

Note: on Render disks, uploads should also live on the disk. Set `UPLOAD_DIR=/app/data/uploads` in the service's environment if you want receipts to survive deploys (the blueprint's disk covers `/app/data`).

## Fly.io

`fly.toml` is included (region `sin` — change to taste).

```bash
fly launch --copy-config --no-deploy   # creates the app from fly.toml
fly volumes create splitledger_data --size 1
fly secrets set JWT_SECRET=$(node -e "console.log(require('crypto').randomBytes(48).toString('hex'))")
fly deploy
```

`fly.toml` already points `DATABASE_PATH` and `UPLOAD_DIR` into the volume.

## Heroku

Heroku's filesystem is ephemeral, so SQLite data is lost on dyno restarts — fine for demos, not for real use. Prefer Render/Fly/VPS for persistence. To demo anyway:

```bash
heroku create my-splitledger
heroku stack:set container
# add heroku.yml:
#   build:
#     docker:
#       web: Dockerfile
heroku config:set JWT_SECRET=<random> NODE_ENV=production
git push heroku main
```

## VPS (Ubuntu / any Docker host)

```bash
git clone <your-repo> splitledger && cd splitledger
echo "JWT_SECRET=$(openssl rand -hex 48)" > .env
docker compose up -d --build
```

The app is on port 4000. Put a reverse proxy with TLS in front, e.g. Caddy:

```
# /etc/caddy/Caddyfile
splitledger.example.com {
    reverse_proxy localhost:4000
}
```

Set `APP_URL=https://splitledger.example.com` in `.env` so invite links use the public URL.

### Without Docker (bare Node ≥ 22.5)

```bash
cd frontend && npm ci && npm run build && cp -r dist ../backend/public
cd ../backend && npm ci --omit=dev
NODE_ENV=production JWT_SECRET=<random> node src/server.js
```

Run under systemd or pm2 for restarts.

---

## Operations

**Migrations** apply automatically on boot — new `.sql` files in `backend/src/db/migrations/` run once each, in filename order, tracked in `_migrations`.

**Backups**: the entire state is one SQLite file plus the uploads directory.

```bash
docker compose exec splitledger sh -c "sqlite3 /app/data/splitledger.db '.backup /app/data/backup.db'" 2>/dev/null \
  || docker cp $(docker compose ps -q splitledger):/app/data/splitledger.db ./backup-$(date +%F).db
```

(Copying the file while the app is idle is also fine — WAL mode keeps it consistent.)

**Live FX rates**: set `LIVE_FX_URL` to any endpoint returning `{ "rates": { "INR": 86.0, ... } }` relative to USD (e.g. `https://open.er-api.com/v6/latest/USD`). Rates refresh at boot; without it, the fixed seeded rates apply. Each expense stores the rate used, so changing sources never rewrites history.

**Health check**: `GET /api/health` returns `{ ok: true }` — already wired into the Dockerfile, Render, and Fly configs.

**Scaling notes**: SQLite in WAL mode easily serves this workload on one node (reads are concurrent; writes are short transactions). If you ever outgrow it, the schema is plain SQL — porting to PostgreSQL means swapping the `db/index.js` driver and a handful of `datetime()` calls.
