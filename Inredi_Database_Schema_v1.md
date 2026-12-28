# Inredi • Phase 1 database schema

**PostgreSQL 16 + PostGIS · 45 tables**

## Conventions

| Rule | Detail |
|---|---|
| Standard columns | Every table has `id UUID` (primary key), `created_at`, `updated_at` (`TIMESTAMPTZ`, UTC), `is_active BOOLEAN DEFAULT true` and `is_deleted BOOLEAN DEFAULT false`. They are not repeated below |
| Logs | Log tables are append-only: `id` and `created_at` only, never updated or deleted |
| System tables | Tables marked **(T)** have only `id`, `created_at` and `updated_at` next to their own columns. The app writes them by itself. Those with a time limit are cleaned by `cleanup_daily` ([limits](#how-long-system-rows-are-kept)) |
| Deleting | Ordinary removal is a soft delete (`is_deleted = true`): the row disappears from lists but bookings, payments and payouts still show it. A record still in use can't be deleted, only deactivated. Bookings, payments, earnings, dues, payouts, tickets, SOS alerts and logs are never deleted. Apply separate privacy erasure to eligible personal data while retaining required financial links |
| Review | Tables marked **(R)** also have `status`, `review_note TEXT?`, `reviewed_at TIMESTAMPTZ?` and `reviewed_by UUID?` (→ admins). Review statuses: DRAFT, PENDING, APPROVED, REJECTED. In Phase 1 a company only goes DRAFT → APPROVED. Payout accounts and organization files have separate rules (see each table) |
| Names | Tables are named by module (`booking_*`, `vehicle_category_*`, `customer_*`). `status` (never state), `type` (never kind), `_minor` for money |
| Money | `BIGINT` in COP centavos. COP 18,300 = `1830000` |
| Time | Stored in UTC; business rules use `America/Bogota` |
| Places | `GEOGRAPHY(Point, 4326)`; areas of cities and airports `GEOGRAPHY(MultiPolygon, 4326)` |
| Personal data | Columns marked **(E)** (ID, licence and bank account numbers) are encrypted by the app before saving; the keys are in `.env`, never in the database. Full numbers are shown only to their owner, the company admin who entered them and Superadmin; everyone else sees the last 4 digits. Passwords are bcrypt hashes. Card numbers and Nequi credentials are never stored (Wompi keeps them) |
| Files | Columns ending in `_key` or `_keys` hold AWS S3 object keys (layout in [backend_codebase_plan.md](backend_codebase_plan.md)) |
| Enums | `TEXT` with a `CHECK` constraint |
| `?` | The column can be NULL |
| Not in tables | SMS and email codes, their limits, WebSocket tickets and live driver positions live in Redis. Losing Redis never loses a ride or a payment |

| Module | Tables |
|---|---|
| Admins | admins |
| Sign-in and system | auth_sessions, idempotency_keys, outbox_events, webhook_events |
| Customers | customers, customer_family_members, customer_payment_sources |
| Organizations | organizations, contact_inquiries |
| Drivers | drivers, driver_vehicle_assignments |
| Vehicle categories | vehicle_categories |
| Vehicle types | vehicle_types |
| Vehicles | vehicles |
| Documents | document_requirements, documents |
| Cities | cities, city_places |
| Fares | city_fares |
| Bookings | bookings, booking_events, booking_location_points, booking_offers, booking_messages, booking_ratings, booking_tolls |
| Safety and support | sos_alerts, support_tickets |
| Notifications | notifications |
| Payments | booking_payments, booking_payment_attempts |
| Payouts | payout_accounts, earnings, commission_dues, commission_due_settlements, commission_due_payments, payouts |
| Logs | superadmin_logs, organization_admin_logs, customer_logs, driver_logs |
| Phase 1 controls | vehicle_type_mappings, financial_adjustments, upload_records |
---

## Admins

### `admins`
Portal users. Sign in with email and password.

| Column | Type | Notes |
|---|---|---|
| role | TEXT | SUPERADMIN, ORG_ADMIN |
| organization_id | UUID? | → organizations (ORG_ADMIN only) |
| full_name, phone | TEXT | |
| email | TEXT | Unique |
| password_hash | TEXT? | bcrypt. NULL until the first password is sent |
| must_change_password | BOOLEAN | Default false. true while the password is the temporary one Inredi sent: the portal opens only after the admin sets their own |
| password_changed_at | TIMESTAMPTZ? | A new password ends the admin's other sessions |
| last_login_at | TIMESTAMPTZ? | |

The first Superadmin is created by the seed from `.env`. An ORG_ADMIN is created with the organization by Superadmin and stays inactive until the organization is APPROVED; then a temporary password is emailed to them. It is saved only as a hash and never shown or logged. A Superadmin also needs a code sent to their email at every sign-in.

---

## Sign-in and system

### `auth_sessions` (T)
One row per signed-in phone or browser. Every request checks that its session is still open, so a sign-out works at once.

| Column | Type | Notes |
|---|---|---|
| account_type | TEXT | CUSTOMER, DRIVER, ADMIN |
| customer_id, driver_id, admin_id | UUID? | Exactly one is set |
| refresh_token_hash | TEXT | Unique. Only the hash is saved. Every refresh gives a new token |
| previous_token_hash | TEXT? | The token before it. Still accepted until the new one is used once, so a lost answer doesn't sign anyone out. Used after that, the session is ended: the token was copied |
| push_token | TEXT? | FCM token for customer or driver mobile sessions only. Always NULL for both web admin roles |
| device | TEXT? | Phone model and system, or browser |
| ip | TEXT? | |
| last_used_at, expires_at | TIMESTAMPTZ | Expires 30 days after the last refresh |
| ended_at | TIMESTAMPTZ? | |
| end_reason | TEXT? | SIGNED_OUT, REPLACED, PASSWORD_CHANGED, PHONE_CHANGED, ENDED_BY_ADMIN, TOKEN_REUSED, ACCOUNT_DISABLED, ACCOUNT_DELETED |

A driver has one open session: signing in on another phone ends the first one, and a live trip continues on the new phone.

### `idempotency_keys` (T)
Answers already given, so the same request sent twice does its work once.

| Column | Type | Notes |
|---|---|---|
| account_type | TEXT | CUSTOMER, DRIVER, ADMIN |
| account_id | UUID | Who sent it |
| key | TEXT | The `Idempotency-Key` header: a new UUID for each action, the same one when the app repeats it |
| endpoint | TEXT | Method and path |
| request_hash | TEXT | The same key with another method, resource path or canonical body is refused |
| status_code | SMALLINT | |
| response | JSONB | The first answer, sent again to a repeat |

Saved in the same transaction as the change itself: both exist or neither does. Two equal requests at the same moment: the second waits for the first and gets its answer. Errors are not saved, so the app can try again.

### `outbox_events` (T)
Work that must happen after a change: charge a ride, start the next search wave, send an SOS alert. Saved in the same transaction as the change, so a server that stops in between can't lose it.

| Column | Type | Notes |
|---|---|---|
| type | TEXT | See [outbox types](#enum-values) |
| queue | TEXT | dispatch, default, notifications |
| entity_type, entity_id | TEXT, UUID | The booking, payment, payout… it is about |
| payload | JSONB | IDs and small values only, never a code or a password |
| run_at | TIMESTAMPTZ | Now, or later (a wave timer: 15 s) |
| status | TEXT | PENDING, DONE, FAILED |
| attempts | SMALLINT | Default 0 |
| last_error | TEXT? | |
| done_at | TIMESTAMPTZ? | |

Right after saving, the event is queued for its worker. `outbox_sweep` queues again every 10 seconds any event that is late. A worker locks the row and does nothing if it is already DONE. A failed one is tried again with longer waits for up to 24 hours (pushes and SMS: 10 minutes), then becomes FAILED and raises an error alert.

### `webhook_events` (T)
Every message from Wompi with a valid signature, saved before anything else happens.

| Column | Type | Notes |
|---|---|---|
| source | TEXT | WOMPI_PAYMENTS, WOMPI_PAYOUTS |
| event_type | TEXT | e.g. `transaction.updated` |
| event_key | TEXT | Unique per source: the event's signature checksum. The same message again changes nothing |
| reference | TEXT? | Our payment or payout reference, to search by |
| payload | JSONB | As received |
| status | TEXT | RECEIVED, PROCESSED, IGNORED (not ours, or nothing to change), FAILED |
| error | TEXT? | |
| processed_at | TIMESTAMPTZ? | |

#### How long system rows are kept

| Rows | Kept |
|---|---|
| `idempotency_keys` | 24 hours |
| `outbox_events` DONE | 30 days |
| `auth_sessions` ended or expired | 90 days |
| `booking_location_points` | 90 days; longer while the ride has an open ticket or SOS alert |
| `webhook_events` | 1 year |
| `booking_events`, and FAILED outbox events or webhooks | Not deleted |

---

## Customers

### `customers`
Riders, adults 18+. Sign in with phone and SMS code only.

Columns marked **(S)** are empty only between the first SMS code and the sign-up form; booking needs them.

| Column | Type | Notes |
|---|---|---|
| phone | TEXT? | Unique, +57 format. Empty only after the account is deleted |
| full_name | TEXT? | (S) |
| email | TEXT? | (S) |
| birth_date | DATE? | (S) 18+ |
| photo_key | TEXT? | File storage key |
| saved_places | JSONB | `[{label, address, lat, lng}]`, at most 10 |
| emergency_contacts | JSONB | `[{name, phone}]`, at most 5 |
| default_payment_method | TEXT? | CASH, CARD, NEQUI |
| default_payment_source_id | UUID? | → customer_payment_sources |
| rating_avg | NUMERIC(3,2)? | Shown to drivers once `rating_count ≥ 5` |
| rating_count | INT | Default 0 |
| terms_accepted_at | TIMESTAMPTZ? | (S) |
| privacy_accepted_at | TIMESTAMPTZ? | (S) |
| disabled_reason | TEXT? | Set when Superadmin disables (also safety bans) |
| erased_at | TIMESTAMPTZ? | The customer deleted the account ([what is erased](Inredi_Master_v1.md#610-deleting-an-account)) |

### `customer_family_members`
People a customer books for. Added by hand or picked from the phone's contacts. They have no account.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers |
| name | TEXT | |
| phone | TEXT | For the driver to call the passenger. Unique per customer |
| passenger_type | TEXT | ADULT, TEEN (14–17), OLDER_ADULT (60+) |
| consent_confirmed_at | TIMESTAMPTZ? | Stamp server time on #22 or #23 with explicit consent for current details. Invalidate on identity change. Required for adult contact booking |

### `customer_payment_sources`
Saved cards and Nequi accounts (Wompi payment sources). Charged after drop-off without the customer present.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers |
| type | TEXT | CARD, NEQUI |
| wompi_token_ref | TEXT? | NEQUI: Wompi's Nequi token, waiting for approval in the Nequi app |
| wompi_source_ref | TEXT? | Wompi payment source id. Unique. Set once the source is created (CARD at once; NEQUI after approval) |
| brand | TEXT? | CARD |
| last4 | TEXT? | CARD |
| phone | TEXT? | NEQUI: the Nequi account phone. Unique per customer |
| status | TEXT | PENDING (NEQUI not approved yet), ACTIVE, DECLINED (NEQUI refused in the app), RIDES_BLOCKED |
| decline_count | SMALLINT | Default 0. Two declined charges → RIDES_BLOCKED. A technical error at Wompi doesn't count |

---

## Organizations

### `organizations` (R)
Fleet companies. Superadmin contacts the company, verifies required data and activates it (DRAFT → APPROVED in Create and activate, no separate approval queue). PENDING, ON_HOLD and REJECTED are kept for Phase 2, when a company can sign up by itself.

| Column | Type | Notes |
|---|---|---|
| legal_name | TEXT | |
| trade_name | TEXT? | Optional |
| nit | TEXT | Unique. With its check digit, `900123456-8`; the server verifies the digit |
| address, phone, email | TEXT | |
| city_id | UUID | → cities (main city) |
| is_taxi_company | BOOLEAN | Taxi companies need a transport authorization |
| representative_name, representative_id_type, representative_id_number | TEXT | The number is (E) |
| transport_authorization_no | TEXT? | Taxi companies |
| terms_accepted_at, privacy_accepted_at | TIMESTAMPTZ? | Accepted by the company admin at the first sign-in; the portal opens only after that |

Its bank account is in [`payout_accounts`](#payout_accounts-r) and is required before approval.

### `contact_inquiries`
The public contact form: a general question, or a company that wants to join. Superadmin works through them in the **Contact requests** tab.

| Column | Type | Notes |
|---|---|---|
| type | TEXT | GENERAL, ORGANIZATION |
| full_name, email, phone | TEXT | |
| message | TEXT? | Max 1,000 characters. Required for GENERAL |
| company_name | TEXT? | Required for ORGANIZATION |
| city_name | TEXT? | Required for ORGANIZATION. Typed: it may be a city Inredi doesn't serve yet |
| vehicle_count | INT? | Required for ORGANIZATION |
| privacy_accepted_at | TIMESTAMPTZ | The form can't be sent without it |
| status | TEXT | NEW, CONTACTED, CLOSED |
| note | TEXT? | Superadmin's own note |
| handled_by | UUID? | → admins |
| organization_id | UUID? | → organizations. The company created from this request |

---

## Drivers

### `drivers` (R)
Sign in with phone and SMS code. A direct driver fills in their own application. A fleet driver's details and documents are all entered by the company admin; the organization admin receives the review decision by email and tells approved drivers to sign in by phone OTP.

Columns marked **(S)** can be empty only while `status` is DRAFT: they are required to send the record for review.

| Column | Type | Notes |
|---|---|---|
| type | TEXT | DIRECT, FLEET |
| organization_id | UUID? | → organizations (FLEET only) |
| phone | TEXT? | Unique. Empty only after the account is deleted |
| city_id | UUID? | (S) → cities. Fixed after submission. Chosen by the company admin for fleet drivers |
| vehicle_category_id | UUID? | (S) → vehicle_categories. Exactly one per submitted driver, fixed after submission |
| first_names, last_names | TEXT? | (S) |
| id_type | TEXT? | (S) CC, CE, PPT |
| id_number | TEXT? | (S) (E) |
| id_number_hash | TEXT? | Unique once the application is sent. A keyed hash of the number: finds a duplicate without decrypting |
| birth_date | DATE? | (S) 18+ |
| gender | TEXT? | (S) FEMALE, MALE, OTHER. Checked against the ID; not used for dispatch |
| address | TEXT? | (S) |
| email | TEXT? | (S) |
| licence_number, licence_category | TEXT? | (S) The number is (E). Category must be in the vehicle category's `licence_categories` |
| is_on_duty | BOOLEAN | Default false |
| duty_started_at | TIMESTAMPTZ? | |
| last_seen_at | TIMESTAMPTZ? | Last GPS update, saved at most once a minute. 10 minutes without one → Off Duty (never during a trip) |
| off_duty_requested | BOOLEAN | Off Duty asked during a trip; applied when it ends |
| rating_avg | NUMERIC(3,2)? | |
| rating_count | INT | Default 0 |
| completed_trip_count | INT | Default 0. Teen passenger filter |
| terms_accepted_at, privacy_accepted_at | TIMESTAMPTZ? | Always accepted by the driver: DIRECT before sending the application, FLEET at the first sign-in. On Duty needs both |
| disabled_reason | TEXT? | |
| erased_at | TIMESTAMPTZ? | The driver deleted the account ([what is erased](Inredi_Master_v1.md#610-deleting-an-account)) |

A direct driver's payout account is in [`payout_accounts`](#payout_accounts-r). Fleet drivers have none: their company pays them.

### `driver_vehicle_assignments`
Which vehicle each driver uses, now and before. A company vehicle can have several drivers, but only one On Duty at a time. A direct driver's vehicle has only that driver.

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID | → drivers |
| vehicle_id | UUID | → vehicles. Same city and category as the driver |
| is_active | BOOLEAN | Default false here. true: the vehicle the driver uses now. On Duty needs it |
| started_at | TIMESTAMPTZ? | When the driver started to use it |
| ended_at | TIMESTAMPTZ? | When the driver stopped using it, withdrew it or it was rejected. The row stays as history |

- A driver has at most one vehicle in use. A company's assignment starts at once.
- A direct driver can have one more vehicle waiting: not sent yet, in review, or approved and not used yet. With no vehicle in use, the approved one starts by itself. Otherwise the driver switches to it, and the earlier row ends in the same transaction.
- A direct driver's vehicle that is no longer used, or is withdrawn, is deleted (`is_deleted`) and its plate is free.

---

## Vehicle categories

Managed by Superadmin in the **Vehicle categories** tab (Master 5.2).

### `vehicle_categories`

| Column | Type | Notes |
|---|---|---|
| name | TEXT | Unique display name. Use the generated UUID for references |
| description | TEXT? | |
| plate_service | TEXT | PUBLIC, PRIVATE. Activating a PRIVATE category needs a typed confirmation |
| requires_affiliation | BOOLEAN | Required. Independent of direct or fleet ownership |
| routing_mode | TEXT | CAR by default or MOTORBIKE. Route by mode before pricing |
| licence_categories | TEXT[] | Accepted licence categories (A1, A2, B1, B2, B3, C1, C2, C3) |
| allow_cash_payment | BOOLEAN NOT NULL DEFAULT FALSE | Applies to all types in this category. The seeded Taxi category starts TRUE. A change never touches existing bookings |
| seats_min, seats_max | SMALLINT | Passenger seats |

`is_active = false`: block new registrations, bookings, duty and offers under Master §5.2. Cancel unassigned searches, close open offers and preserve assigned rides. Retain mappings, fares and history. Reactivation never restores closed work or automatically starts duty. A new category starts inactive, so its documents can be added first.

The documents a category asks for are in [`document_requirements`](#document_requirements).

---

## Vehicle types

Managed by Superadmin in the **Vehicle types** tab (Master 5.3).

### `vehicle_types`
What riders choose from. Shown in a city only when it has an active `city_fares` row there.

| Column | Type | Notes |
|---|---|---|
| vehicle_category_id | UUID | → vehicle_categories. Fixed after creation |
| name | TEXT | Unique within the category. Use the generated UUID for references |
| description | TEXT | |
| icon | TEXT | |
| capacity | SMALLINT | Shown to the rider |
| min_seats | SMALLINT? | |
| ev_only | BOOLEAN | Default false. When true require vehicles.is_ev |

---

## Vehicles

### `vehicles` (R)

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID? | → drivers (registered by a direct driver) |
| organization_id | UUID? | → organizations (fleet vehicle). Exactly one of the two |
| vehicle_category_id | UUID | → vehicle_categories. A direct driver's vehicle takes the driver's category |
| city_id | UUID | → cities. Gets offers only here. A direct driver's vehicle takes the driver's city |
| plate | TEXT | Upper case, no spaces. Unique among the vehicles sent for review or approved: one never sent, rejected or deleted doesn't hold its plate |
| brand | TEXT | Shown to the rider with the plate |
| line | TEXT | As on the registration |
| is_ev | BOOLEAN | Required. True only for a fully electric vehicle. Hybrids are false |
| first_registered_on | DATE | First registration on the vehicle form. Superadmin reviews RTM applicability when configured |
| seats | SMALLINT | Passenger seats, within the category's range |
| is_owned_by_driver | BOOLEAN? | DIRECT only. false: the vehicle belongs to someone else, and the owner columns and an OWNER_PERMISSION document are required |
| owner_name | TEXT? | Person or company on the registration |
| owner_id_type | TEXT? | CC, CE, PPT, NIT |
| owner_id_number | TEXT? | (E) |
| affiliated_company_name, affiliated_company_nit, operating_card_number | TEXT? | Required on submission only when the category requires affiliation. Otherwise all three are null. Covered by the vehicle decision |
| on_duty_driver_id | UUID? | → drivers. The one driver On Duty with this vehicle now. Set and cleared under a lock on this row, together with `drivers.is_on_duty`, so two drivers can never be On Duty with the same vehicle |

Whoever registered the vehicle manages it. The API's `vehicle_type_ids` are its active `vehicle_type_mappings`.

---

## Documents

### `document_requirements`
Each requirement belongs to one Vehicle Category and one checklist (Master §5.6). Copy initial driver defaults into new categories. Superadmin can change every row independently. A checklist may be empty.

| Column | Type | Notes |
|---|---|---|
| applies_to | TEXT | DRIVER, VEHICLE |
| vehicle_category_id | UUID | Required FK → vehicle_categories. Fixed after creation |
| code | TEXT? | Internal SELFIE marker on the default photo row only. Survives renames. It has no effect on approval, removal or required status |
| name | TEXT | Unique within category and checklist. Restore an inactive row to reuse its name |
| description | TEXT? | Help text for the uploader |
| is_required | BOOLEAN | false = optional |
| required_since | TIMESTAMPTZ? | Set when it becomes required: added, changed from optional, or switched on again |
| needs_expiry_date | BOOLEAN | The uploader types the expiry date. Turned on later, it applies to new uploads |

Only active requirements for the matching category and checklist apply. Missing required items block new submissions immediately and existing approvals after 30 days from required_since. Optional items never block. Only tracked expiry dates can trigger alerts or expiry blocks. Remove sets is_active=false without deleting the row, files, dates or decisions. Audit changes with previous and new settings. Use first registration for manual RTM applicability review where configured. Recheck current scope before sending queued alerts or blocking duty.

### `documents`
Evidence owned by a driver, vehicle or organization. Driver and vehicle files have no individual review state. A revision references its complete set of file rows by UUID.

| Column | Type | Notes |
|---|---|---|
| organization_id, driver_id, vehicle_id | UUID? | Exactly one is set |
| type | TEXT? | Fixed document types, asked only in certain cases (see enums) |
| document_requirement_id | UUID? | → document_requirements. Exactly one of `type` and this |
| file_keys | TEXT[] | 1–4 files (PDF, JPG, PNG, max 10 MB each) |
| expiry_date | DATE? | Required when the document needs one. Typed by the uploader; Superadmin can correct it. Ignore historical dates when disabled. Only active required items can block duty |
| uploaded_by | TEXT | DRIVER (direct drivers only), ORG_ADMIN, SUPERADMIN |
| uploaded_by_admin_id | UUID? | → admins (ORG_ADMIN, SUPERADMIN) |
| status, review_note, reviewed_at, reviewed_by | TEXT?, TEXT?, TIMESTAMPTZ?, UUID? | Organization documents only. All null for driver and vehicle files |

**Whole application reviews**

Keep status, review_note, reviewed_at and reviewed_by on the driver and vehicle separately. Each has an approved_revision_id UUID?, approved_document_ids UUID[] and pending_revision JSONB? containing a UUID, draft or pending state, full proposed values and document IDs. Use the same encryption rules as the parent, including for staged sensitive data. On first submission use the parent status. For changes retain APPROVED on the parent until the change takes effect.

Lock the parent and check the submitted revision ID. Approve the entire revision atomically or reject with one note. Retain the previous approved data on rejection. Expose the latest decision and note even after rejecting a change to an approved record. Keep the decision, revision ID and evidence references in review history without logging raw personal values. A correction gets a fresh UUID. Driver and vehicle decisions never cascade to each other.

Assess required files and expiry against the approved snapshot only for duty. Keep replaced files for history. New uploads never alter an approved snapshot in place. Organization-only document renewals retain their existing review columns and workflow. Payout certificates follow the payout account decision.

Only the active SELFIE file in the approved driver revision may supply the rider photo. Otherwise return null and display an avatar. OWNER_PERMISSION belongs to a vehicle: the owner's signed permission for this driver to use it with Inredi.

---

## Cities

Managed by Superadmin in the **Cities** tab (Master 5.4).

### `cities`

| Column | Type | Notes |
|---|---|---|
| name, department | TEXT | From the OpenStreetMap search. Unique together |
| service_area | GEOGRAPHY(MultiPolygon) | Our own copy, from the search or an uploaded GeoJSON file. GiST index. Pickup must be inside it |
| map_ref | TEXT? | OpenStreetMap id, e.g. `R1343264`. **Update area** uses it. NULL when a file was uploaded |
| area_updated_at | TIMESTAMPTZ | When the area was last saved |
| test_addresses | JSONB | `[{address, place_id, expected, passes}]`, at least 3 to go active. `place_id` is Google's; the point is asked from Google at each check and not saved. `expected`: ALLOWED or REFUSED as a drop-off. `passes` is the last result |

A new city starts with `is_active = false`. It can become active only with an area, test addresses that all pass, and an active fare. A new area is saved only if the test addresses still pass.

### `city_places`
Other cities and airports where this city's rides can also end, and airports inside the city that have a surcharge or a fixed price. Prices are in `city_fares`.

| Column | Type | Notes |
|---|---|---|
| city_id | UUID | → cities |
| type | TEXT | CITY, AIRPORT |
| name | TEXT | Aeropuerto José María Córdova. An airport's name is shown in the fare breakdown |
| area | GEOGRAPHY(MultiPolygon) | From the search or a file. GiST index. Usually outside `service_area`; an airport inside the city can be here for its surcharge or fixed price |
| map_ref | TEXT? | As in `cities`. Unique per city |
| area_updated_at | TIMESTAMPTZ | |

`is_active = true`: a drop-off is allowed there; a pickup never. The airport surcharge applies when the pickup or drop-off is inside the area of an active AIRPORT; a fixed price when the drop-off is in an active place listed in the fare's `fixed_fares`.

**Checking a point.** ST_Covers alone decides eligibility. The 200 m ST_DWithin search can suggest another pin only. The place must be On. If several fixed-price areas match, the smallest one counts.

---

## Fares

Managed by Superadmin in the **Fares** tab (Master 5.5). This is where a vehicle type gets its price in a city.

### `city_fares`
One row per fare version. Saving an edit inserts a new row and makes it the active one.

| Column | Type | Notes |
|---|---|---|
| city_id | UUID | → cities |
| vehicle_type_id | UUID | → vehicle_types |
| version_no | INT | 1, 2, 3… per city and vehicle type |
| tariff_label | TEXT | e.g. `MED-TAXI-2026` |
| source | TEXT | Where the prices come from: name, link and date. Required |
| finalization_method | TEXT | CALCULATED. A destination with a fixed price changes it to FIXED at the quote |
| waiting_policy | TEXT? | Required for CITY_STEPS. TRAFFIC_PROXY or EXCLUDE |
| pricing_model | TEXT | CITY_STEPS, DISTANCE_TIME |
| starting_minor | BIGINT? | CITY_STEPS |
| distance_step_m | INT? | CITY_STEPS |
| distance_price_minor | BIGINT? | CITY_STEPS |
| waiting_step_s | INT? | CITY_STEPS. Use whole traffic-delay steps only with TRAFFIC_PROXY. EXCLUDE uses zero |
| waiting_price_minor | BIGINT? | CITY_STEPS. Price of each step |
| base_minor, per_km_minor, per_min_minor | BIGINT? | DISTANCE_TIME |
| minimum_minor | BIGINT | |
| rounding_minor | BIGINT | Default 10000 (COP 100) |
| airport_surcharge_minor | BIGINT? | Pickup or drop-off inside an active AIRPORT of the city's `city_places` |
| night_surcharge_minor | BIGINT? | Quoted between `night_from` and `night_to` (Colombia time) |
| night_from, night_to | TIME? | e.g. 19:00–06:00; may cross midnight |
| sunday_surcharge_minor | BIGINT? | Quoted on a Sunday (Colombia time) |
| holidays_as_sunday | BOOLEAN | Default false. True: `sunday_surcharge_minor` is also charged on public holidays. Needs that amount |
| toll_mode | TEXT | NOT NULL DEFAULT 'NONE'. Superadmin sets NONE, INCLUDED or ACTUAL per city and vehicle type on each fare version. Copy ACTUAL as NONE in another city |
| fixed_fares | JSONB | Default `[]`. Fixed prices to places: `[{city_place_id, price_minor, tolls_included}]`. Each place belongs to this city and appears once. True forces INCLUDED, false inherits the fare mode. Snapshot the resolved mode on the booking. Validate place and direction before activation |
| created_by | UUID? | → admins (NULL for the seed) |

A fixed price replaces the whole calculation, surcharges included. NULL surcharge = not charged. Night and Sunday (or holiday) don't add up: the higher applies. Never updated except `is_active`. One active row per (city, vehicle type). Deleting a fare marks all its versions deleted; booked rides keep the version they used.

---

## Bookings

### `bookings`
One row from booking to trip end, with the trip, tolls, cash result and commission.

| Column | Type | Notes |
|---|---|---|
| customer_id | UUID | → customers (booker and payer) |
| rider | TEXT | SELF, FAMILY_MEMBER |
| customer_family_member_id | UUID? | → customer_family_members (FAMILY_MEMBER) |
| passenger_type | TEXT | ADULT, TEEN, OLDER_ADULT (SELF = ADULT) |
| passenger_name, passenger_phone | TEXT? | Copied from the family member at booking |
| city_id | UUID | → cities |
| vehicle_type_id | UUID | → vehicle_types |
| city_fare_id | UUID | → city_fares (the version used) |
| pricing_model, tariff_label | TEXT | Copied from the fare |
| pickup_point, dropoff_point | GEOGRAPHY(Point) | |
| pickup_address, dropoff_address | TEXT | |
| planned_distance_m, planned_duration_s, static_duration_s | INT | From Google Routes (static = without traffic) |
| route_has_tolls | BOOLEAN? | Advisory only. Null if unknown. Never determines payment |
| fare_breakdown | JSONB | Signed quote inputs, estimated_wait_s, waiting_policy, tariff label, fare_minor, surcharges, fixed destination if applicable and total_minor |
| quoted_fare_minor | BIGINT | Immutable quoted base including embedded tolls. Five-minute token before acceptance |
| commission_percent | NUMERIC(5,2) | Copied from config at booking (15) |
| final_fare_minor | BIGINT? | Fare component excluding separate tolls. Embedded fixed price stays whole. Apply capped early-end preview if needed, zero for safety or no-show |
| tolls_total_minor | BIGINT | NOT NULL DEFAULT 0. Freeze eligible receipts once on normal ACTUAL completion only |
| finalization_method | TEXT | FIXED or CALCULATED |
| toll_mode | TEXT | NOT NULL DEFAULT 'NONE'. INCLUDED, NONE or ACTUAL. Immutable after booking |
| toll_accepted_at | TIMESTAMPTZ? | Server time of explicit booker acceptance for ACTUAL only |
| toll_snapshot | JSONB | Immutable quote evidence with tolls_included, notice version and text, advisory, fare version and accepted method. No count or booth coordinates |
| settled_toll_ids | UUID[] | NOT NULL DEFAULT empty array. Freeze unique chargeable receipt IDs with final amount. Empty for zero extras |
| settlement_status | TEXT | PENDING, CLEARED, REVIEW. Only unresolved early-stop pricing needs REVIEW. Receipts and GPS do not gate payment |
| filters, coverage_snapshot, compensation_snapshot | JSONB | At booking persist filters, category and type UUIDs, coverage and the selected routing mode with its route metrics. At assignment freeze optional operator and agreed shares in basis points |
| guarantee_status | TEXT | NONE, REVIEW, ELIGIBLE, CREDITED, DENIED. Keep reason on ticket |
| total_minor | BIGINT? | Null until settlement or review clears. Final base plus eligible actual tolls. Only ACTUAL completion may exceed the quoted base |
| payment_method | TEXT | CASH, CARD, NEQUI |
| customer_payment_source_id | UUID? | → customer_payment_sources (CARD, NEQUI) |
| status | TEXT | See [booking statuses](#enum-values) |
| search_attempt_no | SMALLINT | 1, 2 … Goes up with every new search: **Search again**, or a driver release while the category remains active |
| search_wave | SMALLINT? | 1, 2, 3: a position in the config's list of waves. A timer of another attempt or wave does nothing |
| search_started_at | TIMESTAMPTZ? | |
| retry_until | TIMESTAMPTZ? | 30 s to tap **Search again**. After that the booking closes as NO_DRIVER by itself |
| excluded_driver_ids | UUID[] | Drivers who released this booking |
| driver_id | UUID? | → drivers |
| vehicle_id | UUID? | → vehicles |
| organization_id | UUID? | → organizations. Payee for fleet drivers, frozen at assignment |
| pin | CHAR(4)? | Shown to the booker, who shares it with the family member; checked by the server. Stays the same if the driver changes |
| pin_attempts | SMALLINT | 5 wrong → locked 1 minute |
| pin_locked_until | TIMESTAMPTZ? | |
| tracking_token | TEXT? | Unique. Live-map link the booker can share, for every booking. Set when the first driver is assigned and kept if the driver changes; valid until 1 h after `ended_at`. A cancelled ride shows only that it was cancelled |
| assigned_at, arrived_at, started_at, ended_at | TIMESTAMPTZ? | |
| actual_distance_m | INT | Added up from GPS updates during the trip |
| last_location | GEOGRAPHY(Point)? | |
| last_location_at | TIMESTAMPTZ? | Stuck-trip check |
| early_end_reason | TEXT? | RIDER_REQUEST, SAFETY |
| checkin_prompted_at | TIMESTAMPTZ? | "Did your trip end?" sent |
| closed_by_admin_id | UUID? | → admins (stuck trip closed) |
| cancelled_by | TEXT? | CUSTOMER, DRIVER, SYSTEM |
| cancel_reason | TEXT? | See [reasons](#enum-values) |
| cancel_note | TEXT? | Required for OTHER |
| cash_status | TEXT? | PENDING (closed, awaiting cash report), FULL, SHORT, REFUSED, DISPUTED |
| cash_collected_minor | BIGINT? | NULL until reported. Apply the API #57 validation rules against frozen total_minor |
| commission_minor | BIGINT? | `commission_percent` of the final fare (not tolls), IVA included |
| commission_iva_minor | BIGINT? | IVA part of the commission |

### `booking_events` (T)
The full history of a ride, one row per change, in order. Append-only.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| type | TEXT | See [booking events](#enum-values) |
| from_status, to_status | TEXT? | When the status changed |
| actor_type | TEXT | CUSTOMER, DRIVER, SUPERADMIN, SYSTEM |
| actor_id | UUID? | |
| driver_id, vehicle_id | UUID? | → drivers, vehicles at that moment: every driver a ride had, not only the last |
| reason | TEXT? | |
| details | JSONB | e.g. the attempt and wave, or the cash result |

### `booking_location_points` (T)
Record a point every 15 seconds while IN_PROGRESS for safety and dispute history. Superadmin access only. No running fare calculation.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| driver_id | UUID | → drivers |
| location | GEOGRAPHY(Point) | |
| accuracy_m, speed | REAL? | |
| recorded_at | TIMESTAMPTZ | The phone's time. Unique per booking. Points kept by the phone while it had no signal arrive later and still count |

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
| close_reason | TEXT? | TAKEN, CANCELLED, INELIGIBLE, DRIVER_BUSY, CATEGORY_INACTIVE |

A driver has at most 3 OPEN offers. **Accepting:** in one transaction the booking and then the driver are locked, everything is checked again (offer open and in time, booking still searching in the same attempt, driver free and without blockers), and only then the ride is given. Of ten drivers tapping at once, one wins.

### `booking_messages`
Trip chat between booker and driver, from assignment to trip end.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| driver_id | UUID | → drivers. The driver of this conversation: after a driver change, the new driver and the rider start an empty chat. Superadmin sees all |
| sender_type | TEXT | CUSTOMER, DRIVER |
| body | TEXT | Max 500 characters |
| sent_at | TIMESTAMPTZ | |
| read_at | TIMESTAMPTZ? | |

### `booking_ratings`

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| customer_id | UUID | → customers |
| driver_id | UUID | → drivers |
| type | TEXT | CUSTOMER_TO_DRIVER, DRIVER_TO_CUSTOMER |
| stars | SMALLINT | 1–5 |
| feedback_tags | TEXT[] | NOT NULL DEFAULT '{}'. Distinct string codes from API #36. Empty for DRIVER_TO_CUSTOMER. |
| comment | TEXT? | Plain string independent of tags. Trim, store blank as NULL, max 300 characters. |

The booker submits one overall ride score (CUSTOMER_TO_DRIVER). Resolve the final driver and vehicle from the booking. Only stars affect averages. Saving a rating updates `rating_avg` and `rating_count` on the rated person. A driver's rating of a ride with a family member stays on that ride: the booker wasn't in the car.

### `booking_tolls`
One row per receipt. Lock the parent booking before insert, dispute and close. On ACTUAL completion verify the booked mode and saved consent, select this booking’s ELIGIBLE items once, freeze their IDs and sum and set them to SETTLED in the same transaction. No upload creates a charge. Mark unused eligible evidence RECORDED or EXCEPTION. After settlement keep the frozen set immutable and link any dispute through a ticket.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings. IN_PROGRESS, COMPLETED or ENDED_EARLY on submission |
| driver_id | UUID | → drivers. Must be the driver who performed the trip |
| status | TEXT | ELIGIBLE before cutoff, SETTLED in the frozen total, RECORDED for included or unused proof, EXCEPTION for review |
| ticket_id | UUID? | Required for EXCEPTION. SETTLED can link a later dispute without changing the total |
| amount_minor | BIGINT | NOT NULL. Actual positive amount in centavos |
| receipt_checksum | TEXT | Mandatory server checksum of the clean image. Flag suspected reuse across bookings |
| receipt_file_key | TEXT | Photo of the receipt. Unique: the same receipt can't be added twice |
| location | GEOGRAPHY(Point)? | Where it was added |
| added_at | TIMESTAMPTZ | Server time of submission |

---

## Safety and support

### `sos_alerts`

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings |
| raised_by | TEXT | CUSTOMER, DRIVER |
| customer_id | UUID? | → customers |
| driver_id | UUID? | → drivers |
| location | GEOGRAPHY(Point)? | Last known point when raised. A customer's alert goes to Superadmin and their emergency contacts; a driver's, to Superadmin |
| status | TEXT | OPEN, ACKNOWLEDGED, RESOLVED |
| acknowledged_by | UUID? | → admins |
| acknowledged_at, resolved_at | TIMESTAMPTZ? | |
| resolution_note | TEXT? | |

### `support_tickets`

| Column | Type | Notes |
|---|---|---|
| raised_by | TEXT | CUSTOMER, DRIVER, ORG_ADMIN, SUPERADMIN, SYSTEM |
| customer_id, driver_id, admin_id, organization_id | UUID? | Who raised it |
| booking_id | UUID? | → bookings. Required for TOLL_REVIEW |
| category | TEXT | LOST_ITEM, CASH_SHORTFALL, SAFETY_REVIEW, TOLL_REVIEW, TRIP_REPORT, PAYMENT, ACCOUNT, FARE_REVIEW, REFUND, FINAL_SETTLEMENT, OTHER |
| commission_action, resolution_ref | TEXT?, TEXT? | CHARGE_FULL, CHARGE_PARTIAL, WAIVE, KEEP_UNDER_REVIEW and proof reference |
| verified_fare_minor | BIGINT? | Amount used to calculate cash dues |
| assigned_admin_id, review_due_at | UUID?, TIMESTAMPTZ? | FK admins and next deadline |
| response_history | JSONB | The chat: each message with its sender, time, text and images. Added under a row lock, so none is lost |
| last_message_at, last_message_by | TIMESTAMPTZ?, TEXT? | USER or SUPERADMIN. Shows which open tickets wait for an answer |
| image_keys | TEXT[] | Up to five clean TICKET_IMAGE keys per ticket, and up to five per response_history entry. Validate ownership and binding |
| disputed_kind, disputed_id | TEXT?, UUID? | Set both for a dispute. Validate the target toll receipt (BOOKING_TOLL), attempt, cash receipt, dues payment, adjustment or individual payout. Index the pair and status. A case alone cannot post money |
| description | TEXT | Max 1,000 characters |
| status | TEXT | OPEN, IN_REVIEW, RESOLVED. RESOLVED is closed for good: no more messages, never opened again |
| resolution_note | TEXT? | |
| resolved_by | UUID? | → admins |
| resolved_at | TIMESTAMPTZ? | |

---

## Notifications

### `notifications`
Mobile inbox only. Each item can trigger FCM push. Both web admin roles use SEND_EMAIL outbox events for account and operational messages, including fleet review results to the organization admin. Onurix SEND_SMS covers only phone OTPs and customer SOS contacts. Track each delivery in the outbox, separate from inbox rows. SOS also uses sos_alerts and the live Superadmin view. Family members get nothing from Inredi: the booker shares the ride with them from the app.

| Column | Type | Notes |
|---|---|---|
| recipient_type | TEXT | CUSTOMER or DRIVER |
| customer_id, driver_id | UUID? | Exactly one is set and matches recipient_type |
| type | TEXT | See [notification types](#enum-values) |
| title | TEXT | |
| body | TEXT | |
| data | JSONB | Links for the app, e.g. `{"booking_id": "…"}` |
| push_sent_at | TIMESTAMPTZ? | |
| read_at | TIMESTAMPTZ? | |

---

## Payments

### `booking_payments`
One per card or Nequi booking, created at drop-off when there is something to charge. Cash rides have no row; their result is on `bookings`.

| Column | Type | Notes |
|---|---|---|
| booking_id | UUID | → bookings. Unique |
| customer_id | UUID | → customers (payer) |
| amount_minor | BIGINT | Cleared booking total_minor. Do not add tolls again |
| paid_minor | BIGINT | Default 0 |
| status | TEXT | See [payment statuses](#enum-values) |
| paid_at | TIMESTAMPTZ? | |
| reminders_sent | SMALLINT | Default 0. Reminders already sent while UNPAID (1, 3 and 6 days after the trip) |
| guaranteed_at | TIMESTAMPTZ? | Driver's earnings created while UNPAID (7 days after the trip) |

### `booking_payment_attempts`
Every try to collect a fare: the first charge, or a retry using a card or Nequi account. Never overwritten, so a dispute can be checked from start to end.

| Column | Type | Notes |
|---|---|---|
| booking_payment_id | UUID | → booking_payments |
| attempt_no | SMALLINT | 1, 2 … Unique per payment |
| method | TEXT | CARD, NEQUI |
| customer_payment_source_id | UUID | → customer_payment_sources (CARD, NEQUI) |
| amount_minor | BIGINT | |
| status | TEXT | See [attempt statuses](#enum-values) |
| reference | TEXT | Unique. Ours: `{booking_payment_id}-{attempt_no}`. Sent to Wompi, and used to ask about it |
| wompi_transaction_id | TEXT? | Wompi's own id. Needed later for refunds |
| failure_reason | TEXT? | What Wompi answered |
| wompi_fee_minor | BIGINT? | Paid by Inredi |
| last_response | JSONB? | Wompi's last answer about it |
| sent_at, finished_at | TIMESTAMPTZ? | |

An old fare paid with the next booking is one more attempt here, never part of the new ride's payment. One attempt can be open (CREATED or SENT) at a time. SENT is saved **before** Wompi is called: after a crash or a timeout the attempt is only looked up, never charged blindly. If money still arrives twice for one fare, a PAYMENT ticket opens by itself so Superadmin can return it.

Manual refunds use financial_adjustments. Automated refunds are deferred.

---

## Payouts

### `payout_accounts` (R)
Where a direct driver or a company is paid. A change adds a new row, so every past payout still shows the account it used. `status`: PENDING, ON_HOLD, APPROVED, REJECTED.

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID? | → drivers (DIRECT only) |
| organization_id | UUID? | → organizations. Exactly one of the two |
| method | TEXT | BANK, NEQUI (organizations: BANK only) |
| bank_code, bank_name | TEXT | The bank's id in Wompi's list, and its name from that list. NEQUI uses Nequi's id there |
| account_type | TEXT? | SAVINGS, CHECKING (BANK) |
| account_number | TEXT | (E) For NEQUI, the Nequi phone |
| account_last4 | TEXT | Shown in lists |
| holder_name, holder_id_type | TEXT | Copied from the driver or company: it is always their own account |
| holder_id_number | TEXT | (E) |
| certificate_document_id | UUID? | → documents (BANK_CERTIFICATE). Required to approve it |
| activated_at, replaced_at | TIMESTAMPTZ? | Effective interval, independent of approval |
| reverified_at | TIMESTAMPTZ? | Required on the prior account after rejection |

Lock the payee for changes and payout submission. Notify on change. Hold transfers while a candidate awaits review or activation, or the prior account needs revalidation. Close the previous interval and open the next in one transaction after approval and 48 h from creation.

### `earnings`
Money Inredi owes a direct driver or an organization.

| Column | Type | Notes |
|---|---|---|
| driver_id | UUID? | → drivers (DIRECT) |
| organization_id | UUID? | → organizations. Exactly one of the two |
| booking_id | UUID? | → bookings |
| type | TEXT | CARD_FARE (digital fare less commission), TOLL (one aggregate earning for separately itemized digital tolls only, 100%). No separate earning for embedded or cash tolls |
| amount_minor | BIGINT | |
| is_guaranteed | BOOLEAN | Created by the 7-day unpaid guarantee |
| available_at | TIMESTAMPTZ | Payment + 48 h; guarantee: at once |
| status | TEXT | UNPAID or PAID. Unreserved UNPAID earnings become AVAILABLE at available_at. Never abandon a small balance |
| payout_id | UUID? | → payouts. Set when a payout is created with it, so it can't be paid twice; cleared if that payout fails |

### `commission_dues`
Commission owed to Inredi on cash rides.

| Column | Type | Notes |
|---|---|---|
| driver_id, organization_id | UUID? | Exactly one |
| booking_id | UUID | → bookings. Unique |
| amount_minor | BIGINT | The booking's `commission_minor` (15 % of the cash fare, not tolls) |
| settled_minor | BIGINT | Default 0. The sum of its SETTLED rows below |
| status | TEXT | OPEN, PAID (all of it settled), WAIVED |
| first_notified_at | TIMESTAMPTZ? | First notice for an uncovered due. Immutable once set |
| due_at | TIMESTAMPTZ? | First notice plus seven days. Retries and reminders preserve this deadline |

### `commission_due_settlements`
Allocate oldest dues first, in whole or in part, to a payout offset or an in-app payment.

| Column | Type | Notes |
|---|---|---|
| commission_due_id | UUID | → commission_dues |
| amount_minor | BIGINT | All of the due or part of it |
| payout_id | UUID? | → payouts |
| commission_due_payment_id | UUID? | → commission_due_payments. Exactly one of the two |
| status | TEXT | RESERVED while unresolved, SETTLED when confirmed, RELEASED on definitive failure |

Lock the payee then dues in stable order. RESERVED plus SETTLED cannot exceed the original due. Allocate offsets oldest first and reserve only the uncovered remainder for collection. Each part belongs to one operation. Settle once, update settled_minor and mark fully covered dues PAID atomically.

### `commission_due_payments`
One attempt by a direct driver or organization admin. Keep failed attempts. Use the existing secure payment processing path. Store no raw card details, phone or reusable credentials here.

| Column | Type | Notes |
|---|---|---|
| driver_id, organization_id | UUID? | Exactly one |
| amount_minor | BIGINT | |
| method | TEXT | CARD or NEQUI |
| reference, idempotency_key | TEXT | Unique merchant reference and unique request key per payee |
| input_secret_ref | TEXT? | Expiring protected input reference for unsent attempts. Clear after use or expiry. Never persist raw credentials |
| wompi_transaction_id, failure_reason | TEXT? | Unique provider transaction when known and sanitized failure detail |
| status | TEXT | CREATED, SENT, UNKNOWN, PAID, FAILED. An uncertain attempt retains its allocation |
| paid_at | TIMESTAMPTZ? | |
| sent_at, finished_at | TIMESTAMPTZ? | Stamp before submission and on definitive result respectively. UNKNOWN stays reserved |

### `payouts`
One transfer to a direct driver (weekly, bank or Nequi) or an organization (monthly, bank only). The row is created by the payout run, just before the money is sent. The next payouts, not created yet, are calculated live from `earnings` and `commission_dues` ([statuses](#payout-statuses)).

| Column | Type | Notes |
|---|---|---|
| payout_no | BIGINT | Unique, from a sequence. Shown as PO-311 |
| driver_id, organization_id | UUID? | Exactly one |
| cycle | TEXT | WEEKLY, MONTHLY |
| period_start, period_end | DATE | Reporting cycle only. Include every prior unpaid, unreserved earning with available_at at or before cutoff |
| fares_minor | BIGINT | Card and Nequi fares: the sum of its CARD_FARE earnings |
| tolls_minor | BIGINT | The sum of its TOLL earnings |
| dues_minor | BIGINT | Dues netted, whole or in part |
| amount_minor | BIGINT | Net amount. Zero for full offset, ordinary positive minimum COP 20,000. Exempt verified final settlement |
| is_final | BOOLEAN | Default false. True for deletion settlement only |
| provider_batch_id, provider_transaction_id | TEXT? | Track individual result separately from batch |
| payout_account_id | UUID? | → payout_accounts. The account used. NULL when nothing is sent |
| method | TEXT? | BANK, NEQUI (organizations: BANK only) |
| destination | TEXT? | Masked account, e.g. "Nequi •••• 4321" |
| wompi_fee_minor | BIGINT? | Paid by Inredi |
| wompi_ref | TEXT? | Wompi's own id of the transfer |
| status | TEXT | PENDING, SUBMITTED, PAID, FAILED, WAITING_FUNDS |
| failure_reason | TEXT? | FAILED: what Wompi answered |
| retry_of_payout_id | UUID? | → payouts. The failed payout that this one replaces |
| scheduled_at | TIMESTAMPTZ | The run it belongs to |
| submitted_at, paid_at, failed_at | TIMESTAMPTZ? | |

A transfer above Wompi's limit is split into several rows for the same period, each with its own earnings.

**Settlement examples (COP).** With 50,000 available and 60,000 due, close a zero transfer internally with 50,000 offset and leave 10,000 payable in-app. With no earnings, create no payout. For a positive net below 20,000, leave both sides unposted and recompute the net next cycle. Exclude the covered portion from Pay dues and duty blocks. Never create a second earning for the carry. Verified final settlement bypasses the minimum.

#### Payout statuses

| Shown as | Saved as | Meaning | What happens next |
|---|---|---|---|
| SCHEDULED | Not saved, calculated | In the next run | Sent on the payout day |
| WAITING_ACCOUNT | Calculated | Missing or changing account, verification or 48 h pending | Recheck before any unsent transfer |
| CARRIED_FORWARD | Not saved, calculated | Under COP 20,000 | Added to the next run |
| WAITING_FUNDS | WAITING_FUNDS | Not enough money in Wompi | Tried again every day at 09:00, or at once with **Retry** |
| SENDING | PENDING, SUBMITTED | Sent, or about to be; Wompi has not answered yet | The webhook or `reconcile_wompi` gives the result |
| PAID | PAID | Wompi confirmed it | Earnings become PAID |
| FAILED | FAILED | Wompi refused it | Its earnings and dues are released, so they join the next run, or go at once with **Retry** (a new payout row). The failed row keeps its amounts |

---

## Logs

Append-only. Superadmin reads all four in the Logs tab. A company admin reads only their own company's: `organization_admin_logs` and `driver_logs` with that `organization_id`.

| Table | Who acted | Typical actions |
|---|---|---|
| `superadmin_logs` | `admin_id` → admins (SUPERADMIN) | SEED_APPLIED, REVIEW_DECISION, VEHICLE_TYPES_CHANGED, CATEGORY_CREATED, CATEGORY_CHANGED, DOCUMENT_REQUIREMENT_ADDED, DOCUMENT_REQUIREMENT_CHANGED, VEHICLE_TYPE_CREATED, VEHICLE_TYPE_CHANGED, CITY_CREATED, CITY_CHANGED, CITY_PLACE_ADDED, CITY_PLACE_CHANGED, FARE_VERSION_CREATED, FARE_SWITCHED, ORGANIZATION_CREATED, ORGANIZATION_CHANGED, TEMPORARY_PASSWORD_SENT, CONTACT_INQUIRY_CHANGED, DOCUMENT_UPLOADED, EXPIRY_DATE_CORRECTED, ACCOUNT_DISABLED, RECORD_DELETED, TRIP_CLOSED, PAYOUT_RETRIED, SOS_ACKNOWLEDGED, PASSWORD_CHANGED, DOCUMENTS_VIEWED, SESSIONS_ENDED, SIGNED_IN |
| `organization_admin_logs` | `admin_id` → admins (ORG_ADMIN), `organization_id` | SIGNED_IN, TERMS_ACCEPTED, PASSWORD_CHANGED, DRIVER_ADDED, DRIVER_CHANGED, DRIVER_REMOVED, DOCUMENT_UPLOADED, VEHICLE_REGISTERED, VEHICLE_MAPPED, VEHICLE_UNMAPPED, VEHICLE_DISABLED, VEHICLE_REMOVED, BANK_CHANGED, DOCUMENTS_VIEWED |
| `customer_logs` | `customer_id` → customers | SIGNED_IN, PROFILE_CHANGED, FAMILY_MEMBER_ADDED, PAYMENT_SOURCE_ADDED, PAYMENT_SOURCE_REMOVED, BOOKING_CREATED, BOOKING_CANCELLED, ACCOUNT_DELETED |
| `driver_logs` | `driver_id` → drivers, `organization_id?` (the driver's company at that moment) | SIGNED_IN, TERMS_ACCEPTED, APPLICATION_SUBMITTED, VEHICLE_REQUESTED, VEHICLE_CHANGED, DOCUMENT_UPLOADED, ON_DUTY, OFF_DUTY, OFFER_ACCEPTED, RIDE_RELEASED, TOLL_RECEIPT_SAVED, TRIP_ENDED, BANK_CHANGED, ACCOUNT_DELETED |

Columns in each: the actor column, `action TEXT`, `entity_type TEXT?`, `entity_id UUID?`, `reason TEXT?`, `details JSONB`, `ip TEXT?`, `created_at`. `details` holds IDs and field names, never the personal data itself. DOCUMENTS_VIEWED is written each time the portal gives view links to someone's files, with the document IDs.

---

## Enum values

| Name | Values |
|---|---|
| Review status | DRAFT, PENDING, APPROVED, REJECTED |
| Organization document status only | PENDING, APPROVED, REJECTED |
| ID type | CC, CE, PPT (vehicle owners also NIT) |
| Fixed document types | BANK_CERTIFICATE (payout account), RUT, CHAMBER_CERTIFICATE, REPRESENTATIVE_ID, TRANSPORT_AUTHORIZATION, LIABILITY_INSURANCE (companies), OWNER_PERMISSION (a vehicle that belongs to someone else). Every other driver and vehicle document is a row of `document_requirements` |
| Contact request type | GENERAL, ORGANIZATION |
| Contact request status | NEW, CONTACTED, CLOSED |
| Passenger type | ADULT, TEEN, OLDER_ADULT |
| City place type | CITY, AIRPORT |
| Booking status | SEARCHING, RETRY_AVAILABLE, NO_DRIVER, ASSIGNED, ARRIVED, IN_PROGRESS, COMPLETED, ENDED_EARLY, NO_SHOW, CANCELLED |
| Live booking statuses | SEARCHING, RETRY_AVAILABLE, ASSIGNED, ARRIVED, IN_PROGRESS |
| Booking events | CREATED, SEARCH_STARTED, WAVE_STARTED, SEARCH_ENDED, DRIVER_ASSIGNED, DRIVER_RELEASED, ARRIVED, STARTED, TOLL_RECEIPT_SAVED, CHECKIN_SENT, SOS_RAISED, ENDED, CASH_RECORDED, CLOSED_BY_SUPERADMIN, CANCELLED |
| Customer cancel reasons | CHANGED_PLANS, WAIT_TOO_LONG, DRIVER_NOT_MOVING, DRIVER_ASKED_TO_CANCEL, BOOKED_BY_MISTAKE, SAFETY_CONCERN, OTHER |
| System cancel reason | CATEGORY_INACTIVE. Set cancelled_by=SYSTEM, status=CANCELLED and record one CANCELLED event. No collection, earnings or dues |
| Driver release reasons | VEHICLE_PROBLEM, CANNOT_REACH_PICKUP, PASSENGER_ASKED_TO_CANCEL, SAFETY_CONCERN, OTHER |
| Payment method (customer) | CASH, CARD, NEQUI |
| Payment source type | CARD, NEQUI |
| Payment source status | PENDING, ACTIVE, DECLINED, RIDES_BLOCKED |
| Payout method | BANK, NEQUI (direct drivers); BANK only (organizations) |
| Payment status | PROCESSING, PAID, UNPAID, UNKNOWN |
| Payment attempt status | CREATED, SENT, APPROVED, DECLINED, VOIDED, ERROR |
| Outbox types | NEXT_WAVE, CLOSE_SEARCH, SOS_ALERT, CHARGE_PAYMENT, CHARGE_DUES, SEND_PAYOUT, PROCESS_WEBHOOK, SEND_PUSH, SEND_SMS, SEND_EMAIL, SEND_TEMPORARY_PASSWORD, DELETE_FILES |
| Payout status | PENDING, SUBMITTED, PAID, FAILED, WAITING_FUNDS; calculated for the next run: SCHEDULED, WAITING_ACCOUNT, CARRIED_FORWARD |
| Notification types | BOOKING_ASSIGNED, TOLL_UPDATED, DRIVER_ARRIVED, TRIP_ENDED, FARE_UNPAID, PAYMENT_SOURCE_UPDATED, REVIEW_RESULT, DOCUMENT_EXPIRING, DOCUMENT_EXPIRED, DOCUMENT_REQUIREMENT_ADDED, DUES_NOTICE, DUES_PAYMENT_RESULT, DUES_BLOCKED, PAYOUT_PAID, PAYOUT_WAITING_ACCOUNT, PAYOUT_ACCOUNT_CHANGED, PAYOUT_FAILED, TICKET_UPDATED, RATING_REQUEST |

## Key indexes and constraints

In migrations, add the filter once to reusable data indexes below using `WHERE NOT is_deleted` or `AND NOT is_deleted`, except those of the (T) tables, which have no such column, and retained financial records, payment references, webhook identities and `payout_number`, which remain unique across history.

When a value that a person typed breaks a unique index (phone, ID number, plate, NIT, email, code or name), the API answers `ALREADY_REGISTERED`, never a database error. So the first one wins, even when two arrive at the same moment.

```sql
CREATE UNIQUE INDEX live_self    ON bookings(customer_id)               WHERE rider='SELF'          AND status IN ('SEARCHING','RETRY_AVAILABLE','ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE UNIQUE INDEX live_family  ON bookings(customer_family_member_id) WHERE rider='FAMILY_MEMBER' AND status IN ('SEARCHING','RETRY_AVAILABLE','ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE UNIQUE INDEX live_driver  ON bookings(driver_id)                 WHERE status IN ('ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE UNIQUE INDEX live_vehicle ON bookings(vehicle_id)                WHERE status IN ('ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE UNIQUE INDEX one_winner   ON booking_offers(booking_id, search_attempt_no) WHERE status='ACCEPTED';
CREATE UNIQUE INDEX one_offer    ON booking_offers(booking_id, search_attempt_no, driver_id);
CREATE INDEX open_offers         ON booking_offers(driver_id) WHERE status='OPEN';
CREATE UNIQUE INDEX one_rating   ON booking_ratings(booking_id, type);
CREATE UNIQUE INDEX route_point  ON booking_location_points(booking_id, recorded_at);
CREATE UNIQUE INDEX one_receipt  ON booking_tolls(receipt_file_key);
CREATE UNIQUE INDEX one_toll_image ON booking_tolls(booking_id, receipt_checksum);
CREATE UNIQUE INDEX one_payment  ON booking_payments(booking_id);
CREATE UNIQUE INDEX attempt_no   ON booking_payment_attempts(booking_payment_id, attempt_no);
CREATE UNIQUE INDEX attempt_ref  ON booking_payment_attempts(reference);
CREATE UNIQUE INDEX ride_provider_tx ON booking_payment_attempts(wompi_transaction_id) WHERE wompi_transaction_id IS NOT NULL;
CREATE UNIQUE INDEX one_open_attempt ON booking_payment_attempts(booking_payment_id) WHERE status IN ('CREATED','SENT');
CREATE UNIQUE INDEX one_earning  ON earnings(booking_id, type) WHERE type IN ('CARD_FARE','TOLL');
CREATE UNIQUE INDEX one_due      ON commission_dues(booking_id);
CREATE UNIQUE INDEX active_fare  ON city_fares(city_id, vehicle_type_id) WHERE is_active;
CREATE UNIQUE INDEX fare_version ON city_fares(city_id, vehicle_type_id, version_no);
CREATE UNIQUE INDEX map_driver   ON driver_vehicle_assignments(driver_id)  WHERE is_active;
CREATE UNIQUE INDEX map_waiting  ON driver_vehicle_assignments(driver_id)  WHERE NOT is_active AND ended_at IS NULL;
CREATE INDEX vehicle_drivers     ON driver_vehicle_assignments(vehicle_id) WHERE ended_at IS NULL;
CREATE UNIQUE INDEX duty_vehicle ON vehicles(on_duty_driver_id) WHERE on_duty_driver_id IS NOT NULL;
CREATE UNIQUE INDEX dues_ref ON commission_due_payments(reference);
CREATE UNIQUE INDEX dues_provider ON commission_due_payments(wompi_transaction_id) WHERE wompi_transaction_id IS NOT NULL;
CREATE UNIQUE INDEX dues_key ON commission_due_payments((driver_id IS NULL), coalesce(driver_id, organization_id), idempotency_key);
CREATE UNIQUE INDEX dues_pending ON commission_due_payments((driver_id IS NULL), coalesce(driver_id, organization_id)) WHERE status IN ('CREATED','SENT','UNKNOWN');
CREATE UNIQUE INDEX current_account ON payout_accounts(coalesce(driver_id, organization_id)) WHERE status='APPROVED' AND activated_at IS NOT NULL AND replaced_at IS NULL AND NOT is_deleted;
CREATE UNIQUE INDEX waiting_account ON payout_accounts(coalesce(driver_id, organization_id)) WHERE (status IN ('PENDING','ON_HOLD') OR (status='APPROVED' AND activated_at IS NULL)) AND NOT is_deleted;
CREATE UNIQUE INDEX approved_org_doc ON documents(organization_id, type) WHERE organization_id IS NOT NULL AND status='APPROVED';
CREATE UNIQUE INDEX waiting_org_doc ON documents(organization_id, type) WHERE organization_id IS NOT NULL AND status='PENDING';
CREATE UNIQUE INDEX driver_id_no ON drivers(id_number_hash) WHERE id_number_hash IS NOT NULL AND status <> 'DRAFT';
CREATE UNIQUE INDEX vehicle_plate ON vehicles(plate) WHERE status IN ('PENDING','APPROVED');
CREATE UNIQUE INDEX one_driver_session ON auth_sessions(driver_id) WHERE driver_id IS NOT NULL AND ended_at IS NULL;
CREATE UNIQUE INDEX refresh_token ON auth_sessions(refresh_token_hash);
CREATE UNIQUE INDEX one_answer   ON idempotency_keys(account_type, account_id, key);
CREATE UNIQUE INDEX one_webhook  ON webhook_events(source, event_key);
CREATE UNIQUE INDEX family_phone ON customer_family_members(customer_id, phone) WHERE NOT is_deleted;
CREATE UNIQUE INDEX source_ref   ON customer_payment_sources(wompi_source_ref) WHERE wompi_source_ref IS NOT NULL;
CREATE UNIQUE INDEX nequi_phone  ON customer_payment_sources(customer_id, phone) WHERE type='NEQUI' AND NOT is_deleted;
CREATE UNIQUE INDEX requirement_name ON document_requirements(vehicle_category_id, applies_to, name);
CREATE UNIQUE INDEX category_selfie ON document_requirements(vehicle_category_id) WHERE code = 'SELFIE';
CREATE UNIQUE INDEX category_display_name ON vehicle_categories(lower(trim(name))) WHERE NOT is_deleted;
CREATE UNIQUE INDEX type_display_name ON vehicle_types(vehicle_category_id, lower(trim(name))) WHERE NOT is_deleted;
CREATE UNIQUE INDEX payout_number  ON payouts(payout_no);
CREATE INDEX org_driver_logs     ON driver_logs(organization_id, created_at) WHERE organization_id IS NOT NULL;
CREATE INDEX city_area           ON cities USING gist(service_area);
CREATE INDEX place_area          ON city_places USING gist(area);
CREATE UNIQUE INDEX city_name    ON cities(name, department);
CREATE UNIQUE INDEX place_map    ON city_places(city_id, map_ref) WHERE map_ref IS NOT NULL;
CREATE INDEX doc_expiry          ON documents(expiry_date) WHERE NOT is_deleted AND expiry_date IS NOT NULL;
-- Lists and jobs that run often
CREATE INDEX late_events         ON outbox_events(run_at) WHERE status='PENDING';
CREATE INDEX open_attempts       ON booking_payment_attempts(sent_at) WHERE status='SENT';
CREATE INDEX unpaid_fares        ON booking_payments(customer_id) WHERE status='UNPAID';
CREATE INDEX live_bookings       ON bookings(status) WHERE status IN ('SEARCHING','RETRY_AVAILABLE','ASSIGNED','ARRIVED','IN_PROGRESS');
CREATE INDEX customer_bookings   ON bookings(customer_id, created_at DESC);
CREATE INDEX driver_bookings     ON bookings(driver_id, created_at DESC);
CREATE INDEX company_bookings    ON bookings(organization_id, created_at DESC) WHERE organization_id IS NOT NULL;
CREATE INDEX booking_history     ON booking_events(booking_id, created_at);
CREATE INDEX booking_chat        ON booking_messages(booking_id, driver_id, sent_at);
CREATE INDEX unpaid_earnings     ON earnings(coalesce(driver_id, organization_id), available_at) WHERE status='UNPAID';
CREATE INDEX open_dues           ON commission_dues(coalesce(driver_id, organization_id), created_at) WHERE status='OPEN';
CREATE INDEX due_parts           ON commission_due_settlements(commission_due_id);
CREATE INDEX waiting_tickets     ON support_tickets(last_message_at) WHERE status <> 'RESOLVED' AND last_message_by = 'USER';
CREATE INDEX inbox               ON notifications(coalesce(customer_id, driver_id), created_at DESC);
ALTER TABLE booking_ratings ADD CHECK (stars IS NOT NULL AND stars BETWEEN 1 AND 5);
ALTER TABLE booking_ratings ADD CHECK (char_length(comment) <= 300);
ALTER TABLE booking_ratings ADD CHECK (type = 'CUSTOMER_TO_DRIVER' OR cardinality(feedback_tags) = 0);
ALTER TABLE customers ADD CHECK (terms_accepted_at IS NULL OR is_deleted OR num_nulls(full_name, email, birth_date, privacy_accepted_at) = 0);
ALTER TABLE drivers   ADD CHECK (status = 'DRAFT' OR is_deleted OR num_nulls(city_id, vehicle_category_id, first_names, last_names, id_type, id_number, birth_date, gender, address, email, licence_number, licence_category) = 0);
ALTER TABLE vehicles  ADD CHECK ((driver_id IS NULL) <> (organization_id IS NULL));
ALTER TABLE vehicles  ADD CHECK ((driver_id IS NULL) = (is_owned_by_driver IS NULL));
ALTER TABLE vehicles  ADD CHECK (is_deleted OR is_owned_by_driver IS NOT FALSE OR num_nulls(owner_name, owner_id_type, owner_id_number) = 0);
ALTER TABLE driver_vehicle_assignments ADD CHECK (NOT is_active OR (started_at IS NOT NULL AND ended_at IS NULL));
ALTER TABLE documents ADD CHECK (num_nonnulls(driver_id, vehicle_id, organization_id) = 1);
ALTER TABLE documents ADD CHECK ((type IS NULL) <> (document_requirement_id IS NULL));
ALTER TABLE contact_inquiries ADD CHECK ((type = 'GENERAL' AND message IS NOT NULL) OR (type = 'ORGANIZATION' AND num_nulls(company_name, city_name, vehicle_count) = 0));
ALTER TABLE documents ADD CHECK (organization_id IS NOT NULL OR num_nonnulls(status, review_note, reviewed_at, reviewed_by) = 0);
ALTER TABLE customer_payment_sources ADD CHECK (is_deleted OR (type = 'CARD' AND last4 IS NOT NULL) OR (type = 'NEQUI' AND phone IS NOT NULL));
ALTER TABLE payouts ADD CHECK (organization_id IS NULL OR method IS NULL OR method = 'BANK');
ALTER TABLE payouts ADD CHECK (amount_minor = fares_minor + tolls_minor - dues_minor);
ALTER TABLE payouts ADD CHECK (is_final OR amount_minor=0 OR amount_minor>=2000000);
ALTER TABLE city_fares ADD CHECK (toll_mode IN ('NONE','INCLUDED','ACTUAL'));
ALTER TABLE bookings ADD CHECK (toll_mode IN ('NONE','INCLUDED','ACTUAL') AND ((toll_mode='ACTUAL') = (toll_accepted_at IS NOT NULL)));
ALTER TABLE bookings ADD CHECK (final_fare_minor IS NULL OR final_fare_minor BETWEEN 0 AND quoted_fare_minor);
ALTER TABLE bookings ADD CHECK ((tolls_total_minor = 0 AND cardinality(settled_toll_ids)=0) OR (tolls_total_minor > 0 AND toll_mode='ACTUAL' AND status='COMPLETED' AND total_minor IS NOT NULL AND cardinality(settled_toll_ids)>0));
ALTER TABLE bookings ADD CHECK (finalization_method IN ('CALCULATED','FIXED'));
ALTER TABLE bookings ADD CHECK (tolls_total_minor >= 0 AND (total_minor IS NULL OR (final_fare_minor IS NOT NULL AND final_fare_minor >= 0 AND total_minor = final_fare_minor + tolls_total_minor)));
ALTER TABLE bookings ADD CHECK (status <> 'COMPLETED' OR (total_minor IS NOT NULL AND final_fare_minor = quoted_fare_minor));
ALTER TABLE booking_tolls ADD CHECK ((status IN ('RECORDED','ELIGIBLE') AND ticket_id IS NULL) OR (status='EXCEPTION' AND ticket_id IS NOT NULL) OR status='SETTLED');
ALTER TABLE payout_accounts ADD CHECK (activated_at IS NULL OR (status='APPROVED' AND activated_at >= created_at + interval '48 hours'));
ALTER TABLE payouts ADD CHECK (amount_minor = 0 OR (amount_minor > 0 AND num_nulls(payout_account_id, method, destination) = 0));
ALTER TABLE payout_accounts ADD CHECK (organization_id IS NULL OR method = 'BANK');
ALTER TABLE auth_sessions   ADD CHECK (num_nonnulls(customer_id, driver_id, admin_id) = 1);
ALTER TABLE booking_payments ADD CHECK (amount_minor > 0 AND paid_minor >= 0);
ALTER TABLE booking_payment_attempts ADD CHECK (amount_minor > 0 AND method IN ('CARD','NEQUI') AND customer_payment_source_id IS NOT NULL);
ALTER TABLE notifications ADD CHECK ((recipient_type='CUSTOMER' AND customer_id IS NOT NULL AND driver_id IS NULL)
 OR (recipient_type='DRIVER' AND driver_id IS NOT NULL AND customer_id IS NULL));
ALTER TABLE bookings ADD CHECK (
 (cash_status IS NULL AND cash_collected_minor IS NULL) OR
 (cash_status IS NOT NULL AND payment_method='CASH' AND status IN ('COMPLETED','ENDED_EARLY')
 AND total_minor IS NOT NULL AND total_minor>0 AND (
 (cash_status='PENDING' AND cash_collected_minor IS NULL) OR
 (cash_collected_minor IS NOT NULL AND (
 (cash_status='FULL' AND cash_collected_minor=total_minor) OR
 (cash_status='SHORT' AND cash_collected_minor>0 AND cash_collected_minor<total_minor) OR
 (cash_status='REFUSED' AND cash_collected_minor=0) OR
 (cash_status='DISPUTED' AND cash_collected_minor>=0))))));
ALTER TABLE commission_due_payments ADD CHECK (amount_minor > 0 AND method IN ('CARD','NEQUI') AND status IN ('CREATED','SENT','UNKNOWN','PAID','FAILED') AND (status='PAID') = (paid_at IS NOT NULL));
ALTER TABLE booking_tolls   ADD CHECK (amount_minor > 0);
ALTER TABLE commission_dues ADD CHECK (amount_minor > 0 AND settled_minor BETWEEN 0 AND amount_minor);
ALTER TABLE commission_due_settlements ADD CHECK (amount_minor > 0 AND num_nonnulls(payout_id, commission_due_payment_id) = 1);
-- Exactly one payee: payout_accounts, earnings, commission_dues, commission_due_payments, payouts
ALTER TABLE payout_accounts ADD CHECK (num_nonnulls(driver_id, organization_id) = 1);
ALTER TABLE earnings ADD CHECK (num_nonnulls(driver_id, organization_id) = 1);
ALTER TABLE commission_dues ADD CHECK (num_nonnulls(driver_id, organization_id) = 1);
ALTER TABLE commission_due_payments ADD CHECK (num_nonnulls(driver_id, organization_id) = 1);
ALTER TABLE payouts ADD CHECK (num_nonnulls(driver_id, organization_id) = 1);
```

## Phase 1 control records

Apply standard IDs and timestamps. Never delete or edit posted money records. All references below are foreign keys unless marked external.

### `vehicle_type_mappings`

vehicle_id UUID → vehicles, vehicle_type_id UUID → vehicle_types, approved_by UUID → admins, approved_at TIMESTAMPTZ. Require matching category, seats and EV eligibility. Unique active pair. Archive withdrawn mappings. Revalidate at acceptance.

### `financial_adjustments`

Every adjustment has a ticket_id referencing support_tickets. Finance links or creates the case in the same transaction. Superadmin actions are audited.

| Column | Type | Rules |
|---|---|---|
| type | TEXT | REFUND uses attempt_id, CASH_REFUND and TOLL_CREDIT use booking_id on a toll case, FINAL_SETTLEMENT uses payout_id |
| attempt_id, booking_id, payout_id | UUID? | Exactly one FK to booking_payment_attempts, bookings or payouts as determined by type |
| mode, amount_minor, currency | TEXT?, BIGINT, TEXT | FULL or PARTIAL for rider returns, positive amount in COP minor units, currency COP |
| reason, responsible_party | TEXT | Required rationale and liability assigned to INREDI, DRIVER or ORGANIZATION |
| status | TEXT | REQUESTED, PROCESSING, VERIFIED, FAILED or REJECTED. VERIFIED displays as Completed |
| external_ref, proof_key | TEXT? | Unique reference when present. Require reference and clean ADJUSTMENT_PROOF before verification. A confirmed failure also requires evidence |
| recorded_by, verified_by, verified_at | UUID, UUID?, TIMESTAMPTZ? | Admin FKs. Stamp verification and keep status transitions in admin logs |
| commission_reversal_minor, iva_reversal_minor, payee_reduction_minor | BIGINT | Each defaults to zero. IVA is included in the commission reversal. Only corrections really made |

Lock the original target and re-read REQUESTED, PROCESSING and VERIFIED totals before reserving. Cap by captured payment or verified cash toll difference, net of prior corrections. FULL uses the remainder. Reserve across competing cases. Block duplicate credits and parallel final transfers. Only confirmed failure or rejection frees a reservation. Unknown results remain PROCESSING. Keep the original fare and receipt immutable.

Lock the booking for cross-attempt corrections. Cap cumulative reductions by original component amounts. IVA reversal cannot exceed gross commission reversal. Gross commission reversal plus payee reduction cannot exceed the refund. Inredi bears any unallocated difference. Apply once by adjustment ID on verification, including a separate recovery against future earnings for transfers already paid. Keep historical payouts intact. Never create a second provider transfer to record a refund.

#### Finance read model

Use a SQL view or equivalent query, without a second writable ledger. UNION ALL individual booking_payment_attempts, recorded driver cash, commission_due_payments, payouts and financial_adjustments. Identify a movement by source kind plus row UUID. Link refunds to their parent. Show internal netting as NONCASH. Do not count allocations, batch headers or duplicate representations of a final transfer. Index provider_batch_id, individual transfer references, adjustment target with status and verification date. Scope queries by environment and mask destinations.

- Net rider receipts use confirmed digital rider attempts by finished_at less VERIFIED digital refunds by verified_at. A cash toll reimbursement is an outgoing correction, outside this digital subtotal. Keep disputed and failed attempts searchable.
- Store bookings.commission_recognized_at TIMESTAMPTZ when earned under the settlement rules. Aggregate each recognized booking once using commission_minor minus commission_iva_minor. Subtract verified commission reversals net of their IVA by verification date. Collecting prior dues never earns commission again.
- Group available earnings by payee before joining aggregated dues. Apply cutoff, hold, threshold and reservation rules. Count each eligible positive recipient once. Distinguish projections from actual payments. Use Bogotá dates and exclusive end boundaries.

### `upload_records`

file_key TEXT unique, uploader_type TEXT, uploader_id UUID, owner_id UUID, purpose TEXT, object_version TEXT?, checksum TEXT?, status TEXT (ISSUED, SCANNING, CLEAN, REJECTED, ATTACHED, PURGED), expires_at TIMESTAMPTZ. Bind immutable version to tenant and purpose. Index status and expiry.

### Additional fields and invariants

- customers and drivers each add deletion_requested_at TIMESTAMPTZ? and deletion_status TEXT (NONE, PENDING, ERASED). Keep erased_at. Recheck debts and open adjustments under lock before erasure.
- Add hold_started_at TIMESTAMPTZ? to drivers and organizations for account changes. Never submit while set. Add manual_reference TEXT? to payouts for verified offline final settlement. A final bank transfer still requires a verified destination.
- Add booking_events types FARE_HELD, FARE_CLEARED, GUARANTEE_REVIEW, REFUND_VERIFIED. Extend admin logs with DISPUTE_LINKED, ACCESS_VIEWED, ADJUSTMENT_RECORDED and CASH_RESOLVED.
- Save each party's share in basis points (10,000 in total) and its amount; the amounts add up to the fare without tolls. The ride's payee receives what is left after the commission and pays anyone else outside Inredi.
- Cleanup jobs skip the records of an open case. Apply the same limits to file versions, backups, precise locations, support text and idempotency responses.

