# Inredi Phase 1 — Sequence Diagrams

This directory contains detailed Mermaid **sequence diagrams** (`.mmd`) for the entire Inredi Phase 1 (Version 1.0) product, built directly from the specification markdown files (`Inredi_Master_v1.md`, `Inredi_API_v1.md`, `Inredi_Database_Schema_v1.md`, `Inredi_Onboarding_v1.md`, `Inredi_Fares_v1.md`, `Inredi_Commercial_Model_v1.md`, and `Inredi_Bootstrap_Seed_v1.md`).

Each `.mmd` file can be rendered directly in GitHub, VS Code Mermaid extensions, [mermaid.live](https://mermaid.live), or with `mermaid-cli` (`mmdc`).

## Index

| # | Flow | File | Spec Coverage |
|---|---|---|---|
| 1 | **Full End-to-End Product Flow** | [01_full_end_to_end_flow.mmd](01_full_end_to_end_flow.mmd) | Complete lifecycle: seed → onboarding → duty → quote/booking → dispatch → trip → settlement → ratings/refunds → payouts |
| 2 | **Auth, WebSocket, Uploads & Deletion** | [02_auth_account_and_profile_flow.mmd](02_auth_account_and_profile_flow.mmd) | SMS OTP, portal bcrypt login, JWT refresh, WS ticket handshake, file uploads, phone change/lost phone, 30-day account deletion |
| 3 | **Onboarding & Verification** | [03_onboarding_org_driver_vehicle_flow.mmd](03_onboarding_org_driver_vehicle_flow.mmd) | Bootstrap seed, organization public request, direct & fleet driver applications, vehicle registration, ownership docs, ride options & mapping |
| 4 | **Guests & Teen (14–17) Family Flow** | [04_guests_and_teen_family_flow.mmd](04_guests_and_teen_family_flow.mmd) | Saved guests (SMS-only PIN), teen family link invitation & SA review, 3-min adult approval with card, turning 18 auto-unlink |
| 5 | **Driver Duty Gates & Document Expiry** | [05_driver_duty_and_doc_expiry_flow.mmd](05_driver_duty_and_doc_expiry_flow.mmd) | All 13 duty blockers, Redis GEO updates, graceful off-duty during live trip, daily 00:05 30d/7d alerts, auto off-duty & renewal |
| 6 | **Quote, Booking & Wompi Card Hold** | [06_quote_booking_and_card_hold_flow.mmd](06_quote_booking_and_card_hold_flow.mmd) | Card tokenization, PostGIS city check, Google Routes + constants fare engine, 5-min quote token, Wompi pre-auth hold & free cancel |
| 7 | **3-Wave Dispatch & Offer Race** | [07_dispatch_waves_and_offer_race_flow.mmd](07_dispatch_waves_and_offer_race_flow.mmd) | Waves 1–3 (1.5 / 3.5 / 6 km, 15s each), `one_winner` race resolution, guest SMS, driver release, 30s retry window & `NO_DRIVER` |
| 8 | **Trip Execution, Chat, SOS & Stuck** | [08_trip_execution_chat_sos_and_stuck_flow.mmd](08_trip_execution_chat_sos_and_stuck_flow.mmd) | Arrival (150m/50m), 5-min no-show, 4-digit PIN (5 tries / 1m lock), live GPS (4s), chat, SOS, stuck trip monitor, early/safety ends & ratings |
| 9 | **Settlement, Cash, Refunds & Webhooks** | [09_payment_settlement_refunds_and_webhooks_flow.mmd](09_payment_settlement_refunds_and_webhooks_flow.mmd) | Full/partial/direct capture, unpaid fare link, cash confirmation vs shortfall ticket, 85%/15% refund, idempotent Wompi webhook & 15m poll |
| 10 | **Dues & Scheduled Payouts** | [10_dues_and_scheduled_payouts_flow.mmd](10_dues_and_scheduled_payouts_flow.mmd) | Hourly dues job, 7-day links, COP 100k cap block, manual bank transfer, Monday/1st business day payouts, 48h holds, min COP 20k & `WAITING_FUNDS` |
| 11 | **Organization & Superadmin Operations** | [11_superadmin_and_org_operations_flow.mmd](11_superadmin_and_org_operations_flow.mmd) | 6-tab Organization Portal, 10-tab Superadmin Portal, live SOS sound alert, ride option edits, safety bans, stuck trip close & audit logs |

---

## Key Architecture & Rule Reminders (Reflected in Diagrams)

- **Server Authority**: Only the server prices rides (`app/fares/constants.py`), picks the winning driver (`one_winner` unique partial index), advances statuses (forward-only), and releases earnings (48 h after capture & bank update).
- **Wompi Safety**: Card numbers never reach Inredi. Timeouts move to `UNKNOWN` and are reconciled by the 15-minute job — never retried blindly. Webhook handlers are idempotent by forward-only status checks.
- **No Offers Before Payment Gate**: Cash rides start dispatch immediately; card rides wait for hold authorization.
- **Trip Completion Never Waits for Payment**: Capture and settlement occur asynchronously after `COMPLETED` / `ENDED_EARLY`.
- **Money Conventions**: Integer COP centavos (`_minor`), 15% commission including 19% IVA, 85% driver/organization earning, no wallet/instant withdrawals.
- **Timezones**: Stored in UTC; night/Sunday/holiday fares, document expiry, and Monday/monthly payout schedules run in `America/Bogota`.

---

## 1. Full End-to-End Product Flow

```mermaid
sequenceDiagram
    autonumber
    title Inredi Phase 1 — Full End-to-End Product Flow

    actor Superadmin as Superadmin
    actor OrgAdmin as Organization Admin
    actor Driver as Driver (Direct / Fleet)
    actor Customer as Customer / Adult
    actor Teen as Teen (14-17) / Guest
    participant Backend as Inredi Backend (REST + WebSocket)
    participant Database as PostgreSQL + PostGIS
    participant Redis as Redis (Geospatial / OTP / WebSocket)
    participant Celery as Celery Worker / Beat
    participant GoogleRoutes as Google Routes
    participant Twilio as Twilio (SMS)
    participant PushService as Push Notifications (FCM / APNs)
    participant Wompi as Wompi Gateway

    %% =========================================================
    %% PHASE 1: BOOTSTRAP & ONBOARDING
    %% =========================================================
    rect rgb(235, 245, 255)
        Note over Superadmin, Wompi: Phase 1 — Bootstrap Seed & Onboarding Reviews
        Celery->>Database: alembic upgrade head & python -m app.cli seed
        Note right of Database: Seeds Superadmin (.env), vehicle_categories,<br/>ride_options (TAXI on, GO/XL/MOTO off), cities (Bogotá/Medellín/Cali)

        OrgAdmin->>Backend: POST /organizations (company, admin, bank, documents)
        Backend->>Database: Insert organization (PENDING) & admin (inactive)
        Backend->>PushService: Notify Superadmin (REVIEW_WAITING)
        Superadmin->>Backend: PATCH /organizations/{id} (APPROVED, doc dates, bank)
        Backend->>Database: Activate organization & organization admin + superadmin_logs
        Backend->>PushService: Notify Org Admin (REVIEW_RESULT)

        alt Fleet Driver
            OrgAdmin->>Backend: POST /drivers (phone, ID, category)
            Backend->>Database: Insert driver (INVITED) + admin_logs
            Backend->>Twilio: Send invite SMS
        end

        Driver->>Backend: POST /auth/otp + /auth/otp/verify (SMS OTP)
        Backend->>Twilio: Send 6-digit code (stored in Redis)
        Backend-->>Driver: JWT access (15 min) + refresh (30 days)
        Driver->>Backend: PATCH /me (personal data, licence, documents, submit=true)
        Driver->>Backend: POST /vehicles (plate, documents, ownership — or OA for fleet)
        Backend->>Database: Save driver & vehicle (PENDING) + suggested ride options
        Superadmin->>Backend: PATCH /drivers/{id} & PATCH /vehicles/{id} (APPROVED, valid_until, ride_option_codes)
        Backend->>Database: Mark APPROVED + superadmin_logs
        OrgAdmin->>Backend: PUT /vehicles/{id}/driver (direct driver maps own)
        Backend->>Database: Insert active drivers_vehicle_map
        Backend->>PushService: Notify Driver (REVIEW_RESULT)
    end

    %% =========================================================
    %% PHASE 2: DRIVER GOES ON DUTY
    %% =========================================================
    rect rgb(235, 255, 240)
        Note over Driver, Redis: Phase 2 — Driver Duty Gate & Live GPS
        Driver->>Backend: POST /realtime/ticket & WebSocket auth
        Backend->>Redis: Issue & consume 60 sec single-use ticket
        Backend-->>Driver: WebSocket ready (heartbeat 20 sec)
        Driver->>Backend: PUT /driver/duty {on_duty: true, lat, lng}
        Backend->>Database: Check all 13 blockers (documents, approvals, map, dues, city)
        Backend->>Redis: Add driver to GEO index (active city)
        Backend-->>Driver: 200 OK (on_duty: true) + WebSocket driver.duty.changed
        loop Every 10 sec on duty (4 sec on trip)
            Driver->>Backend: WebSocket driver.location {lat, lng, accuracy_m}
            Backend->>Redis: Update GEO position
        end
    end

    %% =========================================================
    %% PHASE 3: QUOTE, BOOKING & PAYMENT HOLD
    %% =========================================================
    rect rgb(255, 248, 230)
        Note over Customer, Wompi: Phase 3 — Quote, Booking & Card Hold
        Customer->>Backend: POST /auth/otp & /auth/otp/verify
        Backend-->>Customer: JWT tokens
        Customer->>Backend: POST /quotes {pickup, dropoff}
        Backend->>Database: PostGIS service_area check (same active city)
        Backend->>GoogleRoutes: Request route (distance_m, duration_s, static_duration_s)
        GoogleRoutes-->>Backend: Route metrics
        Backend->>Backend: Price using code constants (TAXI_METER / PRIVATE_SIMPLE)
        Backend-->>Customer: Fixed fares + 5-minute signed quote_token

        Customer->>Backend: POST /bookings {quote_token, rider_type, payment_method}
        Backend->>Database: Verify token, no unpaid fare, unique live booking index

        opt rider_type == TEEN (Approved family_members link)
            Backend->>Database: Status = PENDING_APPROVAL (3-minute expiry)
            Backend->>PushService: Notify Adult (GUARDIAN_APPROVAL_REQUEST)
            Backend->>Twilio: SMS Adult approval request
            Customer->>Backend: POST /bookings/{id}/approval {approve: true, payment_source_id}
            Backend->>Database: guardian_approval_status = APPROVED
        end

        alt payment_method == CARD
            Backend->>Database: Status = PAYMENT_PENDING
            Backend->>Wompi: Place pre-auth hold for quoted_fare_minor
            Wompi-->>Backend: Hold AUTHORIZED (or POST /webhooks/wompi)
            Backend->>Database: payments.status = AUTHORIZED, booking = SEARCHING
        else payment_method == CASH
            Backend->>Database: booking.status = SEARCHING (no payments row)
        end
    end

    %% =========================================================
    %% PHASE 4: 3-WAVE DISPATCH
    %% =========================================================
    rect rgb(245, 238, 255)
        Note over Driver, Wompi: Phase 4 — 3-Wave Dispatch (45 sec total)
        loop Wave 1 (1.5 km, 0-15 sec) -> Wave 2 (3.5 km, 15-30 sec) -> Wave 3 (6 km, 30-45 sec)
            Celery->>Redis: GEOSEARCH up to 5 eligible drivers in radius
            Celery->>Database: Insert booking_offers (OPEN, expires_at = +15 sec)
            Celery-->>Driver: WebSocket offer.created + Push Notification
        end

        alt First Driver Accepts
            Driver->>Backend: PATCH /offers/{id} {status: ACCEPTED}
            Backend->>Database: Unique index one_winner -> ASSIGNED, 4-digit PIN,<br/>freeze organization_id, close sibling offers (TAKEN)
            Backend-->>Driver: WebSocket booking.changed (ASSIGNED)
            Backend-->>Customer: WebSocket booking.changed (ASSIGNED + PIN) + Push Notification
            opt rider_type == GUEST
                Backend->>Twilio: SMS guest driver name, plate & 4-digit PIN
            end
            opt rider_type == TEEN
                Backend->>PushService: Notify Adult (TEEN_TRIP_UPDATE)
            end
        else No Winner in 45 sec
            Celery->>Database: booking.status = RETRY_AVAILABLE (30 sec window)
            Customer->>Backend: POST /bookings/{id}/retry (or timeout -> NO_DRIVER + void hold)
        end
    end

    %% =========================================================
    %% PHASE 5: TRIP EXECUTION & SAFETY
    %% =========================================================
    rect rgb(255, 238, 238)
        Note over Driver, PushService: Phase 5 — Pickup, PIN, Live Trip, Chat & SOS
        Driver->>Backend: POST /bookings/{id}/status {ARRIVED} (<= 150 m, accuracy <= 50 m)
        Backend->>Database: Status = ARRIVED, start 5-minute no-show timer
        Backend->>PushService: Notify Customer (DRIVER_ARRIVED)

        alt No Rider after 5 min
            Driver->>Backend: POST /bookings/{id}/status {NO_SHOW}
            Backend->>Database: Status = NO_SHOW, final_fare_minor = 0
            opt CARD booking
                Backend->>Wompi: Void card hold
            end
        else Rider Shares 4-Digit PIN
            Driver->>Backend: POST /bookings/{id}/status {IN_PROGRESS, pin}
            Backend->>Database: Verify PIN (5 wrong -> 1-minute lock) -> IN_PROGRESS
            Backend-->>Customer: WebSocket booking.changed (IN_PROGRESS)
            par Live Tracking & Chat
                Driver->>Backend: WebSocket driver.location (every 4 sec)
                Backend-->>Customer: WebSocket booking.location
            and Trip Chat
                Customer->>Backend: POST /bookings/{id}/messages {body}
                Backend-->>Driver: WebSocket message.created
            and Optional SOS Emergency
                Customer->>Backend: POST /sos {booking_id, lat, lng}
                Backend->>Database: Insert sos_cases (OPEN)
                Backend-->>Superadmin: WebSocket sos.changed (live sound alert)
                Backend->>Twilio: Alert emergency contacts (app dials 123)
            end
            Driver->>Backend: POST /bookings/{id}/status {COMPLETED | ENDED_EARLY, cash?}
            Backend->>Database: Finalize fare (locked / re-priced <= quote / COP 0 safety)<br/>Save commission_minor (15%) & commission_iva_minor (19% inside 15%)
            Backend-->>Customer: WebSocket booking.changed (receipt) + Push Notification (TRIP_ENDED)
        end
    end

    %% =========================================================
    %% PHASE 6: SETTLEMENT, RATINGS, REFUNDS & PAYOUTS
    %% =========================================================
    rect rgb(235, 250, 245)
        Note over Superadmin, Wompi: Phase 6 — Settlement, Split, Support & Scheduled Payouts
        alt CARD Ride
            Backend->>Wompi: Capture hold (or partial / capture+refund / direct charge)
            Wompi-->>Backend: CAPTURED (or webhook POST /webhooks/wompi)
            alt Capture & Direct Charge Failed
                Backend->>Database: payment = UNPAID, create 7-day Wompi link
                Backend->>PushService: Notify Customer (FARE_UNPAID — blocks new bookings)
            else Captured
                Backend->>Database: Insert earnings (CARD_FARE, 85%, PENDING, available_at = +48 hours)
            end
        else CASH Ride
            alt cash.status == FULL
                Backend->>Database: Insert dues (15%, OPEN)
            else SHORT / REFUSED / DISPUTED
                Backend->>Database: Auto-open support_tickets (CASH_SHORTFALL, no dues yet)
            end
        end

        par Ratings (within 7 days)
            Customer->>Backend: POST /bookings/{id}/ratings {stars, comment}
            Driver->>Backend: POST /bookings/{id}/ratings {stars, comment}
            Backend->>Database: Update rating_avg & rating_count
        and Optional Card Refund
            Customer->>Backend: POST /support-tickets {REFUND_REQUEST}
            Superadmin->>Backend: PATCH /support-tickets/{id} {refund_minor}
            Backend->>Wompi: Issue refund to card
            Backend->>Database: Insert refunds + negative earnings (REFUND_SHARE 85%)
            Backend->>PushService: Notify Customer (REFUND_ISSUED)
        end

        Celery->>Database: Scheduled Payout Run (Direct: Mon 09:00 | Organization: 1st business day 09:00)
        Note right of Celery: Verify bank APPROVED (+48 hours since change)<br/>Net AVAILABLE earnings - OPEN dues
        alt Net >= COP 20,000 & Wompi Balance OK
            Celery->>Wompi: Submit payout transfer
            Wompi-->>Backend: POST /webhooks/wompi (payout PAID)
            Backend->>Database: Update payouts=PAID, earnings=PAID, dues=NETTED
            Backend->>PushService: Notify Driver / OA (PAYOUT_PAID)
        else Remaining Dues > 0
            Celery->>Wompi: Create 7-day Wompi dues link
            Celery->>PushService: Notify Driver / OA (DUES_LINK)
        end
    end
```

---

## Individual Detailed Flows

Each detailed diagram is stored standalone in its `.mmd` file in this directory:

1. [02_auth_account_and_profile_flow.mmd](02_auth_account_and_profile_flow.mmd) — Phone/SMS OTP, Portal login, JWT refresh, WebSocket ticket handshake, File uploads, Phone change/lost phone, and 30-day account deletion.
2. [03_onboarding_org_driver_vehicle_flow.mmd](03_onboarding_org_driver_vehicle_flow.mmd) — Seed bootstrap, Organization public request & approval, Direct vs Fleet driver onboarding, Vehicle registration, Ownership docs, Ride option confirmation & driver-vehicle mapping.
3. [04_guests_and_teen_family_flow.mmd](04_guests_and_teen_family_flow.mmd) — Saved guests & SMS-only PIN, Teen (14–17) family link review, 3-minute adult ride approval with card, manual revoke & turning 18 auto-unlink.
4. [05_driver_duty_and_doc_expiry_flow.mmd](05_driver_duty_and_doc_expiry_flow.mmd) — All 13 duty blockers, Redis GEO tracking, graceful off-duty during live trip, daily 00:05 expiry alerts (30d/7d), automatic off-duty & renewal.
5. [06_quote_booking_and_card_hold_flow.mmd](06_quote_booking_and_card_hold_flow.mmd) — Wompi card tokenization, PostGIS city check, Google Routes + code constant pricing, 5-minute quote token, booking validation, card pre-auth hold & free pre-pickup cancel.
6. [07_dispatch_waves_and_offer_race_flow.mmd](07_dispatch_waves_and_offer_race_flow.mmd) — 3-wave GEO dispatch (1.5 / 3.5 / 6 km, 15s offers), `one_winner` race handling, guest SMS, driver release re-dispatch, 30s retry window & `NO_DRIVER`.
7. [08_trip_execution_chat_sos_and_stuck_flow.mmd](08_trip_execution_chat_sos_and_stuck_flow.mmd) — Arrival (150m/50m accuracy), 5-min no-show, 4-digit PIN (5 tries / 1m lock), 4s live GPS, trip chat, SOS emergency, 5-min stuck trip monitor, end modes & 7-day ratings.
8. [09_payment_settlement_refunds_and_webhooks_flow.mmd](09_payment_settlement_refunds_and_webhooks_flow.mmd) — Async card capture (full/partial/capture+refund/direct charge), unpaid fare link, cash confirmation & shortfall ticket, support refunds (85%/15%), idempotent Wompi webhook & 15-min `UNKNOWN` poll.
9. [10_dues_and_scheduled_payouts_flow.mmd](10_dues_and_scheduled_payouts_flow.mmd) — Hourly dues job, 7-day payment links, COP 100k cap duty block, manual bank transfer recording, Monday/1st-business-day payouts, 48h holds, COP 20k min, netting & `WAITING_FUNDS`.
10. [11_superadmin_and_org_operations_flow.mmd](11_superadmin_and_org_operations_flow.mmd) — Organization 6-tab portal operations, Superadmin 10-tab dashboard, live SOS alerts, ride option edits, customer safety bans, stuck trip closing, ticket resolution & unified audit logs.
