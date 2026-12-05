# Requirements Document

## Introduction

Take Ownership sells checked, refurbished laptops, phones, and tablets. This document specifies the lean web shop to be built: a customer store and an owner admin, running locally on the owner's computer. Scope is the lean 90-minute build; extras are out of scope (see [Out of scope](#out-of-scope)).

Source of truth: `docs/requirements.md`, `docs/TECH_STACK.md`, `docs/BRAND.md`, `seed/seed-products.json`.

## Requirements

## Actors

- **Customer**: browses the store, buys devices, sees the order confirmation.
- **Owner (admin)**: manages products and views orders. No sign-in; both roles run on the same computer.

## User stories

### Store

- **US-1 Home page**: As a customer, I see a grid of products with photo, name, price, condition-grade badge, and battery as a number, so I can judge condition and stock at a glance.
- **US-2 Search**: As a customer, I search products by name, so I can find a device quickly. Matching ignores upper/lower case.
- **US-3 Filters**: As a customer, I filter by category and by grade, so I can narrow the grid. Filters combine with search.
- **US-4 Sold out**: As a customer, I see "Sold out" on devices with stock 0, so I don't try to buy them.
- **US-5 Product page**: As a customer, I open a product page and see photo, description, price, grade with its meaning, a battery bar, stock, a quantity picker, and add-to-cart.
- **US-6 Cart**: As a customer, I change quantities and remove lines in the cart, and I see subtotal, shipping, and total. The header always shows the number of cart items, counting every unit (not lines).
- **US-7 Checkout**: As a customer, I enter name, phone, email, and address, and place the order with no online payment. All four fields are required: an empty field shows an error and no order is created.
- **US-8 Confirmation**: As a customer, after placing the order I see a confirmation page with the order code and total.

### Admin

- **US-9 Product list**: As the owner, I see a products table with grade and battery, so I can review inventory.
- **US-10 Add/edit product**: As the owner, I add and edit products, including grade and battery, and the store shows the change at once. A new product may have no photo or use an image already in `seed/images/`.
- **US-11 Orders list**: As the owner, I see orders newest first, with order code, customer, total, and status (New, Shipping, Completed, Cancelled). A new order starts as New.

### System

- **US-12 Seeding**: As the owner, an empty database self-seeds the 10 devices from `seed/seed-products.json` with photos, and `npm run seed` resets products to the sample data and deletes every order.
- **US-13 Money display**: As a customer, all money shows as Vietnamese dong formatted like `190.000 ₫`, as integer VND.

## Rules (behavioral requirements)

- **R-1 Cart counting**: The header cart count is the sum of line quantities (units), not the number of lines.
- **R-2 Shipping**: Subtotal ≥ 500.000 ₫ → shipping 0 ₫; otherwise shipping 30.000 ₫. Total = subtotal + shipping.
- **R-3 Money**: Prices, shipping, totals are integer VND, displayed with thousands separators and the ₫ symbol.
- **R-4 Stock guard**: A quantity above stock, or any quantity of a sold-out device, cannot be ordered. The server blocks it, not just the UI.
- **R-5 Order transaction**: Placing an order is one server transaction: check stock, lower stock, create the order. On failure (e.g. insufficient stock) nothing changes.
- **R-6 Required checkout fields**: name, phone, email, address — all four required; an empty field blocks order creation with an error.
- **R-7 Battery validation**: battery is an integer 0–100, required for laptops, phones, tablets; absent (null) for accessories.
- **R-8 Search**: case-insensitive match on product name.
- **R-9 Battery display**: battery shows as a number (a bar alone is not enough).
- **R-10 Grades**: A (Like new), B (Light wear), C (Visible wear), Parts (For parts), each with its own badge color.
- **R-11 Data persistence**: server-side data survives page refresh and backend restart.
- **R-12 Seed data integrity**: id, name, category, grade, battery, price, stock of the 10 sample products stay unchanged; names/descriptions stay Vietnamese.

## Acceptance criteria

### Store

- **AC-1**: `npm install` then `npm run dev` starts backend and frontend; the home page shows all 10 sample devices with the right photo, price, grade, and battery number.
- **AC-2**: Searching "macbook" finds the MacBook Air M1; a search in different casing (e.g. "MACBOOK", "macBook") gives the same result.
- **AC-3**: Filtering by category Laptop yields exactly d01–d03; by grade A yields d01, d04, d07, d09; category and grade filters combine with search.
- **AC-4**: d03 and d08 (stock 0) show "Sold out" and cannot be added to an order.
- **AC-5**: The product page shows description, grade with meaning, battery bar plus number, stock, quantity picker, and add-to-cart.
- **AC-6**: Adding 2 units of one product and 1 of another shows cart count 3; changing a quantity updates the count; removing a line drops its units.
- **AC-7**: Subtotal 490.000 ₫ (Pixel 6) shows shipping 30.000 ₫ and total 520.000 ₫; a subtotal of 500.000 ₫ or more shows shipping 0 ₫ and total = subtotal.
- **AC-8**: Submitting checkout with any of name, phone, email, address empty shows an error and creates no order.
- **AC-9**: A valid order creates a confirmation page with an order code and the total; stock drops by the ordered quantity; the order appears in admin as New, newest first.

### Admin

- **AC-10**: The products table lists all products with grade and battery.
- **AC-11**: Adding a product with all valid fields succeeds and the product appears in the store immediately; editing grade/battery shows the change at once.
- **AC-12**: Adding a laptop without battery, or with battery 101 or "abc", is rejected; an accessory with battery 90 is rejected (or battery not required); battery must be an integer 0–100 for laptop/phone/tablet.
- **AC-13**: The orders table lists orders newest first with code, customer, total, status.

### Rules and system

- **AC-14**: Requesting an order with quantity > stock fails server-side; no order is created and stock is unchanged.
- **AC-15**: A failed order leaves no partial changes: stock, products, and orders are exactly as before.
- **AC-16**: Restarting the backend keeps all data; refreshing the browser keeps the current view consistent with server data.
- **AC-17**: `npm run seed` restores the 10 sample products unchanged (id, name, category, grade, battery, price, stock) and deletes all orders.
- **AC-18**: All money renders as integer VND with `₫` (e.g. `190.000 ₫`, `14.900.000 ₫`).
- **AC-19**: The UI follows `docs/BRAND.md`: Instrument Sans/Serif/JetBrains Mono fonts, the defined palette, rounded panels, plain tone.

### Build and tests

- **AC-20**: Layout is: `frontend/` (Node 22.12+, TypeScript, React, Vite, React Router, React Hook Form, TanStack Query), `backend/` (Python 3.12, uv, FastAPI), `pyproject.toml` + `uv.lock` at root, `package.json` at root with `frontend/` as npm workspace.
- **AC-21**: One SQLite file via SQLAlchemy Core only, no raw SQL; empty DB self-seeds; backend serves `seed/images/` at the `image` path relative to `seed/`.
- **AC-22**: Root scripts: `install` (postinstall runs `uv sync`), `dev` (starts both), `seed` (reset + delete orders), `test` (runs all tests, fails on any failure).
- **AC-23**: Vitest frontend unit tests, pytest backend tests covering shipping and stock, and one Playwright e2e in `e2e/` that places an order (channel `'chrome'`, starts the app itself, uses its own database).
- **AC-24**: `npm test` passes from a clean checkout with no other process running.
- **AC-25**: The app causes no errors in the browser console during normal use.

## Out of scope

- All "Extras, if there's time" items in `docs/requirements.md` (sorting, cart persistence, phone/email format validation, product deletion, status changes, order lookup, admin overview).
- Sign-in, online payment, discount codes, serial numbers per device, image upload, email, dark mode, phone layout, deployment.
