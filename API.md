# SplitLedger API Reference

Base path: `/api`. All responses are JSON. Authenticated endpoints require `Authorization: Bearer <token>`.

Errors return `{ "error": "message" }` with an appropriate HTTP status (400 validation, 401 auth, 403 forbidden, 404 not found, 429 rate-limited).

Amounts are always **integer cents** (`amountCents: 600000` = 6000.00). Dates are `YYYY-MM-DD`.

Rate limits: 300 requests/min globally on `/api`, 30 requests/15 min on `/api/auth/*`.

---

## Auth

### POST /auth/register
Body: `{ name, email, password }` (password ≥ 8 chars)
→ `201 { token, user: { id, name, email, avatar_url } }`

### POST /auth/login
Body: `{ email, password }` → `{ token, user }`

### POST /auth/forgot-password
Body: `{ email }` → `{ ok: true, devToken? }`. Always returns ok (no account enumeration). The reset link is logged server-side; in development the token is also returned as `devToken`.

### POST /auth/reset-password
Body: `{ token, password }` → `{ ok: true }`. Tokens expire after 1 hour and are single-use.

### GET /auth/me
→ `{ user }`

### PATCH /auth/me
Multipart or JSON. Fields: `name`, optional file field `avatar` (jpg/png/webp/gif). → `{ user }`

---

## Groups

### GET /groups
→ `{ groups: [{ id, name, description, currency, member_count, total_cents, role }] }`

### POST /groups
Body: `{ name, description?, currency }` → `201 { group }`. Creator becomes admin.

### GET /groups/:groupId
→ `{ group: { ..., myRole }, members: [{ user_id, name, email, avatar_url, role }] }`

### PATCH /groups/:groupId  *(admin)*
Body: `{ name?, description? }` → `{ group }`. Base currency is immutable.

### DELETE /groups/:groupId  *(admin)*
→ `{ ok: true }`. Cascades to all group data.

---

## Members & invites

### POST /groups/:groupId/members  *(admin)*
Body: `{ email, role? }` — user must already have an account. → `201 { ok: true }`

### PATCH /groups/:groupId/members/:userId  *(admin)*
Body: `{ role: "admin" | "member" }` → `{ ok: true }`

### DELETE /groups/:groupId/members/:userId
Admins can remove anyone; members can remove themselves (leave). Blocked if the member has a non-zero balance. → `{ ok: true }`

### POST /groups/:groupId/invites
→ `201 { token, joinPath: "/join/<token>" }`. Links expire after 7 days.

### GET /invites/:token  *(public)*
→ `{ group: { name, description, currency, member_count } }` — preview before joining.

### POST /invites/:token/join  *(authenticated)*
→ `{ group }` — joins as member.

---

## Expenses

Nested under `/groups/:groupId/expenses`. Group membership required.

### GET /groups/:groupId/expenses
Query: `from`, `to`, `categoryId`, `memberId`, `limit` (≤200), `offset`.
→ `{ total, expenses: [{ id, description, amount_cents, currency, fx_rate, amount_base_cents, split_type, expense_date, paid_by, paid_by_name, category_id, category_name, receipt_path, notes, splits: [{ user_id, name, share_cents, percentage }] }] }`

### GET /groups/:groupId/expenses/:expenseId
→ `{ expense }` including `items` (with `participants`) for itemized splits.

### POST /groups/:groupId/expenses
JSON body, **or** multipart with a `payload` field containing the JSON plus a `receipt` file (jpg/jpeg/png/webp/gif/pdf).

Common fields: `{ description, amountCents, currency?, categoryId?, paidBy, expenseDate, notes?, splitType }`
`currency` defaults to the group currency; foreign currencies are converted via USD cross rates and the rate is stored on the expense. `fxRate` may be supplied to override.

Split-type-specific fields:

| splitType | extra fields |
|---|---|
| `equal` | `participants: [userId]` |
| `percentage` | `splits: [{ userId, percentage }]` — must total 100 (±0.01) |
| `custom` | `splits: [{ userId, amountCents }]` — must total `amountCents` exactly (validated in the paid currency) |
| `itemized` | `items: [{ name, amountCents, participants: [userId] }]` — items must total `amountCents` |

→ `201 { expense }`

### PUT /groups/:groupId/expenses/:expenseId
Same body as create; splits are fully replaced. → `{ expense }`

### DELETE /groups/:groupId/expenses/:expenseId
Soft delete. → `{ ok: true }`

---

## Balances & settlements

### GET /groups/:groupId/balances
→ `{ balances: [{ userId, name, email, avatarUrl, role, balanceCents }] }`
Positive = owed money; negative = owes. Balances always sum to zero.

### GET /groups/:groupId/settlement-suggestions
→ `{ suggestions: [{ fromUserId, fromName, toUserId, toName, amountCents }] }`
Minimal transfer set (≤ n−1 transactions).

### GET /groups/:groupId/settlements
→ `{ settlements: [{ id, from_user, from_name, to_user, to_name, amount_cents, method, note, settled_at }] }`

### POST /groups/:groupId/settlements
Body: `{ fromUserId, toUserId, amountCents, method?, note? }` → `201 { ok, id }`

---

## Analytics, export, activity

### GET /groups/:groupId/analytics
Query: `from?`, `to?`.
→ `{ totals: { count, total_cents }, byCategory: [{ category, total_cents, count }], byPayer: [{ user_id, name, paid_cents }], byShare: [{ user_id, name, share_cents }], timeline: [{ month: "YYYY-MM", total_cents, count }] }`

### GET /groups/:groupId/export.csv
→ `text/csv` attachment: expense rows, then balances, then suggested settlements.

### GET /groups/:groupId/activity
Query: `limit?`, `offset?`.
→ `{ activity: [{ id, action, entity_type, entity_id, user_id, user_name, details, created_at }] }`

---

## Recurring expenses

### GET /groups/:groupId/recurring
→ `{ recurring: [{ id, description, amount_cents, currency, frequency, next_run_date, active, paid_by, paid_by_name, split_config }] }`

### POST /groups/:groupId/recurring
Body: `{ description, amountCents, currency, categoryId?, paidBy, splitType, participants?|splits?, frequency: "weekly"|"monthly", nextRunDate }` → `201 { recurring }`
The scheduler runs at boot and daily at 00:15; missed runs are caught up (max 12 occurrences per cycle).

### PATCH /groups/:groupId/recurring/:id
Body: `{ active: boolean }` → `{ ok: true }`

### DELETE /groups/:groupId/recurring/:id → `{ ok: true }`

---

## Split templates

### GET /groups/:groupId/templates → `{ templates: [{ id, name, split_type, config }] }`
### POST /groups/:groupId/templates — `{ name, splitType, config }` → `201 { ok, id }`
### DELETE /groups/:groupId/templates/:id → `{ ok: true }`

---

## Misc

### GET /categories → `{ categories: [{ id, name, icon }] }` (10 seeded)
### GET /currencies → `{ currencies: ["USD", "EUR", "GBP", "INR", ...] }` (13 supported)
### GET /notifications → `{ notifications: [{ id, type, message, group_name, read, created_at }] }` (query `unread=1` to filter)
### POST /notifications/read — `{ ids: [id] | "all" }` → `{ ok: true }`
### GET /health *(public)* → `{ ok: true, ts }`

Uploaded files are served from `/uploads/...` (outside `/api`).
