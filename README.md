# SplitLedger

A self-hostable expense sharing and settlement system in the spirit of Tricount / Splitwise. Create groups, log expenses with four kinds of splits, attach receipts, and settle up with the minimum number of transfers — all amounts handled as integer cents so the math is always exact.

**Stack:** Node.js 22 + Express, SQLite via Node's built-in `node:sqlite` (zero native dependencies), React 18 + Vite, Recharts. Ships as a single container: the backend serves the built frontend.

## Features

**Core**
- Email/password auth with JWT, bcrypt-hashed passwords, password reset flow, avatar upload
- Groups with admin/member roles, add by email or shareable 7-day invite links
- Expenses with four split types: equal, percentage, custom amounts, and itemized (per-item participants)
- Receipt attachments (images/PDF), 10 seeded categories, edit and soft-delete
- Automatic balance calculation and **optimal settlement suggestions** (greedy max-debtor/max-creditor matching, at most n−1 transfers)
- Payment recording with method/note, full payment history
- Analytics dashboard: category pie, paid-vs-share bars per person, monthly timeline, custom period filtering
- CSV export of expenses + balances + suggested settlements

**Advanced**
- Multi-currency: pay in any of 13 currencies, auto-converted into the group's base currency via USD cross rates (fixed seeded rates, or live rates from a configurable endpoint)
- Recurring expenses (weekly/monthly) created automatically by a daily scheduler, with catch-up on missed days
- Reusable split templates
- In-app notifications for new expenses and payments
- Full activity log / audit trail of every change
- Dark mode

## Quick start (local)

Requires Node.js ≥ 22.5 (for `node:sqlite`).

```bash
# Backend
cd backend
npm install
cp ../.env.example .env        # optional in dev; defaults work
npm run dev                    # API on http://localhost:4000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev                    # UI on http://localhost:5173 (proxies /api to :4000)
```

Migrations run automatically on boot (tracked in a `_migrations` table). Run tests with `cd backend && npm test` — 35 tests covering split math, multi-currency conversion, settlement optimization, and the full API flow.

### Production build (no Docker)

```bash
cd frontend && npm install && npm run build
rm -rf ../backend/public && cp -r dist ../backend/public
cd ../backend && npm install --omit=dev
JWT_SECRET=$(node -e "console.log(require('crypto').randomBytes(48).toString('hex'))") \
NODE_ENV=production node src/server.js
```

The whole app is now on `http://localhost:4000`.

## Docker

```bash
docker compose up -d --build
```

Open http://localhost:4000. Data and uploads persist in named volumes. Set `JWT_SECRET` in your shell or a `.env` next to `docker-compose.yml`.

## Deploying

See [DEPLOYMENT.md](DEPLOYMENT.md) for Render (one-click via `render.yaml`), Fly.io (`fly.toml`), Heroku, and plain VPS instructions.

## Documentation

- [API.md](API.md) — every endpoint with request/response shapes
- [DEPLOYMENT.md](DEPLOYMENT.md) — hosting guides
- [USER_GUIDE.md](USER_GUIDE.md) — end-user manual
- [.env.example](.env.example) — all configuration variables

## Design notes

- **Money is integer cents everywhere.** Splits use the largest-remainder method so shares always sum exactly to the total; itemized and FX-converted splits pin rounding drift onto the largest share.
- **Settlement optimization** repeatedly matches the largest debtor with the largest creditor — provably ≤ n−1 transfers, which is optimal in the worst case.
- **Multi-currency** stores the paid amount, currency, FX rate, and the converted base amount on every expense, so historical entries never shift when rates change.
- **Security:** JWT bearer auth, bcrypt (cost 10), helmet, CORS, global + auth-specific rate limits, and 100% parameterized SQL statements (injection covered by a test).
- **Scalability:** indexed SQLite with WAL handles hundreds of groups and tens of thousands of expenses comfortably on a single small instance; balances are computed with two aggregate queries, not per-expense loops.

## Scope notes

- Google OAuth is not included; the schema and auth layer accommodate adding it later.
- Password reset tokens are generated and logged server-side (and returned in dev responses) rather than emailed — wire in any SMTP provider in `routes/auth.js` where indicated.
- Export is CSV (opens in Excel/Sheets); PDF generation was left out to keep the image dependency-free.
- Email reminders and blockchain settlement verification are out of scope.

## License

MIT
