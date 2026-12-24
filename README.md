# Eazeevent

> **Make your Event Easy and Grand!**

**Live Demo:** [https://eazeevent.onrender.com](https://eazeevent.onrender.com)  
**Backend API:** [https://eazeevent-backend.onrender.com](https://eazeevent-backend.onrender.com) · [API Docs (`/docs`)](https://eazeevent-backend.onrender.com/docs)

Eazeevent is a full-stack Event Management and Vendor Marketplace platform built with **FastAPI**, **SQLAlchemy**, and **Vanilla JavaScript**. It connects event hosts (customers) with verified service providers (vendors) and equips administrators with platform analytics, vendor verification, escrow management, and support tools—all enhanced by **Eazee AI**, a Gemini-powered event planning concierge.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [API Reference](#api-reference)
- [Local Development Setup](#local-development-setup)
- [Environment Variables](#environment-variables)
- [Docker Deployment](#docker-deployment)
- [Cloud Deployment (Render)](#cloud-deployment-render)
- [Testing & Continuous Integration](#testing--continuous-integration)
- [Security Highlights](#security-highlights)
- [Operational Notes](#operational-notes)
- [Credits & Source Attribution](#credits--source-attribution)

---

## Architecture Overview

```mermaid
flowchart LR
    UI["Static Frontend (HTML / Tailwind / Vanilla JS)"] -->|REST + JWT Bearer| API["FastAPI Backend"]
    API --> DB[("SQLite (Dev) / PostgreSQL (Prod)")]
    API --> RZP["Razorpay Payments API"]
    API --> AI["Google Gemini 2.5 Flash API"]
    API --> SMTP["SMTP Mail Server (or Console Simulator)"]
    API --> PDF["ReportLab PDF Invoices"]
    API --> FS["Local Static Uploads (/static/uploads)"]
```

- **Frontend:** Multi-page static HTML/CSS/JS application. Authenticated session state (JWT access token and user metadata) is stored in `sessionStorage` and cleared when the tab/browser closes.
- **Backend:** Modular FastAPI server with 8 route modules under `backend/app/routers/`.
- **Startup Defaults:** On every boot, `ensure_defaults()` in `backend/app/main.py` automatically creates missing database tables, default platform settings, and the initial admin account (`admin@eazeevent.com` / `admin123`) idempotently.

---

## Key Features

### Customer Portal (`dashboard.html`, `vendors.html`)
- **Event Dashboard:** Countdown tracking, budget progress, recent bookings, and inquiry status at a glance.
- **Budget & Expense Tracker:** Create, update, and delete expenses; the backend automatically recalculates total spending and flags the profile as `ON TRACK` or `AT RISK` (with exact overbudget amount).
- **Guest & RSVP Management:** Track guests, contact details, invitation sent status, and RSVP state (`Attending`, `Declined`, `Pending`).
- **Event Checklist & Timeline:** Organize planning tasks with categories/due dates and build a day-by-day/hourly event schedule.
- **Vendor Marketplace & Reviews:** Search and filter verified vendors by category, city, and keyword; submit inquiries; leave star ratings and reviews for vendors you have contacted or booked.
- **PDF Invoices & Receipts:** Download branded, ReportLab-generated booking invoices (`INV-00001`, etc.) showing itemized amounts, paid totals, and balance due.
- **Support Tickets:** Submit categorized, prioritized support requests directly to the platform admin team.

### Vendor Dashboard (`vendor_dashboard.html`)
- **Business Profile & Packages:** Manage business details, services offered, starting price, JSON packages, and uploaded images/proof documents.
- **Inquiry-to-Booking Workflow:** Update customer inquiries (`New Request`, `In Discussion`, `Booked`, `Declined`). Moving an inquiry to `Booked` automatically generates a confirmed booking, increments the vendor's booking count, and creates a `Pending` escrow transaction.
- **Availability Calendar:** Block and unblock specific event dates (`YYYY-MM-DD`).
- **Reviews & Earnings:** Reply directly to customer reviews, inspect transaction history, and view net earnings vs. escrow balance (calculated after platform commission).
- **Eazee Boost:** Purchase visibility boost plans (₹999 / ₹1,799 / ₹2,999) via Razorpay checkout.

### AI Concierge & Communication
- **Eazee AI Chat (`POST /api/ai/chat`):** Powered by **Gemini 2.5 Flash** with live context injected from verified vendors and the customer's wedding date, budget, and checklist. If no Gemini API key is configured, it gracefully falls back to local database vendor search by category and city.
- **Social Caption Generator (`POST /api/ai/generate-caption`):** Creates event/vendor captions in tones like *Romantic & Elegant*, *Fun & Playful*, *Professional & Formal*, and *Emotional & Heartfelt*, with template fallbacks.
- **AI Vendor Matchmaker (`GET /api/ai/match-vendors`):** Ranks top 3 verified vendors based on city match, remaining budget fit, and rating.
- **Inquiry-Scoped Chat (`/api/chat/{inquiry_id}`):** Direct messaging between the customer and vendor belonging to a specific inquiry.

### Payments, Escrow & Invoices
- **Razorpay Integration:** Server-side order creation derives the amount directly from the booking record (`booking.amount - booking.paid_amount`), preventing client-side price tampering.
- **Signature & Amount Verification:** Verifies the Razorpay HMAC signature and fetches the live payment record from Razorpay to confirm the captured amount matches the balance due before updating booking status and recording an escrow deposit.
- **Escrow Ledger:** Admin can release escrow funds to vendors (marking the booking as paid) or refund them (cancelling the booking).
- **PDF Invoices:** On-demand downloadable PDF receipts via ReportLab with ownership checks (accessible only to the booking's customer, vendor, or an admin).

### Admin Control Panel (`admin_*.html`)
- **Overview Analytics:** Real-time counts of customers, vendors, verified vendors, pending approvals, total non-cancelled revenue, and commission earned.
- **Vendor Verification:** Review uploaded proof documents and approve pending vendors (pending vendors are blocked from logging in until verified; verification triggers an email alert).
- **Customer Management:** Update customer risk status, delete accounts, or temporarily impersonate a customer account (with admin token restoration on exit).
- **Dynamic Admin Profile:** View and update administrator name, email, and password from the profile modal.
- **Finance & Platform Settings:** Configure platform name, support email, commission rate (default `5%`), currency symbol (default `₹`), maintenance mode, and Gemini API key.
- **Support Tickets & Activity Logs:** Reply to/resolve customer tickets and review administrative activity logs.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | HTML5, TailwindCSS, CSS3 Variables (`css/global.css`), Vanilla JavaScript (ES6+), Fetch API, Google Fonts, Material Symbols |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic |
| **ORM & Database** | SQLAlchemy 2.0, SQLite (local default), PostgreSQL 15 (Docker / Render production) |
| **Authentication** | PyJWT (`HS256`, 24h expiry), `bcrypt` password hashing, FastAPI `HTTPBearer` + `RoleChecker` |
| **Payments & PDF** | Razorpay Python SDK, ReportLab |
| **AI & Notifications** | Google Gemini 2.5 Flash REST API (`requests`), Python `smtplib` (with local console simulator fallback) |
| **Testing & CI** | Pytest, pytest-mock, GitHub Actions |
| **Deployment** | Docker, Docker Compose, Render (Web Service + Static Site + PostgreSQL) |

---

## Project Structure

```text
eazeevent/
├── .github/
│   └── workflows/
│       └── tests.yml                # GitHub Actions CI — runs pytest on push/PR to main
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   ├── admin.py             # Admin analytics, profile, verification, escrow, tickets
│   │   │   ├── ai.py                # Gemini AI concierge, caption generator, vendor matchmaker
│   │   │   ├── auth.py              # Registration, login (rate-limited), OTP password reset
│   │   │   ├── chat.py              # Inquiry-scoped customer–vendor messaging
│   │   │   ├── customers.py         # Customer profile, expenses, guests, checklist, timeline, tickets
│   │   │   ├── invoices.py          # ReportLab PDF invoice/receipt generation
│   │   │   ├── payments.py          # Razorpay order creation & verified escrow recording
│   │   │   └── vendors.py           # Public directory, vendor portal, reviews, boost, uploads, calendar
│   │   ├── config.py                # .env loader & Settings (auto-normalizes postgres:// URLs)
│   │   ├── database.py              # SQLAlchemy engine, SessionLocal, get_db dependency
│   │   ├── deps.py                  # JWT bearer authentication & RoleChecker RBAC guard
│   │   ├── main.py                  # FastAPI app, CORS, static mounts, router registration, ensure_defaults()
│   │   ├── models.py                # 16 SQLAlchemy ORM database models
│   │   ├── notifications.py         # SMTP email sender with local console simulator fallback
│   │   ├── schemas.py               # Pydantic request/response validation schemas
│   │   └── security.py              # bcrypt hashing & HS256 JWT token utilities
│   ├── tests/                       # 43 automated pytest tests (isolated SQLite, mocked Razorpay)
│   │   ├── conftest.py
│   │   ├── test_admin.py
│   │   ├── test_ai.py
│   │   ├── test_auth.py
│   │   ├── test_chat_and_boost.py
│   │   ├── test_customer.py
│   │   ├── test_marketplace.py
│   │   ├── test_payments.py
│   │   └── test_timeline_tickets.py
│   ├── .dockerignore
│   ├── .env.example                 # Backend environment variable template
│   ├── Dockerfile                   # Multi-stage Python 3.11-slim image
│   ├── requirements.txt             # Runtime & test dependencies
│   ├── seed.py                      # Destructive clean DB reset + default admin seeder
│   └── test_api.py                  # Legacy manual API script
├── css/
│   └── global.css                   # Shared styles and CSS custom properties
├── js/
│   ├── config.js                    # Auto-switches API_BASE_URL between localhost and Render
│   ├── index.js                     # Landing page & auth UI logic
│   ├── dashboard.js                 # Customer portal logic
│   ├── vendors.js                   # Vendor marketplace browsing & inquiries
│   ├── vendor_dashboard.js          # Vendor portal logic
│   └── admin.js                     # Admin portal, profile modal & impersonation handling
├── report_images/                   # Project report image assets
├── index.html                       # Public landing page
├── dashboard.html                   # Customer dashboard
├── vendors.html                     # Public vendor marketplace
├── vendor_dashboard.html            # Vendor management dashboard
├── admin_overview.html              # Admin overview & analytics
├── admin_customers.html             # Admin customer management
├── admin_vendors.html               # Admin vendor verification
├── admin_finance.html               # Admin transactions & escrow ledger
├── admin_settings.html              # Admin platform & AI settings
├── .env.example                     # Root Docker Compose env template (POSTGRES_PASSWORD)
├── .gitignore
├── docker-compose.yml               # FastAPI + PostgreSQL 15 with healthcheck
├── smoke_test.py                    # End-to-end live API smoke test script
└── README.md
```

---

## Database Schema

All models are defined in [`backend/app/models.py`](backend/app/models.py) and auto-created on startup via `Base.metadata.create_all(bind=engine)`:

| Table | Purpose |
|---|---|
| `users` | Core accounts (`email`, `hashed_password`, `name`, `role`, `is_active`) |
| `customer_profiles` | Phone, wedding date, estimated/actual budget, `ON TRACK`/`AT RISK` status, proof file |
| `vendor_profiles` | Business info, category, city, rating, verification status, pricing, JSON packages, boost flag |
| `expenses` | Customer budget line items, paid amounts, and payment status |
| `guests` | Guest contact info, RSVP status, and invitation tracking |
| `checklist_items` | Customer planning tasks with category, status, and due dates |
| `timeline_items` | Customer event schedule entries (day/date, time, description) |
| `inquiries` | Customer-to-vendor requests (`New Request`, `In Discussion`, `Booked`, `Declined`) |
| `bookings` | Confirmed bookings linked to customer and vendor with amount/paid tracking |
| `transactions` | Escrow deposit, payout, refund, and boost fee ledger records |
| `reviews` | Customer ratings/reviews for vendors with vendor reply support |
| `chat_messages` | Messages scoped to individual inquiries |
| `blocked_dates` | Vendor unavailable calendar dates (`YYYY-MM-DD`) |
| `support_tickets` | Customer support tickets with JSON-serialized admin replies |
| `activity_logs` | Administrative audit/activity feed |
| `admin_settings` | Platform name, support email, commission rate, currency symbol, maintenance mode, Gemini API key |

---

## API Reference

Interactive OpenAPI documentation is available at `http://127.0.0.1:8000/docs` when the backend is running.

| Group | Prefix | Key Endpoints | Auth |
|---|---|---|---|
| **Health** | `/` | `GET /` | Public |
| **Auth** | `/api/auth` | `POST /register/customer`, `POST /register/vendor`, `POST /login`, `POST /password-reset/request`, `POST /password-reset/confirm` | Public |
| **Customer** | `/api/customer` | `GET/PUT /profile`, CRUD `/expenses`, CRUD `/guests`, CRUD `/checklist`, `GET/POST/DELETE /timeline`, `GET /bookings`, `GET/POST /inquiries`, `POST /tickets` | Customer |
| **Vendors (Public)** | `/api/vendors` | `GET ""` (filter by `category`, `city`, `q`), `GET /{vendor_id}`, `GET /{vendor_id}/reviews`, `POST /upload` | Public |
| **Vendors (Action)** | `/api/vendors` | `POST /{vendor_id}/reviews` | Customer |
| **Vendors (Portal)** | `/api/vendors/portal` | `GET/PUT /profile`, `GET /bookings`, `GET /inquiries`, `PUT /inquiries/{id}`, `POST /reviews/{id}/reply`, `GET /transactions`, `GET /earnings`, `POST /boost/create-order`, `POST /boost/verify-signature`, `GET /calendar/blocked`, `POST /calendar/toggle-block` | Vendor |
| **Payments** | `/api/payments` | `POST /create-order`, `POST /verify-signature` | Customer (owner) |
| **Invoices** | `/api/invoices` | `GET /booking/{booking_id}` (downloads PDF) | Booking owner or Admin |
| **Chat** | `/api/chat` | `GET /{inquiry_id}`, `POST /{inquiry_id}` | Inquiry customer or vendor |
| **AI** | `/api/ai` | `POST /chat`, `POST /generate-caption`, `GET /match-vendors` (customer) | Public / Customer |
| **Admin** | `/api/admin` | `GET/PUT /profile`, `GET /overview`, `GET /customers`, `PUT /customers/{email}/status`, `DELETE /customers/{email}`, `POST /impersonate/{email}`, `GET /vendors`, `POST /vendors/{id}/verify`, `GET/PUT /settings`, `GET /tickets`, `POST /tickets/{id}/reply`, `POST /tickets/{id}/resolve`, `GET/POST /activities`, `GET /transactions`, `POST /transactions/{id}/release`, `POST /transactions/{id}/refund` | Admin |

---

## Local Development Setup

### Prerequisites
- Python **3.11+** (3.9+ compatible)
- Git
- A modern web browser

### 1. Backend Setup

```bash
# 1. Go to the backend directory
cd backend

# 2. Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Windows (CMD):
.\venv\Scripts\activate.bat
# Linux / macOS:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create backend/.env from the template and set a strong SECRET_KEY
cp .env.example .env
# Generate a secure SECRET_KEY:
python -c "import secrets; print(secrets.token_hex(32))"

# 5. Start the FastAPI server
uvicorn app.main:app --reload --port 8000
```

On startup, `ensure_defaults()` automatically creates `eazeevent.db`, default platform settings, and the default administrator account:
- **Email:** `admin@eazeevent.com`
- **Password:** `admin123` *(change this immediately after logging in)*

> **Note on `backend/seed.py`:** Running `python seed.py` calls `Base.metadata.drop_all()` before recreating tables and seeding only the admin user and default settings. Only use it when you want to **wipe and reset** the database.

API docs are served at `http://127.0.0.1:8000/docs`.

### 2. Frontend Setup

Serve the repository root with any static HTTP server (to avoid `file://` origin CORS issues):

```bash
# From the repository root:
python -m http.server 5500
```

Then open `http://127.0.0.1:5500/index.html` (or use VS Code's **Live Server** extension). `js/config.js` automatically targets `http://127.0.0.1:8000` when accessed from `localhost` or `127.0.0.1`.

---

## Environment Variables

### Backend (`backend/.env` — see [`backend/.env.example`](backend/.env.example))

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | Yes | *(none — app fails to start if unset)* | Secret key used to sign HS256 JWT tokens |
| `DATABASE_URL` | No | `sqlite:///./eazeevent.db` | SQLAlchemy DB URL (`postgres://` is auto-rewritten to `postgresql://`) |
| `ALLOWED_ORIGINS` | Recommended | `*` | Comma-separated CORS origins (e.g. `http://127.0.0.1:5500,http://localhost:5500`) |
| `API_BASE_URL` | No | `http://127.0.0.1:8000` | Base URL reference for local development |
| `RAZORPAY_KEY_ID` | For payments | placeholder | Razorpay key ID (`rzp_test_...` / `rzp_live_...`) |
| `RAZORPAY_KEY_SECRET` | For payments | placeholder | Razorpay secret key (backend only — never expose to frontend) |
| `SMTP_HOST` | Optional | `smtp.gmail.com` | SMTP host for transactional emails |
| `SMTP_PORT` | Optional | `587` | SMTP TLS port |
| `SMTP_USER` | Optional | `""` | SMTP username (if unset, emails print to the console simulator) |
| `SMTP_PASSWORD` | Optional | `""` | SMTP password or app password |
| `SMTP_FROM_EMAIL` | Optional | `noreply@eazeevent.com` | Sender email address |

### Root (`.env` — see [`.env.example`](.env.example), Docker Compose only)

| Variable | Required | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | Yes (Docker) | Password interpolated by `docker-compose.yml` for the PostgreSQL container and `DATABASE_URL` |

> **Gemini API Key:** Configured dynamically at runtime through **Admin Settings** (stored in the `admin_settings` table). If omitted, Eazee AI uses built-in local fallbacks.

---

## Docker Deployment

```bash
# 1. Create root .env (sets POSTGRES_PASSWORD)
cp .env.example .env

# 2. Create backend/.env (sets SECRET_KEY, ALLOWED_ORIGINS, Razorpay/SMTP keys)
cp backend/.env.example backend/.env

# 3. Build and start PostgreSQL 15 + FastAPI backend
docker-compose up --build -d
```

- **PostgreSQL 15:** Health-checked with `pg_isready` before the backend starts (`condition: service_healthy`).
- **FastAPI Backend:** Exposed on port `8000`, with uploaded files persisted in `./backend/static/uploads`.
- Default admin and platform settings are created automatically on container startup.

---

## Cloud Deployment (Render)

### Backend (Render Docker Web Service)
- **Root Directory:** `backend`
- **Environment:** Docker (`backend/Dockerfile`, listens on `${PORT:-8000}`)
- **Required Env Vars:** `SECRET_KEY`, `DATABASE_URL` (Render PostgreSQL add-on — `postgres://` URLs are normalized automatically), `ALLOWED_ORIGINS`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` (plus optional `SMTP_*`).

### Frontend (Render Static Site)
- **Root Directory:** `.`
- **Build Command:** *(blank)*
- **Publish Directory:** `.`
- Update the production URL in [`js/config.js`](js/config.js) if deploying to a different backend service URL:
  ```js
  const API_BASE_URL = (window.location.hostname === "127.0.0.1" || window.location.hostname === "localhost")
      ? "http://127.0.0.1:8000"
      : "https://eazeevent-backend.onrender.com";
  ```

---

## Testing & Continuous Integration

### Automated Test Suite (43 tests)

```bash
cd backend
python -m pytest tests/ -v --tb=short
```

Tests cover authentication and password reset, customer CRUD, admin endpoints, vendor search/inquiries/bookings/PDF invoices, mocked Razorpay payments, chat & boost flows, timelines/support tickets, and AI endpoints—all running against an isolated SQLite database with no live credentials needed.

### GitHub Actions CI

Every push and pull request to `main` runs the full test suite automatically via [`.github/workflows/tests.yml`](.github/workflows/tests.yml) on Python 3.12.

### Live Smoke Test

`smoke_test.py` exercises customer registration/login, public vendor listing, admin login/overview, vendor registration, admin verification, and vendor portal access against the configured `BASE_URL`:

```bash
python smoke_test.py
```

---

## Security Highlights

- **Fail-fast Secrets:** `SECRET_KEY` has no hardcoded default; startup raises an error if unset.
- **Password & Token Security:** Passwords are hashed with `bcrypt`; sessions use HS256 JWTs (24h expiry) stored in `sessionStorage`.
- **Role-Based Access Control (RBAC):** Dedicated `RoleChecker` guards protect customer, vendor, and admin routes. Pending vendors cannot log in until approved by an admin.
- **Ownership Checks:** Payments, invoices, inquiries, bookings, expenses, guests, checklist items, timeline items, reviews, and chat messages verify caller ownership.
- **Payment Integrity:** Razorpay order amounts are computed server-side from booking records, and verification cross-checks both the HMAC signature and the actual captured payment amount.
- **Rate Limiting & Upload Validation:** In-memory rate limits protect login (5/min/email), password reset OTP requests (1/60s/email, 5 verification attempts max, 10m expiry, non-enumerating response), and file uploads (10/min/IP, 5MB cap, extension + MIME allowlist).

---

## Operational Notes

- **Change default admin credentials immediately** after first login (`admin@eazeevent.com` / `admin123`).
- **In-memory state:** Login rate limits, upload rate limits, and password-reset OTPs are stored in process memory and reset on server restart (use Redis if scaling to multiple workers).
- **Destructive seed script:** `backend/seed.py` drops all tables before seeding; startup defaults in `app/main.py` are safe and idempotent.
- **Local uploads:** Uploaded images and proof documents are stored under `backend/static/uploads/`; attach persistent storage or object storage (e.g. S3/Cloudinary) for ephemeral cloud filesystems.

---

## Credits & Source Attribution

This repository is a standalone snapshot of the **Eazeevent** project hosted under `sonu50527/eazeevent`, originally developed at [Hrithik08raj/Eazeevent](https://github.com/Hrithik08raj/Eazeevent). Original project authorship and prior development credit belong to **Hrithik Raj (`Hrithik08raj`)** and contributors.
