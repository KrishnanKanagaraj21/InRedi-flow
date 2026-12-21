# Inredi • Phase 1 database schema

**Version 1.0 · PostgreSQL 16 + PostGIS · 30 tables**

## Conventions

| Rule | Detail |
|---|---|
| Standard columns | Every table has `id UUID` (primary key), `created_at` and `updated_at` (`TIMESTAMPTZ`, UTC). Log tables have `created_at` only. They are not repeated below |
| Active and deleted | Tables marked **(A)** also have `is_active BOOLEAN DEFAULT true` and `is_deleted BOOLEAN DEFAULT false`. Deleting is always a soft delete |
| Review | Tables marked **(R)** also have `status`, `review_note TEXT?`, `reviewed_at TIMESTAMPTZ?` and `reviewed_by UUID?` (→ admins). Review statuses: DRAFT, PENDING, ON_HOLD, APPROVED, REJECTED |
| Names | One word per idea across the project: `status` (never state), `type` (never kind), `_minor` for money |
| Money | `BIGINT` in COP centavos. COP 18,300 = `1830000` |
| Time | Stored in UTC; business rules use `America/Bogota` |
| Places | `GEOGRAPHY(Point, 4326)`; city areas `GEOGRAPHY(MultiPolygon, 4326)` |
| Personal data | Stored as plain text in Phase 1. Passwords are bcrypt hashes. Card numbers are never stored (Wompi keeps them) |
| Enums | `TEXT` with a `CHECK` constraint |
| `?` | The column can be NULL |
| Not in tables | SMS codes, WebSocket tickets, live driver positions and rate limits live in Redis. Fares are constants in code ([fares document](Inredi_Fares_v1.md)) |

| Area | Tables |
|---|---|
| People | customers, customer_guests, family_members, organizations, admins, drivers |
| Vehicles | vehicle_categories, ride_options, cities, vehicles, drivers_vehicle_map, documents |
| Rides | bookings, booking_offers, messages, ratings, sos_cases, support_tickets, notifications |
| Money | payment_sources, payments, refunds, earnings, dues, dues_payments, payouts |
| Logs | superadmin_logs, admin_logs, customer_logs, driver_logs |

---

## People

### `customers` (A)
Riders. Sign in with phone and SMS code only.

| Column | Type | Notes |
|---|---|---|
| phone | TEXT | Unique, +57 format |
| full_name | TEXT | |
| email | TEXT? | |
| birth_date | DATE | Adults 18+; teens 14–17 only through `family_members` |
| type | TEXT | ADULT, TEEN. A teen becomes ADULT at 18 |
| photo_key | TEXT? | File storage key |
| saved_places | JSONB | `[{label, address, lat, lng}]`, at most 10 |
| emergency_contacts | JSONB | `[{name, phone}]`, at most 5 |
| default_payment_method | TEXT? | CASH, CARD |
| default_payment_source_id | UUID? | → payment_sources |
| rating_avg | NUMERIC(3,2)? | Shown to drivers once `rating_count ≥ 5` |
| rating_count | INT | Default 0 |
| push_token | TEXT? | FCM or APNs token of the current phone |
| terms_accepted_at | TIMESTAMPTZ | |
| privacy_accepted_at | TIMESTAMPTZ | Law 1581/2012 |
| disabled_reason | TEXT? | Set when Superadmin disables (also safety bans) |
| deletion_requested_at | TIMESTAMPTZ? | Account is anonymized and `is_deleted` set 30 days later; clearing it cancels |

### `customer_guests` (A)
People a customer books for. Added by hand or picked from the phone's contacts.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers |
| name | TEXT | |
| phone | TEXT | Unique per customer among rows not deleted |

### `family_members` (A, R)
A teen (14–17) linked to an adult customer. The invitation is the same row.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers (the adult) |
| teen_customer_id | UUID? | → customers. Set when the teen signs in and accepts |
| teen_name | TEXT | |
| teen_phone | TEXT | |
| status | TEXT | INVITED, then the review statuses. Teen rides need APPROVED |
| invite_expires_at | TIMESTAMPTZ | 48 h after the invitation |

Documents: GUARDIAN_ID, TEEN_ID, CIVIL_REGISTRY (in `documents`). `is_active = false` when revoked or the teen turns 18.

### `organizations` (A, R)
Fleet companies. Created from the public request form; Superadmin approves.

| Column | Type | Notes |
|---|---|---|
| legal_name, trade_name | TEXT | |
| nit, nit_check_digit | TEXT | NIT unique |
| legal_form | TEXT | SAS, SA, LTDA, OTHER |
| address, phone, email | TEXT | |
| city_id | UUID | → cities (main city) |
| is_taxi_company | BOOLEAN | Taxi companies need a transport authorization |
| representative_name, representative_id_type, representative_id_number | TEXT | |
| transport_authorization_no | TEXT? | Taxi companies |
| bank_name, bank_account_type, bank_account_number, bank_holder_name, bank_holder_nit | TEXT? | Monthly payouts. Account type SAVINGS or CHECKING |
| bank_status | TEXT? | Review statuses; payouts need APPROVED |
| bank_updated_at | TIMESTAMPTZ? | Payouts wait 48 h after a change |

### `admins` (A)
Portal users. Sign in with email and password.

| Column | Type | Notes |
|---|---|---|
| role | TEXT | SUPERADMIN, ORG_ADMIN |
| organization_id | UUID? | → organizations (ORG_ADMIN only) |
| full_name, phone | TEXT | |
| email | TEXT | Unique |
| password_hash | TEXT | bcrypt |
| last_login_at | TIMESTAMPTZ? | |

The first Superadmin is created by the seed from `.env`. An ORG_ADMIN is created with the organization request and stays inactive until the organization is APPROVED.

### `drivers` (A, R)
Sign in with phone and SMS code. Review statuses plus INVITED (fleet driver added by a company, not signed in yet).

| Column | Type | Notes |
|---|---|---|
| type | TEXT | DIRECT, FLEET |
| organization_id | UUID? | → organizations (FLEET only) |
| phone | TEXT | Unique |
| city_id | UUID | → cities |
| vehicle_category_id | UUID | → vehicle_categories (what they drive; fixed after submission) |
| first_names, last_names | TEXT | |
| id_type | TEXT | CC, CE, PPT |
| id_number | TEXT | Unique |
| birth_date | DATE | 18+ |
| gender | TEXT? | FEMALE, MALE, OTHER. Checked against the ID; not used for dispatch in Phase 1 |
| address | TEXT | |
| email | TEXT? | |
| licence_number, licence_category | TEXT | Category must be in the vehicle category's list |
| control_card_number | TEXT? | Taxi only |
| taxi_company_name, taxi_company_nit | TEXT? | Taxi only: company on the operating card |
| payout_method | TEXT? | BANK, NEQUI, DAVIPLATA (DIRECT only) |
| bank_name, bank_account_type, bank_account_number, bank_holder_name | TEXT? | NEQUI and DAVIPLATA use the phone number as the account |
| bank_status | TEXT? | Review statuses |
| bank_updated_at | TIMESTAMPTZ? | Payouts wait 48 h after a change |
| is_on_duty | BOOLEAN | Default false |
| duty_started_at | TIMESTAMPTZ? | |
| off_duty_requested | BOOLEAN | Off Duty asked during a trip; applied when it ends |
| rating_avg | NUMERIC(3,2)? | |
| rating_count | INT | Default 0 |
| push_token | TEXT? | |
| terms_accepted_at, privacy_accepted_at | TIMESTAMPTZ? | |
| disabled_reason | TEXT? | |
| deletion_requested_at | TIMESTAMPTZ? | As for customers |

---

## Vehicles, catalog and cities

### `vehicle_categories` (A)
Seeded. One row per kind of vehicle, with its rules.

| Column | Type | Notes |
|---|---|---|
| code | TEXT | Unique: TAXI, PRIVATE_CAR, MOTORCYCLE, MOTOCARRO |
| name | TEXT | Shown in the apps |
| plate_service | TEXT | PUBLIC, PRIVATE |
| seats_min, seats_max | SMALLINT | Passenger seats |
| licence_categories | TEXT[] | Accepted licence categories |
| driver_documents | TEXT[] | Document types the driver adds (on top of ID, selfie and licence) |
| vehicle_documents | JSONB | `[{type, required, count, has_valid_until}]` |
| sort_order | SMALLINT | |

MOTOCARRO is seeded with `is_active = false` (registration closed).

### `ride_options` (A)
Seeded. What the rider books.

| Column | Type | Notes |
|---|---|---|
| code | TEXT | Unique: TAXI, GO, XL, MOTO |
| name | TEXT | InRedi Taxi, InRedi Go, InRedi XL, InRedi Moto |
| description | TEXT | |
| icon | TEXT | |
| capacity | SMALLINT | |
| pricing_model | TEXT | TAXI_METER, PRIVATE_SIMPLE |
| match_category_codes | TEXT[] | Vehicle categories it fits |
| match_min_seats | SMALLINT? | |
| sort_order | SMALLINT | |

### `cities` (A)
Seeded.

| Column | Type | Notes |
|---|---|---|
| dane_code | TEXT | Unique |
| name, department | TEXT | |
| service_area | GEOGRAPHY(MultiPolygon) | GiST index |
| ride_option_codes | TEXT[] | Ride options switched on in this city |

### `vehicles` (A, R)

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID? | → drivers (direct driver's vehicle) |
| organization_id | UUID? | → organizations (fleet vehicle). Exactly one of the two |
| vehicle_category_id | UUID | → vehicle_categories |
| city_id | UUID | → cities. Gets offers only here |
| plate | TEXT | Unique, upper case, no spaces |
| make, line, colour | TEXT | |
| model_year | SMALLINT | |
| body_type | TEXT | HATCHBACK, SEDAN, SUV, VAN, MOTORCYCLE |
| seats, doors | SMALLINT | |
| has_ac | BOOLEAN | |
| fuel_type | TEXT | GASOLINE, DIESEL, GNV, HYBRID, ELECTRIC |
| engine_number, chassis_number | TEXT | |
| owned_by | TEXT | DRIVER, ORGANIZATION, THIRD_PARTY, LEASING |
| owner_name, owner_id_type, owner_id_number | TEXT? | THIRD_PARTY and LEASING |
| operating_card_number | TEXT? | Taxi |
| taxi_company_name, taxi_company_nit | TEXT? | Taxi |
| ride_option_codes | TEXT[] | Confirmed by Superadmin at approval. Offers need at least one |

### `drivers_vehicle_map` (A)
Which driver drives which vehicle. A driver can go On Duty only with an active row.

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID | → drivers |
| vehicle_id | UUID | → vehicles. Same city and category as the driver |
| started_at | TIMESTAMPTZ | |
| ended_at | TIMESTAMPTZ? | Set with `is_active = false` |

### `documents`
Files submitted for review, linked to their owner.

| Column | Type | Notes |
|---|---|---|
| driver_id, vehicle_id, organization_id, family_member_id | UUID? | Exactly one is set |
| type | TEXT | See [document types](#enum-values) |
| position | SMALLINT | Default 1; photos 1–4 |
| file_key | TEXT | File storage key (PDF, JPG, PNG, max 10 MB) |
| valid_until | DATE? | Entered by Superadmin at approval. Drives expiry alerts and the duty block |
| is_deleted | BOOLEAN | A new upload replaces the file in the same row |

---

## Rides

### `bookings`
One row from booking to trip end, with the trip, cash result and commission.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers (who booked) |
| rider_type | TEXT | SELF, GUEST, TEEN |
| customer_guest_id | UUID? | → customer_guests (GUEST) |
| teen_customer_id | UUID? | → customers (TEEN) |
| family_member_id | UUID? | → family_members (TEEN) |
| payer_customer_id | UUID | Booker, or the adult for a teen |
| city_id | UUID | → cities |
| ride_option_id | UUID | → ride_options |
| pickup_point, dropoff_point | GEOGRAPHY(Point) | |
| pickup_address, dropoff_address | TEXT | |
| planned_distance_m, planned_duration_s, static_duration_s | INT | From Google Routes (static = without traffic) |
| pricing_model | TEXT | TAXI_METER, PRIVATE_SIMPLE |
| tariff_label | TEXT | Fare constants used, e.g. `BOG-TAXI-2026` |
| fare_breakdown | JSONB | Inputs and amounts of the formula |
| quoted_fare_minor | BIGINT | Locked at booking |
| final_fare_minor | BIGINT? | At the end |
| payment_method | TEXT | CASH, CARD |
| payment_source_id | UUID? | → payment_sources (CARD) |
| status | TEXT | See [booking statuses](#enum-values) |
| guardian_approval_status | TEXT? | PENDING, APPROVED, DECLINED, EXPIRED (TEEN) |
| guardian_approval_expires_at | TIMESTAMPTZ? | 3 minutes |
| search_attempt_no | SMALLINT | 1, 2 … |
| search_wave | SMALLINT? | 1–3 |
| search_started_at, retry_until | TIMESTAMPTZ? | |
| excluded_driver_ids | UUID[] | Drivers who released this booking |
| driver_id | UUID? | → drivers |
| vehicle_id | UUID? | → vehicles |
| organization_id | UUID? | → organizations. Payee for fleet drivers, frozen at assignment |
| pin | CHAR(4)? | Shown to the rider; checked by the server |
| pin_attempts | SMALLINT | 5 wrong → locked 1 minute |
| pin_locked_until | TIMESTAMPTZ? | |
| assigned_at, arrived_at, started_at, ended_at | TIMESTAMPTZ? | |
| actual_distance_m | INT | Added up from GPS updates during the trip |
| last_location | GEOGRAPHY(Point)? | |
| last_location_at | TIMESTAMPTZ? | Stuck-trip check |
| early_end_reason | TEXT? | RIDER_REQUEST, SAFETY |
| checkin_prompted_at | TIMESTAMPTZ? | "Did your trip end?" sent |
| closed_by_admin_id | UUID? | → admins (stuck trip closed) |
| cancelled_by | TEXT? | CUSTOMER, GUARDIAN, DRIVER, SYSTEM |
| cancel_reason | TEXT? | See [reasons](#enum-values) |
| cancel_note | TEXT? | Required for OTHER |
| cash_status | TEXT? | FULL, SHORT, REFUSED, DISPUTED |
| cash_collected_minor | BIGINT? | |
| commission_minor | BIGINT? | 15 % of the final fare, IVA included |
| commission_iva_minor | BIGINT? | IVA part of the commission |

Unique while live (PENDING_APPROVAL … IN_PROGRESS): `customer_id` for SELF, `customer_guest_id` for GUEST, `teen_customer_id` for TEEN, and `driver_id`.

### `booking_offers`

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| driver_id | UUID | → drivers |
| vehicle_id | UUID | → vehicles |
| search_attempt_no, wave | SMALLINT | |
| distance_m | INT | Straight line to pickup |
| expires_at | TIMESTAMPTZ | 15 s after sending |
| status | TEXT | OPEN, ACCEPTED, DECLINED, EXPIRED, CLOSED |
| close_reason | TEXT? | TAKEN, CANCELLED, INELIGIBLE, DRIVER_BUSY |

Unique: `(booking_id, search_attempt_no, driver_id)`; one ACCEPTED per booking and attempt. A driver has at most 3 OPEN offers.

### `messages`
Trip chat, from assignment to trip end. Sorted by `sent_at`.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| sender_type | TEXT | CUSTOMER, DRIVER |
| body | TEXT | Max 500 characters |
| sent_at | TIMESTAMPTZ | |
| read_at | TIMESTAMPTZ? | |

### `ratings`

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| customer_id | UUID | → customers |
| driver_id | UUID | → drivers |
| type | TEXT | CUSTOMER_TO_DRIVER, DRIVER_TO_CUSTOMER |
| stars | SMALLINT | 1–5 |
| comment | TEXT? | Max 300 characters |

Unique `(booking_id, type)`. Saving a rating updates `rating_avg` and `rating_count` on the rated person.

### `sos_cases`

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| raised_by | TEXT | CUSTOMER, DRIVER |
| customer_id | UUID? | → customers |
| driver_id | UUID? | → drivers |
| location | GEOGRAPHY(Point)? | Last known point when raised |
| status | TEXT | OPEN, ACKNOWLEDGED, RESOLVED |
| acknowledged_by | UUID? | → admins |
| acknowledged_at, resolved_at | TIMESTAMPTZ? | |
| resolution_note | TEXT? | |

### `support_tickets`

| Column | Type | Notes |
|---|---|---|
| raised_by | TEXT | CUSTOMER, DRIVER, ORG_ADMIN, SUPERADMIN, SYSTEM |
| customer_id, driver_id, admin_id, organization_id | UUID? | Who raised it |
| booking_id | UUID? | → bookings. Required for REFUND_REQUEST |
| category | TEXT | REFUND_REQUEST, LOST_ITEM, CASH_SHORTFALL, SAFETY_REVIEW, TRIP_REPORT, PAYMENT, ACCOUNT, OTHER |
| refund_reason | TEXT? | CHARGED_TWICE, CHARGED_MORE, NO_TRIP, ENDED_EARLY, OTHER |
| description | TEXT | Max 1,000 characters |
| status | TEXT | OPEN, IN_REVIEW, RESOLVED |
| resolution_note | TEXT? | |
| resolved_by | UUID? | → admins |
| resolved_at | TIMESTAMPTZ? | |

### `notifications`
In-app inbox for customers, drivers and admins. The same row drives the push message.

| Column | Type | Notes |
|---|---|---|
| recipient_type | TEXT | CUSTOMER, DRIVER, ADMIN |
| customer_id, driver_id, admin_id | UUID? | Exactly one is set |
| type | TEXT | See [notification types](#enum-values) |
| title | TEXT | |
| body | TEXT | |
| data | JSONB | Links for the app, e.g. `{"booking_id": "…"}` |
| push_sent_at | TIMESTAMPTZ? | |
| sms_sent_at | TIMESTAMPTZ? | Only for types that also send SMS |
| read_at | TIMESTAMPTZ? | |

---

## Money

### `payment_sources` (A)
Saved cards (Wompi payment sources).

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers |
| wompi_source_ref | TEXT | Unique |
| brand | TEXT | |
| last4 | TEXT | |
| status | TEXT | ACTIVE, RIDES_BLOCKED (the card cannot take holds) |

### `payments`
One per card booking. Cash rides have no row; their result is on `bookings`.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings. Unique |
| customer_id | UUID | → customers (payer) |
| payment_source_id | UUID? | → payment_sources |
| hold_minor | BIGINT | Quoted fare held |
| captured_minor | BIGINT | Default 0 |
| refunded_minor | BIGINT | Default 0 |
| wompi_fee_minor | BIGINT? | Paid by Inredi |
| status | TEXT | See [payment statuses](#enum-values) |
| settlement_path | TEXT? | PARTIAL_CAPTURE, CAPTURE_AND_REFUND, DIRECT_CHARGE, PAYMENT_LINK |
| wompi_transaction_ref | TEXT? | |
| link_url, wompi_link_ref | TEXT? | Payment link for an UNPAID fare |
| link_expires_at | TIMESTAMPTZ? | 7 days |
| authorized_at, captured_at | TIMESTAMPTZ? | |

### `refunds`

| Column | Type | Notes |
|---|---|---|
| payment_id | UUID | → payments |
| support_ticket_id | UUID? | → support_tickets (SUPPORT) |
| amount_minor | BIGINT | Total never above `captured_minor` |
| reason | TEXT | HOLD_DIFFERENCE, SUPPORT |
| status | TEXT | REQUESTED, APPROVED, DECLINED, UNKNOWN |
| wompi_ref | TEXT? | |
| requested_by | UUID? | → admins |

### `earnings`
Money Inredi owes a direct driver or an organization.

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID? | → drivers (DIRECT) |
| organization_id | UUID? | → organizations. Exactly one of the two |
| booking_id | UUID? | → bookings |
| type | TEXT | CARD_FARE (85 % of a card fare), REFUND_SHARE (negative, 85 % of a refund), ADJUSTMENT (±, with a ticket) |
| amount_minor | BIGINT | Signed |
| available_at | TIMESTAMPTZ | Capture + 48 h |
| status | TEXT | PENDING, AVAILABLE, PAID, HELD |
| payout_id | UUID? | → payouts |
| support_ticket_id | UUID? | → support_tickets (ADJUSTMENT) |

### `dues`
Commission owed to Inredi on cash rides.

| Column | Type | Notes |
|---|---|---|
| driver_id, organization_id | UUID? | Exactly one |
| booking_id | UUID | → bookings. Unique |
| amount_minor | BIGINT | 15 % of the cash fare |
| status | TEXT | OPEN, NETTED, PAID, WAIVED |
| payout_id | UUID? | → payouts (NETTED) |
| dues_payment_id | UUID? | → dues_payments (PAID) |

### `dues_payments`
A payment link or a bank transfer that pays open dues.

| Column | Type | Notes |
|---|---|---|
| driver_id, organization_id | UUID? | Exactly one |
| amount_minor | BIGINT | |
| method | TEXT | LINK, BANK_TRANSFER |
| link_url, wompi_link_ref | TEXT? | LINK |
| expires_at | TIMESTAMPTZ? | 7 days (LINK) |
| bank_reference | TEXT? | BANK_TRANSFER, recorded by Superadmin |
| recorded_by | UUID? | → admins |
| status | TEXT | OPEN, PAID, EXPIRED, CANCELLED |
| paid_at | TIMESTAMPTZ? | |

One OPEN link per driver or organization.

### `payouts`
One transfer to a direct driver (weekly) or an organization (monthly).

| Column | Type | Notes |
|---|---|---|
| driver_id, organization_id | UUID? | Exactly one |
| cycle | TEXT | WEEKLY, MONTHLY |
| period_start, period_end | DATE | |
| earnings_minor | BIGINT | Sum of AVAILABLE earnings |
| dues_minor | BIGINT | Open dues netted |
| amount_minor | BIGINT | Transferred (≥ COP 20,000) |
| destination | TEXT | Masked account, e.g. "Nequi •••• 4321" |
| wompi_fee_minor | BIGINT? | Paid by Inredi |
| wompi_ref | TEXT? | |
| status | TEXT | PENDING, SUBMITTED, PAID, FAILED, WAITING_FUNDS |
| scheduled_at, paid_at | TIMESTAMPTZ | |

A transfer above Wompi's limit is split into several rows for the same period.

---

## Logs

Append-only. Superadmin reads all four in the Logs tab; nobody else sees them.

| Table | Who acted | Typical actions |
|---|---|---|
| `superadmin_logs` | `admin_id` → admins (SUPERADMIN) | REVIEW_DECISION, RIDE_OPTIONS_CHANGED, ACCOUNT_DISABLED, TRIP_CLOSED, REFUND_ISSUED, DUES_RECORDED, SOS_ACKNOWLEDGED, DOCUMENT_VIEWED |
| `admin_logs` | `admin_id` → admins (ORG_ADMIN), `organization_id` | DRIVER_ADDED, DRIVER_REMOVED, VEHICLE_REGISTERED, VEHICLE_MAPPED, VEHICLE_DISABLED, BANK_CHANGED |
| `customer_logs` | `customer_id` → customers | SIGNED_IN, PROFILE_CHANGED, CARD_ADDED, BOOKING_CREATED, BOOKING_CANCELLED, DELETION_REQUESTED |
| `driver_logs` | `driver_id` → drivers | SIGNED_IN, APPLICATION_SUBMITTED, ON_DUTY, OFF_DUTY, OFFER_ACCEPTED, RIDE_RELEASED, TRIP_ENDED, BANK_CHANGED |

Columns in each: the actor column, `action TEXT`, `entity_type TEXT?`, `entity_id UUID?`, `reason TEXT?`, `details JSONB`, `ip TEXT?`, `created_at`.

---

## Enum values

| Name | Values |
|---|---|
| Review status | DRAFT, PENDING, ON_HOLD, APPROVED, REJECTED (drivers also INVITED; family members also INVITED) |
| Document types | ID_FRONT, ID_BACK, SELFIE, DRIVER_LICENCE, CONTROL_CARD, VEHICLE_REGISTRATION, OPERATING_CARD, SOAT, RTM, LIABILITY_INSURANCE, VEHICLE_PHOTO, OWNER_AUTHORIZATION, OWNER_ID, LEASING_CONTRACT, RUT, CHAMBER_CERTIFICATE, REPRESENTATIVE_ID, TRANSPORT_AUTHORIZATION, BANK_CERTIFICATE, GUARDIAN_ID, TEEN_ID, CIVIL_REGISTRY |
| Booking status | PENDING_APPROVAL, PAYMENT_PENDING, PAYMENT_FAILED, SEARCHING, RETRY_AVAILABLE, NO_DRIVER, ASSIGNED, ARRIVED, IN_PROGRESS, COMPLETED, ENDED_EARLY, NO_SHOW, CANCELLED, DECLINED, EXPIRED |
| Live booking statuses | PENDING_APPROVAL, PAYMENT_PENDING, SEARCHING, RETRY_AVAILABLE, ASSIGNED, ARRIVED, IN_PROGRESS |
| Customer cancel reasons | CHANGED_PLANS, WAIT_TOO_LONG, DRIVER_NOT_MOVING, DRIVER_ASKED_TO_CANCEL, BOOKED_BY_MISTAKE, SAFETY_CONCERN, OTHER |
| Driver release reasons | VEHICLE_PROBLEM, CANNOT_REACH_PICKUP, PASSENGER_ASKED_TO_CANCEL, SAFETY_CONCERN, OTHER |
| Payment status | PENDING, AUTHORIZED, CAPTURED, FAILED, UNKNOWN, VOIDED, UNPAID, PAID_BY_LINK, REFUNDED, PARTIAL_REFUND |
| Notification types | BOOKING_ASSIGNED, DRIVER_ARRIVED, TRIP_ENDED, GUARDIAN_APPROVAL_REQUEST, TEEN_TRIP_UPDATE, FARE_UNPAID, REFUND_ISSUED, FAMILY_INVITE, FAMILY_REVIEWED, REVIEW_RESULT, DOCUMENT_EXPIRING, DOCUMENT_EXPIRED, DUES_LINK, DUES_BLOCKED, PAYOUT_PAID, PAYOUT_WAITING_ACCOUNT, TICKET_UPDATED, RATING_REQUEST, SOS_OPENED, REVIEW_WAITING |

## Key indexes and constraints

```sql
CREATE UNIQUE INDEX live_self   ON bookings(customer_id)       WHERE rider_type='SELF'  AND status IN (<live>);
CREATE UNIQUE INDEX live_guest  ON bookings(customer_guest_id) WHERE rider_type='GUEST' AND status IN (<live>);
CREATE UNIQUE INDEX live_teen   ON bookings(teen_customer_id)  WHERE rider_type='TEEN'  AND status IN (<live>);
CREATE UNIQUE INDEX live_driver ON bookings(driver_id)         WHERE status IN ('ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE UNIQUE INDEX one_winner  ON booking_offers(booking_id, search_attempt_no) WHERE status='ACCEPTED';
CREATE INDEX open_offers        ON booking_offers(driver_id) WHERE status='OPEN';
CREATE UNIQUE INDEX map_driver  ON drivers_vehicle_map(driver_id)  WHERE is_active;
CREATE UNIQUE INDEX map_vehicle ON drivers_vehicle_map(vehicle_id) WHERE is_active;
CREATE UNIQUE INDEX one_rating  ON ratings(booking_id, type);
CREATE UNIQUE INDEX open_dues_link ON dues_payments(coalesce(driver_id, organization_id)) WHERE status='OPEN' AND method='LINK';
CREATE UNIQUE INDEX guest_phone ON customer_guests(customer_id, phone) WHERE NOT is_deleted;
CREATE INDEX city_area          ON cities USING gist(service_area);
CREATE INDEX doc_expiry         ON documents(valid_until) WHERE NOT is_deleted AND valid_until IS NOT NULL;
ALTER TABLE ratings  ADD CHECK (stars BETWEEN 1 AND 5);
ALTER TABLE vehicles ADD CHECK ((driver_id IS NULL) <> (organization_id IS NULL));
ALTER TABLE documents ADD CHECK (num_nonnulls(driver_id, vehicle_id, organization_id, family_member_id) = 1);
```
