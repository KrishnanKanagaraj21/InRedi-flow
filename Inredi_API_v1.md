# Inredi • Phase 1 API, realtime events and webhooks

**164 REST endpoints grouped by app · 16 realtime events · 2 webhooks**

Tables are in the [database schema](Inredi_Database_Schema_v1.md). Field names match the columns. The code layout is in the [backend codebase plan](backend_codebase_plan.md).

## 1. Conventions

| Rule | Detail |
|---|---|
| Base URL | `/api/v1`, JSON, UTF-8 |
| Grouped by app | `/rider/…` customer app (**C**), `/driver/…` driver app (**D**), `/organization/…` company portal (**OA**), `/superadmin/…` Superadmin portal (**SA**). Shared endpoints have no app prefix. Each group checks its role once; a token of another role gets 403 |
| Sign-in | `Authorization: Bearer <access_token>`. Access token: JWT, 15 minutes. Refresh token: a random text, 30 days, replaced at every refresh and saved only as a hash. Every request checks that the session is open and the account active, so a sign-out works at once |
| Sessions | One row per phone or browser. A driver has one: signing in on another phone ends the first, and a live trip continues on the new one. A closed session gets 401 SESSION_ENDED |
| Scope | Lists return only what the caller may see: a customer their own, a driver their own, an organization admin their fleet, Superadmin everything |
| First sign-in of a company admin | With a temporary password, every `/organization` endpoint except `GET /organization/me` and the first sign-in answers 403 PASSWORD_CHANGE_REQUIRED |
| Errors | `{"code": "…", "message": "…", "details": {…}?}` with 400, 401, 403, 404, 409, 422, 429 (too many tries, with `details.retry_after_s`) or 503. `message` is in Spanish |
| Money | Integer centavos, fields end in `_minor` |
| Time | ISO 8601 in UTC |
| Lists | `?page=1&page_size=20` (max 100); response `{items, page, total}` |
| Files | Ask for an upload link with `POST /uploads`, upload the file straight to S3, then send the returned `file_key` in the form. Detail responses include 5-minute signed view links |
| Deleting | `DELETE` is a soft delete (`is_deleted = true`): the record leaves the lists, and old bookings and payouts still show it. A record still in use → 409 IN_USE with what uses it in `details`; deactivate it instead (`is_active: false`) |
| Safe repeats | Endpoints marked **(K)** need an `Idempotency-Key` header: a new UUID for each action, kept by the app while it repeats that action. A repeat gets the first answer and does nothing again. Behind it, the database also refuses duplicates: one live booking per rider, one rating per side, one payment per booking, one toll per receipt; status changes only move forward |
| Personal numbers | ID, licence and bank account numbers come back in full only to their owner, the company admin who entered them and Superadmin; otherwise the last 4 digits |

## 2. Endpoints

### 2.1 Shared (no app prefix)

| # | Method and path | Who | What it does |
|---|---|---|---|
| 1 | `POST /auth/otp` | Public | Sends one 6-digit Onurix OTP to a Colombian mobile (+57). Registration uses the same sign-in code. No welcome SMS. Body `{phone, app: CUSTOMER\|DRIVER, purpose: SIGN_IN\|CHANGE_PHONE}`. At most 1 per minute and 5 per hour for each phone |
| 2 | `POST /auth/otp/verify` | Public | Checks the code; signs in or signs up. `{phone, app, code, device?, push_token?}` → tokens and `is_new` |
| 3 | `POST /auth/login` | Public | Portal sign-in `{email, password, code?}`. Company admin: returns tokens, the role and `must_change_password`. Superadmin: the right password emails a 6-digit code and answers `{code_required: true}`; the same call with `code` returns the tokens. 5 wrong passwords lock the account for 15 minutes |
| 4 | `POST /auth/password/code` | Public | Forgot or change password (Superadmin and company admins): emails a 6-digit code, valid 10 minutes. Body `{email}`. The answer is the same whether the email exists or not. At most 1 per minute and 5 per hour for each email |
| 5 | `POST /auth/password` | Public | `{email, code, new_password}` (min 12 characters). Sets the new password and ends the account's other sessions |
| 6 | `POST /auth/refresh` | All | New access and refresh tokens. The old refresh token works until the new one is used once, so a lost answer signs nobody out; after that, using it ends the session |
| 7 | `POST /auth/logout` | C, D, OA, SA | Ends this session and its mobile push registration, if any. Admin emails continue. A driver goes Off Duty first; refused during a trip |
| 8 | `POST /uploads` | C, D, OA, SA | `{purpose, owner_id?, content_type, size_bytes}` → `{file_key, upload_url, fields, expires_at}`: a signed S3 upload valid 10 minutes. S3 refuses files over 10 MB or not PDF, JPG or PNG. `purpose`: CUSTOMER_PHOTO, DRIVER_DOCUMENT, VEHICLE_DOCUMENT, ORGANIZATION_DOCUMENT, TOLL_RECEIPT, TICKET_IMAGE (JPG or PNG), ADJUSTMENT_PROOF (Superadmin only). The server checks the caller may upload for `owner_id`. |
| 9 | `GET /app-settings` | All | Active vehicle categories, active driver_requirements[] and vehicle_requirements[] per category with id, name, description, is_required and needs_expiry_date, vehicle types, active cities, the bank list for payout accounts, `payments {mode: MOCK\|WOMPI, public_key, terms_url, personal_data_url, acceptance_token, personal_data_token}` for saving a card or Nequi, and `settings_version` |
| 10 | `GET /health` | Public | `{database, redis, late_jobs}`. 200 when all is well; 503 when the database or Redis doesn't answer, or jobs are over 2 minutes late. For Docker and the outside monitor |
| 11 | `POST /contact-inquiries` | Public | The contact form: `{type: GENERAL\|ORGANIZATION, full_name, email, phone, message?, accept_privacy: true}`; ORGANIZATION also `{company_name, city_name, vehicle_count}`. Superadmin is notified |
| 12 | `GET /t/{token}` | Public | Live-map page of a shared ride: driver name and photo (active selfie in the approved application or null), vehicle brand, plate, live position, status. Always shows the current driver. No PIN. After the trip it only says that it ended, without a position, and expires 1 h later |
| 13 | `GET /notifications` | C, D | Mobile inbox, newest first, with `unread_count` |
| 14 | `POST /notifications/read` | C, D | `{ids}` or `{all: true}` |
| 15 | `POST /realtime/ticket` | C, D, OA, SA | Single-use WebSocket ticket, valid 60 s |
| 16 | `POST /webhooks/wompi` | Wompi | Payment events: transactions (rider and dues charges) and Nequi tokens ([section 6](#6-wompi-webhooks)) |
| 17 | `POST /webhooks/wompi-payouts` | Wompi | Payout events ([section 6](#6-wompi-webhooks)) |

### 2.2 Rider app (`/rider`, role C)

| # | Method and path | Screen | What it does |
|---|---|---|---|
| 18 | `GET /rider/me` | Profile | Own profile |
| 19 | `PATCH /rider/me` | Sign up, Profile | Sign up: `{full_name, email, birth_date, accept_terms: true}`, all required (18+); `accept_terms` covers the terms and the privacy policy. Later: name, email, photo, saved places, emergency contacts, default payment method, push token (kept in the session), new phone with its code (ends the other sessions) |
| 20 | `DELETE /rider/me` | App or web | **(K)** `{confirm:true}`. Return 202 PENDING with reasons while obligations remain, otherwise 200 ERASED. See §2.6 |
| 21 | `GET /rider/family-members` | Who travels | Saved family members |
| 22 | `POST /rider/family-members` | Who travels | `{name, phone, passenger_type, consent_confirmed:true}`, typed or picked from contacts. The same phone updates the row |
| 23 | `PATCH /rider/family-members/{id}` | Profile → Family | Edits name, phone or type with renewed consent_confirmed=true |
| 24 | `DELETE /rider/family-members/{id}` | Profile → Family | Removes one (not during its live booking) |
| 25 | `GET /rider/payment-sources` | Profile → Payment methods, Confirm | Saved cards and Nequi accounts with their status |
| 26 | `POST /rider/payment-sources` | Profile → Payment methods | **(K)** Card: `{type: CARD, card_token, acceptance_token, personal_data_token}` → ACTIVE. Nequi: `{type: NEQUI, phone, acceptance_token, personal_data_token}` → PENDING; Wompi asks the rider to approve in the Nequi app; the result comes by webhook and `payment_source.changed` Map personal_data_token to accept_personal_auth at the provider boundary. Keep acceptance_token separate. |
| 27 | `DELETE /rider/payment-sources/{id}` | Profile → Payment methods | Removes a card or Nequi account (not while it pays a live booking or an unpaid fare) |
| 28 | `POST /rider/quotes` | Choose a ride | `{pickup, dropoff, filters?}` with `{lat,lng,address}` per pin. Check coverage and active route. Return city, pending_fares[] and eligible options with ETA, allowed_payment_methods, breakdown, signed quote_token (5 min) and the price fields in §2.6. Return 422 CITY_NOT_AVAILABLE for an invalid pin and TOLL_UNPRICED for a route that can't be priced |
| 29 | `POST /rider/bookings` | Confirm | **(K)** `{quote_token, accept_actual_tolls?, rider: SELF\|FAMILY_MEMBER, customer_family_member_id?, payment_method: CASH\|CARD\|NEQUI, customer_payment_source_id?}`. Require accept_actual_tolls=true for ACTUAL or return 422 TOLL_CONSENT_REQUIRED. Save the notice version and acceptance time. The points and base price come from the token: that price holds for its 5 minutes, also if night starts or a new fare is saved meanwhile. Apply §2.6 gates before search. Card or Nequi with an old unpaid fare → 409 UNPAID_FARE: the app pays it first with #37 and then books, after explicit confirmation of the separate debt amount. Older debt alone does not block an eligible cash booking |
| 30 | `GET /rider/bookings` | My bookings | Own bookings. Filters: `status`, `live`, `from`, `to` |
| 31 | `GET /rider/bookings/{id}` | Driver assigned, Trip, Receipt | Booking with trip, driver (name, rating, photo nullable, show an avatar if absent), vehicle (`plate`, `brand`), PIN, toll_mode, toll_items[] {id,amount_minor,status,redacted_receipt_url?}, provisional_total_minor, total_minor after closure, payment and receipt. Booker only. Use expiring links for redacted receipts and withhold unredacted images. From the first assigned driver until the ride ends also `share {url, text}`: a ready message in Spanish with driver, vehicle, plate and live-map link, plus the PIN when the ride is for a family member. The app opens the phone's share menu with it |
| 32 | `POST /rider/bookings/{id}/retry` | Searching | **(K)** While the category is active, search again from wave 1 within 30 s of a timeout. Later the booking is already closed as NO_DRIVER |
| 33 | `POST /rider/bookings/{id}/cancel` | Searching, Driver assigned | `{reason, note?}` before the trip starts, free |
| 34 | `GET /rider/bookings/{id}/messages` | Driver assigned, Trip | Trip chat with the current driver |
| 35 | `POST /rider/bookings/{id}/messages` | Driver assigned, Trip | **(K)** Sends `{body}` |
| 36 | `POST /rider/bookings/{id}/rating` | Rate | `{stars, feedback_tags?, comment?}` within 7 days of COMPLETED or ENDED_EARLY |
| 37 | `POST /rider/booking-payments/{id}/settle` | Unpaid fare banner, Confirm | **(K)** Pay an UNPAID fare using an owned active card or Nequi source `{customer_payment_source_id}`. Return PROCESSING. Reconcile the current attempt before allowing another. On approval return PAID without duplicating guaranteed earnings. |
| 38 | `POST /rider/sos-alerts` | SOS | **(K)** `{booking_id, lat?, lng?}`. Saved together with its alert to Superadmin and the emergency contacts, so the alert can't be lost |
| 39 | `GET /rider/support-tickets` | Help | Own tickets with their messages |
| 40 | `POST /rider/support-tickets` | Help | **(K)** Opens a ticket `{category, booking_id?, description, image_keys?, toll_id?}`, or adds a message to an open one `{ticket_id, description, image_keys?}`. For TOLL_REVIEW require booking_id and toll_id for a receipt on the caller’s booking. Lock the ride, open or reuse one case and exclude the disputed item before close. After close use #161 without rewriting the charge |

### 2.3 Driver app (`/driver`, role D)

| # | Method and path | Screen | What it does |
|---|---|---|---|
| 41 | `GET /driver/me` | Home, Application | Profile, status, documents with expiry dates, vehicle, payout account, `blockers[]` |
| 42 | `PATCH /driver/me` | Application | Direct drivers: the application `{city_id, vehicle_category_id, first_names, last_names, id_type, id_number, birth_date, gender, address, email, licence_number, licence_category}`, all required to send it; the payout account, in the driver's own name: `payout_account {method: BANK, bank_code, account_type, account_number}` or `{method: NEQUI, phone}` (a change is a new account, reviewed again; hold unsent transfers until activation or prior-account revalidation); `submit: true` to send for review. All drivers: push token (kept in the session) and `accept_terms: true` for the terms and privacy policy (direct drivers before sending, fleet drivers at the first sign-in) |
| 43 | `DELETE /driver/me` | App or web | **(K)** `{confirm:true}`. Same as #20. Trigger final settlement even below the payout minimum. Notify the fleet after departure |
| 44 | `POST /driver/documents` | Application, Documents | Direct drivers: uploads or renews one own document (the company admin does it for fleet drivers, #76): `{type: BANK_CERTIFICATE\|document_requirement_id, file_keys[], expiry_date?}`. `expiry_date` required when the document needs one. Stage replacements on the complete driver revision. Bank proof belongs to the payout account |
| 45 | `POST /driver/vehicle` | Application, Change taxi | Direct drivers: registers the taxi they drive, the first one or a new one: `{plate, brand, line, is_ev, first_registered_on, seats, affiliated_company_name?, affiliated_company_nit?, operating_card_number?, is_owned_by_driver}`; when `is_owned_by_driver` is false also `{owner_name, owner_id_type, owner_id_number}`. City and category are the driver's own |
| 46 | `GET /driver/vehicle` | Documents and vehicle | `{current, waiting}`: the taxi in use and the one waiting, with documents, confirmed vehicle types, status and review note |
| 47 | `PATCH /driver/vehicle` | Documents and vehicle | Direct drivers: stages changes to the current or replacement vehicle; `submit: true` sends it for review, including corrections after rejection (the first taxi goes with the application, #42) |
| 48 | `POST /driver/vehicle/documents` | Documents and vehicle | Direct drivers: uploads or renews one vehicle document `{vehicle_id?, type: OWNER_PERMISSION\|document_requirement_id, file_keys[], expiry_date?}`; `vehicle_id` is needed only while a second taxi waits. OWNER_PERMISSION is required when the vehicle belongs to someone else. Stage files on the vehicle revision |
| 49 | `PUT /driver/vehicle/assignment` | Documents and vehicle | Direct drivers: **Use this taxi** `{vehicle_id}`. Switches to the approved taxi that waits and ends the old one (must be Off Duty). A driver without a taxi in use doesn't need this: the approved one starts by itself |
| 50 | `DELETE /driver/vehicle/assignment` | Documents and vehicle | Direct drivers: stops using a taxi, or withdraws the one that waits: `?vehicle_id=` (must be Off Duty). That taxi is deleted and its plate is free |
| 51 | `PUT /driver/duty` | Home | `{on_duty, lat, lng}`. Going On Duty locks the vehicle, runs every check and returns all `blockers` at once. 10 minutes without GPS ends duty by itself (never during a trip) |
| 52 | `GET /driver/offers` | Offer card | Open offers, nearest first |
| 53 | `PATCH /driver/offers/{id}` | Offer card | `{status: ACCEPTED\|DECLINED}`. The booking and the driver are locked and checked again, so the first valid acceptance wins and nobody else can |
| 54 | `GET /driver/bookings` | Trips history | Own trips. Filters: `status`, `from`, `to` |
| 55 | `GET /driver/bookings/{id}` | Trip | Pickup, drop-off, passenger, quoted base, toll_mode, toll_items[] with amounts and statuses, provisional_total_minor and frozen total_minor after close, payment status, cash_status and cash_collected_minor. Never expose PIN |
| 56 | `POST /driver/bookings/{id}/release` | Trip | Releases the ride before pickup `{reason, note?}`; restart without this driver only while the category is active, otherwise cancel at zero charge |
| 57 | `POST /driver/bookings/{id}/status` | Trip, Cash at drop-off, "Did your trip end?" | `ARRIVED`, `IN_PROGRESS` (with `pin`; again later = "Still on trip"), `NO_SHOW`, `COMPLETED`, `ENDED_EARLY` (with `early_end_reason`). **(K)** for previews, terminal actions and cash reports. Follow §2.6 for ACTUAL and early stops. Report the known fixed cash result directly on ordinary NONE or INCLUDED completion |
| 58 | `POST /driver/bookings/{id}/tolls` | Add toll | **(K)** Performing driver only. Send `{amount_minor,receipt_file_key,lat?,lng?}` per positive receipt, with CLEAN owned TOLL_RECEIPT from #8 and #163. During IN_PROGRESS an eligible ACTUAL item returns 201 ELIGIBLE. INCLUDED is evidence only (RECORDED). NONE, suspicious submissions and late evidence after COMPLETED or ENDED_EARLY return EXCEPTION with TOLL_REVIEW. Response `{id,status,ticket_id,provisional_total_minor,total_changed:false}`. Frozen total never changes. Replay same key, reject duplicate evidence with 409 ALREADY_RECORDED. Notify the booker via booking.changed and TOLL_UPDATED with no raw file links |
| 59 | `GET /driver/bookings/{id}/messages` | Trip | Own chat with the rider, never an earlier driver's |
| 60 | `POST /driver/bookings/{id}/messages` | Trip | **(K)** Sends `{body}` |
| 61 | `POST /driver/bookings/{id}/rating` | Rate | `{stars, comment?}` for the rider, within 7 days |
| 62 | `GET /driver/earnings` | Pagos pendientes | Direct drivers: earnings (fares, tolls), open dues, and the next payout with its date, amounts and status (SCHEDULED, WAITING_ACCOUNT, CARRIED_FORWARD) plus all-period settlement summary and transaction history below |
| 63 | `GET /driver/payouts` | Pagos pendientes | Direct drivers: own payouts with number, status, fares, tolls, dues, amount and account |
| 64 | `POST /driver/dues/payments` | Pay dues | **(K)** Confirm the full uncovered amount by card or Nequi. See the shared contract below |
| 65 | `POST /driver/sos-alerts` | SOS | **(K)** `{booking_id, lat?, lng?}`. Alerts Superadmin |
| 66 | `GET /driver/support-tickets` | Help | Own tickets with their messages |
| 67 | `POST /driver/support-tickets` | Help | **(K)** Also before the driver is approved. Opens a ticket `{category, booking_id?, description, image_keys?}`, or adds a message `{ticket_id, description, image_keys?}` |

### 2.4 Organization portal (`/organization`, role OA)

| # | Method and path | Screen | What it does |
|---|---|---|---|
| 68 | `POST /organization/me/first-sign-in` | First sign-in | `{new_password, accept_terms: true}`: replaces the temporary password (min 12 characters) and accepts the terms and privacy policy for the company. Opens the portal; returns new tokens |
| 69 | `GET /organization/me` | Header, Earnings and payouts | Admin profile and the company: data, documents, bank account, status |
| 70 | `PATCH /organization/me` | Earnings and payouts | Admin profile, company contacts, `payout_account {bank_code, account_type, account_number}` (bank only; reviewed again, and hold unsent transfers until activation or prior-account revalidation) |
| 71 | `POST /organization/documents` | Company | Uploads or renews a company document. Renewals wait for Superadmin's approval, as for drivers |
| 72 | `POST /organization/drivers` | Drivers | Adds a fleet driver with every detail `{city_id, vehicle_category_id, first_names, last_names, phone, id_type, id_number, birth_date, gender, address, email, licence_number, licence_category}` → DRAFT. The driver fills in no form |
| 73 | `GET /organization/drivers` | Drivers | Fleet drivers. Filters: `status`, `vehicle_category_id`, `documents=EXPIRED\|EXPIRING`, `on_duty` |
| 74 | `GET /organization/drivers/{id}` | Drivers | Details, status and review note, documents, mapped vehicle, rides by month with fares, ratings, `terms_accepted_at` (empty until the first sign-in) |
| 75 | `PATCH /organization/drivers/{id}` | Drivers | Corrects the driver's details; `submit: true` sends the driver for review once the documents are uploaded (review outcome emailed to the organization admin by #109); `is_active` |
| 76 | `POST /organization/drivers/{id}/documents` | Drivers | Uploads or renews one of the driver's documents: `{document_requirement_id, file_keys[], expiry_date?}`. Attach to the next complete revision |
| 77 | `DELETE /organization/drivers/{id}` | Drivers | Removes the driver from the fleet (not during a trip): unmaps the vehicle and frees the phone, so the driver can apply again alone or with another company |
| 78 | `POST /organization/vehicles` | Vehicles | Registers a vehicle `{city_id, vehicle_category_id, plate, brand, line, is_ev, first_registered_on, seats, affiliated_company_name?, affiliated_company_nit?, operating_card_number?}` |
| 79 | `GET /organization/vehicles` | Vehicles | Fleet vehicles. Filters as for drivers |
| 80 | `GET /organization/vehicles/{id}` | Vehicles | Vehicle, documents, vehicle types, its drivers and who is On Duty |
| 81 | `PATCH /organization/vehicles/{id}` | Vehicles | Correct fields and resubmit with submit=true; `is_active` |
| 82 | `POST /organization/vehicles/{id}/documents` | Vehicles | Uploads or renews one vehicle document. Attach to the next complete revision |
| 83 | `DELETE /organization/vehicles/{id}` | Vehicles | Removes the vehicle from the fleet (not during a trip) and frees the plate |
| 84 | `PUT /organization/vehicles/{id}/driver` | Vehicles | Assigns a driver `{driver_id}`, any day and without a review (same city and category, both approved, driver Off Duty). A vehicle can have several drivers. A driver has one vehicle: assigning another replaces it |
| 85 | `DELETE /organization/vehicles/{id}/driver` | Vehicles | Unassigns one driver: `?driver_id=` (must be Off Duty) |
| 86 | `GET /organization/bookings` | Rides | Fleet rides. Filters: `month`, `driver_id`, `status` |
| 87 | `GET /organization/bookings/{id}` | Rides | Ride detail: driver, vehicle, fare, tolls, payment method and status |
| 88 | `GET /organization/earnings` | Earnings and payouts | This month: card and Nequi earnings, tolls, cash dues, net, and the next payout with its status plus all-period settlement summary and transaction history below |
| 89 | `GET /organization/payouts` | Earnings and payouts | The company's payouts with number, status, fares, tolls, dues, amount and account (bank transfers) |
| 90 | `POST /organization/dues/payments` | Pay dues | **(K)** Confirm the full uncovered amount by card or Nequi. See the shared contract below |
| 91 | `GET /organization/support-tickets` | Support tickets | The company's tickets with their messages |
| 92 | `POST /organization/support-tickets` | Support tickets | **(K)** Opens a ticket `{category, booking_id?, description, image_keys?}`, or adds a message `{ticket_id, description, image_keys?}` |
| 93 | `GET /organization/logs` | Logs | What this company's admin and its drivers did, newest first. Only actions made while the driver was in this company. Filters: `actor_type=ORG_ADMIN\|DRIVER`, `driver_id`, `action`, `from`, `to` |

### 2.5 Superadmin portal (`/superadmin`, role SA)

| # | Method and path | Tab | What it does |
|---|---|---|---|
| 94 | `GET /superadmin/me` | Header | Own profile |
| 95 | `GET /superadmin/alerts` | Header | Open SOS, pending reviews, tickets waiting for an answer, uncertain payments and payout issues with severity, record ID and destination. No statistics |
| 96 | `GET /superadmin/contact-inquiries` | Contact requests | Requests from the public form, newest first. Filters: `type`, `status` |
| 97 | `PATCH /superadmin/contact-inquiries/{id}` | Contact requests | `{status: CONTACTED\|CLOSED, note}` |
| 98 | `DELETE /superadmin/contact-inquiries/{id}` | Contact requests | Deletes a request (spam, duplicates) |
| 99 | `GET /superadmin/organizations` | Organizations | Companies. Filters: `status`, `documents`, `dues` |
| 100 | `POST /superadmin/organizations` | Organizations | Starts Create and activate. Save an inactive DRAFT for uploads: company `{legal_name, trade_name?, nit, address, city_id, phone, email, is_taxi_company, transport_authorization_no?}` (`nit` with its check digit), representative `{name, id_type, id_number}`, admin `{full_name, email, phone}`, the company's own bank account `{bank_code, account_type, account_number}` (bank only), `contact_inquiry_id?` |
| 101 | `GET /superadmin/organizations/{id}` | Organizations | Company, documents, drivers, vehicles, bank, dues |
| 102 | `PATCH /superadmin/organizations/{id}` | Organizations | Edits any detail, also the admin's name, email and phone; `{activate: true, documents: [{id, expiry_date}]}` after verifying mandatory files, operator credentials where applicable and initial bank details. Set APPROVED once without a separate approval step: activates the admin and emails the temporary password; renewals `documents: [{id, status: APPROVED\|REJECTED, expiry_date?, review_note?}]`; bank review `payout_account {id, status, review_note?}`; `is_active` with reason |
| 103 | `DELETE /superadmin/organizations/{id}` | Organizations | Deletes the company with its admin, drivers and vehicles. Refused with a live ride, earnings not paid out, open dues or an unpaid fare |
| 104 | `POST /superadmin/organizations/{id}/temporary-password` | Organizations | Emails the admin a new temporary password (the first one was lost, or the email was wrong). The old one stops working |
| 105 | `POST /superadmin/organizations/{id}/documents` | Organizations | Uploads a document for the company. Approved at once: Superadmin checks it while uploading |
| 106 | `GET /superadmin/organizations/{id}/dues-payments` | Organizations | Read-only paginated dues history for this payee, including payment attempts, offsets, amounts, dates, status and references. Mask payer details. |
| 107 | `GET /superadmin/drivers` | Drivers | All drivers or pending revisions ordered by nearest expiry. Filters: `status`, `type`, `city_id`, `vehicle_category_id`, `documents=EXPIRED\|EXPIRING\|WAITING`, `dues=OPEN\|OVERDUE`, `blocked`, `on_duty` |
| 108 | `GET /superadmin/drivers/{id}` | Drivers | Profile, documents with expiry dates, vehicle, blockers, rides by month, payout account, dues, rating, cancellation rate |
| 109 | `PATCH /superadmin/drivers/{id}` | Drivers | Review the complete driver revision with {revision_id, status, review_note?}. Email one fleet outcome to the organization admin with sign-in instructions on approval. Direct drivers receive inbox and push. Separate payout account review `payout_account {id, status, review_note?}`; `phone` (lost number); `sign_out: true` ends the sessions and the duty (lost phone, or a company taxi left On Duty), after any live trip; `is_active` with reason |
| 110 | `POST /superadmin/drivers/{id}/documents` | Drivers | Uploads a document for the driver. Stage on the next application revision. No automatic approval |
| 111 | `GET /superadmin/drivers/{id}/dues-payments` | Drivers | Read-only paginated dues history for this payee, including payment attempts, offsets, amounts, dates, status and references. Mask payer details. |
| 112 | `DELETE /superadmin/drivers/{id}` | Drivers | Deletes the driver, and the vehicle a direct driver registered. Refused with a live ride, earnings not paid out, open dues or an unpaid fare. The phone can sign up again: to ban someone, deactivate them |
| 113 | `GET /superadmin/vehicles` | Vehicles | Applications and all vehicles, same filters as drivers. A direct driver's request says `request: NEW\|CHANGE`, with the current plate on a CHANGE |
| 114 | `GET /superadmin/vehicles/{id}` | Vehicles | Vehicle, owner details when it belongs to someone else, documents, suggested and confirmed vehicle types, its drivers and who is On Duty |
| 115 | `PATCH /superadmin/vehicles/{id}` | Vehicles | Review the complete vehicle revision with {revision_id, status, review_note?, vehicle_type_ids?}. Require eligible types on approval. Allow later type assignment and is_active changes separately |
| 116 | `POST /superadmin/vehicles/{id}/documents` | Vehicles | Uploads a document for the vehicle. Stage on the next application revision. No automatic approval |
| 117 | `DELETE /superadmin/vehicles/{id}` | Vehicles | Deletes the vehicle and unassigns its drivers. Refused during a trip |
| 118 | `GET /superadmin/vehicle-categories` | Vehicle categories | Categories with `requires_affiliation`, `routing_mode`, `allow_cash_payment`, editable driver_requirements[] and vehicle_requirements[] per category, numbers of driver and vehicle documents, `in_use` |
| 119 | `POST /superadmin/vehicle-categories` | Vehicle categories | Creates a category `{name, description?, plate_service, requires_affiliation, routing_mode?, licence_categories, seats_min, seats_max, allow_cash_payment?: boolean}`. Cash defaults to false. It starts inactive: create independent editable ID front, ID back, selfie and licence rows once. Edit either list before activation. Empty lists allowed |
| 120 | `PATCH /superadmin/vehicle-categories/{id}` | Vehicle categories | Accepts `allow_cash_payment` (boolean, omitted keeps current value). Return the saved flag on #119 and #120. Edit details including requires_affiliation and routing_mode; `is_active` follows §2.6. A PRIVATE category needs `confirm_text` to activate |
| 121 | `DELETE /superadmin/vehicle-categories/{id}` | Vehicle categories | Deletes a category without active drivers, vehicles or vehicle types, and deactivates its requirements while preserving upload and review history |
| 122 | `GET /superadmin/document-requirements` | Vehicle Categories → checklists | What Inredi asks to upload. Filters: `applies_to=DRIVER\| Require vehicle_category_id and applies_to (DRIVER or VEHICLE). Default active only. Use is_active=false to list removed requirements |
| 123 | `POST /superadmin/document-requirements` | Vehicle Categories → checklists | {vehicle_category_id, applies_to, name, description?, is_required, needs_expiry_date}. Create an active item in the open list |
| 124 | `PATCH /superadmin/document-requirements/{id}` | Vehicle Categories → checklists | Edit any row with {name?, description?, is_required?, needs_expiry_date?, is_active?}. Category and checklist stay fixed. Restore with is_active=true |
| 125 | `DELETE /superadmin/document-requirements/{id}` | Vehicle Categories → checklists | Remove any item by setting is_active=false. Idempotent. Keep its ID, files, decisions and audit history. This overrides the general DELETE convention |
| 126 | `GET /superadmin/vehicle-types` | Vehicle types | Filter `vehicle_category_id`; each with the cities where it has an active fare and `in_use` |
| 127 | `POST /superadmin/vehicle-types` | Vehicle types | {vehicle_category_id, name, description?, icon, capacity, min_seats, ev_only?, tolls_included, is_active}. ev_only defaults false. Return server-generated UUID |
| 128 | `PATCH /superadmin/vehicle-types/{id}` | Vehicle types | Edits it including ev_only or `is_active`; `add_to_vehicle_ids[]` ticks it on approved vehicles that fit (seats, EV eligibility) |
| 129 | `DELETE /superadmin/vehicle-types/{id}` | Vehicle types | Deletes a type without an active fare, a vehicle that has it ticked or a live ride |
| 130 | `GET /superadmin/map-search` | Cities | `?q=Aeropuerto José María Córdova`: one OpenStreetMap search per tap on **Search**. Returns `[{map_ref, name, department, type: CITY\|AIRPORT, area}]` for the map. `?map_ref=` reads one place again (**Update area** shows the new area before saving) |
| 131 | `GET /superadmin/cities` | Cities | Cities with their areas, places, test addresses with the last result, and active fares |
| 132 | `POST /superadmin/cities` | Cities | `{map_ref}`: the server reads the place again and saves name, department and area. Backup: `{name, department, area (GeoJSON)}`. Starts inactive |
| 133 | `PATCH /superadmin/cities/{id}` | Cities | Edits `name`, `department`, `test_addresses: [{address, place_id, expected}]`; a new area with `update_area: true` or `area` (GeoJSON); `is_active`. Checks the test addresses each time and returns the results. Turning it on, or a new area, is refused while one fails (422 CITY_TEST_FAILED) |
| 134 | `POST /superadmin/city-places` | Cities → Rides can also end in | `{city_id, type: CITY\|AIRPORT, map_ref}`, or with `{name, area (GeoJSON)}` as backup. Added Off |
| 135 | `PATCH /superadmin/city-places/{id}` | Cities → Rides can also end in | Edits `name`, the area (as for cities) or `is_active` |
| 136 | `GET /superadmin/city-fares` | Fares | One row per city and vehicle type with its active version (or the latest one when switched off) and `versions_count`. Return `toll_mode` for the current and historical versions. Filters `city_id`, `vehicle_type_id`, `versions=true` for history |
| 137 | `POST /superadmin/city-fares` | Fares | Saves a fare for a city and vehicle type: the first one, or a new version made active (the previous one inactive). `source` is required. The price fields follow `pricing_model`: `CITY_STEPS` as in the [example](#3-main-examples), or `DISTANCE_TIME` with `base_minor`, `per_km_minor` and `per_min_minor`; the minimum, rounding, surcharges and fixed prices are for both. `holidays_as_sunday` (default false): the Sunday surcharge is also charged on public holidays; 422 without `sunday_surcharge_minor`. `fixed_fares[]?` = `{city_place_id, price_minor, tolls_included}`: the price of rides that end in that place, instead of the calculated one; only places of the same city. `copy_to_city_ids[]` saves the same values in other cities, without fixed destination settings. Accept `toll_mode` (NONE by default, INCLUDED or ACTUAL). Reject unknown values with 422. Fixed `tolls_included=true` forces INCLUDED, otherwise inherit the fare mode. Reset ACTUAL to NONE for other cities on copy. Record the old and new modes in Superadmin logs. Require a source, finalization_method=CALCULATED and waiting_policy (TRAFFIC_PROXY or EXCLUDE for CITY_STEPS). Approved fixed destinations use FIXED. Activate immediately for new quotes only |
| 138 | `PATCH /superadmin/city-fares/{id}` | Fares | Only `is_active`: switch a vehicle type off in a city, or reactivate this version immediately after validating the configuration. Disable the previous version atomically. No scheduling |
| 139 | `POST /superadmin/city-fares/preview` | Fares | Prices unsaved fare values on the standard example and on `{pickup, dropoff}` if given (with the fixed price if it applies); returns the breakdown, effective `toll_mode` and rider notice using the same rules as #28 |
| 140 | `DELETE /superadmin/city-fares/{id}` | Fares | Deletes the fare of that city and vehicle type with all its versions; riders no longer see the type there. Booked rides keep their price |
| 141 | `GET /superadmin/customers` | Customers | Search by phone or name |
| 142 | `GET /superadmin/customers/{id}` | Customers | Profile, family members, payment methods (masked), bookings, unpaid fares, tickets |
| 143 | `PATCH /superadmin/customers/{id}` | Customers | `is_active` with `disabled_reason` (also safety bans); `phone` (lost number); `sign_out: true` ends the sessions (lost phone) |
| 144 | `GET /superadmin/bookings` | Bookings | Filters: `status`, `payment_status`, `payment_method`, `city_id`, `driver_id`, `from`, `to`, `live`, `stuck` |
| 145 | `GET /superadmin/bookings/{id}` | Bookings | Booker, passenger, every driver the ride had, vehicle, full timeline, route driven, fare breakdown, tolls with receipts, payment with each attempt, cash result, chats plus commission, IVA, earnings, payout IDs, disputes and refund history with Finance links. Refunds are read-only here |
| 146 | `POST /superadmin/bookings/{id}/close` | Bookings | **(K)** Closes a stuck trip `{reason, cash?, preview?, end_token?}` using #57 preview and commit rules for ACTUAL completion. Use a documented cash result or leave it PENDING. If reports conflict, record DISPUTED with the reported amount. Never infer payment |
| 147 | `GET /superadmin/payouts` | Finance | One list: the next payouts, calculated live, and every payout already created. Each row: `id` (an upcoming row uses the payee's ID), `payout_no` (empty until created), `cycle_label` (2027-W13, 2027-03), payee and type, fares, tolls, dues, net, date, account, status. Filters: `search` (payee or number), `cycle`, `status`, `payee_type=DRIVER\|ORGANIZATION`, `method`, `from`, `to`, `view` (UPCOMING, PROCESSING, HISTORY), `batch_id`, `disputed`. Return batch reference and breakdown by individual result, including count and amount. Preview rows use a distinct payee key, never a transfer ID |
| 148 | `GET /superadmin/finance/summary` | Finance | Require from, to. Return as_of, gross_rider_minor, verified_refunds_minor, net_rider_minor, commission_ex_iva_minor, outstanding_dues_minor, next_drivers, next_organizations, balance_minor?, balance_at?, shortfall_minor? |
| 149 | `GET /superadmin/payouts/{id}` | Finance | Amounts, account, each ride and due in it, dates (scheduled, sent, paid or failed), failure reason, Wompi reference, and the payout it replaces or that replaced it plus batch ID, individual provider reference, disputes and per-driver breakdown for fleets |
| 150 | `POST /superadmin/payouts/{id}/retry` | Finance | **(K)** WAITING_FUNDS: sends it now. FAILED: creates a new payout for that payee and sends it. Refused if the balance or the account isn't ready |
| 151 | `GET /superadmin/sos-alerts` | SOS | SOS alerts, open first |
| 152 | `PATCH /superadmin/sos-alerts/{id}` | SOS | `{status: ACKNOWLEDGED\|RESOLVED, resolution_note}` |
| 153 | `GET /superadmin/support-tickets` | Support tickets | All tickets with their messages. Filters: `category`, `status`, `waiting=true` (the user wrote last) |
| 154 | `POST /superadmin/support-tickets` | Support tickets | **(K)** Raises a ticket `{category, booking_id?, description, image_keys?}` |
| 155 | `PATCH /superadmin/support-tickets/{id}` | Support tickets | **(K)** `{status, resolution_note, image_keys?, response?, resolution_ref?, review_due_at?, commission_action?, verified_fare_minor?, cleared_total_minor?, proof_key?}`. `response` adds a message to the chat. RESOLVED closes the ticket for good |
| 156 | `GET /superadmin/logs` | Logs | `?actor_type=SUPERADMIN\|ORG_ADMIN\|CUSTOMER\|DRIVER&actor_id&action&from&to` |

### 2.6 Phase 1 operations and contract extensions

| # | Method and path | Who | Contract |
|---|---|---|---|
| 157 | `GET /help` | All roles | Spanish role-specific manuals and complaint instructions. Return {version, sections[]} |
| 158 | `GET /superadmin/finance/transactions` | Finance | Query and paginate ALL or RIDER movements including failed attempts. See Finance contract below |
| 159 | `GET /superadmin/finance/transactions/{id}` | Finance | Return movement, related attempts, booking, original and linked transfers, masked destination, refund history, remaining_minor, dispute IDs and allowed actions |
| 160 | `POST /superadmin/finance/transactions/{id}/disputes` | Finance | **(K)** {reason, ticket_id?, image_keys?}. Create or link a payment case for a receipt, refund or individual payout. Return ticket_id and status. Resolve with #155 |
| 161 | `POST /superadmin/finance/adjustments` | Finance | **(K)** Request or update a manual adjustment. Rider refunds originate exclusively in Rider Payments. See contract below |
| 162 | `POST /superadmin/booking-payments/{id}/reconcile` | SA | **(K)** 202 queues status lookup only. #145 shows all attempts, incident and adjustment history |
| 163 | `GET /uploads/status` | Upload owner | file_key query. Return {status,expires_at}. Require CLEAN and matching actor, owner, purpose and immutable version on attachment |
| 164 | `GET /account/deletion` | C, D | Return {status,reasons,remaining_minor,case_id}. Allow restricted access while pending. Revoke sessions after erasure |

**Binding changes to existing endpoints**

- #122–125 are embedded in Vehicle Categories. Any item can be optional, renamed or removed, including selfie and licence. Log changes, increment settings_version and publish app_settings.changed. Recheck active category and checklist on upload and submission. Reject stale or mismatched IDs with 422 DOCUMENT_REQUIREMENT_INVALID. Removed items stop blocking and sending alerts immediately. No named checklist item is mandatory in code. Only Superadmin decides complete driver and vehicle revisions. Licence number and accepted category remain separate driver checks.
- Require active mandatory items for new submissions. When a requirement becomes active and mandatory, notify existing approved holders and give 30 days for missing evidence. Optional items never block. Expiry changes apply as in Master §5.6. #12 and #31 return null without an active selfie on the approved application. Never substitute another document image.
- #45 and #78 require is_ev (true only for fully electric vehicles). #47 and #81 allow corrections subject to review. Return is_ev on vehicle details and ev_only on type reads. #115, #128 and dispatch enforce seat and EV rules alongside Superadmin approval. Recheck at acceptance. Hybrids can serve types with ev_only=false.

- #8 accepts TICKET_IMAGE and ADJUSTMENT_PROOF for authorized owners. #9 includes enabled methods, category UUIDs, requires_affiliation and routing_mode, teen_rides_enabled=false, filters and help version. Payment mode describes the installed integration and cannot be selected by clients. Only development builds may return MOCK. After cutover return WOMPI only.
- #36 and #61 allow one submission per side within 7 days of COMPLETED or ENDED_EARLY. Require integer stars from 1 to 5. The optional comment is a plain string, trimmed to remove surrounding whitespace, with at most 300 characters. Treat blank as absent.
- #36 records the booker's overall ride score for the final driver. feedback_tags is an optional array of distinct strings (default []). Allowed codes are friendly_driver, safe_driving, clean_vehicle, rude_behaviour, unsafe_driving, dirty_vehicle and poor_vehicle_condition. Tags and comment are independent. Reject invalid values with 422. Example without tags: `{"stars":4,"comment":"The pickup was easy."}`
- A ticket is a chat between the user and Superadmin. Both can write until Superadmin closes it with RESOLVED. A closed ticket can be read but never opened again: a message to it → 409 TICKET_CLOSED, and the user opens a new one. Each reply sends TICKET_UPDATED to a rider or driver, or an email to a company admin. Ticket creation, messages and #155 accept up to five clean, owned image keys per message via #8. #39, #66, #91 and #153 return authorized images and response history. #153 includes links to disputed movements. Notes and status edits alone never post money. Only the explicit #155 decisions below may settle cash commission or clear an early fare. Refunds require #161.
- #28 resolves each vehicle type to its category on the server. Remove CASH unless `allow_cash_payment` is true and all other rules allow it. Example with cash off and both digital methods available: `"allowed_payment_methods":["CARD","NEQUI"]`. #29 rereads the category before booking. A policy rejection requires a fresh quote and selection. Confirmed rides retain their method. All cash examples and recovery prompts require an eligible new booking.
- #28 accepts optional filters {vehicle_type_id, min_driver_stars}. Return eligible vehicles as anonymized options with model, class, driver rating and ETA. When a minimum is selected, only rated drivers meeting it qualify. Bind allowed_payment_methods for each option, filters, finalization_method, fare_minor, toll_mode, toll_notice_version, route_has_tolls, tolls_included, tolls_total_minor, total_minor and tariff to quote_token. #29 checks exact pins and requires the method in both the signed list and the current policy (422 PAYMENT_METHOD_NOT_ALLOWED). Reject a source on CASH. For digital require an owned ACTIVE source of the chosen type, otherwise 422 PAYMENT_SOURCE_NOT_ELIGIBLE. Verify the selected adult contact belongs to the booker and has current consent (422 PASSENGER_CONSENT_REQUIRED). No dispatch or collection on rejection. Reject teen contacts and bookings while disabled.
- #28, #29, #31 and #55 carry toll_mode (INCLUDED, NONE or ACTUAL), toll_notice_version and nullable route_has_tolls. Resolve the active fare as in #137. Set tolls_included true only for effective INCLUDED. At #29 recheck active coverage and fare availability. Preserve the signed base and city_fare_id until the original five-minute expiry despite price-only edits. Reject changed effective toll mode or notice version with 409 QUOTE_INVALID before booking. Refresh and reconfirm. Freeze the effective mode at booking. Only ACTUAL with consent makes receipts submitted through #58 eligible for extra charges at normal closure. Evidence alone never changes the price. Reject unsupported routes with TOLL_UNPRICED. True means detected, false means none expected, null means unknown. The advisory never sets a price or establishes eligibility.
- At #28/#29 total_minor and quoted_fare_minor represent the base, tolls_total_minor is zero. Label ACTUAL as base plus actual documented tolls. During the trip provisional_total_minor = base + eligible receipts. At completion total_minor = final_fare_minor + frozen tolls_total_minor. Never add a toll already included. Keep old debts separate.
- #57/#146 ACTUAL preview signs booking, performer, termination reason, eligible IDs and amounts, policy revision and totals for five minutes. Check again under lock. Reject a stale preview with 409 TOLL_PREVIEW_CHANGED and no collection. Refresh with a new key. Commit once and return the stored result on replay. For NONE and INCLUDED allow direct completion with zero extras. Late proof cannot increase any payment.
- For positive ACTUAL cash totals or priced early stops, commit with end_token and no cash field. Return the terminal status, frozen total and cash_status=PENDING. Release the driver. After collection the assigned driver repeats #57 with the same terminal status, cash and a new key. For ENDED_EARLY repeat the original reason. Only the cash result may change. Recover the saved result from #55 on reconnect. For ordinary known fixed cash, submit the result at completion. #146 may record a verified report. No cash report on digital, zero or unresolved fares.
- FULL equals total, SHORT is positive below total, REFUSED is zero and DISPUTED records a nonnegative reported amount. Lock the ride, record once and create dues only on FULL or verified resolution. Short, refused or disputed results open or reuse one review case. Replays return the existing result. Reject conflicting reports with 409 CASH_ALREADY_RECORDED. After 30 minutes pending, open one follow-up case. Never assume refusal or ask for cash again.
- #37 settles oldest debt first. Wait for confirmed success before #29. Never retry a 409 with changed input under a completed key. Requote on expiry and obtain confirmation. After 20 seconds an eligible adult can separately choose cash if permitted for the new booking. A late approval only settles the referenced debt.
- #119 and #127 generate immutable UUIDs. Use IDs for references, never names. No code input. Each category controls cash, affiliation and routing_mode (CAR by default or MOTORBIKE). After filtering inactive entries, #28 requests one route per distinct eligible mode for the same pins. Each option carries routing_mode, distance_m, duration_s, static_duration_s and nullable route_has_tolls. Only single-mode responses may repeat shared route fields at the top level. Price separately by type. #139 uses only the selected type’s mode. Bind the selected mode and route to the token. Omit unsupported modes. If none have route coverage return 422 ROUTE_UNAVAILABLE. #29 rejects a changed mode with QUOTE_INVALID.
- #120 is_active=false removes the category from #9 and #28. Reject new registrations, #29, #32, going on duty and #53 acceptance for this category with 409 CATEGORY_INACTIVE. One driver retains one category after submission. Recheck under lock at commit. Close OPEN offers and cancel SEARCHING or RETRY_AVAILABLE bookings as SYSTEM with reason CATEGORY_INACTIVE and no charge. Publish offer.closed, booking.changed, driver.duty.changed and app_settings.changed as applicable.
- A committed assignment wins over a later switch. Allow normal ASSIGNED, ARRIVED and IN_PROGRESS actions, including settlement. If #56 releases while inactive, return CANCELLED without charge or redispatch. Idle drivers go off duty immediately, busy drivers after their ride ends or is released. Reactivation restores eligible options, never cancelled work or duty automatically.
- #45/#47 and #78/#81 collect affiliated_company_name, affiliated_company_nit and operating_card_number only when requires_affiliation is true. Require the three values and validate NIT format on submission. Otherwise hide them and store null. No field review actions or separate affiliation checks during dispatch.
- #42/#47/#75/#81 accept submit=true for initial and updated applications. A direct driver’s initial submission can send both together, with separate revision IDs. Return revision_id, status and review_note for the latest submission alongside the current approval on driver and vehicle details. #108/#114 return the complete submitted revision and current approved version. #109 and #115 accept one decision (APPROVED or REJECTED) per pending revision. Require one note for rejection. Reject field or document decisions with 422. Reject a stale revision with 409 APPLICATION_CHANGED. Unchanged files carry forward. Replacements, including uploads by Superadmin, take effect only upon approval of the full revision. Retain the previous approval during review or rejection subject to expiry. Notify once per decision.
- Change of taxi (direct drivers): one taxi in use and at most one waiting (409 VEHICLE_REQUEST_OPEN). The old taxi keeps working until the driver switches with #49; if the new one is rejected, nothing changes. If requested, Superadmin reviews the control card for the new pairing even within the same company.
- A company vehicle can have several drivers, one On Duty at a time. The others get the blocker VEHICLE_IN_USE until that driver goes Off Duty. Rating, earnings, dues and blocks belong to each driver; an expired vehicle document stops them all.
- **Already registered.** A value that must be unique is checked each time someone enters or changes it: driver's phone (#72, #75, #109), driver's ID number (#42, #72, #75), plate (#45, #47, #78, #81), rider's new phone (#19, #143), company NIT (#100, #102), company admin's email (#70, #100, #102), and the names Superadmin creates (#119, #123, #124, #127, #128, #132–#135). ID number and plate are checked again when the application is sent, because one never sent holds neither. If it exists → 409 ALREADY_REGISTERED with every repeated field at once. It never says who has it; only Superadmin also gets the existing record's id. The screens show the message under the field with **Open a support ticket** (category ACCOUNT). At sign-in (#2) a known phone simply signs in, and one phone can be both a rider and a driver.
- #57 and #146 return {status,settlement_status,total_minor,payment,cash_status,cash_collected_minor,ticket_id}. Normal and stuck closures freeze the final breakdown atomically and return final_fare_minor and tolls_total_minor. Safety and no-show total zero. For a rider-requested early stop use a one-time preview priced as in [Master 6.1](Inredi_Master_v1.md#61-cities-vehicle-types-and-fares), never above the quoted base and without tolls. If the saved route is too incomplete to price, close in REVIEW with a FARE_REVIEW case and no collection until resolved. #57 uses {status:"IN_PROGRESS",checkin:true} for an existing prompt only. Initial start requires PIN.
- #135 and all publication paths verify active coverage, direction, price and toll terms. #139 previews the same breakdown.
- #155 **(K)** accepts response, resolution_ref and review_due_at. Resolving a cash discrepancy requires commission_action and verified_fare_minor. Notes need neither. KEEP_UNDER_REVIEW stays IN_REVIEW. FULL requires full verified fare, PARTIAL a positive lower amount, WAIVE zero. Use CHARGE_FULL and CHARGE_PARTIAL on the wire. For unresolved early stops require cleared_total_minor and proof, keep it between zero and the quoted base, then clear the fare once under lock and use the normal settlement path. A ticket note alone cannot move money.
- On deletion stop new work, retain settlement status access and open a final case if needed. Complete only after verified settlement. #109 and #102 accept payout_account.reverify_previous=true after rejection. Changes hold unsent payouts including retries.


### Finance contract for Superadmin

- #148 and #158 use Bogotá calendar dates [from, to). Return COP minor units. Group by confirmed movement time for cash flows and recognition time for earned commission. Deduct only verified returns to the payer of Inredi receipts. Exclude driver-held cash, internal offsets, dues receipts and transfers from net rider collections. Commission includes recognized cash commissions, subtracts stored IVA and reverses only approved net commission corrections.
- Use null for unknown balance or shortfall. Each forecast returns {run_at, net_minor, recipient_count, held_count, held_minor, carried_minor}. Use #147 eligibility at the next cutoff regardless of date filters. Count distinct positive eligible recipients after netting, direct drivers weekly and organizations monthly. Funding status is separate.
- #158 accepts scope=ALL or RIDER, search, from, to, method, kind, status, disputed, batch_id and cursor. Search by internal or provider ID, booking, batch or party. Return {items, next_cursor}. Each item includes id, kind, direction (IN, OUT or NONCASH), amount_minor, status, effective_at?, created_at, method, party, booking_id?, batch_id?, provider_ref?, parent_id?, disputed and affects_cash. Show unconfirmed attempts by creation date. Use one row per individual movement, never add a batch total as a transfer. RIDER includes original receipts, attempted charges and their returns.
- #161 REQUEST accepts {action, type, reason, responsible_party, ticket_id?, mode?, amount_minor?, attempt_id?, booking_id?, payout_id?}. Digital REFUND takes a successful attempt_id. CASH_REFUND takes a confirmed cash toll case booking_id. FULL reserves all remaining value. PARTIAL requires a positive amount within the remaining limit. Link or create a ticket. Other types are TOLL_CREDIT against a verified booking difference and FINAL_SETTLEMENT against a payout, each with a positive amount. Return 201 {adjustment_id, status, amount_minor, remaining_minor}. Never send money on request.
- #161 UPDATE accepts {action, adjustment_id, status, external_ref?, proof_key?, reason?, commission_reversal_minor?, iva_reversal_minor?, payee_reduction_minor?}. REQUESTED moves to PROCESSING or REJECTED. PROCESSING moves to VERIFIED (UI Completed) with unique reference and proof, or FAILED with confirmed failure evidence. Require reasons for rejection or failure. Keep unknown results PROCESSING. Return 200 with current adjustment and remaining amount. Reject conflicts or excess reservations with 409, invalid targets with 422 and unauthorized access with 403. Replay identical keys safely. Only VERIFIED posts a movement. See schema for allocation limits.
- Use the original verified channel when available. No arbitrary saved source or automated refund in Phase 1. Booking and support responses expose read-only links. #162 checks existing payment status only. Superadmin controls city availability through #133 and individual external destinations through #135. Check active coverage at quote and booking, including after a configuration change. Dashboard, analytics and CSV are Phase 2.


## 3. Main examples

**Rider Payments · manual partial refund (#161)**

For a COP 30,000 receipt, reserve COP 5,000. Amounts below use hundredths of COP. Use a fresh idempotency key per action and reuse that key on retries.

```json
{"action":"REQUEST","type":"REFUND","attempt_id":"at_01","mode":"PARTIAL","amount_minor":500000,"reason":"Verified toll difference","responsible_party":"INREDI"}
```

```json
{"adjustment_id":"adj_01","status":"REQUESTED","amount_minor":500000,"remaining_minor":2500000}
```

```json
{"action":"UPDATE","adjustment_id":"adj_01","status":"PROCESSING"}
```

After the external return is confirmed, record the proof. The original receipt stays unchanged.

```json
{"action":"UPDATE","adjustment_id":"adj_01","status":"VERIFIED","external_ref":"return-015","proof_key":"proof/015.jpg"}
```


**Upload a document file** `POST /uploads`
```json
{"purpose": "VEHICLE_DOCUMENT", "owner_id": "v_01", "content_type": "application/pdf", "size_bytes": 482113}
```
```json
{"file_key": "vehicles/v_01/5f1c….pdf", "upload_url": "https://inredi-dev-files.s3.amazonaws.com/",
 "fields": {"key": "vehicles/v_01/5f1c….pdf", "Content-Type": "application/pdf", "policy": "…", "x-amz-signature": "…"},
 "expires_at": "2026-12-21T02:40:00Z"}
```

**Register a taxi that belongs to someone else** `POST /driver/vehicle`
```json
{"plate": "ABC123", "brand": "Kia", "line": "Picanto", "is_ev": false, "first_registered_on": "2023-03-01", "seats": 4,
 "affiliated_company_name": "Taxis del Valle S.A.", "affiliated_company_nit": "900123456-8", "operating_card_number": "1234567",
 "is_owned_by_driver": false, "owner_name": "María Gómez", "owner_id_type": "CC", "owner_id_number": "43000000"}
```
```json
{"id": "v_01", "status": "DRAFT", "plate": "ABC123", "brand": "Kia", "is_owned_by_driver": false}
```

**A plate that is already registered** `POST /driver/vehicle` → 409
```json
{"code": "ALREADY_REGISTERED", "message": "Esta placa ya está registrada en Inredi. Si crees que es un error, abre un ticket de soporte.",
 "details": {"fields": ["plate"]}}
```

**Save a Nequi account** `POST /rider/payment-sources`
```json
{"type": "NEQUI", "phone": "+573001234567", "acceptance_token": "eyJ…", "personal_data_token": "eyJ…"}
```
```json
{"id": "ps_02", "type": "NEQUI", "phone": "+57300•••4567", "status": "PENDING"}
```

**Quote** `POST /rider/quotes`
```json
{"pickup": {"lat": 6.2088, "lng": -75.5675, "address": "Parque Lleras, El Poblado"},
 "dropoff": {"lat": 6.2518, "lng": -75.5636, "address": "Parque Bolívar, Centro"}}
```
```json
{"city": {"id": "c_med", "name": "Medellín"}, "route_has_tolls": false, "distance_m": 5000, "duration_s": 1260, "static_duration_s": 900,
 "pending_fares": [{"booking_payment_id": "bp_07", "amount_minor": 3000000, "ride_date": "2026-03-12"}],
 "options": [
  {"vehicle_type": {"id": "vt_taxi", "name": "InRedi Taxi", "capacity": 4}, "eta_s": 240, "routing_mode":"CAR", "distance_m":5000, "duration_s":1260, "static_duration_s":900, "route_has_tolls":false,
   "allowed_payment_methods":["CASH","CARD","NEQUI"],"finalization_method":"CALCULATED","toll_mode":"NONE","toll_notice_version":"v1","fare_minor": 1970000, "tolls_included": false, "tolls_total_minor":0,"total_minor":1970000,"tariff_label": "MED-TAXI-2026",
   "breakdown": {"starting": 590000, "distance": 1200000, "waiting": 180000, "minimum": 830000,
                 "surcharges": [], "subtotal": 1970000, "total": 1970000},
   "quote_token": "eyJ…", "expires_at": "2026-12-21T02:35:00Z"}]}

```

**Fixed destination fixture** (separate test quote for José María Córdova, with tolls included.)
```json
{"routing_mode":"CAR", "distance_m":24400, "duration_s":2280, "static_duration_s":2100, "vehicle_type": {"id": "vt_taxi", "name": "InRedi Taxi", "capacity": 4}, "eta_s": 240,
 "allowed_payment_methods":["CASH","CARD","NEQUI"],"finalization_method":"FIXED", "toll_mode":"INCLUDED","toll_notice_version":"v1","route_has_tolls":true,"fare_minor": 13200000, "tolls_included": true, "tariff_label": "MED-TAXI-2026",
 "tolls_total_minor":0,"total_minor":13200000,
 "breakdown": {"fixed_fare": {"place": "Aeropuerto José María Córdova", "amount": 13200000}, "total": 13200000},
 "quote_token": "eyJ…", "expires_at": "2026-12-21T02:35:00Z"}
```

**A point outside the allowed areas** `POST /rider/quotes` → 422
```json
{"code": "CITY_NOT_AVAILABLE", "message": "Todavía no llegamos a este destino. Mueve el pin o elige otro lugar.",
 "details": {"point": "DROPOFF"}}
```

**Book for a family member, paid with Nequi** `POST /rider/bookings` after the passenger's consent, with an active Nequi account and no older unpaid fare.
```json
{"quote_token": "eyJ…", "rider": "FAMILY_MEMBER", "customer_family_member_id": "f_01", "payment_method": "NEQUI", "customer_payment_source_id": "ps_02"}
```
```json
{"id": "b_01", "status": "SEARCHING", "rider": "FAMILY_MEMBER", "passenger_type": "OLDER_ADULT", "quoted_fare_minor": 1970000, "toll_mode":"NONE","toll_notice_version":"v1","route_has_tolls":false,"fare_minor":1970000,"total_minor":1970000,"tolls_included":false,"tolls_total_minor":0,"payment_method": "NEQUI", "search_wave": 1}
```

**Share a ride for a family member** (part of `GET /rider/bookings/b_01` once a driver is assigned)
```json
{"share": {"url": "https://<host>/t/9f3c…",
           "text": "Tu viaje con Inredi: Carlos Pérez, Kia Picanto, placa ABC123. PIN para el conductor: 4821. Síguelo en vivo: https://<host>/t/9f3c…"}}
```

**ACTUAL ride b_02**. All amounts are centavos. The rider sees COP 30,000 plus actual tolls and agrees before dispatch.
```json
{"allowed_payment_methods":["CASH","CARD","NEQUI"],"finalization_method":"CALCULATED","fare_minor":3000000,"route_has_tolls":true,"toll_mode":"ACTUAL","toll_notice_version":"v1","tolls_included":false,"tolls_total_minor":0,"total_minor":3000000,"quote_token":"q2"}
```

**Accept the notice** at #29.
```json
{"quote_token":"q2","rider":"SELF","payment_method":"CASH","accept_actual_tolls":true}
```

**Add a toll** at #58 after the clean upload. Only the provisional total changes.
```json
{"amount_minor":1200000,"receipt_file_key":"tolls/b_02/77a0.jpg"}
```
```json
{"id":"bt_02","status":"ELIGIBLE","ticket_id":null,"provisional_total_minor":4200000,"total_changed":false}
```

After a second eligible receipt of 800000, preview #57 with `{"status":"COMPLETED","preview":true}`. Confirm the returned snapshot with a fresh idempotency key.
```json
{"final_fare_minor":3000000,"tolls_total_minor":2000000,"total_minor":5000000,"toll_ids":["bt_02","bt_03"],"end_token":"e2","expires_at":"2026-12-21T03:10:00Z"}
```
```json
{"status":"COMPLETED","end_token":"e2"}
```
The server freezes the amount and releases the driver.
```json
{"status":"COMPLETED","total_minor":5000000,"cash_status":"PENDING","cash_collected_minor":null}
```
Once COP 50,000 has been received, use #57 with a new key. Retry the same report with its own key if the response is lost.
```json
{"status":"COMPLETED","cash":{"status":"FULL","collected_minor":5000000}}
```

**End a card or Nequi trip with NONE or INCLUDED tolls** `POST /driver/bookings/b_01/status`
```json
{"status":"COMPLETED"}
```
```json
{"id": "b_01", "status": "COMPLETED", "settlement_status":"CLEARED", "final_fare_minor": 1970000, "tolls_total_minor": 0, "total_minor": 1970000,
 "commission_minor": 295500, "commission_iva_minor": 47181, "payment": {"status": "PROCESSING"}}
```

**Add a city** `POST /superadmin/cities`, with a result of `GET /superadmin/map-search?q=Medellín, Antioquia`
```json
{"map_ref": "R1343264"}
```
```json
{"id": "c_med", "name": "Medellín", "department": "Antioquia", "map_ref": "R1343264", "area_updated_at": "2027-01-11T15:00:00Z",
 "test_addresses": [], "places": [], "is_active": false}
```

**Save a fare version** `POST /superadmin/city-fares`
```json
{"city_id":"c_med","vehicle_type_id":"vt_taxi","tariff_label":"MED-TAXI-2026","source":"Medellín taxi tariff 2026","finalization_method":"CALCULATED",
 "pricing_model":"CITY_STEPS","starting_minor":590000,"distance_step_m":82,"distance_price_minor":20000,
 "waiting_step_s":60,"waiting_price_minor":30000,"minimum_minor":830000,"rounding_minor":10000,
 "waiting_policy":"TRAFFIC_PROXY",
 "airport_surcharge_minor": null, "night_surcharge_minor": null, "night_from": null, "night_to": null, "sunday_surcharge_minor": null, "holidays_as_sunday": false,
 "toll_mode": "NONE",
 "fixed_fares": [{"city_place_id": "cp_01", "price_minor": 13200000, "tolls_included": true}]}
```
```json
{"id": "cf_09", "version_no": 2, "is_active": true, "replaced_id": "cf_01"}
```

**Payouts list** `GET /superadmin/payouts` (one upcoming, one created)
```json
{"page": 1, "total": 2, "items": [
  {"id": "d_07", "payout_no": null, "cycle": "WEEKLY", "cycle_label": "2027-W13", "payee": {"type": "DRIVER", "name": "Felipe Castañeda"},
   "fares_minor": 28460000, "tolls_minor": 2460000, "dues_minor": 300000, "amount_minor": 30620000,
   "destination": "Nequi •••• 4321", "scheduled_at": "2027-03-29T14:00:00Z", "status": "SCHEDULED"},
  {"id": "po_01", "payout_no": 311, "cycle": "MONTHLY", "cycle_label": "2027-02", "payee": {"type": "ORGANIZATION", "name": "TransAndes"},
   "fares_minor": 210000000, "tolls_minor": 9000000, "dues_minor": 4500000, "amount_minor": 214500000,
   "destination": "Bancolombia •••• 8890", "scheduled_at": "2027-03-01T14:00:00Z", "status": "PAID"}]}
```

**Go On Duty refused** `PUT /driver/duty` → 403
```json
{"code": "DUTY_BLOCKED", "message": "No puedes conectarte todavía",
 "details": {"blockers": [{"code": "VEHICLE_DOCUMENT_EXPIRED", "document": "SOAT", "expiry_date": "2026-12-01"},
                          {"code": "DUES_OVERDUE", "amount_minor": 4500000}]}}
```

## 4. Main error codes

| Code | When |
|---|---|
| CITY_NOT_AVAILABLE | A point outside the allowed areas. `details.point`: PICKUP or DROPOFF |
| CITY_TEST_FAILED | A city turned on, or a new area, while a test address fails (`details` lists them) or there are fewer than 3 |
| CITY_NOT_READY | A city turned on without an active fare |
| AREA_INVALID | An uploaded area that isn't a closed area, isn't in Colombia or covers another active city |
| MAP_SEARCH_UNAVAILABLE | OpenStreetMap doesn't answer: try later or upload an area file |
| NO_VEHICLE_TYPES | No active category, type and fare combination matches the city and filters |
| CATEGORY_INACTIVE | 409. Stop registration or dispatch and reload available options. Existing assignments follow §2.6 |
| ROUTE_UNAVAILABLE | 422. No eligible routing mode has coverage for these pins |
| QUOTE_EXPIRED, QUOTE_INVALID | Token expired, altered or invalidated by changed toll terms. Refresh and reconfirm |
| TOTAL_CHANGED | Preview expired or its amounts changed. Preview again |
| LIVE_BOOKING_EXISTS | The rider (self or family member) already has a live booking |
| PAYMENT_METHOD_NOT_ALLOWED | 422. Refresh the quote and select a permitted payment method before dispatch |
| UNPAID_FARE | Booking with a card or Nequi while an old fare is UNPAID. `details` has the fares and amounts. Pay them first, or book with cash if permitted |
| PAYMENT_SOURCE_NOT_ACTIVE | The card or Nequi account is not ACTIVE (a Nequi account still PENDING, or DECLINED) |
| PAYMENT_SOURCE_NOT_ELIGIBLE | 422. The card or Nequi account isn't the rider's, isn't ACTIVE or isn't of the chosen method |
| PASSENGER_CONSENT_REQUIRED | 422. The family member isn't the rider's or has no current consent |
| PAYMENT_SOURCE_BLOCKED | The card or Nequi account was declined twice; use another eligible method. Cash only for a permitted new booking |
| TEEN_DISABLED | 422. Unaccompanied teen rides disabled |
| TOLL_UNPRICED | 422. This route can't be priced |
| TOLL_CONSENT_REQUIRED | 422. Show the actual toll notice and request explicit acceptance |
| TOLL_PREVIEW_CHANGED | 409. Refresh the expired or changed preview before settlement |
| ACCOUNT_HOLD | 409. Payout change or verification pending |
| FILE_NOT_READY | 409. Attachment unavailable or unverified |
| PAYOUT_METHOD_NOT_ALLOWED | A company tried a Nequi payout account (bank only), or a fleet driver tried to add a payout account |
| PIN_INVALID, PIN_LOCKED | Wrong PIN; 5 wrong tries lock it for 1 minute |
| OFFER_TAKEN, OFFER_EXPIRED | Another driver won, or 15 s passed |
| DUTY_BLOCKED, DRIVER_NOT_ELIGIBLE | `details.blockers` lists every reason |
| VEHICLE_TYPE_MISMATCH | A vehicle type the vehicle doesn't fit |
| TERMS_NOT_ACCEPTED | A rider's sign-up, a direct driver's application or a company admin's first sign-in was sent without `accept_terms` |
| PROFILE_INCOMPLETE | A rider tried to book before sending the sign-up form |
| PASSWORD_CHANGE_REQUIRED | The company admin still has the temporary password |
| SESSION_ENDED | Signed out, replaced by another phone, or ended by Superadmin: sign in again |
| TOO_MANY_ATTEMPTS | 429. Too many codes asked, or 5 wrong passwords. `details.retry_after_s` says how long to wait |
| IDEMPOTENCY_KEY_REQUIRED, IDEMPOTENCY_KEY_REUSED | A **(K)** endpoint without the header, or the same key with another body |
| CODE_INVALID | Wrong or expired SMS or email code; after 5 wrong tries a new code is needed |
| NIT_INVALID | The NIT's check digit is missing or wrong |
| MANAGED_BY_ORGANIZATION | A fleet driver tried to change details, documents or a vehicle that the company admin manages |
| LICENCE_CATEGORY_NOT_ACCEPTED | Licence category not allowed for the vehicle category |
| APPLICATION_CHANGED | 409. Reload the latest application revision before deciding |
| ALREADY_REGISTERED | 409. A phone, ID number, plate, NIT, email, code or name that another record already has. `details.fields` lists them. The user can open a support ticket |
| VEHICLE_REQUEST_OPEN | 409. The driver already has a taxi waiting: finish or withdraw it first |
| TICKET_CLOSED | 409. The ticket is closed: open a new one |
| DOCUMENT_REQUIRED | Submitting without a required document (also the owner's permission for a vehicle that belongs to someone else) |
| EXPIRY_DATE_REQUIRED | A document that needs an expiry date was sent without one |
| UPLOAD_NOT_ALLOWED | The caller may not upload for that `owner_id`, or the purpose doesn't match |
| IN_USE | Deleting a record still in use: `details` says what uses it (drivers, vehicles, vehicle types, fares, a live ride, money not paid out) |
| DOCUMENT_REQUIREMENT_INVALID | Inactive, unknown or wrong category or checklist. Reload #9 before retrying |
| TOLL_RECEIPT_REQUIRED | #58 needs a bill photo. This error never blocks trip closure |
| CASH_ALREADY_RECORDED | 409. The cash result was already reported with another answer |
| ALREADY_RECORDED | A toll receipt or a bank reference that was already used |
| DUES_CHANGED / DUES_PENDING | 409. Refresh the balance or follow the existing pending payment. Never submit a second charge |
| PAYMENT_IN_PROGRESS | Paying a fare, or booking with a card or Nequi, while a new attempt for an old unpaid fare has no final answer yet. After 20 seconds the app offers cash only if allowed for the new booking |
| WOMPI_UNAVAILABLE | 503. Wompi doesn't answer while saving a payment method: try again |
| INVALID_TOLL_EVIDENCE | Invalid owner, file or booking state. Never change the fare |
| INSUFFICIENT_FUNDS | Retrying a payout while the Wompi balance doesn't cover it |
| STATUS_NOT_ALLOWED | The booking or record can't move to that status now |

**Duty blockers:** ACCOUNT_DISABLED, TERMS_NOT_ACCEPTED, DRIVER_NOT_APPROVED, VEHICLE_NOT_APPROVED, DRIVER_DOCUMENT_EXPIRED, VEHICLE_DOCUMENT_EXPIRED, REQUIRED_DOCUMENT_MISSING, CATEGORY_INACTIVE, CITY_NOT_ACTIVE, ORGANIZATION_DISABLED, NO_VEHICLE_ASSIGNED, VEHICLE_DISABLED, VEHICLE_IN_USE, NO_VEHICLE_TYPES, DUES_OVERDUE, DUES_OVER_LIMIT, POSITION_STALE. Return application_review_pending on the driver or vehicle when an update awaits review.

## 5. Realtime events (WebSocket)

Connect to `wss://<host>/ws` (served by the same FastAPI app), then send `auth` with a ticket from `POST /realtime/ticket`. Frames are `{"event": "…", "data": {…}, "sent_at": "…"}`. After a reconnect the app re-reads state with the booking detail or `me` endpoint of its app. The public live-map page polls `GET /t/{token}` every 5 seconds instead.

| Event | Direction | Sent to | Data |
|---|---|---|---|
| `auth` | app → server | — | `{ticket}` |
| `ready` | server → app | Caller | `{heartbeat_s: 20}` |
| `ping` / `pong` | both | — | Keep-alive every 20 s |
| `driver.location` | app → server | — | `{lat, lng, accuracy_m, heading, speed, recorded_at, booking_id?}` every 10 s on duty, 4 s on a trip. Without signal the app keeps the points of a trip and sends them later: an old one never moves the live position, but completes the saved route |
| `driver.duty.changed` | server → app | Driver | `{on_duty, reason}` (e.g. DOCUMENT_EXPIRED, REQUIRED_DOCUMENT_MISSING, DUES_BLOCK, NO_GPS) |
| `offer.created` | server → app | Driver | Offer with vehicle type, pickup, drop-off, fare, `total_minor`, `toll_mode`, `tolls_total_minor`, `route_has_tolls`, `tolls_included`, payment method, rider rating, `passenger_type`, `expires_at` |
| `offer.closed` | server → app | Driver | `{offer_id, reason}` |
| `booking.changed` | server → app | Customer, driver | Booking with its new `status`, toll_mode, provisional_total_minor, receipt status changes, frozen breakdown at closure, total and payment status (search, trip, payment and cash results) |
| `booking.location` | server → app | Customer | Driver position while ASSIGNED, ARRIVED or IN_PROGRESS |
| `message.created` | server → app | Customer, driver | New chat message |
| `payment_source.changed` | server → app | Customer | `{id, type, status}` when a Nequi account is approved or declined, or a source is blocked |
| `sos.changed` | server → app | Superadmin portal | SOS alert opened, acknowledged or resolved (portal plays a sound while OPEN) |
| `notification.created` | server → app | Customer or driver recipient only | New mobile inbox item |
| `app_settings.changed` | server → app | All connected apps | `{settings_version}`; the app reloads `GET /app-settings` |
| `error` | server → app | Caller | `{code, message}`. SESSION_ENDED also closes the connection |

## 6. Wompi webhooks

1. The signature is checked with Wompi's events secret. A wrong one gets 401 and nothing is saved.
2. The message is saved in `webhook_events` and answered 200. The same message again changes nothing.
3. The worker processes it: finds our reference, checks **amount and currency**, and moves the record forward, never back. If that fails, it is tried again; Wompi doesn't have to send it twice.

A message that arrives late, twice or in another order gives the same result. During development the temporary mock sends its results through the same steps.

**`POST /webhooks/wompi`** (payments)

| Wompi event | Effect |
|---|---|
| `transaction.updated`, ride charge APPROVED | Attempt → APPROVED, `booking_payments` → PAID, create earnings once unless already guaranteed (available 48 h later) |
| `transaction.updated`, DECLINED | Attempt → DECLINED, payment → UNPAID, rider notified, source `decline_count` + 1 |
| `transaction.updated`, ERROR or VOIDED | Reconcile first. Definitive nonpayment becomes UNPAID. A reversal after payment opens a case and freezes further collection pending review |
| Amount or currency different from ours, or a fare paid twice | The payment doesn't change; a PAYMENT ticket opens for Superadmin |
| `transaction.updated`, dues reference | Route separately from rider attempts. Verify signature, environment, amount, COP and reference. APPROVED settles reserved dues once. Definitive nonpayment releases them. Keep uncertain or mismatched results reserved for reconciliation and review |
| `nequi_token.updated` | Nequi account APPROVED → the server creates the Wompi payment source → ACTIVE; DECLINED → DECLINED. Rider notified (`payment_source.changed`) |

**`POST /webhooks/wompi-payouts`** (payouts)

| Wompi event | Effect |
|---|---|
| `payout.updated` | Batch status only. Reconcile member transfers individually |
| `transaction.updated` | Match payout transfer ID and amount. Confirmed success settles reserved amounts once. Definitive failure releases reservations. Unknown stays reserved |

#### In-app dues and settlement contract

- #62 and #64 require a direct driver. #88 and #90 require the organization admin. Derive the payee from the session. Fleet drivers cannot pay company dues. #106 and #111 are Superadmin reads only.
- #62 and #88 return `eligible_minor, open_dues_minor, reserved_dues_minor, offset_minor, payable_minor, carry_minor, transfer_minor, due_at, pending_payment_id, transactions[], next_cursor`. Each transaction includes `id, kind, amount_minor, status, occurred_at, reference` with kinds EARNING, COMMISSION_DUE, OFFSET, DUES_PAYMENT or PAYOUT. Amounts are positive magnitudes. History filters never limit the settlement query.
- Across all cycles let E be available unpaid earnings excluding payout reservations and D be open dues less reservations. Offset = min(E,D). Payable = D minus offset. Net = E minus offset. Carry a positive net below 2,000,000 COP minor units unless final. Otherwise transfer the positive net subject to holds. Return zero transfer for a full offset or shortfall. The forecast does not post entries. #147 and #148 use the same rules.
- #64 and #90 accept `{amount_minor, method, acceptance_token, accept_personal_auth, card_token?, phone_number?}` with Idempotency-Key. CARD takes only a fresh card token and NEQUI only a registered 10-digit Colombian mobile number as method detail. Never accept raw card data. Under the payee lock require the current full positive payable amount. Reject a changed quote with DUES_CHANGED and a competing attempt with DUES_PENDING. Replay the original result for the same key and request.
- Return 202 with `{payment_id, reference, amount_minor, status, next_action}`. Status is CREATED, SENT, UNKNOWN, PAID or FAILED. Next action is APPROVE_IN_NEQUI, WAIT or NONE. Refresh #62 or #88 on return or notification. For COP 15,000 send 1500000. Never mark paid from the client. #16 and reconciliation finalize the same attempt.
- After the first uncovered notice, preserve the seven-day deadline across retries. Block new duty on overdue uncovered dues or above the COP 100,000 cap per direct driver or per active fleet driver in aggregate. A pending collection cannot clear a blocker. Recheck on settlement.

## 7. Background jobs

The API calls Wompi directly only for acceptance data and to save a card or Nequi account. The payout worker refreshes the balance before submission. Charges and payouts are always sent by the worker, from `outbox_events`. The full list of what runs where is in the [backend codebase plan](backend_codebase_plan.md#5-workers-and-beat).

| Job | Runs on | When | What it does |
|---|---|---|---|
| `send_push`, `send_sms`, `send_email` | Worker | On demand | FCM and inbox only for C/D. Onurix SMS only for phone OTP and customer SOS contacts. SMTP email to OA/SA for account and operational events per Master §6.8. No portal inbox or push. OA/SA receive 403 on #13 and #14 |
| `next_wave` | Dispatch worker | 15 s after each wave | Starts the next wave or moves the booking to RETRY_AVAILABLE; if every driver of a wave declines, the next wave starts at once. A timer of an older attempt or wave does nothing |
| `close_search` | Dispatch worker | 30 s after RETRY_AVAILABLE | Closes the booking as NO_DRIVER if the rider didn't search again |
| `sos_alert` | Dispatch worker | At once | Immediately publish sos.changed to Superadmin with sound and independently queue Superadmin email. Only customer SOS sends Onurix SMS to up to five emergency contacts |
| `charge_payment`, `charge_dues`, `send_payout`, `process_webhook` | Worker | At once | Sends a charge or payout saved before; processes a saved Wompi message |
| `scan_upload`, `delete_files` | Worker | On demand | Checks an uploaded file's real content, type and size (CLEAN or REJECTED); erases the files of a deleted account |
| `outbox_sweep` | Beat → dispatch worker | Every 10 seconds | Queues again every saved event that is late, for example after a restart of Redis or a worker |
| `reconcile_wompi` | Beat → worker | Every 5 minutes | Payment attempts SENT over 5 minutes ago without a final answer, Nequi accounts PENDING for over 10 minutes, payouts not final, unresolved dues attempts: asks Wompi and moves each record forward. Never charges twice. No answer after 30 minutes: opens a case |
| `stuck_trips` | Beat → worker | Every 5 minutes | Sends "Did your trip end?" after 3× planned time + 60 minutes, or 30 minutes without GPS; ends the duty of drivers without a trip and without GPS for 10 minutes; opens one case when a cash ride has no cash report 30 minutes after its end |
| `unpaid_guarantee` | Beat → worker | Hourly | Remind on days 1, 3 and 6. On day 7 check the guarantee rules of [Master 6.5](Inredi_Master_v1.md#65-payments) before the credit. Recheck exceptions |
| `dues` | Beat → worker | Hourly | Recheck uncovered balances, first notices, deadlines and duty eligibility. Apply the cap immediately on balance changes |
| `activate_accounts` | Beat → worker | Hourly | Starts using an approved payout account 48 h after it was added |
| `review_cases` | Beat → worker | Hourly | Escalates open cases past their review date; checks guarantees under review again |
| `documents_daily` | Beat → worker | Daily 00:05 | Ignore inactive items. Notify only where expiry tracking is enabled 30 and 7 days before `expiry_date` and on the day it expires, every driver of the vehicle and the company; only expired required items end duty after any live trip; reminds about a new required document and blocks duty 30 days after it became required |
| `payouts_daily` | Beat → worker | Daily 09:00 | 1. Tries again the payouts WAITING_FUNDS, oldest first. 2. On Mondays creates and sends the direct drivers' payouts (bank or Nequi). 3. On the first weekday (Monday to Friday) of the month, the organizations' (bank). Use all eligible periods and the same settlement calculation as #62 and #88. Checks the Wompi balance: what it doesn't cover becomes WAITING_FUNDS and Superadmin is notified. Never pays twice. Public holidays are not checked |
| `finalize_deletions` | Beat → worker | Daily 03:00 | Erases accounts waiting for deletion once their balances are settled |
| `cleanup_daily` | Beat → worker | Daily 03:00 | Deletes unused uploads, trip routes after 90 days and old system rows ([how long each is kept](Inredi_Database_Schema_v1.md#how-long-system-rows-are-kept)) |
