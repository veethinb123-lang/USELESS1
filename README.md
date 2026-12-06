# USELESS™

**Things You Don't Need. But Deserve.**

USELESS™ is a full-stack e-commerce storefront for charmingly unnecessary objects, built with a responsive Midnight Navy / Daylight Slate HTML/CSS/JavaScript frontend and a Python Flask + SQLite REST API backend.

## Project Map

### Frontend (`frontend/`)
- `index.html` — Editorial storefront landing page (hero, catalog, studio telemetry, manifesto, reviews carousel & form, newsletter, contact form, cart drawer).
- `shop.html` — Full catalog view with category pills, search bar, price filters, and sorting.
- `product.html` — Individual product detail view with stock status, quantity selector, and object reviews.
- `auth.html` — Sign in and account registration with automatic guest cart merging.
- `checkout.html` — Test-mode checkout flow (`test_card`, `test_upi`, `cod_test`) and order confirmation.
- `account.html` — Collector profile, authenticated order history, and guest order receipt lookup.
- `admin.html` — Role-protected Studio Admin Console (analytics, product/category CRUD, order fulfillment, review moderation, contact messages).
- `css/style.css`, `css/responsive.css` — Design tokens, Midnight Navy / Daylight Slate themes, and responsive layouts.
- `js/` — `api.js`, `products.js`, `layout.js`, `cart.js`, `main.js`, `auth.js`, `product-detail.js`, `checkout.js`, `account.js`, `admin.js`.
- `assets/icons/favicon.svg` — Studio brand icon.

### Backend (`backend/`)
- `app.py` — Flask server entry point, CORS configuration, security headers, static frontend serving, and `--create-admin` CLI.
- `database.py` — SQLite connection, schema initialization, backwards-compatible migrations, and catalog seeding.
- `models.py` — Database CRUD operations, atomic order placement, and admin analytics.
- `routes.py` — `/api/*` REST endpoints for auth, catalog, cart, orders, reviews, contact, newsletter, and admin operations.
- `requirements.txt` — Pinned Python dependencies (`Flask`, `Flask-Cors`, `itsdangerous`, `Werkzeug`).
- `test_api.py` — Automated integration test suite.

## Setup & Run

```powershell
# Activate virtual environment (or create one and install backend/requirements.txt)
.\.venv\Scripts\python.exe backend\app.py
```

Open `http://127.0.0.1:5000/` in your browser.

### Create an Admin Account

```powershell
.\.venv\Scripts\python.exe backend\app.py --create-admin --email admin@useless.local
```

### Run Automated Tests

```powershell
.\.venv\Scripts\python.exe backend\test_api.py
```
