# Inredi • Phase 1 API, realtime events and webhooks

**Version 1.0 · 68 REST endpoints · 14 realtime events · 1 webhook**

Tables are in the [database schema](Inredi_Database_Schema_v1.md). Field names match the columns.

## 1. Conventions

| Rule | Detail |
|---|---|
| Base URL | `/api/v1`, JSON, UTF-8 |
| Sign-in | `Authorization: Bearer <access_token>`. Access token: JWT, 15 minutes. Refresh token: JWT, 30 days. Every request checks that the account is active |
| Who can call | Each endpoint lists the roles: **C** customer, **D** driver, **OA** organization admin, **SA** Superadmin, **Public** no token |
| Scope | List endpoints return only what the caller may see: a customer their own, a driver their own, an organization admin their fleet, Superadmin everything |
| Errors | `{"code": "…", "message": "…", "details": {…}?}` with 400, 401, 403, 404, 409 or 422. `message` is in Spanish |
| Money | Integer centavos, fields end in `_minor` |
| Time | ISO 8601 in UTC |
| Lists | `?page=1&page_size=20` (max 100); response `{items, page, total}` |
| Files | Upload first with `POST /uploads`, then send the returned `file_key` in the form. Detail responses include 5-minute signed view URLs |
| Safe repeats | Repeated requests can't create duplicates: one live booking per rider, one rating per side, status changes only move forward, and Wompi references are the payment ID |

## 2. Endpoints

### Sign-in and account

| # | Method and path | Who | What it does |
|---|---|---|---|
| 1 | `POST /auth/otp` | Public | Sends a 6-digit SMS code. Body `{phone, app: CUSTOMER\|DRIVER, purpose: SIGN_IN\|CHANGE_PHONE}` |
| 2 | `POST /auth/otp/verify` | Public | Checks the code; signs in or signs up. Returns tokens and `is_new` |
| 3 | `POST /auth/login` | Public | Portal sign-in with email and password. Returns tokens and the admin's role |
| 4 | `POST /auth/refresh` | All | New access and refresh tokens |
| 5 | `GET /me` | C, D, OA, SA | Own profile. Driver: adds status, documents, vehicle, bank, `blockers[]`. OA: adds the organization |
| 6 | `PATCH /me` | C, D, OA | Edits own profile. Customer: name, email, photo, saved places, emergency contacts, default payment, push token, consents, new phone with its code. Driver: the application form, documents, payout account, push token, `submit: true` to send for review. OA: organization bank account and contacts |
| 7 | `POST /me/deletion` | C, D | Asks to delete the account (30-day grace). Refused while a ride is live, a fare is unpaid or dues or earnings are open |
| 8 | `DELETE /me/deletion` | C, D | Cancels the deletion during the grace period |
| 9 | `POST /uploads` | C, D, OA, Public | Returns `{file_key, upload_url}` for one file (PDF, JPG, PNG, max 10 MB). Public only for the organization request |
| 10 | `GET /catalog` | All | Vehicle categories with their required fields and documents, ride options, and active cities |

### Guests and family (customer app)

| # | Method and path | Who | What it does |
|---|---|---|---|
| 11 | `GET /guests` | C | Saved guests |
| 12 | `POST /guests` | C | Adds a guest `{name, phone}`, typed or picked from the phone's contacts. The same phone updates the name |
| 13 | `DELETE /guests/{id}` | C | Removes a guest |
| 14 | `POST /family` | C | Invites a teen `{teen_name, teen_phone, documents[]}` (guardian ID, teen ID, civil registry) |
| 15 | `GET /family` | C, SA | Adult: their teens. Teen: their adult. SA: links to review (`?status=PENDING`) |
| 16 | `POST /family/{id}/accept` | C (teen) | Teen accepts after signing in: birth date and consent. Status → PENDING |
| 17 | `PATCH /family/{id}` | SA | Review: `{status, review_note}` |
| 18 | `DELETE /family/{id}` | C (adult) | Ends the link |

### Quotes, bookings and trips

| # | Method and path | Who | What it does |
|---|---|---|---|
| 19 | `POST /quotes` | C | `{pickup, dropoff}` → the city's ride options with fixed fares, each with a signed `quote_token` valid 5 minutes ([fares](Inredi_Fares_v1.md)). Outside every city → 422 CITY_NOT_AVAILABLE |
| 20 | `POST /bookings` | C | `{quote_token, rider_type, customer_guest_id?, teen_customer_id?, payment_method, payment_source_id?}`. Starts the guardian approval (teen), the card hold or the search |
| 21 | `GET /bookings` | C, D, OA, SA | Bookings in scope. Filters: `status`, `city_id`, `driver_id`, `from`, `to`, `live`, `stuck` (SA) |
| 22 | `GET /bookings/{id}` | C, D, OA, SA | Booking with trip, driver, vehicle, PIN (rider only), payment, refunds, cash result and receipt |
| 23 | `POST /bookings/{id}/approval` | C (adult) | Guardian `{approve, payment_source_id}` for a teen booking |
| 24 | `POST /bookings/{id}/retry` | C | Search again from wave 1 within 30 s of a timeout |
| 25 | `POST /bookings/{id}/cancel` | C, D | Customer cancels `{reason, note?}`. Assigned driver releases the ride (booking goes back to search) |
| 26 | `POST /bookings/{id}/status` | D, SA | Moves the trip: `ARRIVED`, `IN_PROGRESS` (with `pin`; again later = "Still on trip"), `NO_SHOW`, `COMPLETED`, `ENDED_EARLY` (with `early_end_reason`). Cash rides send `cash {status, collected_minor}`. SA: `COMPLETED` with `reason` closes a stuck trip |
| 27 | `GET /bookings/{id}/messages` | C, D | Trip chat |
| 28 | `POST /bookings/{id}/messages` | C, D | Sends `{body}` |
| 29 | `POST /bookings/{id}/ratings` | C, D | `{stars, comment?}` within 7 days of COMPLETED or ENDED_EARLY |
| 30 | `GET /offers` | D | Open offers, nearest first |
| 31 | `PATCH /offers/{id}` | D | `{status: ACCEPTED\|DECLINED}`. The first valid acceptance wins |
| 32 | `PUT /driver/duty` | D | `{on_duty, lat, lng}`. Going On Duty runs every check and returns all `blockers` at once |

### Drivers, vehicles and organizations

| # | Method and path | Who | What it does |
|---|---|---|---|
| 33 | `POST /drivers` | OA | Adds a fleet driver `{first_names, last_names, phone, id_type, id_number, vehicle_category_id}` → status INVITED; SMS sent |
| 34 | `GET /drivers` | OA, SA | Drivers in scope. Filters: `status` (Verification view = PENDING, ON_HOLD), `type`, `city_id`, `documents=EXPIRED\|EXPIRING`, `dues=OPEN\|OVERDUE`, `blocked`, `on_duty` |
| 35 | `GET /drivers/{id}` | OA, SA | Profile, documents, vehicle, blockers, rides by month, dues, rating, cancellation rate |
| 36 | `PATCH /drivers/{id}` | OA, SA | OA: `is_active`, or remove from the fleet. SA: review `{status, review_note, documents: [{id, valid_until}]}`, bank review, `phone` (lost number), `is_active` with reason |
| 37 | `POST /vehicles` | D (direct), OA | Registers a vehicle with its fields and documents |
| 38 | `GET /vehicles` | D, OA, SA | Vehicles in scope. Same filters as drivers |
| 39 | `GET /vehicles/{id}` | D, OA, SA | Vehicle, documents, suggested and confirmed ride options, current driver |
| 40 | `PATCH /vehicles/{id}` | D, OA, SA | Owner: correct fields or documents and resubmit; OA `is_active`. SA: review `{status, review_note, ride_option_codes, documents: [{id, valid_until}]}`, change `ride_option_codes` later |
| 41 | `PUT /vehicles/{id}/driver` | D (direct), OA | Maps a driver `{driver_id}` (same city and category, both approved) |
| 42 | `DELETE /vehicles/{id}/driver` | D (direct), OA | Ends the mapping (driver must be Off Duty) |
| 43 | `POST /organizations` | Public | Organization request: company, representative, admin `{full_name, email, phone, password}`, bank and documents → PENDING |
| 44 | `GET /organizations` | SA | Requests and companies. Filters: `status`, `documents`, `dues` |
| 45 | `GET /organizations/{id}` | OA (own), SA | Company, documents, drivers, vehicles, dues |
| 46 | `PATCH /organizations/{id}` | SA | Review `{status, review_note, documents}` (APPROVED activates the admin), bank review, `is_active` with reason |
| 47 | `GET /customers` | SA | Search by phone or name |
| 48 | `GET /customers/{id}` | SA | Profile, family links, bookings, tickets |
| 49 | `PATCH /customers/{id}` | SA | `is_active` with `disabled_reason` (also safety bans); `phone` (lost number) |

### Payments and money

| # | Method and path | Who | What it does |
|---|---|---|---|
| 50 | `GET /payment-sources` | C | Saved cards |
| 51 | `POST /payment-sources` | C | Saves a card from a Wompi token |
| 52 | `DELETE /payment-sources/{id}` | C | Removes a card |
| 53 | `POST /payments/{id}/settle` | C | Pays an UNPAID fare: `{payment_source_id}` or `{method: LINK}` → link URL |
| 54 | `GET /earnings` | D (direct), OA | Earnings, open dues, next payout date and amount, payouts history |
| 55 | `GET /payouts` | D (direct), OA, SA | Transfers in scope. SA filters: `cycle`, `status`, period |
| 56 | `POST /dues-payments` | D (direct), OA, SA | D/OA: get the payment link for open dues. SA: record a bank transfer `{driver_id\|organization_id, amount_minor, bank_reference}` |

### Safety, support, notifications

| # | Method and path | Who | What it does |
|---|---|---|---|
| 57 | `POST /sos` | C, D | `{booking_id, lat?, lng?}`. Saved first, then alerts |
| 58 | `GET /sos` | SA | SOS cases, open first |
| 59 | `PATCH /sos/{id}` | SA | `{status: ACKNOWLEDGED\|RESOLVED, resolution_note}` |
| 60 | `POST /support-tickets` | C, D, OA, SA | `{category, booking_id?, refund_reason?, description}` |
| 61 | `GET /support-tickets` | C, D, OA, SA | Tickets in scope |
| 62 | `PATCH /support-tickets/{id}` | SA | `{status, resolution_note, refund_minor?}`. A refund is sent to the card: 85 % from the driver's earning, 15 % from Inredi's commission |
| 63 | `GET /notifications` | C, D, OA, SA | Inbox, newest first, with `unread_count` |
| 64 | `POST /notifications/read` | C, D, OA, SA | `{ids}` or `{all: true}` |

### Superadmin and system

| # | Method and path | Who | What it does |
|---|---|---|---|
| 65 | `GET /dashboard` | SA | Live searches and trips, open SOS, reviews waiting, next payout, Wompi balance alert |
| 66 | `GET /logs` | SA | `?actor_type=SUPERADMIN\|ORG_ADMIN\|CUSTOMER\|DRIVER&actor_id&action&from&to` |
| 67 | `POST /realtime/ticket` | C, D, OA, SA | Single-use WebSocket ticket, valid 60 s |
| 68 | `POST /webhooks/wompi` | Wompi | Transaction, payment link and payout events ([section 6](#6-wompi-webhook)) |

## 3. Main examples

**Quote** `POST /quotes`
```json
{"pickup": {"lat": 4.6533, "lng": -74.0836}, "dropoff": {"lat": 4.6097, "lng": -74.0817}}
```
```json
{"city": {"id": "c_bog", "name": "Bogotá"},
 "options": [{"ride_option": {"code": "TAXI", "name": "InRedi Taxi", "capacity": 4},
   "fare_minor": 2000000, "distance_m": 5000, "duration_s": 1260,
   "breakdown": {"starting": 450000, "distance": 795000, "waiting": 238500, "night": 380000, "door_to_door": 140000},
   "quote_token": "eyJ…", "expires_at": "2026-12-21T02:35:00Z"}]}
```

**Book for a saved guest** `POST /bookings`
```json
{"quote_token": "eyJ…", "rider_type": "GUEST", "customer_guest_id": "g_01", "payment_method": "CASH"}
```
```json
{"id": "b_01", "status": "SEARCHING", "rider_type": "GUEST", "quoted_fare_minor": 2000000, "payment_method": "CASH", "search_wave": 1}
```

**End a cash trip** `POST /bookings/b_01/status`
```json
{"status": "COMPLETED", "cash": {"status": "FULL", "collected_minor": 2000000}}
```
```json
{"id": "b_01", "status": "COMPLETED", "final_fare_minor": 2000000, "commission_minor": 300000, "commission_iva_minor": 47899}
```

**Go On Duty refused** `PUT /driver/duty` → 403
```json
{"code": "DUTY_BLOCKED", "message": "No puedes conectarte todavía",
 "details": {"blockers": [{"code": "VEHICLE_DOCUMENT_EXPIRED", "document_type": "SOAT", "valid_until": "2026-12-01"},
                          {"code": "DUES_OVERDUE", "amount_minor": 4500000}]}}
```

**Approve a vehicle** `PATCH /vehicles/v_01` (Superadmin)
```json
{"status": "APPROVED", "ride_option_codes": ["TAXI"],
 "documents": [{"id": "d_11", "valid_until": "2027-06-30"}, {"id": "d_12", "valid_until": "2027-12-31"}]}
```

**Organization request** `POST /organizations`
```json
{"legal_name": "Taxis Ejemplo SAS", "nit": "900000000", "nit_check_digit": "1", "legal_form": "SAS",
 "city_id": "c_bog", "is_taxi_company": true, "address": "Calle 1 # 2-3", "phone": "+576010000000", "email": "info@example.com",
 "representative": {"name": "Ana Pérez", "id_type": "CC", "id_number": "1000000000"},
 "transport_authorization_no": "RES-000",
 "admin": {"full_name": "Luis Gómez", "email": "admin@example.com", "phone": "+573000000000", "password": "••••••••"},
 "bank": {"bank_name": "Bancolombia", "account_type": "SAVINGS", "account_number": "00000000000", "holder_name": "Taxis Ejemplo SAS", "holder_nit": "900000000"},
 "documents": [{"type": "RUT", "file_key": "up/01"}, {"type": "CHAMBER_CERTIFICATE", "file_key": "up/02"}]}
```

## 4. Main error codes

| Code | When |
|---|---|
| CITY_NOT_AVAILABLE | Pickup or drop-off outside an active city, or in different cities |
| QUOTE_EXPIRED, QUOTE_INVALID | Token older than 5 minutes, or altered |
| LIVE_BOOKING_EXISTS | The rider already has a live booking |
| UNPAID_FARE | The customer has an UNPAID fare |
| CARD_RIDES_BLOCKED | The card can't take holds; pay cash |
| PIN_INVALID, PIN_LOCKED | Wrong PIN; 5 wrong tries lock it for 1 minute |
| OFFER_TAKEN, OFFER_EXPIRED | Another driver won, or 15 s passed |
| DUTY_BLOCKED, DRIVER_NOT_ELIGIBLE | `details.blockers` lists every reason |
| RIDE_OPTION_MISMATCH | A ride option the vehicle doesn't fit |
| LICENCE_CATEGORY_NOT_ACCEPTED | Licence category not allowed for the vehicle category |
| STATUS_NOT_ALLOWED | The booking or record can't move to that status now |

**Duty blockers:** ACCOUNT_DISABLED, DRIVER_NOT_APPROVED, VEHICLE_NOT_APPROVED, DRIVER_DOCUMENT_EXPIRED, VEHICLE_DOCUMENT_EXPIRED, CITY_NOT_ACTIVE, ORGANIZATION_DISABLED, NO_VEHICLE_MAPPED, VEHICLE_DISABLED, NO_RIDE_OPTIONS, DUES_OVERDUE, DUES_OVER_LIMIT, POSITION_STALE.

## 5. Realtime events (WebSocket)

Connect to `wss://<host>/ws`, then send `auth` with a ticket from `POST /realtime/ticket`. Frames are `{"event": "…", "data": {…}, "sent_at": "…"}`. After a reconnect the app re-reads state with `GET /bookings/{id}` or `GET /me`.

| Event | Direction | Sent to | Data |
|---|---|---|---|
| `auth` | app → server | — | `{ticket}` |
| `ready` | server → app | Caller | `{heartbeat_s: 20}` |
| `ping` / `pong` | both | — | Keep-alive every 20 s |
| `driver.location` | app → server | — | `{lat, lng, accuracy_m, heading, speed, recorded_at, booking_id?}` every 10 s on duty, 4 s on a trip |
| `driver.duty.changed` | server → app | Driver | `{on_duty, reason}` (e.g. DOCUMENT_EXPIRED, DUES_BLOCK, NO_GPS) |
| `offer.created` | server → app | Driver | Offer with ride option, pickup, drop-off, fare, payment method, rider rating, `expires_at` |
| `offer.closed` | server → app | Driver | `{offer_id, reason}` |
| `booking.changed` | server → app | Customer, teen's adult, driver | Booking with its new `status` (search, approval, trip, payment and cash results) |
| `booking.location` | server → app | Customer, teen's adult | Driver position while ASSIGNED, ARRIVED or IN_PROGRESS |
| `message.created` | server → app | Customer, driver | New chat message |
| `sos.changed` | server → app | Superadmin portal | SOS case opened, acknowledged or resolved (portal plays a sound while OPEN) |
| `notification.created` | server → app | Recipient | New inbox item |
| `error` | server → app | Caller | `{code, message}` |

## 6. Wompi webhook

`POST /webhooks/wompi`, checked with Wompi's event signature. Every update is safe to receive twice because it only moves a record forward from its current status.

| Wompi event | Effect |
|---|---|
| Transaction approved, declined or voided | Updates `payments` (hold, capture, direct charge) or the booking's payment step |
| Payment link paid | UNPAID fare → PAID_BY_LINK, or `dues_payments` → PAID and its dues → PAID |
| Payout result | `payouts` → PAID or FAILED |

## 7. Background jobs

| Job | When | What it does |
|---|---|---|
| Offer expiry and waves | Every second | Expires offers after 15 s; starts the next wave |
| Payment check | Every 15 minutes | Asks Wompi for UNKNOWN payments and refunds |
| Stuck trips | Every 5 minutes | Sends "Did your trip end?" after 3× planned time + 60 minutes, or 30 minutes without GPS |
| Document expiry | Daily 00:05 | Notifies 30 and 7 days before `valid_until`; on expiry ends duty after any live trip |
| Dues | Hourly | Creates links, blocks duty when a link passes 7 days or dues pass the cap |
| Weekly payout | Monday 09:00 | Direct drivers |
| Monthly payout | First business day 09:00 | Organizations |
| Account deletion | Daily 03:00 | Anonymizes accounts 30 days after `deletion_requested_at` |
| Family | Daily | Ends links when the teen turns 18 |
