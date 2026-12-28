# Inredi • Backend codebase plan

**Phase 1**

How the Phase 1 backend is built: tech stack, Docker services, `.env` and S3, payments with Wompi, workers and beat, and the folder structure with what each file holds. Business rules are in the [master plan](Inredi_Master_v1.md), tables in the [database schema](Inredi_Database_Schema_v1.md), endpoints in the [API](Inredi_API_v1.md). Endpoint numbers (#) below are the ones in the API doc.

---

## 1. Tech stack

| Area | Choice | What it's for |
|---|---|---|
| Language | Python 3.13 | Docker image `python:3.13-slim` |
| Packages | uv, with `pyproject.toml` and `uv.lock` | `pyproject.toml` lists the libraries; `uv.lock` pins every exact version and is committed |
| Web framework | FastAPI on Uvicorn | REST endpoints, the `/ws` WebSocket, API docs at `/docs` |
| Settings | pydantic-settings | Reads `.env` |
| Database access | SQLAlchemy 2.x (async), asyncpg, GeoAlchemy2 | All database access, PostGIS columns |
| Migrations | Alembic | Database schema changes |
| Background jobs | Celery 5 + Celery beat, Redis as broker | Ride search timers, charges, payouts, messages, scheduled jobs ([section 5](#5-workers-and-beat)) |
| Cache and realtime | Redis 7 | Driver positions (GEO), SMS and email codes, WebSocket tickets, realtime events between `api` copies |
| Sign-in | PyJWT, bcrypt | Access tokens, quote tokens, password hashes |
| Encryption | cryptography | ID, licence and bank account numbers, encrypted before they reach the database |
| Error alerts | sentry-sdk | Tells the team about errors, failed jobs and late jobs. Personal data is removed before sending. Off while `SENTRY_DSN` is empty |
| Outside APIs | httpx | Wompi, Google Maps, the OpenStreetMap search and Onurix as plain HTTP calls (no SDKs) |
| Push | firebase-admin | FCM for Android and iOS |
| Holidays | holidays | Colombia's public holidays, for the fare's **Also on holidays** switch. Works offline; 0.99 or later has the holiday added in June 2026 |
| Email | Python's own `smtplib` | Both web admins (authentication, recovery, review outcomes and operational alerts) through any SMTP server; no extra library |
| File storage | boto3 | Signed S3 upload and view links |
| Tests | pytest, pytest-asyncio | Dev group only, not in the Docker image |

**pyproject.toml**
```toml
[project]
name = "inredi-backend"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "fastapi",
    "uvicorn[standard]",
    "pydantic-settings",
    "email-validator",
    "sqlalchemy[asyncio]",
    "asyncpg",
    "alembic",
    "geoalchemy2",
    "redis",
    "celery",
    "httpx",
    "pyjwt",
    "bcrypt",
    "cryptography",
    "boto3",
    "firebase-admin",
    "holidays>=0.99",
    "sentry-sdk",
]

[dependency-groups]
dev = ["pytest", "pytest-asyncio"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
```

Not used on purpose: tenacity (saved work is tried again by the outbox, [5.1](#51-how-saved-work-runs)), the Onurix SDK (one httpx call), phonenumbers (a simple +57 check), shapely (PostGIS checks GeoJSON), structlog (Python's logging).

---

## 2. Docker services

| Service | What it runs | Why we need it |
|---|---|---|
| `api` | FastAPI: all 164 endpoints, the `/ws` WebSocket and both Wompi webhooks. Calls Wompi directly only for acceptance data and to save a card or Nequi account | Every app and portal talks to it |
| `worker` | Celery worker, queues `default` and `notifications` | Charges, payouts, Wompi messages, push, SMS and email, and the jobs that beat starts |
| `worker-dispatch` | Celery worker, only the queue `dispatch` | The 15-second search timers and SOS alerts. A long payout run can never delay them |
| `beat` | Celery beat, **exactly one copy** | Starts the scheduled jobs on time |
| `postgres` | `postgis/postgis:16` | The 45 tables, and the areas of cities and airports |
| `redis` | `redis:7` | Celery broker, driver positions, SMS and email codes, WebSocket tickets, realtime events |

- `api`, `worker`, `worker-dispatch` and `beat` are **one image** with four start commands. `api` and the workers can run several copies; `beat` never more than one.
- Every service has `restart: always`. Docker only marks a stuck container as unhealthy, it doesn't restart it: so the `api` check calls `GET /health` every 30 seconds, and after 3 calls without any answer it stops the process and Docker starts it again. A 503 counts as an answer: restarting the API doesn't repair a database.
- Redis saves to disk (append-only file). If it is lost anyway, positions come back within 10 seconds, saved work is queued again from the database, and people ask for a new code.
- Files go to **AWS S3 in every environment**, including dev. There is no local storage service.
- Migrations and the seed are commands, not services ([section 8](#8-commands)).

---

## 3. `.env` and S3 storage

### 3.1 `.env.example`

```
# App
APP_ENV=local                       # local | staging | production
SECRET_KEY=change-me                # signs access and quote tokens
ENCRYPTION_KEYS=                    # encrypts ID and bank numbers; newest first, old ones kept to read old data
HASH_KEY=                           # finds duplicate ID numbers; never changes
SENTRY_DSN=                         # error alerts; empty = off
CORS_ORIGINS=http://localhost:3000,http://localhost:3001
TRACKING_BASE_URL=http://localhost:3000/t   # live-map link that riders share
ORGANIZATION_PORTAL_URL=http://localhost:3001   # link in the email with the temporary password

# Database
POSTGRES_USER=inredi
POSTGRES_PASSWORD=inredi
POSTGRES_DB=inredi
DATABASE_URL=postgresql+asyncpg://inredi:inredi@postgres:5432/inredi
TEST_DATABASE_URL=postgresql+asyncpg://inredi:inredi@localhost:5432/inredi_test

# Redis
REDIS_URL=redis://redis:6379/0

# File storage (AWS S3)
S3_BUCKET=inredi-dev-files          # your bucket; one per environment
S3_REGION=us-east-1                 # your bucket's region
S3_ACCESS_KEY_ID=                   # key of the IAM user below
S3_SECRET_ACCESS_KEY=

# Wompi credentials and API endpoints for sandbox testing and live deployment
WOMPI_BASE_URL=https://sandbox.wompi.co/v1   # production: https://production.wompi.co/v1
WOMPI_PUBLIC_KEY=
WOMPI_PRIVATE_KEY=
WOMPI_EVENTS_SECRET=                # checks webhook signatures
WOMPI_INTEGRITY_SECRET=             # signs transaction requests
WOMPI_PAYOUTS_BASE_URL=https://api.sandbox.payouts.wompi.co/v1   # production: https://api.payouts.wompi.co/v1
WOMPI_PAYOUTS_API_KEY=
WOMPI_PAYOUTS_USER_PRINCIPAL_ID=
WOMPI_PAYOUTS_EVENTS_SECRET=        # checks payout webhooks (confirm with Wompi)

# Google Maps
GOOGLE_MAPS_API_KEY=

# City search (OpenStreetMap; used only when Superadmin adds or updates an area)
MAP_SEARCH_URL=https://nominatim.openstreetmap.org
MAP_SEARCH_API_KEY=                 # only for a paid provider
MAP_SEARCH_USER_AGENT=inredi-backend   # the service asks every app to say its name

# Business numbers (defaults shown). Restart api, both workers and beat after a change
SEARCH_WAVES_KM=[1.5,3.5,6]
DRIVERS_PER_WAVE=5
OFFER_SECONDS=15
COMMISSION_PERCENT=15               # IVA included; saved on each booking
IVA_PERCENT=19
PAYOUT_MINIMUM_COP=20000
DUES_LIMIT_COP=100000
PIN_SUGGESTION_RADIUS_M=200
TEEN_RIDES_ENABLED=false
PAYMENT_ESCALATION_MINUTES=30

# Onurix (SMS)
ONURIX_CLIENT_ID=
ONURIX_API_KEY=

# Email (SMTP)
SMTP_HOST=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM=                          # sender address

# Firebase (push)
FCM_CREDENTIALS_FILE=/app/secrets/firebase.json   # service account file, never committed

# First Superadmin (seed)
SUPERADMIN_EMAIL=
SUPERADMIN_PASSWORD=                # min 12 characters
SUPERADMIN_NAME=Superadmin
```

`.env` is never committed; `.env.example` is. With `APP_ENV=production` the server refuses to start with the mock, with `SECRET_KEY=change-me` or without the encryption keys. Keep a copy of `ENCRYPTION_KEYS` and `HASH_KEY` in a safe place outside the server: without them the encrypted numbers can't be read again. With `APP_ENV=local` and no Onurix or SMTP keys, codes are written to the log. The business numbers can be left out: `config.py` holds the same defaults ([master 6.9](Inredi_Master_v1.md#69-numbers-in-config)).

### 3.2 How files are saved

1. The app asks for an upload link: `POST /uploads {purpose, owner_id, content_type, size_bytes}` (#8).
2. The API checks the caller may upload for that owner and builds the file key (3.3).
3. The API returns a **signed upload link valid 10 minutes**. S3 itself refuses files over 10 MB or not PDF, JPG or PNG.
4. The app uploads **straight to S3**; the file never passes through our server. The app then sends the `file_key` in the form.
5. To view a file, detail endpoints return a **signed view link valid 5 minutes**.
6. Quarantine uploads. Scan actual bytes, verify signature, MIME and size, bind the immutable S3 version to its owner and purpose. Serve attached clean versions only. Remove abandoned uploads after 24 hours. Deleting a file erases all its versions.
7. When a portal opens someone's documents, the log records who opened which ones.

### 3.3 Where files go in the bucket

| Folder | What | Key |
|---|---|---|
| `customers/` | Profile photos | `customers/{customer_id}/{uuid}.jpg` |
| `drivers/` | ID, selfie, licence, control card, payout certificate | `drivers/{driver_id}/{uuid}.{ext}` |
| `vehicles/` | Vehicle documents and photos | `vehicles/{vehicle_id}/{uuid}.{ext}` |
| `organizations/` | Company documents | `organizations/{organization_id}/{uuid}.{ext}` |
| `tolls/` | Toll receipt photos | `tolls/{booking_id}/{uuid}.jpg` |

### 3.4 Bucket setup (dev and production)

| Setting | Value |
|---|---|
| Buckets | One per environment, e.g. `inredi-dev-files` and `inredi-prod-files`. Dev never writes to production |
| Public access | Block all. Files are reachable only through signed links |
| CORS | Allow `POST` and `GET` from the portal domains (and `http://localhost:3000`, `:3001` on the dev bucket). Mobile apps don't need CORS |
| IAM user | One per environment, with prefix-scoped `s3:PutObject`, `s3:GetObject` and `s3:GetObjectVersion`. Restrict `s3:DeleteObject` and `s3:DeleteObjectVersion` to the retention worker. Scope object permissions on `arn:aws:s3:::<bucket>/*`. Its key goes in `S3_ACCESS_KEY_ID` and `S3_SECRET_ACCESS_KEY` |
| Encryption | S3 default encryption (SSE-S3) on |
| Versioning | Enable versioning. Keep attached versions until the file is deleted. Expire unclaimed uploads after 24 h |

---

## 4. Payments with Wompi

### 4.1 Who pays and who gets paid

| Who | Pays with / is paid to |
|---|---|
| Customer | Cash (straight to the driver), a saved card, a saved Nequi account |
| Direct driver | Paid weekly to a bank or Nequi account in their own name |
| Organization | Paid monthly by bank transfer only |
| Fleet driver | Paid by their organization, outside Inredi |

### 4.2 Mock now, Wompi later

Wompi's approval is delayed, so everything is built and tested on a mock first.

| | |
|---|---|
| Files | Use `integrations/wompi_mock.py` temporarily in development. Once credentials arrive, replace the payment and payout imports with `integrations/wompi.py` using the same interface. Remove the mock module from the application. No provider selector or automatic fallback |
| Same path | The mock sends its results through the same code as the Wompi webhooks, so statuses, earnings, notifications and reconciliation are really tested |
| Cases | Approved, declined, error, voided, no balance, pending, no answer (timeout), the same message twice, wrong amount, Nequi refused, payout paid, payout failed, balance too low. Chosen by the test card, the Nequi phone or the payout account |
| In the apps | Test cards only. In mock mode the app never asks for a real card |
| Safety | With `APP_ENV=production` the server refuses to start while the mock is still in the build |
| Switching | Deploy the Wompi build to staging first. Isolate mock, sandbox and live data, queues, keys and callbacks. Validate signed events, collections and individual payout results in sandbox before enabling each live capability |

### 4.3 What runs where

| Action | Where it runs | How |
|---|---|---|
| Save a card (#26) | API, direct Wompi call | The app turns the card into a Wompi token; the API creates a Wompi payment source → ACTIVE |
| Save a Nequi account (#26) | API, direct Wompi call | The API asks Wompi for a Nequi token with the phone → PENDING. Wompi asks the rider to approve it in the Nequi app. The `nequi_token.updated` webhook (#16) says APPROVED → the API creates the payment source → ACTIVE; or DECLINED |
| Charge at drop-off | Worker | End Ride (#57) saves the trip, a PROCESSING payment, its first attempt and a `CHARGE_PAYMENT` event in one transaction, and answers the driver at once. The worker marks the attempt SENT, then sends one Wompi transaction on the saved card or Nequi source, reference `{payment_id}-{attempt}`. The rider doesn't need to approve it |
| Charge result | Webhook (#16) | Signature checked → saved in `webhook_events` → 200. The worker checks amount and currency → PAID or UNPAID. The same event twice changes nothing |
| Pay an unpaid fare (#37) | Worker | Pay now with an active card or Nequi source, or settle before the next digital booking. Reconcile the existing attempt first. Never create duplicate earnings |
| Payout retry (#150) | Worker | Superadmin only. Sends a payout that waited for funds, or replaces a failed one |
| Wompi balance | Payout worker | Check before submission using the configured payout account balance lookup. Cache balance and timestamp by environment for Finance, showing unavailable when unsupported. No provider call on page load |
| Missing result | `reconcile_wompi` | Lookup every five minutes. A timeout, duplicate reference or missing result never authorizes resubmission. Open an incident after 30 minutes and review daily |
| Unpaid reminders and guarantee | `unpaid_guarantee` job | Database and push only, no Wompi call |
| Pay dues (#64, #90) | Worker | Confirm the full uncovered amount in-app. Create CHARGE_DUES once, submit a one-time card or Nequi transaction, then reconcile via #16 or lookup |
| Payouts | `payouts_daily` job | Wompi third-party payouts. Direct drivers on Mondays: bank or Nequi (Nequi is in Wompi's bank list). Organizations on the first weekday of the month: bank only. The payee's ID (driver ID, company NIT) goes with each payout. Results by webhook (#17) or reconciliation ([4.5](#45-how-a-payout-is-tracked)) |

### 4.4 Rules that keep payments safe

1. **Save first, then call Wompi.** The attempt exists, marked SENT, before money moves, so reconciliation can always find it.
2. **A timeout is UNKNOWN, never "failed".** Only reconciliation resolves it.
3. Retry only proven unsent work. A SENT attempt stays reserved until a definitive result. Never turn uncertainty into UNPAID by age.
4. Persist the transfer ID before sending. Use provider-supported idempotency and reconcile individual transaction events. A batch result alone never marks earnings paid.
5. **Statuses only move forward**, and unique indexes block duplicates: one payment per booking, one earning per booking and type, one due per booking. An earning belongs to one payout at a time, and each part of a due to one payout or one in-app attempt.
6. **A card or Nequi ride never switches to cash.** UNPAID means another card or Nequi account, or the next card or Nequi ride. The driver of a later ride never collects it.
7. **Webhooks are checked** with Wompi's events secret (`WOMPI_EVENTS_SECRET`, `WOMPI_PAYOUTS_EVENTS_SECRET`) before anything changes, and the amount and currency must match ours.
8. **Amounts need no conversion.** Wompi takes `amount_in_cents`, the same as our `_minor` columns.
9. **No pre-authorization in Phase 1.** Wompi offers it only to Aggregator merchants on some processors.
10. **Every attempt is kept**, with Wompi's own transaction id. Manual refunds need it.
11. **Money received twice, or in another amount, is never hidden:** a PAYMENT ticket opens by itself for Superadmin.

### 4.5 How a payout is tracked

1. Lock the payee. Select all unpaid, unreserved earnings available by cutoff across every cycle, including earlier small balances and late-clearing rides. Respect holds. Match unreserved commission oldest first. Compute the positive net and uncovered dues separately.
2. For positive net below COP 20,000 leave earnings and matched dues unposted for recomputation, except verified final settlement. Never collect matched dues in-app. With no earnings create no payout. When earnings are fully consumed, settle those earnings and matched dues atomically in a PAID zero row without calling Wompi. Notify on uncovered dues.
3. For a transferable net, create one PENDING payout, attach earnings and reserve matched dues in one transaction.
4. It checks the Wompi balance and sends in order, oldest first → SUBMITTED. What the balance doesn't cover → WAITING_FUNDS, and Superadmin is notified.
5. Wompi's answer: PAID → its earnings are PAID and its dues SETTLED. FAILED → the reason is saved, its earnings and dues are released, and the payee and Superadmin are notified.
6. The Payouts list joins the saved payouts with the next ones, which are calculated by the same function that `payouts_daily` uses. So what Superadmin sees as "Scheduled" is what will be sent.

#### In-app collection and concurrency

- One calculation serves forecasts, duty checks, #62, #88 and collection. Lock the driver or company row first everywhere (dues payment, payout, result), then the dues in ID order. Never hold a lock during a Wompi call.
- Under the lock, compute the uncovered amount again, refuse an old confirmation and give a repeated key its first answer. Save the attempt, its reservations and the `CHARGE_DUES` event together. A card token or Nequi phone is kept only as a short-lived protected reference, never in logs. Never charge a payout account.
- The attempt follows [4.4](#44-rules-that-keep-payments-safe): sent once, UNKNOWN on a timeout, looked up every 5 minutes, a case after 30 minutes. Approved: post it once. Definitely failed: release only its own reservations. Pending dues stay out of deductions and don't unlock duty.
- The 7-day deadline is set once, at the first notice, and checked every hour. The cap (COP 100,000, or that amount per active fleet driver for a company) is checked on every balance change. Paying removes only this blocker.

---

## 5. Workers and beat

**The `api` answers requests and the `/ws` WebSocket.** Everything that must happen later, must not be lost or could slow a request goes to a worker.

### 5.1 How saved work runs

1. The API saves the change (for example End Ride) and an `outbox_events` row in **one transaction**. Either both are saved or neither is.
2. Right after, it puts the event in its queue. The worker locks the row, does the work and marks it DONE.
3. If the server, Redis or a worker stops in between, `outbox_sweep` finds the late event within 10 seconds and queues it again.
4. Every task is safe to run twice: it looks at the current status first and does nothing if the work is done.
5. Retry safe nonfinancial work with backoff for up to 24 hours. Escalate failures. Never replay uncertain financial submissions. Prioritize SOS and dispatch.

Only sign-in and password codes skip the outbox: they are short-lived and never written to the database, and the user can ask for another one.

### 5.2 On demand

| Task | Queue | Module | What it does |
|---|---|---|---|
| `send_push` | `notifications` | Notifications | FCM only for open customer and driver sessions with a push token. A failure never blocks the request |
| `send_sms` | `notifications` | Notifications | Onurix SMS only for phone OTPs (including signup, resend and phone change) and customer SOS contacts |
| `send_email` | `notifications` | Accounts | Email through SMTP: both web admins receive account and operational email per Master §6.8. Include Superadmin sign-in codes, recovery, temporary passwords and organization admin fleet review outcomes. A temporary password is made by the worker just before sending and saved only as a hash |
| `next_wave` | `dispatch` | Dispatch | Queued with a 15 s delay (`OFFER_SECONDS`) when a wave starts. Starts the next wave, or moves the booking to RETRY_AVAILABLE. If every driver declines, the next wave starts at once without waiting. It carries the attempt and wave it belongs to, and does nothing if the booking has moved on. Expired offers need no job: an offer past `expires_at` can't be accepted |
| `close_search` | `dispatch` | Dispatch | 30 s after RETRY_AVAILABLE: closes the booking as NO_DRIVER, so the rider can book again |
| `sos_alert` | `dispatch` | Safety | Immediately publish sos.changed to Superadmin with sound and independently queue Superadmin email. Only customer SOS sends Onurix SMS to up to five emergency contacts |
| `charge_payment`, `charge_dues` | `default` | Payments, payouts | Sends a saved attempt to Wompi |
| `send_payout` | `default` | Payouts | Sends a saved payout to Wompi |
| `process_webhook` | `default` | Payments, payouts | Processes a saved Wompi message |
| `scan_upload` | `default` | Documents | Checks the real content, type and size of an uploaded file and marks it CLEAN or REJECTED. A file can be used only when it is CLEAN |
| `delete_files` | `default` | Accounts | Erases the files of a deleted account from S3 |

### 5.3 Scheduled (beat starts them, a worker runs them)

| Job | When | Module | What it does |
|---|---|---|---|
| `outbox_sweep` | Every 10 s | All | Queues saved work that is late. On the `dispatch` queue, so it never waits |
| `reconcile_wompi` | Every 5 min | Payments, payouts | Payment attempts SENT over 5 min ago without a final answer, Nequi accounts PENDING for over 10 min, payouts not final, unresolved dues attempts. No answer after 30 min: opens a case |
| `stuck_trips` | Every 5 min | Trips | "Did your trip end?" after 3× planned time + 60 min or 30 min without GPS. Also ends the duty of drivers without a trip and without GPS for 10 min, and opens one case when a cash ride has no cash report 30 min after its end |
| `unpaid_guarantee` | Hourly | Payments | Reminders 1, 3 and 6 days after the trip; on day 7 checks the guarantee rules of [master 6.5](Inredi_Master_v1.md#65-payments) and credits the payee once |
| `dues` | Hourly | Payouts | Notify on uncovered dues and enforce first-notice deadlines. Recheck cap on each balance change |
| `activate_accounts` | Hourly | Payouts | Starts using an approved payout account 48 h after it was added and lets the waiting payouts go |
| `review_cases` | Hourly | Support | Escalates open cases past their review date and checks guarantees under review again |
| `documents_daily` | Daily 00:05 | Documents | Skip inactive items. For tracked dates send expiry alerts at 30 and 7 days and on the day; ends duty after any live trip when a required document expires; new required documents (reminder, then block after 30 days) |
| `payouts_daily` | Daily 09:00 | Payouts | Tries again the payouts waiting for funds; on Mondays pays the direct drivers (bank or Nequi); on the first weekday (Monday to Friday) of the month the organizations (bank). Public holidays are not checked |
| `finalize_deletions` | Daily 03:00 | Accounts | Erases accounts waiting for deletion once their balances are settled |
| `cleanup_daily` | Daily 03:00 | All | Deletes unused uploads after 24 h, trip routes after 90 days and old system rows ([how long each is kept](Inredi_Database_Schema_v1.md#how-long-system-rows-are-kept)) |

All times are `America/Bogota`.

---

## 6. Architecture

```
api/v1/<app>/  →  services/  →  models/
                     ↑
        workers/tasks.py and /ws call the same services
```

- **`api` and `schemas` are split by app**: `common` (shared), `rider`, `driver`, `organization`, `superadmin`. Each file matches screens, and each app folder checks its role once.
- **URLs carry the app name**, e.g. `/api/v1/rider/bookings`, `/api/v1/superadmin/city-fares`. Shared endpoints have no prefix: `/api/v1/auth/…`, `/api/v1/uploads`, `/api/v1/webhooks/wompi`.
- **`services` are split by domain, not by app.** The same rule serves several apps: ending a trip is used by the driver app and by Superadmin; documents by drivers, companies and Superadmin; bookings by all four. Each rule is written once.
- **`models` are split by table group.**
- **Endpoints are thin.** They read the request, call a service and return a schema. Services hold every rule and own the database transaction. A service never calls Wompi, Onurix, FCM or email inside an open transaction. Services may call other services and `integrations/`; endpoints never call `integrations/`.
- **Locks are always taken in the same order**: booking, then driver, then payment. So two requests can wait for each other but never block each other.
- **Every file starts with a short docstring** saying what it holds.

---

## 7. Folder structure

```
inredi-backend/
├── app/
│   ├── main.py
│   ├── cli.py
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── redis.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   ├── enums.py
│   │   └── utils.py
│   ├── api/
│   │   ├── deps.py
│   │   └── v1/
│   │       ├── router.py
│   │       ├── common/
│   │       │   ├── auth.py
│   │       │   ├── uploads.py
│   │       │   ├── public.py
│   │       │   ├── notifications.py
│   │       │   └── webhooks.py
│   │       ├── rider/
│   │       │   ├── profile.py
│   │       │   ├── rides.py
│   │       │   └── support.py
│   │       ├── driver/
│   │       │   ├── account.py
│   │       │   ├── duty.py
│   │       │   ├── trips.py
│   │       │   ├── earnings.py
│   │       │   └── support.py
│   │       ├── organization/
│   │       │   ├── company.py
│   │       │   ├── drivers.py
│   │       │   ├── vehicles.py
│   │       │   ├── rides.py
│   │       │   ├── earnings.py
│   │       │   ├── support.py
│   │       │   └── logs.py
│   │       └── superadmin/
│   │           ├── alerts.py
│   │           ├── organizations.py
│   │           ├── drivers.py
│   │           ├── vehicles.py
│   │           ├── documents.py
│   │           ├── catalog.py
│   │           ├── customers.py
│   │           ├── bookings.py
│   │           ├── finance.py
│   │           ├── support.py
│   │           └── logs.py
│   ├── schemas/
│   │   ├── base.py
│   │   ├── common/          (same file names as api/v1/common)
│   │   ├── rider/           (same file names as api/v1/rider)
│   │   ├── driver/          (same file names as api/v1/driver)
│   │   ├── organization/    (same file names as api/v1/organization)
│   │   └── superadmin/      (same file names as api/v1/superadmin)
│   ├── models/
│   │   ├── base.py
│   │   ├── admin.py
│   │   ├── customer.py
│   │   ├── organization.py
│   │   ├── driver.py
│   │   ├── vehicle.py
│   │   ├── document.py
│   │   ├── catalog.py
│   │   ├── booking.py
│   │   ├── payment.py
│   │   ├── support.py
│   │   ├── log.py
│   │   ├── controls.py
│   │   └── system.py
│   ├── services/
│   │   ├── auth_service.py
│   │   ├── account_service.py
│   │   ├── document_service.py
│   │   ├── catalog_service.py
│   │   ├── fare_service.py
│   │   ├── booking_service.py
│   │   ├── trip_service.py
│   │   ├── dispatch_service.py
│   │   ├── driver_service.py
│   │   ├── vehicle_service.py
│   │   ├── operating_service.py
│   │   ├── finance_service.py
│   │   ├── organization_service.py
│   │   ├── payment_service.py
│   │   ├── payout_service.py
│   │   ├── support_service.py
│   │   ├── notification_service.py
│   │   ├── admin_service.py
│   │   └── system_service.py
│   ├── integrations/
│   │   ├── wompi.py
│   │   ├── wompi_mock.py  # temporary development only, remove at cutover
│   │   ├── maps.py
│   │   ├── messaging.py
│   │   └── storage.py
│   ├── workers/
│   │   ├── celery_app.py
│   │   └── tasks.py
│   └── seed/
│       └── seed_data.json
├── migrations/
│   ├── env.py
│   └── versions/
├── tests/
│   ├── conftest.py
│   ├── test_pricing.py
│   ├── test_money.py
│   ├── test_bookings.py
│   ├── test_dispatch.py
│   ├── test_payments.py
│   ├── test_onboarding.py
│   └── test_system.py
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── uv.lock
├── alembic.ini
├── .env.example
├── .gitignore
├── .dockerignore
└── README.md
```

### 7.1 `app/` top level

| File | Description |
|---|---|
| `main.py` | Creates the FastAPI app: production checks, error alerts, routers, error handlers, CORS; opens the database and Redis; starts the Redis listener that feeds `/ws` |
| `cli.py` | `python -m app.cli seed`: loads `seed/`, safe to run twice, writes the `SEED_APPLIED` log |

### 7.2 `core/`: shared basics

| File | Description |
|---|---|
| `config.py` | Reads every `.env` key of [section 3](#31-envexample), with the defaults of the business numbers (search waves, commission, pin suggestion radius…); logging setup |
| `database.py` | Async engine and session; helpers for paging, soft delete and scope by caller; `run_async()` so Celery tasks can call async services |
| `redis.py` | Redis client and key names (SMS and email codes and their limits, wrong passwords, WebSocket tickets, driver positions, bank list) |
| `security.py` | Access tokens, refresh tokens (random, hashed), signed quote and end-of-ride tokens, WebSocket tickets, bcrypt passwords, encryption and keyed hashes of ID and bank numbers |
| `exceptions.py` | `AppError`, every error code of the API doc, and the handler that returns `{code, message, details}`; a broken unique index becomes `ALREADY_REGISTERED` with the field, in one place for every form |
| `enums.py` | Every enum of the schema: statuses, types, reasons, payment methods |
| `utils.py` | Money (centavos, rounding, commission and IVA), Bogotá time (night, Sunday, public holidays, first weekday of the month), GeoJSON ↔ PostGIS, +57 phone check, NIT check digit |

### 7.3 `api/`: endpoints by app and screen

| File | Description |
|---|---|
| `deps.py` | Database session, current user from the token with an open session, role check per app folder, the `Idempotency-Key` check, paging parameters |
| `v1/router.py` | Joins all app folders under `/api/v1` |

**`common/`**: shared, no app prefix in the URL

| File | Screens | Endpoints | Description |
|---|---|---|---|
| `auth.py` | Sign-in of every app, Forgot password, Sign out | #1–7, #164 | SMS codes, portal login (with an email code for Superadmin), password codes by email, token refresh, sign-out, deletion status |
| `uploads.py` | Every upload | #8, #163 | Signed S3 upload link and file status |
| `public.py` | App start, contact form, live-map page | #9–12, #157 | Role-specific help; app settings; health check; the public contact form; the shared ride's live map (both without sign-in) |
| `notifications.py` | Notification bell, live updates | #13–15, `/ws` | Mobile-only inbox and read actions (#13–14). Preserve WebSocket tickets and authorized portal events (#15) |
| `webhooks.py` | — | #16–17 | Wompi payment events (rider and dues charges, Nequi tokens) and payout events |

**`rider/`**: customer app, `/api/v1/rider/…`

| File | Screens | Endpoints | Description |
|---|---|---|---|
| `profile.py` | Profile, Who travels, Payment methods | #18–27 | Sign-up form and own profile, saved places, emergency contacts, phone change, delete account; family members; cards and Nequi accounts |
| `rides.py` | Choose a ride, Confirm, Searching, Driver assigned, Trip, Receipt, Rate, My bookings, Unpaid fare banner | #28–37 | Quote, book, list, detail (with the message to share), retry, cancel, chat, rate, pay an unpaid fare |
| `support.py` | Help, SOS | #38–40 | SOS; open tickets and chat in them |

**`driver/`**: driver app, `/api/v1/driver/…`

| File | Screens | Endpoints | Description |
|---|---|---|---|
| `account.py` | Start, Application, Documents and vehicle | #41–50 | Profile and application, payout account (bank or Nequi), accepting the terms, delete account; direct drivers' documents; their taxi: register (with the owner's details when it belongs to someone else), change, switch, remove, and its documents |
| `duty.py` | Home, Offer card | #51–53 | On/Off Duty with blockers; list, accept and decline offers |
| `trips.py` | Trip, Cash at drop-off, Card or Nequi at drop-off, "Did your trip end?" | #54–61 | Own trips; release; arrived, PIN, start, no-show, end, cash result; tolls; chat; rate the rider |
| `earnings.py` | Pagos pendientes, Dues | #62–64 | Earnings, payouts, in-app Pay dues and history |
| `support.py` | Help, SOS | #65–67 | SOS; open tickets and chat in them |

**`organization/`**: company portal, `/api/v1/organization/…`

| File | Screens | Endpoints | Description |
|---|---|---|---|
| `company.py` | First sign-in, company profile | #68–71 | First sign-in (new password, terms); admin profile; company contacts and bank account (bank only); company documents |
| `drivers.py` | Drivers | #72–77 | Add with all details, list, detail, correct and send for review, deactivate, delete (remove from the fleet); their documents |
| `vehicles.py` | Vehicles | #78–85 | Register, list, detail, edit, delete; vehicle documents; assign or unassign drivers |
| `rides.py` | Rides | #86–87 | Fleet rides and ride detail |
| `earnings.py` | Earnings and payouts | #88–90 | Earnings, payouts with number and status (bank), in-portal Pay dues and history |
| `support.py` | Support tickets | #91–92 | Open tickets and chat in them |
| `logs.py` | Logs | #93 | Actions of this company's admin and its drivers |

**`superadmin/`**: Superadmin portal, `/api/v1/superadmin/…` (one file per tab, small tabs combined)

| File | Tabs | Endpoints | Description |
|---|---|---|---|
| `alerts.py` | Header | #94–95 | Own profile, actionable SOS, review, payment and payout alerts. Open Bookings on sign-in |
| `organizations.py` | Contact requests, Organizations | #96–106 | Requests from the public form; create, activate, edit and delete companies; temporary password; bank review; upload documents; read dues history |
| `drivers.py` | Drivers | #107–112 | Driver applications and list; decide each revision as a whole; payout account review; lost phone; upload documents; read dues history; delete |
| `vehicles.py` | Vehicles | #113–117 | Vehicle applications and list; review with vehicle types; changes of taxi; change types later; upload documents; delete |
| `documents.py` | Vehicle Categories → both checklists | #122–125 | What drivers and vehicles must upload: list, add, edit, deactivate and restore |
| `catalog.py` | Vehicle categories, Vehicle types, Cities, Fares | #118–121, #126–140 | Categories; vehicle types; city search, cities, the places where rides can also end, test addresses; fare versions with their fixed prices, preview, copy to cities |
| `customers.py` | Customers | #141–143 | Search, profile, disable, lost phone |
| `bookings.py` | Bookings | #144–146 | All bookings with filters; detail; close a stuck trip |
| `finance.py` | Finance | #147–150, #158–162 | Summary, transactions, payout batches and individual transfers, disputes, manual adjustments and payment lookup |
| `support.py` | SOS, Support tickets | #151–155 | SOS acknowledge and resolve; tickets: answer, close |
| `logs.py` | Logs | #156 | The four log tables with filters |

### 7.4 `schemas/`

| File | Description |
|---|---|
| `base.py` | Shared shapes: page `{items, page, total}`, error, map point, money |
| `common/`, `rider/`, `driver/`, `organization/`, `superadmin/` | One file per API file, same name: the request bodies and responses of those endpoints. `common/notifications.py` also holds the WebSocket event frames |

### 7.5 `models/`: the 45 tables

| File | Tables |
|---|---|
| `base.py` | Base class and shared columns (`id`, `created_at`, `updated_at`, `is_active`, `is_deleted`); review mixin (`status`, `review_note`, `reviewed_at`, `reviewed_by`) |
| `admin.py` | admins |
| `customer.py` | customers, customer_family_members, customer_payment_sources |
| `organization.py` | organizations, contact_inquiries |
| `driver.py` | drivers, driver_vehicle_assignments |
| `vehicle.py` | vehicles |
| `document.py` | document_requirements, documents |
| `catalog.py` | vehicle_categories, vehicle_types, cities, city_places, city_fares |
| `booking.py` | bookings, booking_events, booking_location_points, booking_offers, booking_messages, booking_ratings, booking_tolls |
| `payment.py` | booking_payments, booking_payment_attempts, payout_accounts, earnings, commission_dues, commission_due_settlements, commission_due_payments, payouts |
| `support.py` | sos_alerts, support_tickets, notifications |
| `log.py` | superadmin_logs, organization_admin_logs, customer_logs, driver_logs |
| `system.py` | auth_sessions, idempotency_keys, outbox_events, webhook_events |
| `controls.py` | vehicle_type_mappings, financial_adjustments, upload_records |

### 7.6 `services/`: business logic, by domain, shared by every app

| File | Description |
|---|---|
| `auth_service.py` | SMS and email codes in Redis (expiry, tries, limits); sessions (one per driver), refresh and sign-out; Superadmin's second step; customer and driver sign-in or sign-up (a fleet driver is found by phone); portal login; password codes by email, temporary passwords and the first sign-in; tokens |
| `account_service.py` | Rider sign-up form; profile edits for every role; phone change; family members; deleting an account and erasing its data |
| `document_service.py` | Signed upload and view links (key rules of 3.3); document upload; attach immutable file references to full revisions. Driver and vehicle services decide revisions, never files; category-specific editable checklists, including selfie and licence. No file-specific approval rules. Superadmin reviews evidence. Preserve inactive history and invalidate settings caches; required-document and expiry checks; expiry alerts; the 30 days for a new document |
| `catalog_service.py` | UUID-based categories and types, affiliation toggle, cash settings and routing mode; cities and their places (search, areas, test addresses); `check_point()`, the one function that decides if a pickup or drop-off is allowed; app settings and `settings_version` |
| Category changes | Serialize #120 with submissions, duty, bookings, waves, retries and acceptance using the category row first. Update settings and persist notifications through the outbox. On deactivation enforce the cutoff immediately and close unassigned work once per Master §5.2. Preserve existing assignments. Prevent stale jobs from reopening closed searches, including after rapid reactivation |
| `fare_service.py` | One Google Routes request per distinct eligible routing mode for the same pins. Reuse geometry, distance, durations and toll advisory only within that mode. Price each type separately; fixed prices, surcharges and rounding; the signed quote. One function decides the toll mode for the quote (#28) and the fare preview (#139). New fare versions and copies to other cities |
| `booking_service.py` | Create a booking (quote token, live booking, payment source and teen checks; an old unpaid fare first, for card and Nequi); cancel; driver release; retry; chat per driver; ratings, tags and comments (#36, #61), each driver average updated once per ride; the ride's history (`booking_events`); the message to share and the live-map page |
| `trip_service.py` | Arrival, PIN, trip tracking, toll receipts, preview of the final total, early end, safety stop, no-show, cash result, commission and IVA. One function closes a trip for the driver (#57) and for Superadmin (#146), with the booking locked |
| `dispatch_service.py` | Waves, nearest drivers from Redis, eligibility filters, offers, accept (locks and checks again, first wins), decline, `next_wave`, `close_search` |
| `driver_service.py` | Fleet drivers entered by the company; direct drivers' application; accepting the terms; whole driver revisions with one decision, separate from vehicle review; On/Off Duty (one driver per vehicle, under a lock) and blockers; driver positions, Off Duty without GPS |
| `vehicle_service.py` | Register; review; suggested and confirmed vehicle types by seats and EV eligibility. Recheck at dispatch; assign or unassign drivers; a direct driver's change of taxi, the switch, and freeing the plate |
| `operating_service.py` | Check active coverage, driver and vehicle approvals, category match and vehicle mapping |
| `finance_service.py` | Finance totals and transactions, using the same rules as the payout run; disputes; manual refunds and other corrections, never above what is left of the original |
| `organization_service.py` | Save a draft during Create and activate. Validate documents, operator and bank details. Activate the organization and admin once, then enqueue one temporary password email. Keep renewal and bank reviews |
| `payment_service.py` | Cards and Nequi accounts as Wompi payment sources; the charge after drop-off and every other attempt; results from Wompi (amount and currency checked); reconciliation; settling an unpaid fare, its reminders and the 7-day guarantee. A status check from Finance (#162) only looks up, and repeated taps share one lookup |
| `payout_service.py` | Payout accounts of drivers and companies, their review and history; earnings; cash commission dues and how each part was paid; in-app card and Nequi dues payments; dues blocks; the next payouts calculated live; the daily payout run (weekly drivers, monthly companies); balance check, results, retry; forecast by payee |
| `support_service.py` | SOS alerts; support tickets as a chat seen only by its participants, closed for good by Superadmin; read-only refund links |
| `notification_service.py` | Mobile-only inbox and push. Route web admin events through SMTP, never mobile channels. Queue each recipient once per event; sends realtime events through Redis to `/ws` |
| `admin_service.py` | Operational alerts; Superadmin customer screens; writing and reading the four log tables, also for the company portal's Logs (every service writes its logs through here) |
| `system_service.py` | The outbox (save, run, sweep); saved answers for repeated requests; saved Wompi messages; health check; daily cleanup |

### 7.7 `integrations/`: outside services, called only from `services/`

| File | Description |
|---|---|
| `wompi.py` | Acceptance tokens; card payment sources; Nequi tokens and payment sources; transactions and lookup by reference; one-time dues transactions; payouts with an idempotency key; payout balance; webhook signature checks |
| `wompi_mock.py` | The same functions without Wompi, with the cases of [4.2](#42-mock-now-wompi-later). Remove at cutover. Keep any test doubles under tests only |
| `maps.py` | Map CAR to DRIVE and MOTORBIKE to TWO_WHEELER. Group eligible options by mode before calling Routes. Exclude unsupported modes without fallback. Google Routes: distance, duration with and without traffic, planned path geometry. The toll notice comes from the same route call (`extraComputations: TOLLS`): yes, no or unknown. A route Google doesn't cover is unknown, never no. Google Places: the point of a test address. OpenStreetMap: city and airport search with their areas, one request per tap on **Search**, never while typing |
| `messaging.py` | POST https://www.onurix.com/api/v1/sms/send via httpx with client, key, phone (57 plus ten mobile digits), sms and is-transactional=1. Validate +57 mobile recipients including SOS contacts. Check provider response and redact codes, phones and keys. FCM for mobile push and SMTP for both portals |
| `storage.py` | S3 signed upload links (size and type limits) and 5-minute view links; deleting the files of an erased account |

### 7.8 `workers/`

| File | Description |
|---|---|
| `celery_app.py` | Celery app, the three queues, and the beat schedule of [section 5](#5-workers-and-beat) |
| `tasks.py` | Every task of section 5, each a short call into a service |

### 7.9 `seed/`, `migrations/`, `tests/`

| File | Description |
|---|---|
| `seed/seed_data.json` | Stable UUIDs for the Taxi category and both types. Taxi (cash allowed), 12 editable Taxi checklist rows created once with Taxi, InRedi Taxi and InRedi Taxi XL. No cities or fares: Superadmin adds them in the portal ([master 7](Inredi_Master_v1.md#7-seed)) |
| `migrations/env.py` | Connects Alembic to the models |
| `migrations/versions/` | One file per database change; the first creates the 45 tables and their indexes |
| `tests/conftest.py` | Test database (`TEST_DATABASE_URL`), app client, sample data (Medellín with a saved copy of its area, its places and its fare; no calls to OpenStreetMap) |
| `tests/test_pricing.py` | The 4 worked fare examples; fixed prices (On, Off, edge of the place, one place inside another); surcharges; holidays (switch On and Off, the 19 dates of 2027); rounding; early end. Toll modes: 30,000 with receipts of 12,000 and 8,000 → 50,000, commission 4,500, payee 45,500; NONE and INCLUDED never add; ACTUAL becomes NONE on a copy. A price edit keeps the quote for 5 minutes, a toll-mode edit asks for a new one. A changed or old quote is refused |
| `tests/test_bookings.py` | Where a ride can go (on the edge, 1 m and 199 m outside, airports, towns On and Off, switched Off after the quote); test addresses; rider filters, one provider request for three car types, two for car plus bike, one for bike alone, mode-specific prices and tolls, unsupported mode, category rename preserving UUIDs; two bookings at once; teen refused; passenger consent. Cash per category: Taxi On, new category Off, switched off after the quote, a confirmed cash ride still settles. Trip flow, PIN, stuck trip. Receipts: late, repeated, disputed. Cash: result lost and sent again, no report in 30 minutes, 20,000 / 15,000 / 0 → dues 3,000 / 2,250 / 0. Ratings: stars only, tags, 300 and 301 characters, late, twice, family rides |
| `tests/test_dispatch.py` | Category off during quote, booking, retry, offer acceptance, pre-pickup release and trip. Test both lock orders, no charges for cancelled searches, completion and payout for assigned trips, no automatic restart on reactivation, and one category per driver. Waves; filters; ten drivers accepting at once; two drivers of one company taxi going On Duty at once; a required tracked document that expires between offer and acceptance; an old timer after a new search; search closed after 30 seconds; release and new search; separate chats; Redis restarted during a search |
| `tests/test_payments.py` | Card and Nequi sources, also another rider's and a pending one; every attempt kept; webhooks repeated, late, out of order or with a wrong amount; ERROR and VOIDED; server stopped before and after calling Wompi; fare paid twice; unpaid fare at the next booking (card works, card declined, no answer, cash); reminders sent once; guarantee, also when the rider pays at the same moment; the mock refused in production |
| `tests/test_money.py` | Commission and IVA; earnings; netting (the 22,500 example; net −15,000, 0, 10,000 and 20,000; small balances across months). Dues 30,000 with earnings 20,000 → only 10,000 to pay, also with a payout at the same moment, a timeout or a repeat. Payouts: low balance, one paid, one failed and one pending in a batch, retry, never paid twice, account changed or rejected. Finance: 30,000 received and 5,000 returned → 25,000 net; commission 4,500 with 718 IVA → 3,782; a fleet counts once. Refunds: two at once, never above what is left, same key, failed charge, no proof |
| `tests/test_onboarding.py` | Companies (one activation email) and temporary passwords; reviews; category isolation, removing selfie and licence, fallback avatar, independent licence eligibility, preserved history, empty lists, optional expiry, restored requirements, manual approval, EV-only matching and hybrids; expiry dates; complete revisions (approve, reject, stale revision, expiry while pending), no field decisions, no auto-approval from uploads, optional affiliation, independent driver and vehicle outcomes, duty blockers; payout account rules. Change of taxi: the old one works until the switch, rejected, withdrawn, a second request refused. Already registered: every unique value, from each place it can be entered, two at the same moment, an application never sent, a rejected taxi, no owner's data in the answer. A fleet driver moved to another vehicle; a company can't see another company's data; deleting records in use |
| `tests/test_system.py` | Sessions (one phone per driver, lost refresh answer, copied token); sign-out; Superadmin's second step; code and password limits; encryption; the same request twice at the same moment; outbox after a crash; uploads (wrong type, someone else's file, not checked yet); deleting an account with money pending; tickets (messages from both sides at once, someone else's ticket, a closed one refuses); migrations on an empty database. Messages: one code per sign-in, only +57 numbers, no SMS for reviews, portals without inbox or push, SOS with 0 and 5 contacts, SOS sound when email fails |

### 7.10 Root files

| File | Description |
|---|---|
| `Dockerfile` | One image for `api`, both workers and `beat`; installs with `uv sync --frozen --no-dev` |
| `docker-compose.yml` | The 6 services of section 2, with their restart and health checks; Postgres and Redis ports open on localhost for tests |
| `pyproject.toml` | Libraries, the dev group (pytest) and pytest settings |
| `uv.lock` | Exact versions of every library; made by uv, committed |
| `alembic.ini` | Alembic settings |
| `.env.example` | Every key of section 3 |
| `.gitignore`, `.dockerignore` | Keep `.env`, `.venv` and secrets out of git and the image |
| `README.md` | Setup and the commands below |

---

## 8. Commands

Install the libraries locally (creates `.venv` and `uv.lock`):
```powershell
uv sync
```
Add a library (updates `pyproject.toml` and `uv.lock`):
```powershell
uv add <package>
```
Start the services:
```powershell
docker compose up -d --build
```
Create or update the database tables:
```powershell
docker compose run --rm api alembic upgrade head
```
Load the seed:
```powershell
docker compose run --rm api python -m app.cli seed
```
Then sign in as Superadmin and do the first setup: Medellín, its fare, and switch it On ([master 7](Inredi_Master_v1.md#7-seed)).

Run the tests (on your machine, against the Docker Postgres and Redis):
```powershell
uv run pytest
```

---

## 9. Build order

Each step ends with its tests passing before the next one starts.

| Step | What is built | Reliability work in it |
|---|---|---|
| 1. Setup and sign-in | Docker, the 45 tables, seed, sign-in of every app, uploads | Sessions and sign-out, code and password limits, encryption, outbox and its sweep, repeated requests, health check |
| 2. Companies and drivers | Contact form, companies, drivers, vehicles, changing taxi, documents, reviews | "Already registered" checks, one driver On Duty per vehicle, one decision per complete driver or vehicle revision, payout accounts with history, log of document views |
| 3. Rides | Cities, fares, quotes, booking, search, trip, tolls, chat, sharing, SOS | Locks when accepting, numbered searches, search closing, ride history, route, separate chats, early-end preview |
| 4. Payments | Temporary mock, then replace with `wompi.py` for charges, unpaid fares, dues, payouts | Every attempt kept, saved Wompi messages, how each due was paid, reconciliation |
| 5. Finish | Finance and the other portal screens, daily jobs | Delete account, Superadmin's second step, error alerts, backups and one full restore, crash tests |

What each step must test is in [7.9](#79-seed-migrations-tests).
