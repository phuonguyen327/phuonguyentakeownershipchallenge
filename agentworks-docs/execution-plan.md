# Execution Plan — Take Ownership Web Shop (90-minute build)

Lean plan for delivering the requirements in `agentworks-docs/requirements.md` (US-1..US-13, R-1..R-12, AC-1..AC-25). Clarify and requirements are already done; this plan replaces a separate design stage. An `audit.md` is written at the end.

## 1. Repo layout

```
take-ownership-challenge/
├── package.json          # root, npm workspace: ["frontend"]
├── pyproject.toml        # Python 3.12, uv-managed deps
├── uv.lock
├── frontend/             # Node 22.12+, TS, React, Vite, React Router, React Hook Form, TanStack Query
│   ├── package.json
│   └── src/
│       ├── pages/        # Home, Product, Cart, Checkout, Confirmation, admin/Products, admin/Orders
│       ├── components/   # ProductCard, GradeBadge, BatteryBar, Money, Header, etc.
│       ├── api/          # typed fetch client for the backend JSON API
│       ├── format.ts     # VND formatting
│       └── tests/        # Vitest unit tests
├── backend/
│   └── app/
│       ├── main.py       # FastAPI app, serves seed/images/ as static
│       ├── db.py         # SQLAlchemy Core engine, tables, self-seed
│       ├── schema.py     # products / orders / order_lines tables
│       ├── seed.py       # load seed/seed-products.json when DB empty; reset for `npm run seed`
│       ├── routes/       # products, orders, admin
│       ├── rules.py      # shipping, battery validation, order transaction
│       └── tests/        # pytest
├── e2e/
│   ├── playwright.config.ts   # channel: 'chrome', starts app, own DB
│   └── order.spec.ts          # place-an-order e2e
└── seed/ (untouched) / docs/ (untouched)
```

## 2. Backend

- **DB**: one SQLite file (`backend/app.db` in normal runs, a separate file for tests/e2e via env var `DB_PATH`). SQLAlchemy Core only, no raw SQL. Tables: `products` (id, name, category, grade, battery, price, stock, image, description), `orders` (id, code, customer_name, phone, email, address, subtotal, shipping, total, status, created_at), `order_lines` (order_id, product_id, qty, unit_price).
- **Seeding**: on startup, if `products` is empty, load `seed/seed-products.json` (R-12: id, name, category, grade, battery, price, stock unchanged; Vietnamese text kept). `npm run seed` → reset products to seed data and delete all orders (US-12, AC-17).
- **Static images**: FastAPI `StaticFiles` mounts `seed/`; the `image` field is relative to `seed/` (AC-21).
- **Order placement (R-4, R-5, AC-14, AC-15)**: single transaction — begin; for each line SELECT product FOR UPDATE (SQLite: read + check inside transaction); if any qty > stock or stock = 0 → rollback, 409, nothing changed; else UPDATE stock = stock - qty, INSERT order (status "New", code like `TO-XXXXXX`) and order_lines; commit.
- **Shipping (R-2, AC-7)**: `shipping = 0 if subtotal >= 500000 else 30000`; `total = subtotal + shipping`. Pure function in `rules.py`, unit-tested with pytest.
- **Battery (R-7, AC-12)**: on product create/update, battery must be an integer 0–100 when category is laptop/dien-thoai/may-tinh-bang, and null for phu-kien (accessory). Reject 101, "abc", missing on devices; reject non-null on accessories. 422 on violation.
- **Search (R-8, AC-2)**: `lower(name) LIKE lower(%q%)` via SQLAlchemy `func.lower(...).like(...)`.
- **Checkout fields (R-6, AC-8)**: server-side Pydantic model requires name, phone, email, address (non-empty strings); 422 otherwise, no order created. Frontend mirrors with React Hook Form `required` rules.
- **Money (R-3)**: all values integer VND end to end.

API (JSON): `GET /api/products?search=&category=&grade=`, `GET /api/products/{id}`, `POST /api/orders`, `GET /api/orders` (newest first), `POST/PATCH /api/admin/products`, `GET /api/admin/orders`. Validation errors use FastAPI's 422 detail so the frontend can show field errors.

## 3. Frontend

- **Data layer**: TanStack Query for products, orders, cart-affecting mutations; invalidation after order/admin changes so the store updates at once (AC-11).
- **Cart**: React context + reducer, quantities keyed by product id. Header shows unit count = sum of quantities (R-1, AC-6). Not persisted (out of scope).
- **Home**: product grid with photo, name, price, grade badge, battery number; search input, category + grade filter selects (combine with search, AC-3); "Sold out" overlay on stock 0 (AC-4).
- **Product**: photo, description, price, grade with meaning (R-10), battery bar + number (R-9), stock, quantity picker capped at stock, add-to-cart disabled when sold out.
- **Cart**: line quantity edit (clamped to stock), remove, subtotal, shipping (R-2), total.
- **Checkout**: React Hook Form, four required fields, inline errors, submit → POST order → navigate to Confirmation.
- **Confirmation**: order code in JetBrains Mono, total, line summary.
- **Admin/Products**: table (name, category, grade, battery, price, stock), add/edit form with battery validation matching R-7.
- **Admin/Orders**: table newest first: code, customer, total, status (New default).
- **Money**: `formatVnd(n)` → `190.000 ₫` (dot thousands separator, integer VND) — unit-tested.

## 4. Root npm scripts (AC-20, AC-22)

- `install` → `npm install` in workspaces; `postinstall` → `uv sync` (fails clearly if uv missing).
- `dev` → start backend (`uv run uvicorn`) and frontend (`npm --workspace frontend run dev`) together (`concurrently` or a small Node script), with env pointing Vite proxy at the backend.
- `seed` → backend script/endpoint: reset products to seed data, delete all orders.
- `test` → `npm --workspace frontend run test` (vitest run) + `uv run pytest` + `npx playwright test`; fail the whole command if any part fails (AC-24).
- Playwright config: `channel: 'chrome'`, `webServer` starts the app itself, e2e uses its own `DB_PATH` so tests never touch real data.

## 5. Design touches (post-required polish)

Applied after the acceptance-criteria work passes, as time allows:

- Grade badges: A → Sea Green, B → Marigold, C → Coral, Parts → Raspberry (BRAND.md palette, R-10).
- Battery: horizontal bar plus the number, number in JetBrains Mono.
- Stock hint: "Only N left" when stock ≤ 3.
- Confirmation page: Sea Green accent panel, order code prominent in JetBrains Mono.
- Plain empty states (no results, empty cart, no orders) and plain error states — no borders-on-one-edge, rounded panels, light background `#F0F4F5`.
- Tagline in Instrument Serif on the home header; body/headings Instrument Sans.

## 6. Time-boxed stages (90 min)

| Stage | Time | Work |
|---|---|---|
| 0. Skipped | — | Clarify + requirements already done; no separate design.md stage; this plan is the design input. |
| 1. Scaffold | 0–10 | Root package.json + workspace, pyproject, uv env, Vite + React + TS app, install deps, Vite proxy, FastAPI hello + static images. |
| 2. DB + seeding | 10–20 | SQLAlchemy Core schema, self-seed from seed JSON, seed script, `npm run seed`, products list API + search + filters. |
| 3. Store pages | 20–45 | Home grid/search/filters/sold-out, Product, Cart with unit count, VND formatting, Checkout (RHF), Confirmation, router + header. |
| 4. Orders | 45–55 | Order transaction (R-4/R-5), shipping rule, required-fields validation, order code, stock drop. |
| 5. Admin | 55–65 | Products table + add/edit with battery validation, Orders table newest first. |
| 6. Tests | 65–80 | pytest (shipping, stock, battery, order transaction), Vitest (formatVnd, cart count, filters), Playwright e2e (place order, own DB), `npm test` wiring. |
| 7. Polish + audit | 80–90 | Design touches from §5, console check (AC-25), README run notes, write `agentworks-docs/audit.md`. |

If time runs short, priority order: acceptance criteria first, admin second, polish last (polish is explicitly post-required).

## 7. Test plan

- **pytest**: shipping boundary (490.000/500.000/above), battery validation matrix, order transaction rollback on insufficient stock, self-seed and seed reset, case-insensitive search.
- **Vitest**: `formatVnd`, cart unit count and quantity/remove updates, filter combination logic.
- **Playwright** (`e2e/order.spec.ts`): start app via `webServer` with its own DB, browse, add to cart, checkout, submit, assert confirmation code + total and stock drop.
- All test runs use a separate SQLite file (`DB_PATH` env), never the dev database.
