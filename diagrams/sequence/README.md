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

    actor SA as Superadmin
    actor OA as Org Admin
    actor D as Driver (Direct / Fleet)
    actor C as Customer / Adult
    actor T as Teen (14-17) / Guest
    participant API as Inredi Backend (REST + WS)
    participant DB as PostgreSQL + PostGIS
    participant R as Redis (GEO / OTP / WS)
    participant W as Celery Worker / Beat
    participant GM as Google Routes
    participant TW as Twilio (SMS)
    participant PUSH as FCM / APNs
    participant WP as Wompi Gateway

    rect rgb(235, 245, 255)
        Note over SA, WP: Phase 1 — Bootstrap Seed & Onboarding Reviews
        W->>DB: alembic upgrade head & python -m app.cli seed
        Note right of DB: Seeds Superadmin (.env), vehicle_categories,<br/>ride_options (TAXI on, GO/XL/MOTO off), cities (BOG/MED/CLO)

        OA->>API: POST /organizations (company, admin, bank, docs)
        API->>DB: Insert organization (PENDING) & admin (inactive)
        API->>PUSH: Notify SA (REVIEW_WAITING)
        SA->>API: PATCH /organizations/{id} (APPROVED, doc dates, bank)
        API->>DB: Activate organization & org admin + superadmin_logs
        API->>PUSH: Notify OA (REVIEW_RESULT)

        alt Fleet Driver
            OA->>API: POST /drivers (phone, ID, category)
            API->>DB: Insert driver (INVITED) + admin_logs
            API->>TW: Send invite SMS
        end

        D->>API: POST /auth/otp + /auth/otp/verify (SMS OTP)
        API->>TW: Send 6-digit code (stored in Redis)
        API-->>D: JWT access (15m) + refresh (30d)
        D->>API: PATCH /me (personal data, licence, docs, submit=true)
        D->>API: POST /vehicles (plate, docs, ownership — or OA for fleet)
        API->>DB: Save driver & vehicle (PENDING) + suggested ride options
        SA->>API: PATCH /drivers/{id} & PATCH /vehicles/{id} (APPROVED, valid_until, ride_option_codes)
        API->>DB: Mark APPROVED + superadmin_logs
        OA->>API: PUT /vehicles/{id}/driver (direct driver maps own)
        API->>DB: Insert active drivers_vehicle_map
        API->>PUSH: Notify D (REVIEW_RESULT)
    end

    rect rgb(235, 255, 240)
        Note over D, R: Phase 2 — Driver Duty Gate & Live GPS
        D->>API: POST /realtime/ticket & WS auth
        API->>R: Issue & consume 60s single-use ticket
        API-->>D: WS ready (heartbeat 20s)
        D->>API: PUT /driver/duty {on_duty: true, lat, lng}
        API->>DB: Check all 13 blockers (docs, approvals, map, dues, city)
        API->>R: Add driver to GEO index (active city)
        API-->>D: 200 OK (on_duty: true) + WS driver.duty.changed
        loop Every 10s on duty (4s on trip)
            D->>API: WS driver.location {lat, lng, accuracy_m}
            API->>R: Update GEO position
        end
    end

    rect rgb(255, 248, 230)
        Note over C, WP: Phase 3 — Quote, Booking & Card Hold
        C->>API: POST /auth/otp & /auth/otp/verify
        API-->>C: JWT tokens
        C->>API: POST /quotes {pickup, dropoff}
        API->>DB: PostGIS service_area check (same active city)
        API->>GM: Request route (distance_m, duration_s, static_duration_s)
        GM-->>API: Route metrics
        API->>API: Price using code constants (TAXI_METER / PRIVATE_SIMPLE)
        API-->>C: Fixed fares + 5-min signed quote_token

        C->>API: POST /bookings {quote_token, rider_type, payment_method}
        API->>DB: Verify token, no unpaid fare, unique live booking index

        opt rider_type == TEEN (Approved family_members link)
            API->>DB: Status = PENDING_APPROVAL (3-min expiry)
            API->>PUSH: Notify Adult (GUARDIAN_APPROVAL_REQUEST)
            API->>TW: SMS Adult approval request
            C->>API: POST /bookings/{id}/approval {approve: true, payment_source_id}
            API->>DB: guardian_approval_status = APPROVED
        end

        alt payment_method == CARD
            API->>DB: Status = PAYMENT_PENDING
            API->>WP: Place pre-auth hold for quoted_fare_minor
            WP-->>API: Hold AUTHORIZED (or POST /webhooks/wompi)
            API->>DB: payments.status = AUTHORIZED, booking = SEARCHING
        else payment_method == CASH
            API->>DB: booking.status = SEARCHING (no payments row)
        end
    end

    rect rgb(245, 238, 255)
        Note over D, WP: Phase 4 — 3-Wave Dispatch (45s total)
        loop Wave 1 (1.5km, 0-15s) -> Wave 2 (3.5km, 15-30s) -> Wave 3 (6km, 30-45s)
            W->>R: GEOSEARCH up to 5 eligible drivers in radius
            W->>DB: Insert booking_offers (OPEN, expires_at = +15s)
            W-->>D: WS offer.created + Push
        end

        alt First Driver Accepts
            D->>API: PATCH /offers/{id} {status: ACCEPTED}
            API->>DB: Unique index one_winner -> ASSIGNED, 4-digit PIN,<br/>freeze organization_id, close sibling offers (TAKEN)
            API-->>D: WS booking.changed (ASSIGNED)
            API-->>C: WS booking.changed (ASSIGNED + PIN) + Push
            opt rider_type == GUEST
                API->>TW: SMS guest driver name, plate & 4-digit PIN
            end
            opt rider_type == TEEN
                API->>PUSH: Notify Adult (TEEN_TRIP_UPDATE)
            end
        else No Winner in 45s
            W->>DB: booking.status = RETRY_AVAILABLE (30s window)
            C->>API: POST /bookings/{id}/retry (or timeout -> NO_DRIVER + void hold)
        end
    end

    rect rgb(255, 238, 238)
        Note over D, PUSH: Phase 5 — Pickup, PIN, Live Trip, Chat & SOS
        D->>API: POST /bookings/{id}/status {ARRIVED} (<= 150m, acc <= 50m)
        API->>DB: Status = ARRIVED, start 5-min no-show timer
        API->>PUSH: Notify C (DRIVER_ARRIVED)

        alt No Rider after 5 min
            D->>API: POST /bookings/{id}/status {NO_SHOW}
            API->>DB: Status = NO_SHOW, final_fare_minor = 0
            opt CARD booking
                API->>WP: Void card hold
            end
        else Rider Shares 4-Digit PIN
            D->>API: POST /bookings/{id}/status {IN_PROGRESS, pin}
            API->>DB: Verify PIN (5 wrong -> 1 min lock) -> IN_PROGRESS
            API-->>C: WS booking.changed (IN_PROGRESS)
            par Live Tracking & Chat
                D->>API: WS driver.location (every 4s)
                API-->>C: WS booking.location
            and Trip Chat
                C->>API: POST /bookings/{id}/messages {body}
                API-->>D: WS message.created
            and Optional SOS Emergency
                C->>API: POST /sos {booking_id, lat, lng}
                API->>DB: Insert sos_cases (OPEN)
                API-->>SA: WS sos.changed (live sound alert)
                API->>TW: Alert emergency contacts (app dials 123)
            end
            D->>API: POST /bookings/{id}/status {COMPLETED | ENDED_EARLY, cash?}
            API->>DB: Finalize fare (locked / re-priced <= quote / COP 0 safety)<br/>Save commission_minor (15%) & commission_iva_minor (19% inside 15%)
            API-->>C: WS booking.changed (receipt) + Push (TRIP_ENDED)
        end
    end

    rect rgb(235, 250, 245)
        Note over SA, WP: Phase 6 — Settlement, Split, Support & Scheduled Payouts
        alt CARD Ride
            API->>WP: Capture hold (or partial / capture+refund / direct charge)
            WP-->>API: CAPTURED (or webhook POST /webhooks/wompi)
            alt Capture & Direct Charge Failed
                API->>DB: payment = UNPAID, create 7-day Wompi link
                API->>PUSH: Notify C (FARE_UNPAID — blocks new bookings)
            else Captured
                API->>DB: Insert earnings (CARD_FARE, 85%, PENDING, available_at = +48h)
            end
        else CASH Ride
            alt cash.status == FULL
                API->>DB: Insert dues (15%, OPEN)
            else SHORT / REFUSED / DISPUTED
                API->>DB: Auto-open support_tickets (CASH_SHORTFALL, no dues yet)
            end
        end

        par Ratings (within 7 days)
            C->>API: POST /bookings/{id}/ratings {stars, comment}
            D->>API: POST /bookings/{id}/ratings {stars, comment}
            API->>DB: Update rating_avg & rating_count
        and Optional Card Refund
            C->>API: POST /support-tickets {REFUND_REQUEST}
            SA->>API: PATCH /support-tickets/{id} {refund_minor}
            API->>WP: Issue refund to card
            API->>DB: Insert refunds + negative earnings (REFUND_SHARE 85%)
            API->>PUSH: Notify C (REFUND_ISSUED)
        end

        W->>DB: Scheduled Payout Run (Direct: Mon 09:00 | Org: 1st bus. day 09:00)
        Note right of W: Verify bank APPROVED (+48h since change)<br/>Net AVAILABLE earnings - OPEN dues
        alt Net >= COP 20,000 & Wompi Balance OK
            W->>WP: Submit payout transfer
            WP-->>API: POST /webhooks/wompi (payout PAID)
            API->>DB: Update payouts=PAID, earnings=PAID, dues=NETTED
            API->>PUSH: Notify D / OA (PAYOUT_PAID)
        else Remaining Dues > 0
            W->>WP: Create 7-day Wompi dues link
            W->>PUSH: Notify D / OA (DUES_LINK)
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
