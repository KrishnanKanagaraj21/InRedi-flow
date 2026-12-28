# Inredi Phase 1 — Sequence Diagrams

Updated from the latest Phase 1 specifications (`Inredi_Master_v1.md`, `Inredi_API_v1.md`, `Inredi_Database_Schema_v1.md`, and `backend_codebase_plan.md`). All participant aliases and labels use full, readable names.

## Index

| # | Flow | File | Coverage |
|---|---|---|---|
| 1 | **Full End-to-End Product Flow** | [01_full_end_to_end_flow.mmd](01_full_end_to_end_flow.mmd) | Seed & Medellín setup -> onboarding -> duty -> quote/booking -> dispatch -> trip & tolls -> async settlement -> ratings/refunds -> payouts |
| 2 | **Auth, Sessions, Uploads, WebSocket & Deletion** | [02_auth_account_and_profile_flow.mmd](02_auth_account_and_profile_flow.mmd) | Onurix OTP, 1-phone driver session, Superadmin 6-digit email code, first sign-in temp password, rotating refresh, S3 quarantine scan, immediate deletion |
| 3 | **Onboarding & Whole-Revision Reviews** | [03_onboarding_org_driver_vehicle_flow.mmd](03_onboarding_org_driver_vehicle_flow.mmd) | Seed (Taxi, 12 checklists, Taxi/XL), contact form -> Create & Activate, whole-revision driver/vehicle decisions, Change Taxi, multi-driver assignment |
| 4 | **Family Members, Consent & Trip Sharing** | [04_guests_and_teen_family_flow.mmd](04_guests_and_teen_family_flow.mmd) | Adult/Older Adult contacts with consent (teen disabled), Older Adult rating filter, Share Trip `/t/{token}` (no Inredi SMS) |
| 5 | **Driver Duty Gates & Document Expiry** | [05_driver_duty_and_doc_expiry_flow.mmd](05_driver_duty_and_doc_expiry_flow.mmd) | All 17 blockers, vehicle `on_duty_driver_id` lock, 15s route recording, 10-min no-GPS off-duty, daily 00:05 expiry & 30-day new-requirement grace |
| 6 | **Payment Sources, Quotes, Prior Debt & Booking** | [06_quote_booking_and_card_hold_flow.mmd](06_quote_booking_and_card_hold_flow.mmd) | Card & Nequi Wompi sources, multi-mode Google Routes quotes, toll notice & consent, prior UNPAID debt check (no pre-auth hold), free cancel |
| 7 | **3-Wave Dispatch, Locks & Offer Race** | [07_dispatch_waves_and_offer_race_flow.mmd](07_dispatch_waves_and_offer_race_flow.mmd) | `worker-dispatch` outbox, waves 1-3, category->booking->driver lock, per-driver chat isolation, category-off auto-cancel, 30s retry & `NO_DRIVER` |
| 8 | **Trip Execution, Tolls, SOS & Ratings** | [08_trip_execution_chat_sos_and_stuck_flow.mmd](08_trip_execution_chat_sos_and_stuck_flow.mmd) | Arrival (150 m / 50 m), 5-min no-show, PIN, 15s/90d route, ACTUAL toll receipts, preview+commit (`end_token`), SOS (Onurix SMS + sound + email), tags ratings |
| 9 | **Settlement, Guarantee, Cash Recovery & Refunds** | [09_payment_settlement_refunds_and_webhooks_flow.mmd](09_payment_settlement_refunds_and_webhooks_flow.mmd) | Async outbox charge (mock/Wompi), 5-min reconciliation, 7-day unpaid guarantee, PENDING cash recovery, manual Finance `financial_adjustments` refunds |
| 10 | **In-App Dues & Scheduled Payouts** | [10_dues_and_scheduled_payouts_flow.mmd](10_dues_and_scheduled_payouts_flow.mmd) | Hourly dues check, 7-day first-notice deadline, COP 100,000 cap, in-app Card/Nequi Pay dues, 48-hour account hold, daily 09:00 weekly/monthly payouts |
| 11 | **Dynamic Catalog, Org & Superadmin Operations** | [11_superadmin_and_org_operations_flow.mmd](11_superadmin_and_org_operations_flow.mmd) | Vehicle categories & checklists, types, OSM cities & test addresses, versioned fares, 8-screen Org Portal, 14-tab Superadmin Portal & audit logs |

---

## Key Specification Updates Reflected

- **Medellín Launch & Dynamic Setup**: Seed creates Superadmin (`.env`), Taxi category (cash allowed), 12 editable checklist rows, and `InRedi Taxi` (on) / `InRedi Taxi XL` (off). Cities and fares are created by Superadmin in the portal.
- **Adults 18+ Only**: Teen bookings are disabled (`TEEN_DISABLED`); family members have no account and receive no Inredi SMS — the booker shares `/t/{token}` from the app.
- **No Pre-Auth Hold**: Cards and Nequi accounts are saved via Wompi (`wompi_mock.py` in dev) and charged **once after drop-off** via transactional `outbox_events`. Unpaid fares never block eligible cash bookings.
- **Tolls & Two-Step Close**: `toll_mode` (`NONE` / `INCLUDED` / `ACTUAL`), clean receipt uploads during `IN_PROGRESS`, preview + 5-minute `end_token` commit, and 15% commission on base fare only.
- **Whole-Revision Reviews & Multi-Driver Vehicles**: Separate `DRAFT -> PENDING -> APPROVED | REJECTED` decisions for driver and vehicle revisions; company vehicles support multiple assigned drivers with one On Duty at a time.
- **Finance & In-App Dues**: Supervised manual refunds (`financial_adjustments`), in-app one-time Card/Nequi Pay dues (no payment links), oldest-first netting, 48-hour holds, and 7-day unpaid guarantee.
- **Channels & Security**: Onurix SMS (OTP & customer SOS contacts only), SMTP email (web admins, Superadmin 6-digit login code, temp passwords, review outcomes), FCM push (mobile inbox only), encrypted ID/licence/bank numbers, and quarantined S3 uploads (`upload_records`).

---

## 1. Full End-to-End Product Flow

```mermaid
sequenceDiagram
    autonumber
    title Inredi Phase 1 — Full End-to-End Product Flow (Updated Specs)

    actor Superadmin as Superadmin (14-Tab Portal)
    actor OrgAdmin as Organization Admin (8-Screen Portal)
    actor Driver as Driver (Direct / Fleet)
    actor Customer as Customer (Adult 18+)
    participant Backend as FastAPI Backend (/api/v1 + /ws)
    participant Database as PostgreSQL 16 + PostGIS (45 Tables)
    participant Redis as Redis 7 (Geospatial / OTP / WebSocket)
    participant CeleryDispatch as Celery Dispatch Worker
    participant CeleryWorker as Celery Default & Notifications Worker
    participant GoogleRoutes as Google Routes & Places
    participant Onurix as Onurix SMS (+57)
    participant Email as SMTP Email
    participant PushService as Push Notifications (FCM)
    participant Wompi as Wompi (Dev Mock Until Cutover)

    %% =========================================================
    %% PHASE 0: SEED & SUPERADMIN PORTAL SETUP
    %% =========================================================
    rect rgb(240, 242, 248)
        Note over Superadmin, Database: Phase 0 — Bootstrap Seed & Medellín First Setup
        CeleryWorker->>Database: alembic upgrade head & python -m app.cli seed
        Note right of Database: Seeds Superadmin (.env), Taxi category (cash allowed),<br/>12 editable checklist rows, InRedi Taxi (on) & Taxi XL (off).<br/>No cities or fares are seeded.
        Superadmin->>Backend: POST /auth/login (email + password + 6-digit email code)
        Backend->>Email: Send 6-digit sign-in code
        Backend-->>Superadmin: Access token (15 min) + rotating refresh token (30 days)
        Superadmin->>Backend: POST /superadmin/cities (OpenStreetMap search: Medellín)
        Superadmin->>Backend: POST /superadmin/city-places (JMC Airport — starts Off)
        Superadmin->>Backend: POST /superadmin/city-fares (MED-TAXI-2026, toll_mode)
        Superadmin->>Backend: PATCH /superadmin/cities/{id} (min 3 test addresses pass -> Active)
    end

    %% =========================================================
    %% PHASE 1: ONBOARDING & WHOLE-REVISION VERIFICATION
    %% =========================================================
    rect rgb(235, 245, 255)
        Note over Superadmin, PushService: Phase 1 — Contact Form, Create & Activate, Whole-Revision Reviews
        OrgAdmin->>Backend: POST /contact-inquiries (public web form, company inquiry)
        Backend->>Email: Alert Superadmin (new contact request)
        Superadmin->>Backend: POST /superadmin/organizations (enters all company, bank & doc data)
        Superadmin->>Backend: PATCH /superadmin/organizations/{id} {activate: true}
        Backend->>Database: Organization DRAFT -> APPROVED + outbox SEND_TEMPORARY_PASSWORD
        CeleryWorker->>Email: Send portal link + temporary password to Organization Admin
        OrgAdmin->>Backend: POST /organization/me/first-sign-in (new password + accept terms)

        alt Fleet Driver (Entered Completely by Organization Admin)
            OrgAdmin->>Backend: POST /organization/drivers + documents + submit=true
            OrgAdmin->>Backend: POST /organization/vehicles + documents + submit=true
        else Direct Driver (Self-Applies in Driver App)
            Driver->>Backend: POST /auth/otp & /auth/otp/verify (Onurix 6-digit OTP)
            Backend->>Onurix: Send single OTP SMS (stored in Redis)
            Driver->>Backend: PATCH /driver/me (profile, category, payout account, terms, submit=true)
            Driver->>Backend: POST /driver/vehicle + documents (or Change Taxi)
        end

        Superadmin->>Backend: PATCH /superadmin/drivers/{id} {revision_id, status: APPROVED}
        Superadmin->>Backend: PATCH /superadmin/vehicles/{id} {revision_id, status: APPROVED, vehicle_type_ids}
        Note right of Database: Driver & vehicle reviewed separately as whole revisions.<br/>Payout account reviewed separately.
        CeleryWorker->>Email: Email fleet review outcome to Organization Admin
        CeleryWorker->>PushService: Push REVIEW_RESULT to Direct Driver inbox
        OrgAdmin->>Backend: PUT /organization/vehicles/{id}/driver (multi-driver per fleet vehicle)
    end

    %% =========================================================
    %% PHASE 2: DRIVER GOES ON DUTY
    %% =========================================================
    rect rgb(235, 255, 240)
        Note over Driver, Redis: Phase 2 — Duty Gate (17 Blockers) & Vehicle Lock
        Driver->>Backend: PUT /driver/duty {on_duty: true, lat, lng}
        Backend->>Database: Lock vehicle row (on_duty_driver_id) & check all 17 blockers
        Backend->>Redis: Add driver to Geospatial index (active city)
        Backend-->>Driver: 200 OK (on_duty: true) + WebSocket driver.duty.changed
        loop Every 10 sec on duty (4 sec on trip)
            Driver->>Backend: WebSocket driver.location {lat, lng, accuracy_m}
            Backend->>Redis: Update live position (no offers after 30 sec, off duty after 10 min)
        end
    end

    %% =========================================================
    %% PHASE 3: QUOTE, PAYMENT ELIGIBILITY & BOOKING
    %% =========================================================
    rect rgb(255, 248, 230)
        Note over Customer, Wompi: Phase 3 — Quote, Prior Debt Check & Booking (No Pre-Auth Hold)
        Customer->>Backend: POST /auth/otp & /auth/otp/verify (Onurix SMS OTP)
        Customer->>Backend: POST /rider/quotes {pickup, dropoff, filters?}
        Backend->>Database: PostGIS ST_Covers check (active city & allowed destination)
        Backend->>GoogleRoutes: Request 1 route per distinct routing mode (extraComputations: TOLLS)
        GoogleRoutes-->>Backend: Distance, durations & advisory toll flag
        Backend-->>Customer: Options, ETA, allowed methods, toll notice & 5-minute quote_token

        opt Card or Nequi With Prior UNPAID Fare
            Customer->>Backend: POST /rider/booking-payments/{id}/settle (explicit debt confirmation)
            Backend->>Database: Save attempt SENT + outbox CHARGE_PAYMENT
            CeleryWorker->>Wompi: Charge old debt (oldest first)
            Wompi-->>Backend: POST /webhooks/wompi -> PAID (20 sec timeout offers cash if allowed)
        end

        Customer->>Backend: POST /rider/bookings (Idempotency-Key, quote_token, accept_actual_tolls?)
        Backend->>Database: Re-check policy, category, source & adult passenger consent -> SEARCHING
        Backend->>Database: Save outbox NEXT_WAVE (15 sec)
        Note right of Database: NO card pre-authorization hold in Phase 1 — search starts immediately
    end

    %% =========================================================
    %% PHASE 4: 3-WAVE DISPATCH
    %% =========================================================
    rect rgb(245, 238, 255)
        Note over Driver, PushService: Phase 4 — 3-Wave Dispatch (worker-dispatch + Outbox)
        loop Wave 1 (1.5 km, 0-15 sec) -> Wave 2 (3.5 km, 15-30 sec) -> Wave 3 (6 km, 30-45 sec)
            CeleryDispatch->>Redis: GEOSEARCH up to 5 eligible drivers
            CeleryDispatch->>Database: Insert booking_offers (expires_at = +15 sec)
            CeleryDispatch-->>Driver: WebSocket offer.created + Push Notification
        end

        alt First Valid Driver Accepts
            Driver->>Backend: PATCH /driver/offers/{id} {status: ACCEPTED}
            Backend->>Database: Lock booking then driver -> ASSIGNED, 4-digit PIN,<br/>tracking_token (/t/{token}), freeze organization_id, close sibling offers
            Backend-->>Customer: WebSocket booking.changed (ASSIGNED + PIN + share message)
            Note right of Customer: Booker shares trip via WhatsApp/SMS (no SMS from Inredi)
        else No Winner in 45 sec
            CeleryDispatch->>Database: Status = RETRY_AVAILABLE (30 sec window)
            Customer->>Backend: POST /rider/bookings/{id}/retry (or close_search -> NO_DRIVER)
        end
    end

    %% =========================================================
    %% PHASE 5: TRIP EXECUTION, TOLLS & SAFETY
    %% =========================================================
    rect rgb(255, 238, 238)
        Note over Driver, PushService: Phase 5 — Pickup, PIN, Route Recording, Tolls & SOS
        Driver->>Backend: POST /driver/bookings/{id}/status {ARRIVED} (<= 150 m, accuracy <= 50 m)
        alt No Rider After 5 min
            Driver->>Backend: POST /driver/bookings/{id}/status {NO_SHOW} (COP 0)
        else Valid 4-Digit PIN
            Driver->>Backend: POST /driver/bookings/{id}/status {IN_PROGRESS, pin}
            par Live GPS & 90-Day Route Points
                Driver->>Backend: WebSocket driver.location (every 4 sec)
                Backend->>Database: Save booking_location_points (every 15 sec, kept 90 days)
                Backend-->>Customer: WebSocket booking.location
            and Optional Toll Receipt (Parked, ACTUAL Mode)
                Driver->>Backend: POST /driver/bookings/{id}/tolls (amount + clean receipt photo)
                Backend->>Database: Checksum dedup -> ELIGIBLE + booking_tolls
                Backend-->>Customer: WebSocket booking.changed + Push TOLL_UPDATED
            and Optional SOS Alert
                Customer->>Backend: POST /rider/sos-alerts (outbox SOS_ALERT)
                CeleryDispatch-->>Superadmin: WebSocket sos.changed (live sound alert)
                CeleryDispatch->>Onurix: SMS up to 5 customer emergency contacts (app dials 123)
                CeleryDispatch->>Email: Email Superadmin (independent of sound alert)
            end
            Driver->>Backend: POST /driver/bookings/{id}/status {COMPLETED, preview: true}
            Driver->>Backend: POST /driver/bookings/{id}/status {COMPLETED, end_token}
            Backend->>Database: Freeze final_fare_minor, tolls_total_minor & total_minor<br/>Save 15% commission on base fare only + outbox event
        end
    end

    %% =========================================================
    %% PHASE 6: ASYNC SETTLEMENT, GUARANTEE, DUES, REFUNDS & PAYOUTS
    %% =========================================================
    rect rgb(235, 250, 245)
        Note over Superadmin, Wompi: Phase 6 — Post-Trip Charge, 7-Day Guarantee, Dues & Payouts
        alt CARD or NEQUI Ride
            CeleryWorker->>Database: Mark booking_payment_attempts SENT before calling Wompi
            CeleryWorker->>Wompi: Charge frozen total_minor once ({payment_id}-{attempt_no})
            Wompi-->>Backend: POST /webhooks/wompi (saved in webhook_events first)
            CeleryWorker->>Database: APPROVED -> PAID + earnings (85% fare + 100% tolls, mature +48 hours)
            Note right of Database: DECLINED -> UNPAID (reminders days 1, 3, 6).<br/>Day 7 valid trip -> guarantee credited once.<br/>Timeout -> UNKNOWN (reconcile_wompi every 5 min).
        else CASH Ride
            Driver->>Backend: POST /driver/bookings/{id}/status {COMPLETED, cash} (or later if PENDING)
            Note right of Database: FULL -> 15% base commission due (no tolls).<br/>SHORT / REFUSED / DISPUTED -> support ticket.<br/>Missing cash report after 30 min -> follow-up ticket.
        end

        par Ratings (7 days) & Chat Tickets
            Customer->>Backend: POST /rider/bookings/{id}/rating (stars + optional tags + comment)
            Driver->>Backend: POST /driver/bookings/{id}/rating (optional stars + comment)
        and Optional Manual Refund (Finance -> Rider Payments)
            Superadmin->>Backend: POST /superadmin/finance/adjustments (REQUEST -> PROCESSING -> VERIFIED)
        end

        CeleryWorker->>Database: payouts_daily (09:00 Bogota — Direct: Monday | Organization: 1st weekday)
        CeleryWorker->>Wompi: Submit bank / Nequi transfer (net >= COP 20,000, account approved + 48 hours)
        Wompi-->>Backend: POST /webhooks/wompi-payouts -> PAID or FAILED
        Note right of Database: Uncovered remainder -> in-app Pay dues (card / Nequi).<br/>Uncovered > 7 days or > COP 100,000 blocks new duty.
    end
```

---

## Individual Detailed Flows

1. [02_auth_account_and_profile_flow.mmd](02_auth_account_and_profile_flow.mmd) — **Auth, Sessions, Uploads, WebSocket & Deletion**: Onurix OTP, 1-phone driver session, Superadmin 6-digit email code, first sign-in temp password, rotating refresh, S3 quarantine scan, immediate deletion.
2. [03_onboarding_org_driver_vehicle_flow.mmd](03_onboarding_org_driver_vehicle_flow.mmd) — **Onboarding & Whole-Revision Reviews**: Seed (Taxi, 12 checklists, Taxi/XL), contact form -> Create & Activate, whole-revision driver/vehicle decisions, Change Taxi, multi-driver assignment.
3. [04_guests_and_teen_family_flow.mmd](04_guests_and_teen_family_flow.mmd) — **Family Members, Consent & Trip Sharing**: Adult/Older Adult contacts with consent (teen disabled), Older Adult rating filter, Share Trip `/t/{token}` (no Inredi SMS).
4. [05_driver_duty_and_doc_expiry_flow.mmd](05_driver_duty_and_doc_expiry_flow.mmd) — **Driver Duty Gates & Document Expiry**: All 17 blockers, vehicle `on_duty_driver_id` lock, 15s route recording, 10-min no-GPS off-duty, daily 00:05 expiry & 30-day new-requirement grace.
5. [06_quote_booking_and_card_hold_flow.mmd](06_quote_booking_and_card_hold_flow.mmd) — **Payment Sources, Quotes, Prior Debt & Booking**: Card & Nequi Wompi sources, multi-mode Google Routes quotes, toll notice & consent, prior UNPAID debt check (no pre-auth hold), free cancel.
6. [07_dispatch_waves_and_offer_race_flow.mmd](07_dispatch_waves_and_offer_race_flow.mmd) — **3-Wave Dispatch, Locks & Offer Race**: `worker-dispatch` outbox, waves 1-3, category->booking->driver lock, per-driver chat isolation, category-off auto-cancel, 30s retry & `NO_DRIVER`.
7. [08_trip_execution_chat_sos_and_stuck_flow.mmd](08_trip_execution_chat_sos_and_stuck_flow.mmd) — **Trip Execution, Tolls, SOS & Ratings**: Arrival (150 m / 50 m), 5-min no-show, PIN, 15s/90d route, ACTUAL toll receipts, preview+commit (`end_token`), SOS (Onurix SMS + sound + email), tags ratings.
8. [09_payment_settlement_refunds_and_webhooks_flow.mmd](09_payment_settlement_refunds_and_webhooks_flow.mmd) — **Settlement, Guarantee, Cash Recovery & Refunds**: Async outbox charge (mock/Wompi), 5-min reconciliation, 7-day unpaid guarantee, PENDING cash recovery, manual Finance `financial_adjustments` refunds.
9. [10_dues_and_scheduled_payouts_flow.mmd](10_dues_and_scheduled_payouts_flow.mmd) — **In-App Dues & Scheduled Payouts**: Hourly dues check, 7-day first-notice deadline, COP 100,000 cap, in-app Card/Nequi Pay dues, 48-hour account hold, daily 09:00 weekly/monthly payouts.
10. [11_superadmin_and_org_operations_flow.mmd](11_superadmin_and_org_operations_flow.mmd) — **Dynamic Catalog, Org & Superadmin Operations**: Vehicle categories & checklists, types, OSM cities & test addresses, versioned fares, 8-screen Org Portal, 14-tab Superadmin Portal & audit logs.
