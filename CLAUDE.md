# Inredi • Phase 1 instructions

This folder is the Phase 1 specification, Version 1.0. Build only from these files; older Inredi specs (v2.x, v3, `modules/`, OpenAPI JSON) are retired.

## Read first

1. [Inredi_Master_v1.md](Inredi_Master_v1.md): scope, apps and screens, rules, decisions, open decisions.
2. [Inredi_Database_Schema_v1.md](Inredi_Database_Schema_v1.md): the 30 tables, enums, key indexes.
3. [Inredi_API_v1.md](Inredi_API_v1.md): 68 endpoints, error codes, WebSocket events, Wompi webhook, background jobs.
4. For the area you are working on: [Onboarding](Inredi_Onboarding_v1.md), [Fares](Inredi_Fares_v1.md), [Seed](Inredi_Bootstrap_Seed_v1.md), [Commercial model](Inredi_Commercial_Model_v1.md).

The PDF is the flow diagrams; its source is the PPTX of the same name.

## Stack

Python, FastAPI, async SQLAlchemy, Alembic, PostgreSQL 16 + PostGIS, Redis (driver positions GEO, SMS codes, WebSocket tickets, rate limits), Celery worker and scheduler. REST at `/api/v1` and a WebSocket service sharing one domain layer. Providers: Google Maps/Places/Routes, Twilio, FCM/APNs, Wompi.

## Conventions

- Names: `status` (never state), `type` (never kind), money columns end in `_minor` (COP centavos, `BIGINT`).
- Times in UTC; business rules (night, Sunday, holidays, payout days) in `America/Bogota`.
- Soft delete only: `is_active`, `is_deleted`. Reviews use DRAFT, PENDING, ON_HOLD, APPROVED, REJECTED.
- Personal data is plain text in Phase 1. Passwords are bcrypt. Never store card numbers.
- Enums are `TEXT` with a `CHECK` constraint.

## Rules that must hold

- Only the server prices a ride, picks the winning driver, moves a status or decides money is available. The app never sends a fare.
- Fares are constants in `app/fares/constants.py` with a `tariff_label`; the worked examples in the Fares file are unit tests. A fare change is a backend deploy, not a database edit.
- Duplicates are prevented by the unique indexes in the schema and by status changes that only move forward. There are no idempotency, outbox or webhook-inbox tables in Phase 1: every handler, including the Wompi webhook, must be safe to run twice.
- A Wompi timeout is not a failure: check the result later; never retry a charge blindly.
- No offers go out before cash is chosen or a card hold is confirmed. Trip completion never waits for payment.
- The first Superadmin comes from `.env` (`SUPERADMIN_EMAIL`, `SUPERADMIN_PASSWORD`, `SUPERADMIN_NAME`), created only if missing. Never log or print the password.
- Write the action to the right log table: `superadmin_logs`, `admin_logs`, `customer_logs` or `driver_logs`.
- Actions listed in Master section 6.8 create a `notifications` row and a push.

## Do not build in Phase 1

Admin screens for cities, fares, categories or ride options; zone or airport surcharges; surge, discounts or rider fees; MFA, sessions, devices or recovery codes; encryption of personal data; exports; wallets, tips or instant withdrawals; trips between municipalities, destination changes or extra stops; GPS history tables; a women-drivers ride option. Private ride options (Go, XL, Moto) and Motocarro exist in the seed but stay off.

When a choice affects eligibility or money and the spec doesn't settle it, use the default in Master section 8 and note it.

## Editing these documents

- Every file stays "Version 1.0" with a `_v1` name. No change history or "previously" notes anywhere.
- Keep them concise. Markdown files have no diagrams; diagrams live in the PPTX/PDF.
- A change must be applied to every file it touches (Master, schema, API, onboarding, fares, seed, deck) in the same pass.
- Rebuild the PDF from the PPTX with LibreOffice: `soffice --headless --convert-to pdf Inredi_Booking_and_Payout_Flows_v1.pptx`.
