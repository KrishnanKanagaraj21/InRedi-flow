# Inredi • Phase 1 master plan

**Medellín, Colombia**

Inredi lets riders choose a vehicle type, review the fare and book a taxi. Superadmin configures categories, vehicle types, service areas and fares. Start with InRedi Taxi in Medellín.

Phase 1 builds the working application and what keeps it reliable: nothing is lost, charged twice or left stuck when a server restarts or a connection drops ([6.11](#611-what-keeps-it-reliable)).

| File | What it contains |
|---|---|
| **Inredi_Master_v1.md** (this file) | Scope, apps and screens, onboarding, fares, payments and money, seed, technology |
| [Inredi_Database_Schema_v1.md](Inredi_Database_Schema_v1.md) | The 45 tables by module |
| [Inredi_API_v1.md](Inredi_API_v1.md) | 164 REST endpoints grouped by app, realtime events, Wompi webhooks, background jobs |
| [backend_codebase_plan.md](backend_codebase_plan.md) | Tech stack, Docker services, `.env` and S3, payments with Wompi, workers, folder structure |
| [Inredi_Booking_and_Payout_Flows_v1.pdf](Inredi_Booking_and_Payout_Flows_v1.pdf) | 7 slides: vehicle categories, cities and fares, drivers, booking and trip, commission, payouts with dues and refunds |

---

## 1. Phase 1 at a glance

### Included

- **Passengers** are adults booking for themselves or another consenting adult, including older adults. Teen bookings are disabled.
- **Payment** by Cash, a saved card or a saved Nequi account. Cash is paid straight to the driver: notes, or a transfer to the driver's own Nequi, DaviPlata or bank account, outside the app. A card or Nequi account is charged in the app through Wompi, once, after drop-off.
- **Coverage** starts inside Medellín. Every outside destination, José María Córdova airport included, starts Off and Superadmin can switch each one On.
- **Fare and tolls**. Lock the base fare. Tolls are added at drop-off only when the fare's toll mode is ACTUAL and the rider accepted it. A price that includes tolls never adds any.
- **Dispatch** in 3 waves: up to 5 nearest drivers within 1.5 km, then 3.5 km, then 6 km, 15 seconds each. First to accept wins. These numbers, like the commission, are in config ([6.9](#69-numbers-in-config)).
- **Drivers** join directly or through a fleet. Superadmin approves or rejects each driver application and each vehicle application separately. A fleet vehicle can have several assigned drivers, one On Duty at a time.
- **Companies** join through a contact form: Superadmin calls them, enters every detail and selects **Create and activate**; the company admin gets a temporary password by email.
- **Set up by Superadmin** in four tabs: **Vehicle categories** (includes driver and vehicle checklists), **Vehicle types**, **Cities** (found with a search, with the outside places where rides can end) and **Fares** (one per city and vehicle type, versioned).
- **Payments and operations** include verified settlements, a 15% commission, weekly direct and monthly fleet payouts, manual refunds, Finance transaction history, ride ratings, passenger filters and online help. See section 6.
- **Safety and support**: pickup PIN, SOS with "Call 123", emergency contacts, two-way ratings, trip chat, support tickets as a chat with Inredi, in-app notifications, the route of each trip saved for 90 days.
- **Accounts**: sign out, one phone per driver, a code by email for Superadmin's sign-in, limits on codes and wrong passwords, and **Delete account** in both apps ([6.10](#610-deleting-an-account)).
- **Reliability**: saved work that survives a restart, protection against repeated requests, every payment try and every ride change kept ([6.11](#611-what-keeps-it-reliable)).

### Phase 2

| # | What | Notes |
|---|---|---|
| 1 | Automated refunds | Phase 1 supports supervised manual refunds and reconciliation |
| 2 | **Company sign-up in the web app** | The company registers, signs in and fills in its own form; Superadmin reviews it, and files and corrections go back and forth in the portal. The tables, statuses and checks of Phase 1 are already made for it |
| 3 | Dashboard, analytics and exports | Phase 2 adds charts, module statistics, reporting and CSV. Phase 1 shows only operational alerts and Finance totals |
| 4 | **Stops on the way** | Up to 3, added before booking: one price for the full route, one driver, one PIN and one payment. The driver marks each stop Arrived, then Done or Skipped. Waiting is free for 3 minutes per stop, then the fare's waiting price applies. In Phase 1 a ride has one pickup and one drop-off |
| 5 | **Changing a ride during the trip** | Another destination or a new stop, with a new price the rider accepts in the app |
| 6 | **Holiday list in the portal** | Superadmin can see, add or switch off a holiday, without waiting for a library update; and charge holidays without charging Sundays |
| 7 | **Fare with a start date** | A new fare saved ahead with "Starts on". In Phase 1 a fare starts as soon as it is saved |
| 8 | Configuration caching | Measure demand before caching city, category, boundary, fare and bank data. Define expiry, invalidation on updates, fallback and stale-data tests. Keep booking and financial checks authoritative. |
| 9 | Maps API usage and cost controls | Add Places session tokens, debounce typing and pin movement, discard outdated responses, combine duplicate requests and avoid new route calls on payment changes or for each nearby driver. Add Maps request limits, quotas, usage monitoring and billing alerts. |
| 10 | **Shared taxi for direct drivers** | A second independent driver enters the same plate and sends only their own documents; one On Duty at a time. In Phase 1 a direct driver's taxi has one driver, and company taxis can have several |

### Also not in Phase 1

| Left out | When |
|---|---|
| Preconfigured Luxury Taxi, Private Car and Bike services | Configurable but unseeded. Activate only with supported routing and fares |
| Women-drivers option (driver gender is already collected) | When the client asks for it |
| Pickup outside the city, also at its outside airport | Outside Phase 1 |
| Card pre-authorization (hold, then capture) | If Wompi confirms it for Inredi (Wompi offers it only to Aggregator merchants on some processors) |
| Two-step sign-in for company admins, a list of one's own devices, encrypted names, phones and emails | Next phase |
| Commission export, invoicing integration, municipal tax logic | Next phase; the accountant works from the Bookings list |
| Rider penalties (cancellation or no-show fees, strikes) | Next phase |
| Instant withdrawals, tips, in-app PSE or DaviPlata | Next phase |
| Live fleet map, duty history | Next phase |

---

## 2. The apps

| App | Who | Sign-in | Main jobs |
|---|---|---|---|
| Customer app (Android, iOS) | Adults 18+ | Phone + SMS code | Book for self or family, pay, chat, rate, SOS, support |
| Driver app (Android, iOS) | Direct and fleet drivers | Phone + SMS code | Apply, documents, On/Off Duty, offers, trips, tolls, cash confirmation, earnings, dues |
| Organization portal (web) | Fleet company admin | Email + password | Drivers, vehicles, rides, earnings, payouts, support, logs |
| Superadmin portal (web) | Inredi team | Email + password | Contact requests, companies, reviews, vehicle categories and their checklists, vehicle types, cities, fares, customers, bookings, payouts, SOS, support, logs |

Adult passengers can travel without an account. The booker confirms their consent before saving or sharing details.

---

## 3. How a ride works

1. Check pins, active coverage, tariff and filters. Show eligible vehicles, ETA, base fare and the applicable toll notice before booking. Decline unsupported pricing.
2. The rider picks a vehicle type, then who travels: **Me** or a **family member** (saved, picked from contacts, or added: name, phone, type).
3. The rider picks Cash, a card or Nequi, reviews the base and accepts any ACTUAL notice, then taps **Book Ride**. Search starts after eligibility checks and any separately confirmed prior digital debt clears. Cash leaves earlier debt untouched.
4. Run three search waves using the chosen filters and eligibility rules. After 45 seconds allow 30 seconds to retry or cancel.
5. A driver accepts. The booker sees driver, plate, PIN and live map in the app. The app offers **Share trip**: a ready message with driver, vehicle, plate and live-map link (and the PIN when a family member travels), sent by WhatsApp, SMS, email or any other app.
6. The driver taps Arrived within 150 m. The passenger gives the PIN and the trip starts. No passenger after 5 minutes: No Show, fare 0.
7. Track the trip for safety. When safely parked the driver adds each actual toll and receipt. Notify the booker and show the running breakdown.
8. At drop-off remind the driver about missing receipts. Preview and freeze the final total, then confirm cash or queue one digital charge.
9. Both can rate within 7 days. Issues go to support tickets.

Slide 5 of the [PDF](Inredi_Booking_and_Payout_Flows_v1.pdf) shows the main branches.

---

## 4. Onboarding

Companies write through the public contact form; Superadmin contacts them and enters all their details. Direct drivers download the driver app, register themselves and the vehicle they drive. A company admin enters everything for the company's drivers and vehicles; its drivers only sign in and use the app. Every form field is fixed in code. Only the **documents** can change: Superadmin sets what drivers and vehicles must upload, within each [vehicle category](#56-category-checklists).

### 4.1 Review rules

| Rule | Detail |
|---|---|
| What is reviewed | One decision per driver application and one per vehicle application, including their files. Neither decision approves the other. No separate decisions on fields, company affiliation, operating cards or individual uploads. Company onboarding and payout account reviews remain separate |
| Statuses | DRAFT → PENDING → APPROVED or REJECTED. A rejection needs one application note. Correct and resubmit as a fresh revision. Company creation uses DRAFT → APPROVED |
| Already registered | A phone, ID number, plate or NIT can be in Inredi only once ([list below](#already-registered)) |
| Files | PDF, JPG or PNG, max 10 MB each, clear and complete |
| Who uploads | The direct driver (own documents and vehicle), the company admin (its drivers and vehicles) or Superadmin (anyone's, e.g. papers received by email) |
| Expiry dates | A document that needs an expiry date asks for it at upload; whoever uploads types it. Superadmin checks it against the file at review and can correct it. Alerts 30 and 7 days before and on the day it expires, with a button to upload the new one; only an expired, active, required item with expiry tracking enabled blocks On Duty |
| Renewal | Submit the complete updated driver or vehicle application with unchanged details and files carried forward. Superadmin approves or rejects that revision as a unit. The previous approval remains effective until replaced, subject to current duty and expiry rules |
| After approval | Stage corrections, requested documents and renewals together. A rejected change never replaces the last approved version. Show one review outcome for the application |
| New document asked | New applications need it at once. Approved drivers and vehicles get a notice; a **required** document blocks duty 30 days after it became required (`REQUIRED_DOCUMENT_MISSING`). An optional one never blocks |
| Result | In-app notification and push with the result and the note |

#### Already registered

| Value | Checked when |
|---|---|
| Driver's phone | A company adds or corrects a driver; Superadmin changes a lost number |
| Driver's ID number | A direct driver fills in the application; a company adds or corrects a driver |
| Plate | A direct driver registers or changes a taxi; a company registers or corrects a vehicle |
| Rider's phone | A rider changes it; Superadmin changes a lost number |
| Company NIT, company admin's email | Superadmin adds or edits a company; the admin edits their profile |
| Category names, vehicle type names within a category, city and place names, checklist names within each category and list | Superadmin adds or edits one |

- The form isn't saved. The field shows a clear message, for example "This plate is already registered in Inredi. If you think it's a mistake, open a support ticket", with a button that opens the ticket. It never says who has it.
- Superadmin sees the same message with a link to the existing record, answers the ticket and fixes the wrong record: corrects the phone, rejects the application for correction or deletes the unused record.
- An application that was never sent holds neither the plate nor the ID number, so nobody can block a taxi by typing its plate. The first one sent for review keeps it. A rejected or deleted taxi frees its plate.
- A driver who already has an account and now joins a company deletes that account in the app first; then the company can add them.

### 4.2 Organization (fleet company)

1. The company sends the public **contact form**: name, email, phone, company name, city, number of vehicles, a message (optional) and privacy consent. The same form takes general questions (message required).
2. Superadmin sees it in **Contact requests**, calls or writes, and marks it Contacted or Closed.
3. Superadmin taps **Add company**, enters every detail below, uploads the documents and selects **Create and activate**.
4. The company admin gets an email with the portal link and a **temporary password**.
5. At the first sign-in they set their own password and accept the terms and privacy policy for the company. The portal opens only after that.

| Section | Fields |
|---|---|
| Company | Legal name, trade name (optional), NIT with its check digit in one field, address, main city, phone, email, "We operate taxis" yes/no |
| Legal representative | Full name, ID type, ID number |
| Transport authorization | Habilitación resolution number (taxi companies) |
| Company admin | Full name, email, mobile |
| Bank account | Bank, savings or checking, number. It must be the company's own account, so the holder is not asked. Required: companies are paid by bank transfer only (no Nequi) |

Documents: RUT; chamber of commerce certificate (last 30 days); representative's ID; bank certificate (last 30 days); taxi companies also the transport authorization and liability insurance (expiry date).

Superadmin checks: the NIT matches on RUT, chamber certificate and bank certificate; the representative on the chamber certificate matches the ID; a taxi company's authorization is for individual taxi service in that city.

### 4.3 Driver

| Step | What | Fixed or set by Superadmin |
|---|---|---|
| 1 | City and **"¿Qué conduces?"** (an active vehicle category). Fixed after submission | Fixed |
| 2 | First names, last names, ID type (CC, CE, PPT) and number, birth date (18+), gender (checked against the ID, not used for dispatch), home address, email, licence number and category. All required | Fixed |
| 3 | **Driver documents** from the selected category. Show active requirements only, with optional items clearly marked | Vehicle Categories → Driver Documents |
| 4 | Vehicle ([4.5](#45-vehicle)), direct drivers only | Fixed fields + Vehicle Categories → Vehicle Documents |
| 5 | Payout account (optional at sign-up; earnings wait until it is approved): bank (bank, type, number) or Nequi (phone), with its certificate. It must be in the driver's own name, so the holder is not asked. Direct drivers only | Fixed |
| 6 | Accepts the terms and privacy policy. Always the driver: a direct driver before sending the application, a fleet driver at the first sign-in | Fixed |

Superadmin reviews the full profile and documents together. Licence number and accepted licence category remain profile requirements independent of uploads. Issue one decision for the driver. A payout account has its own financial review.

### 4.4 Fleet driver

1. The company admin enters everything in the company portal: city, vehicle category, mobile, the details of step 2 and the documents of step 3 (Superadmin can also upload them), then sends the driver for review. No payout account: the company is paid and pays its drivers outside Inredi.
2. Superadmin reviews the complete driver application. After rejection the company admin can correct it and resubmit.
3. After approval, Inredi emails the organization admin, who tells the driver to install Inredi Driver. The driver signs in with an Onurix OTP on the registered phone, accepts the terms and privacy policy, and uses the app. The driver fills in no form; the company admin also uploads renewals.
4. The company admin assigns the driver to an approved company vehicle of the same city and category, any day and without a review, while the driver is Off Duty. A vehicle can have several drivers, for example one per shift, but only one On Duty at a time: the others see "This taxi is in use" until that driver goes Off Duty. A driver has one vehicle at a time: assigning another replaces it.

The company can deactivate a driver or remove them from the fleet (not during a trip). A removed driver's phone is free again, so they can apply alone or with another company.

### 4.5 Vehicle

Registered by a direct driver (the vehicle they drive, in their city and category) or a company admin (choosing city and category). A direct driver can register a taxi that belongs to someone else with the owner's details and signed permission; Inredi still pays the driver. Bound to one city; gets offers only there.

| Fixed fields | Notes |
|---|---|
| Plate | Upper case, no spaces, unique ([4.1](#already-registered)) |
| City, category | Select the operating city and category. Direct drivers inherit both from their application |
| Brand, model (line), first registration date | Keep the registration date for inspection review |
| Passenger seats, fully electric (Yes/No) | Exclude the driver. Count hybrids as No. Apply the category seat range |
| Transport company name, NIT and operating card number | Show and require only when the category requires transport company affiliation |
| "Does the vehicle belong to you?" | Direct drivers only. If not: the owner's name, ID type (CC, CE, PPT, NIT), ID number and signed permission (file) |

The direct driver or fleet admin enters affiliation details only when requested. Superadmin considers them with the rest of the vehicle application. There are no separate verification buttons, flags or decisions. Fleet ownership and transport affiliation are independent.

Show the active **Vehicle Documents** for the category. The [Taxi defaults](#56-category-checklists) are editable. Superadmin uses first registration to review whether RTM is due when the checklist requests it.

The system suggests the vehicle types the vehicle matches (seats, EV eligibility); Superadmin confirms them at approval and can change them later.

Review the complete vehicle application, including ownership, applicable affiliation details and the category checklist. Choose eligible vehicle types on approval. Reject with one note if corrections are needed.

**Changing taxi** (direct drivers, in **Documents and vehicle**)

1. The driver taps **Change taxi** and submits the new vehicle details and its current checklist. If a control card is requested, Superadmin checks it against the new driver and vehicle pairing, even within the same company.
2. Superadmin sees both plates and approves or rejects the new vehicle application.
3. The old taxi keeps working meanwhile. After approval the driver goes Off Duty and taps **Use this taxi**. If it is rejected, nothing changes.
4. A driver has one taxi in use and at most one waiting. If the old taxi is gone, the driver removes it and can't go On Duty until the new one is approved; then it starts by itself.

### 4.6 Going On Duty

To go On Duty the category must be active. For an existing assignment see §5.2. All other requirements apply: driver and vehicle APPROVED and active; terms and privacy policy accepted by the driver; vehicle with at least one confirmed vehicle type; driver assigned to the vehicle, same city and category; no other driver On Duty with that vehicle; no expired active required document with expiry tracking and no required document missing past its 30 days; fleet driver's company APPROVED and active; city active; no dues block; a fresh GPS position. The app lists every blocker with a button to fix it.

---

## 5. Screens

Keep every screen minimal: one list, filters on top, a detail panel, few buttons. Only the customer and driver apps have an inbox and push notifications. Both web admins receive email. Superadmin also sees actionable operational records and live SOS alerts. Amounts are typed in COP and stored in centavos. The portals are in Spanish and English; the API answers errors with a code and a Spanish message, and the English portal shows its own text for each code.

**Delete** hides a record from every list; old rides, payments and payouts still show it. A record still in use can't be deleted, only deactivated:

| Record | Can be deleted |
|---|---|
| Vehicle category, vehicle type | When nothing active uses it |
| Category document requirement | Remove at any time. Deactivate only this requirement and keep submissions and review history |
| Fare | Any time; booked rides keep their price |
| Vehicle | When it has no live ride |
| Company, driver | When there is no live ride, earnings not paid out, open dues or unpaid fare |
| Contact request | Any time |
| City, its places, customer | No: deactivate |
| Rides, payments, payouts, dues, tickets, SOS, logs | Never |

To ban a driver, deactivate them: a deleted driver could sign up again with the same phone. A person deleting their own account is different: their data is erased ([6.10](#610-deleting-an-account)).

### 5.1 Superadmin portal (14 tabs)

Sign-in: email and password, then a 6-digit code sent to that email. Open **Bookings** after login. Keep actionable SOS, verification, ticket, payment and payout alerts visible across pages. Link each alert to the affected record.

| Tab | What it shows and does |
|---|---|
| Contact requests | Messages from the public form: general questions and companies that want to join. Filters: type, status. Add a note, mark Contacted or Closed, **Add company** (opens the company form with the data already sent), delete |
| Organizations | Companies, with **Add company** (the form of [4.2](#42-organization-fleet-company)). Detail: data, documents, drivers, vehicles, bank, dues. Verify required documents and applicable operator credentials, then **Create and activate** in one workflow. Edit, **Send a new temporary password**; review a bank change; activate or deactivate (reason); delete |
| Drivers | **Applications** and **Drivers**. Filters: type, city, category, status, documents expired or expiring in 30 days, dues open or overdue, blocked, on duty. Detail: profile, documents with expiry dates (**Upload** for the driver, correct a date, include replacements in the next application), vehicle, blockers, rides by month, rating, cancellation rate, payout account, dues with read-only settlement history. Approve or reject the whole driver application; review the payout account and see the earlier ones; **Sign out** of all phones, which also ends the duty (lost phone, or a company taxi left On Duty); activate or deactivate; delete |
| Vehicles | Applications and vehicle list, including replacements with both plates. Review all details and files together. Approve with eligible types or reject with one note. Manage assignments, types and active status |
| Vehicle categories | [General details](#52-vehicle-categories-tab), [Driver Documents and Vehicle Documents](#56-category-checklists) |
| Vehicle types | What riders choose from, each under a category ([5.3](#53-vehicle-types-tab)) |
| Cities | Cities with their area, the outside places where rides can end, and test addresses ([5.4](#54-cities-tab)) |
| Fares | One fare per city and vehicle type, with versions ([5.5](#55-fares-tab)) |
| Customers | Search by phone or name. Profile, family members, bookings, unpaid fares, tickets. Activate or deactivate (also safety bans); **Sign out** of all phones |
| Bookings | Filters: city, status, payment status, date, live, stuck. Detail: booker, passenger, every driver the ride had, vehicle, full timeline, route driven, fare breakdown, tolls with receipts, each payment try with reference and reason, commission and IVA, earnings, payout links, disputes and read-only refund history. Check payment status or open the payment in Finance, cash result, chats. **Close trip** for a stuck trip (a cash ride also asks how much was paid) |
| Finance | Collections, commission excluding IVA, transfers and refunds. See [5.7](#57-finance) |
| SOS | Live list with sound. Detail: who, booking, last point on a map, contacts alerted. Acknowledge, resolve with a note |
| Support tickets | Filter by category, status and waiting for an answer. View the booking and chat with the user, with optional images. **Close** it with a note; a closed ticket is never opened again. Open linked Finance records. Refund history is read-only here |
| Logs | Superadmin, organization admin, customer and driver logs; filters by actor, action and date |

### 5.2 Vehicle categories tab

**Setup order** to offer something new to riders:

1. **Vehicle Categories** → **General Details**. Save an inactive draft, edit **Driver Documents** and **Vehicle Documents**, then select **Save and Activate**.
2. **Vehicle types**: what riders choose, each under a category.
3. **Cities**: find the city with the search, then add the places where rides can also end and the test addresses. It starts Off.
4. **Fares**: pick a city and a vehicle type, then enter the pricing. Then switch the city On.

Riders in that city see the vehicle type when the city, category, type and city fare are active and the route is supported. A category has no fare of its own: fares belong to vehicle types.

Each category owns its checklists. See [category checklists](#56-category-checklists). A category in use can't be deleted, only deactivated. Activating a category with plate service PRIVATE asks for a typed confirmation and is logged.

**Switching a category off**

- Keep one category per driver, fixed after submission. Stop new driver and vehicle registrations, quotes, bookings, duty and offers for this category. Hide its options and take idle drivers off duty.
- Close open offers and cancel SEARCHING and RETRY_AVAILABLE bookings without charge. Notify the rider. An offer accepted before the switch takes effect counts as assigned.
- ASSIGNED, ARRIVED and IN_PROGRESS rides keep their driver, fare and normal completion, cancellation, safety and settlement flows. A driver who releases before pickup while the category is off ends the booking without charge. No replacement search runs. End duty after the ride or release.
- Keep history, applications, approved mappings, fares, documents and outstanding financial obligations. Reactivation restores eligibility under current rules. Drivers go on duty manually. Closed searches and offers stay closed.

**Details** (`vehicle_categories`)

| Field | Key | Example | Rules |
|---|---|---|---|
| Requires transport company affiliation | `requires_affiliation` | Yes · No | On requires company name, NIT and operating card number. Off hides and skips all three |
| Name | `name` | Taxi | Shown in the apps |
| Description | `description` | Taxi de servicio público individual | Optional |
| Plate service | `plate_service` | Public · Private | Activating a Private category asks for a typed confirmation |
| Routing | `routing_mode` | Car or motorbike | Default Car. Motorbike requires route coverage in the city |
| Accepted licences | `licence_categories` | C1, C2, C3 | Multi-select A1–C3 |
| Seats | `seats_min`, `seats_max` | 4, 6 | Without the driver |
| Active | `is_active` | On · Off | |

The server generates UUIDs for categories and vehicle types. No code field is shown. Changing affiliation requirements affects new submissions and the next revision of existing vehicles. Existing approvals stay in effect.

**Payments on Create / Edit** — Show **Allow cash payments** (`allow_cash_payment`). The Taxi category starts On; a new category starts Off. When on, all vehicle types in this category may offer Efectivo. When off, show only eligible in-app cards and Nequi. Hide cash and direct transfers to the driver everywhere, including debt and decline prompts. Card and Nequi need no separate category switches.

When switching vehicle types, clear any unavailable selection and ask the rider to choose again. If needed, offer to add a digital source. If no method is available, disable Book Ride and suggest another option. Never switch a confirmed digital ride to cash. Changes apply to new bookings, including outstanding quotes at confirmation. Existing bookings keep their agreed method.

Use the category name for display and its UUID for references. Superadmin selects cash availability directly. For Luxury Taxi create a separate category with its own checklists and cash setting. Private Car can skip affiliation. For a motorbike select one passenger seat, the applicable licence classes and motorbike routing. Create a vehicle type and activate its city fare before showing it to riders. A category alone does not publish a ride option.

### 5.3 Vehicle types tab

List: name, category, capacity, cities with an active fare, active. Filter by category.

**Vehicle type** (`vehicle_types`): what riders choose from

| Field | Key | Example | Rules |
|---|---|---|---|
| Category | `vehicle_category_id` | Taxi | Fixed after creation |
| Name | `name` | InRedi Taxi XL | Shown to riders and drivers |
| Description | `description` | Taxi para 6 pasajeros | Shown under the name |
| Icon | `icon` | From the icon set | |
| Capacity | `capacity` | 6 | Shown to the rider |
| Min seats | `min_seats` | 6 | Vehicle must have at least this |
| EV only | `ev_only` | Yes · No | Off accepts all powertrains. On requires a fully electric vehicle |
| Active | `is_active` | On · Off | Off: hidden from riders everywhere |

- A vehicle type is shown to riders only when its city, category, type and city fare are active and routing is available ([5.5](#55-fares-tab)).
- A vehicle gets offers for a type only in an active category when Superadmin has ticked it on that vehicle. At vehicle approval the types it fits (category, seats, EV only) are pre-ticked.
- **Add to fitting vehicles** lists the approved vehicles that fit a new type and ticks it on all or some of them at once.

### 5.4 Cities tab

A city's detail has **Details**, **Rides can also end in** and **Test addresses**.

**Add a city**

1. Type the city and its department ("Medellín, Antioquia") and tap **Search**. The department matters: more than one department has a Rionegro.
2. The results are shown on a map. Pick the right one and tap **Add**: name, department and area are filled in. When the search gives both the whole municipality and its urban part, pick the whole municipality.
3. Under **Rides can also end in**, add its airports and any city its taxis may go to, with the same search. An airport is found by its own name ("Aeropuerto José María Córdova").
4. Add the test addresses, save the fare in the Fares tab, and switch the city On.

The search is OpenStreetMap's. Inredi saves its own copy of every area, so rides never depend on it. If the search is down or its area is wrong, Superadmin uploads an area file instead (GeoJSON; it can be drawn on geojson.io). The portal shows "© OpenStreetMap contributors" under these maps.

**Details** (`cities`)

| Field | Key | Example | Rules |
|---|---|---|---|
| Name | `name` | Medellín | From the search; can be edited |
| Department | `department` | Antioquia | From the search. Name and department together are unique |
| Area | `service_area` | The shape on the map | From the search or a file. Pickup must be inside it |
| Map ID | `map_ref` | R1343264 | Set by the system. **Update area** finds the same place again and shows the new area before saving. Empty when a file was uploaded |
| Area date | `area_updated_at` | 23 Dec 2026 | Set by the system |
| Active | `is_active` | On · Off | On needs an area, test addresses that pass and an active fare. Off: no quotes, no On Duty; live trips finish |

**Rides can also end in** (`city_places`)

| Field | Key | Example | Rules |
|---|---|---|---|
| Type | `type` | City · Airport | |
| Name | `name` | Aeropuerto José María Córdova | From the search; can be edited. An airport's name is shown in the fare breakdown |
| Area | `area` | The shape on the map | From the search or a file, with its map ID and date as above |
| Active | `is_active` | On · Off | On: rides can end there, and its fixed price or an airport's surcharge applies. Off: neither (a place inside the city can still be reached, at the calculated price) |

An airport inside the city (Olaya Herrera) is added here only when it has a surcharge or a fixed price. In Medellín it has neither.

**Medellín defaults.** Pickups stay inside the city. External destinations, including JMC, start off. Superadmin can enable each destination separately under **Rides can also end in**.

**Test addresses** (`test_addresses`)

| Field | Example | Rules |
|---|---|---|
| Address | Terminal nacional, Aeropuerto José María Córdova | Picked with the same Google address search that riders use |
| As a drop-off it should be | Allowed · Refused | |
| Result | Passes · Fails | Filled in by the server |

- At least 3: for example a few near the city's edge, each airport terminal, one in each town that is On, and one in a town that must be refused (Sabaneta).
- They are checked again after every change of a city, an area or a place. While one fails, the city can't go On and a new area isn't saved.
- An uploaded file is also checked: a real, closed area, in Colombia, that doesn't cover another active city.
- Every change is logged. Rides already booked are not affected.

### 5.5 Fares tab

This is where a vehicle type gets its price in a city. List: one row per city and vehicle type with its active version (city, vehicle type, label, pricing model, minimum, active, versions). Filters: city, vehicle type.

**New fare**: pick a city and a vehicle type that has no fare there yet, then fill the values. Opening a row shows the active version, **Edit** (saves a new version), the version history, **Preview** and **Copy to cities**.

**Fare** (`city_fares`, one row per version)

| Field | Key | Example | Rules |
|---|---|---|---|
| City | `city_id` | Medellín | Picked at creation; fixed |
| Vehicle type | `vehicle_type_id` | InRedi Taxi | Picked at creation; fixed |
| Version | `version_no` | 3 | Set by the server |
| Label | `tariff_label` | MED-TAXI-2026 | Saved on every booking |
| Source | `source` | Medellín taxi tariff 2026, with its link | Where the prices come from. Required, also on copies |
| Pricing model | `pricing_model` | City steps · Distance and time | Decides which price fields appear |
| Starting fee | `starting_minor` | 5,900 | City steps |
| Distance step and price | `distance_step_m`, `distance_price_minor` | 82 m, 200 | City steps |
| Waiting step and price | `waiting_step_s`, `waiting_price_minor` | 60 s, 300 | Quote only. Use the configured waiting policy below |
| Base, per km, per minute | `base_minor`, `per_km_minor`, `per_min_minor` | 2,500 · 1,100 · 200 | Distance and time |
| Minimum | `minimum_minor` | 8,300 | Both |
| Rounding | `rounding_minor` | 100 | Both; halves round up |
| Airport surcharge | `airport_surcharge_minor` | Empty in Medellín | Pickup or drop-off at one of the city's airports that is On, detected on the map |
| Night surcharge | `night_surcharge_minor` | Empty in Medellín | Quoted between `night_from` and `night_to` |
| Night hours | `night_from`, `night_to` | 19:00, 06:00 | Configurable; may cross midnight |
| Sunday surcharge | `sunday_surcharge_minor` | Empty in Medellín | Quoted on a Sunday, detected automatically |
| Also on holidays | `holidays_as_sunday` | On · Off (Off in Medellín) | A small switch next to the Sunday surcharge. On: the same amount is charged on Colombia's public holidays. Off: holidays cost nothing extra. Can't be On while the Sunday surcharge is empty |
| Fixed prices | `fixed_fares` | JMC, COP 132,000 including toll | Used only while the place is On |
| Waiting policy | `waiting_policy` | TRAFFIC_PROXY or EXCLUDE | Never use full trip duration as taxi waiting time |
| Toll charging method | `toll_mode` | Disabled (NONE, default), Included in fare (INCLUDED), Actual toll charges (ACTUAL) | Superadmin selects one per city and vehicle type in New fare or Edit. Show the receipt and consent requirements before saving |
| Tolls for fixed destinations | `tolls_included` | On or Off | On forces INCLUDED. Off inherits the fare setting. No separate toll amount or booth setup |
| Active | `is_active` | On · Off | One active version per city and vehicle type |

- A surcharge left empty is not charged. Each applies at most once per trip. Night and Sunday (or holiday) don't add up: a Sunday-night booking pays the higher of the two. A holiday that falls on a Sunday is charged once. Airport adds to either.
- **Fixed prices** replace the formula for the selected destination and direction. **Save and Activate** applies to new quotes immediately. Scheduled activation belongs to Phase 2.
- **Saving an edit creates a new version** (`version_no + 1`), makes it active and sets the previous one inactive. Versions are never changed.
- Keep a quoted base and its `city_fare_id` for five minutes across price-only edits. At confirmation recheck coverage, payment eligibility and toll terms. A changed effective toll mode or notice requires a new quote. Confirmed bookings keep their price, method and toll terms.
- **Switch off** a vehicle type in a city by setting its active version inactive; switch it on again by reactivating the latest version.
- **Preview** prices the standard example ([6.1](#61-cities-vehicle-types-and-fares)) and a route picked on the map before saving. **Copy to cities** saves the same values for that vehicle type in other cities, without fixed destinations. Reset ACTUAL to Disabled on copies and show this in the copy confirmation. Review each city separately.

### 5.6 Category checklists

Open **Vehicle Categories → select a category**. Use **Driver Documents** or **Vehicle Documents** beside **General Details**. Each list supports Add, Edit and Remove. The category and list determine the scope automatically. There is no separate Documents page.

**Document** (`document_requirements`)

| Field | Key | Example | Rules |
|---|---|---|---|
| Checklist | `applies_to` | Driver or Vehicle | Set by the open list |
| Category | `vehicle_category_id` | Taxi | Set by the open category |
| Name | `name` | Tarjeta de operación | Shown to whoever uploads |
| Help text | `description` | Foto legible de ambas caras, vigente | Optional; shown under the name |
| Required | `is_required` | Required · Optional | Required: the application or vehicle can't be sent without it |
| Has an expiry date | `needs_expiry_date` | Yes · No | Yes: the uploader types the expiry date; only required items can block duty |
| Remove | `is_active = false` | Deactivate | Preserve files and review history. Restore from inactive items |

- Every document takes 1 to 4 files (front and back).
- All rows, including selfie and driving licence, can be renamed, made optional, changed to track or ignore expiry, removed or restored. An empty checklist is valid. Removed items disappear from forms, reminders and duty checks immediately. Optional items never block. Show an avatar when no active selfie in the approved driver application is available.
- New categories start with independent editable copies of the two ID sides, selfie and driving licence. Add any category-specific items. New required items apply immediately to new applicants. Existing approvals have 30 days to comply, including after reactivation. Enabling expiry applies to future uploads. Disabling it stops reminders and expiry blocks.
- Outside these checklists, because they are asked only in certain cases: company documents ([4.2](#42-organization-fleet-company)), the payout certificate and the owner's permission for a taxi that belongs to someone else.

**Initial Taxi checklist** — five driver and seven vehicle requirements, all editable.

| Asked of | Category | Name | Required | Expiry date |
|---|---|---|---|---|
| Driver | Taxi | Documento de identidad, frente | Required | No |
| Driver | Taxi | Documento de identidad, reverso | Required | No |
| Driver | Taxi | Selfie | Required | No |
| Driver | Taxi | Licencia de conducción | Required | Yes |
| Driver | Taxi | Tarjeta de control | Required | Yes |
| Vehicle | Taxi | Licencia de tránsito | Required | No |
| Vehicle | Taxi | SOAT | Required | Yes |
| Vehicle | Taxi | Revisión técnico-mecánica (RTM) | Required when due based on first registration | Yes |
| Vehicle | Taxi | Tarjeta de operación | Required | Yes |
| Vehicle | Taxi | Pólizas de responsabilidad civil | Required | Yes |
| Vehicle | Taxi | Foto frontal con placa | Required | No |
| Vehicle | Taxi | Foto lateral | Required | No |

### 5.7 Finance

Only Superadmin can open Finance. Use COP and Colombia time. Show the last refresh and distinguish confirmed funds from projected transfers. The four cards are operational totals.

| Card | Calculation |
|---|---|
| Net rider collections | Confirmed rider payments to Inredi less verified rider refunds of those payments in the period. Show gross and returned amounts underneath. Exclude cash paid directly to drivers and commission dues |
| Inredi commission excluding IVA | Earned commission less its recorded IVA and verified commission reversals excluding IVA. Include eligible cash commissions once. Show unpaid dues separately |
| Upcoming driver payouts | Next Monday at 09:00, total eligible net COP and distinct direct drivers due a positive transfer |
| Upcoming organization payouts | First weekday (Monday to Friday) of the month at 09:00, net COP and distinct organizations. Exclude their drivers from direct payouts |

The period filter applies to the first two cards. Forecasts use the next scheduled cutoff. Show holds, carry-forwards and funding shortfalls separately. Search by transaction, provider reference, booking, batch or party. Filter by dates, method, type, status and dispute state.

| Tab | Actions |
|---|---|
| All Transactions | Browse receipts, dues payments, refunds, adjustments and transfers, including failed and pending attempts. Open related booking, payout or rider payment. Show cash held by drivers and noncash offsets separately |
| Rider Payments | Inspect original receipt, payment attempts, refund history, masked method, dispute and remaining refundable amount. Check payment status without resubmission. This is the only place to initiate or verify a rider refund |
| Driver Payouts | Upcoming, Processing and History for direct drivers. Open a batch to see recipients, amounts and individual results |
| Organization Payouts | Same views for fleets. Break down rides and earnings by driver. Pay the organization once |

**Refunds and disputes**

1. Open the original receipt in Rider Payments. Select Full (remaining amount) or Partial, enter the reason and responsible party, and link an existing case or create one automatically. Display the exact amount and destination before confirmation.
2. Reserve the amount. Include pending requests in the limit. Process manually using a verified channel, preferably the original method when supported. Never select an unrelated saved card. Cash toll corrections require evidence of the original cash collection and a verified reimbursement route.
3. Record the external reference and proof. Show Requested, Processing, Completed, Failed or Rejected. Keep uncertain outcomes pending. Only a verified return posts an outgoing transaction. Retain the original receipt and record any approved commission, IVA and payee corrections separately.
4. Show the same outgoing record in both transaction lists. A COP 30,000 receipt and verified COP 5,000 return leave COP 25,000 net. A failed attempt contributes zero. Show disputes on incoming and outgoing records without changing amounts merely because a case opened.

**Payout controls**

Display the last known provider balance with its timestamp or show unavailable. Verify funds before submission. A batch result alone cannot confirm any transfer. Retry only a confirmed failure or an unsent item waiting for funds, after checking eligibility.

**List:** number (PO-311, given when the payout is created), cycle (2027-W13 is the week it is paid; 2027-03 the month it covers), payee, payee type, net, date, status. Search by payee or number; filters: cycle, status, payee type, dates.

**Detail:** card and Nequi earnings, tolls, dues netted, net (COP 0 when the dues took everything); the account used (masked); each ride and due in it; dates scheduled, sent, and paid or failed; the reason if it failed; Wompi's reference; **Retry**.

| Status | Meaning | What happens |
|---|---|---|
| Scheduled | In the next run | Sent on the payout day |
| Waiting for account | Missing account, change in progress or 48-hour hold | Release after verified activation |
| Carried forward | Under COP 20,000 | Added to the next run |
| Waiting for funds | Not enough money in Wompi | Tried again every day at 09:00, or at once with **Retry** |
| Sending | Sent to Wompi, no answer yet | The result comes by webhook, or is checked every 5 minutes |
| Paid | Wompi confirmed it | The payee is notified |
| Failed | Wompi refused it (for example a closed account) | The payee and Superadmin are notified. The money is not lost: it joins the next run, or goes at once with **Retry** after the account is fixed |

**The path of the money**

1. Card or Nequi ride paid → earnings PENDING for 48 h → AVAILABLE. Cash ride → commission due OPEN.
2. At 09:00 Bogotá time, apply all available earnings across cycles to open, unreserved dues oldest first. See section 6.6 for transfer thresholds and in-app collection.
3. Confirm a positive transfer only on individual provider success. A full offset is an internal settlement without a bank transfer.
4. Drivers and company admins see the same payouts, numbers and statuses in **Pagos pendientes** and **Earnings and payouts**.

Reserve each amount once. An in-app payment in progress excludes that portion from deductions, even if the app closes.

### 5.8 Organization portal (8 screens)

| Screen | What it shows and does |
|---|---|
| Sign in | Email and password. **Forgot password**: a code by email, then a new password |
| First sign-in | New password (replaces the temporary one); accept the terms and privacy policy for the company |
| Drivers | List: name, phone, category, status, on duty, dues. **Add driver** (all details and documents), correct and resend. Detail: documents status, assigned vehicle, rides by month with fares, ratings. Deactivate or remove from the fleet |
| Vehicles | List: plate, category, city, status, vehicle types, documents. **Register vehicle** (fixed fields, then the category's vehicle documents). Assign or unassign drivers, any day; see who is On Duty. Deactivate |
| Rides | The fleet's rides: date, driver, vehicle, fare, tolls, payment method, status. Filters: month, driver |
| Earnings and payouts | This month: card and Nequi earnings, tolls, cash dues, net, next payout; payouts with number and status; **Pay dues** by card or Nequi in the portal, transaction history across months; bank account (bank only) |
| Support tickets | Open tickets and chat with Inredi until they are closed |
| Logs | What the company admin and the company's own drivers did; filters by person, action and date. Only from the time a driver was in this company |

The public **contact form** (general question, or a company that wants to join) is on the website, without sign-in. Superadmin and company admins change their password from their profile the same way as **Forgot password**: with a code by email.

### 5.9 Customer app

| Screen | Fields and actions |
|---|---|
| Sign up / sign in | Phone, SMS code; name, email, birth date (18+); accept terms and privacy |
| Home | Map, current location, "Where to?" |
| Choose a ride | Filter by class and minimum driver rating. Show eligible options, pickup ETA and base fare and toll terms (§6.4). Require acceptance for actual tolls. Offer a corrected pin for out-of-area requests |
| Confirm | Chosen vehicle type and fare, who travels, show only the selected option’s permitted methods from #28: **Efectivo** (cash or a transfer straight to the driver), **Nequi** (saved account, charged in the app) or a saved **card**; **Book Ride** |
| Who travels | Me or consenting adult. Teen option hidden |
| Searching | Progress, Cancel. After 45 s: **Search again** or **Cancel**, for 30 s |
| Driver assigned | Driver name, photo or avatar, rating, plate, brand, PIN, live map, **Share trip**, chat, SOS, cancel with reason. For a family member the app opens the share menu by itself and keeps a reminder until the ride is shared; if the driver changes it asks to share again |
| Trip | Live map, Share trip, chat, SOS, base fare, receipt notifications, protected receipt views, provisional total and dispute action |
| Receipt | Fare breakdown, tolls, total, payment method and status, tax note |
| Rate your ride | Ask "How was your ride?" Show one 1-5 star selector, optional feedback tags and a free-text comment (up to 300 characters). Allow stars alone, tags, a comment without tags, or both with the score. Offer Submit and Skip. |
| Unpaid fare banner | Amount and ride date, **Pay now** (card or Nequi). Stays until it is paid; it never stops a cash booking |
| My bookings | Live and past bookings; a live one opens the trip screen |
| Profile | Name, email, photo, phone, saved places, emergency contacts (up to 5), **Family**, **Payment methods** (cards and Nequi accounts; a new Nequi account shows "Aprueba en tu app Nequi" until the rider approves it there), **Sign out**, **Delete account** |
| Help | Support tickets: lost item, payment, other. Each one is a chat with Inredi until it is closed |
| Notifications | Inbox |
| SOS | **Call 123**; alert to Inredi and emergency contacts |

### 5.10 Driver app

| Screen | Fields and actions |
|---|---|
| Start | Phone, SMS code. A fleet driver's record is found by phone; at the first sign-in they only accept the terms. Others choose **Apply as independent driver** |
| Application (direct) | Steps of [4.3](#43-driver); status: draft, in review, approved, rejected (with note) |
| Home | **On Duty / Off Duty**. Blockers with an action each ("SOAT expired on 3 March – Upload", "Dues COP 120,000 – Pay now"), or "This taxi is in use" while another driver is On Duty with it |
| Offer card | Route, total, pickup distance, passenger category, rating, payment method and 15-second timer |
| Trip | Navigate, arrive, verify PIN, no-show, SOS, chat, Add toll (amount and receipt), end reminder, preview total, preview early end, finish and confirm cash if applicable |
| Cash at drop-off | Known fixed total uses one confirmation. For ACTUAL or a priced early stop, wait for the frozen amount, then collect once and report the result. Reopen the receipt after a disconnect. Never prompt for a second collection |
| Card or Nequi at drop-off | "Cobro en proceso"; next ride allowed at once |
| "Did your trip end?" | **End Ride** or **Still on trip** |
| Pagos pendientes (direct) | This week: card and Nequi earnings, tolls, dues, net, next Monday payout to the bank or Nequi account and its status; all-period transaction history and payout status. Without an account: "En espera: agrega tu cuenta" |
| Dues (direct only) | Show eligible earnings, commission owed, offsets, remaining amount and deadline. **Pay dues** opens card or Nequi confirmation. Show pending, paid or failed and refresh after returning from Nequi. Fleet drivers see the company contact instead |
| Documents and vehicle | View files, dates and the overall application outcome. Submit changes together or ask the fleet admin. Show eligible types and actions to replace, switch or remove the vehicle |
| Rate rider | Optional 1-5 stars with an optional comment (up to 300 characters). Submit or skip. |
| Ratings, Help, Notifications | Own average; support tickets as a chat, also before the driver is approved; inbox |
| Profile | **Sign out**, **Delete account** |

---

## 6. Key rules

### 6.1 Cities, vehicle types and fares

- Filter to active cities, categories, types and city fares before routing. Quote all eligible types together. Taxi, Luxury Taxi and Private Car share one CAR route for the same pins. Adding Bike needs one additional MOTORBIKE route. Price each type using its own fare and its mode’s route. Dispatch only to eligible vehicles mapped to the selected type.
- Only the server prices a ride. The app never sends a fare.
- The base price is locked at booking. Only an early end changes it (below). No surge and no booking fee.

**Where a ride can go**

| Point | Allowed |
|---|---|
| Pickup | Only inside an active city |
| Drop-off | Inside that city, or in any city or airport of its **Rides can also end in** list that is On |

- Google gives the exact point of every address. The server checks if that point is inside a saved area (PostGIS). It never compares names, so another spelling can't cause a refusal.
- Use `ST_Covers` on the exact polygon, including its boundary. Within 200 m offer a suggested pin for explicit reselection. Being near is never enough.
- Anything else is refused before Google is asked for a route. The rider sees which point is outside and can move the pin. Refused requests are not saved; a rider who thinks it is wrong can open a support ticket.

**Formulas**

```
FIXED: the ride ends in a place with a fixed price
  fare = fixed price (no formula, no surcharges)

CALCULATED: every other ride, with the fare's pricing model

CITY_STEPS: a price per distance step and per waiting step
  base = starting + floor(distance_m / distance_step_m) × distance_price
                  + floor(estimated_wait_s / waiting_step_s) × waiting_price
  fare = round(max(base, minimum) + surcharges)

DISTANCE_TIME: a price per km and per minute
  price = base + round(distance_m × per_km / 1000) + round(duration_s × per_min / 60)
  fare  = round(max(price, minimum) + surcharges)

surcharges = airport (pickup or drop-off at an airport)
           + max(night (quoted in night hours), sunday (quoted on a Sunday, or on a public holiday
                 when Also on holidays is On))

For all methods:
quoted_fare = fare  # base including any embedded toll
final_total = final_fare + eligible_actual_tolls  # sum once at close under section 6.4
```

| Rule | Detail |
|---|---|
| Inputs | Request one route per distinct routing mode needed for eligible types. Use that route for distance, traffic and static duration, toll advice and fare. Omit unsupported options and never substitute a car route for a motorbike |
| Taxi waiting | TRAFFIC_PROXY uses max(0, duration_s − static_duration_s) as estimated_wait_s. EXCLUDE sets it to zero. |
| Distance and time | Pro-rated; the whole trip duration |
| Fixed price | Exact active polygon only. Choose the smallest matching place |
| Surcharges | The fare's three keys; empty means not charged. Night, Sunday and holiday by the server's clock when the price is quoted, in Colombia time, never the phone's. Airport when the pickup or drop-off is inside the airport's exact area (no 200 m margin) |
| Holiday dates | From the `holidays` Python library inside the backend (0.99 or later, which has the holiday added in June 2026); no outside service is called. A test checks its 19 dates for 2027. When the holidays change, the library is updated |
| Rounding | To `rounding_minor`; halves round up |
| Quote | Sign pins, base, fare version, payment options, toll mode and notice version for five minutes. Use the confirmation rules in Fares |
| Early end asked by the rider | Same formula and fare version on `actual_distance_m`; waiting and time scaled by actual ÷ planned distance; same surcharges; never above the quote. A fixed-price ride uses the formula too. No tolls are added: receipts go to support. The driver sees the new total before collecting. If the saved route is too incomplete to price, the ride closes in REVIEW and nothing is collected until Superadmin sets the fare (#155) |
| Safety end, no-show | Fare 0 |
| Saved on the booking | `city_fare_id`, `tariff_label`, `pricing_model`, `fare_breakdown`, `quoted_fare_minor`, `toll_snapshot`, `toll_mode`, `final_fare_minor`, `tolls_total_minor`, `total_minor` |

**Medellín development example** (InRedi Taxi, version 1). Superadmin enters it in Fares ([section 7](#7-seed)).

| Key | Value | |
|---|---|---|
| `tariff_label` | MED-TAXI-2026 | |
| Starting | 5,900 | |
| Distance | 200 per 82 m | |
| Waiting | 300 per 60 s | TRAFFIC_PROXY |
| Minimum | 8,300 | |
| Airport, night and Sunday surcharges | Empty. Holiday toggle off | No additional booking fee or surge |
| Fixed price | José María Córdova airport, COP 132,000 | Toll included. The airport starts Off |

**Worked examples (unit tests, with this fare unless noted)**

| Trip | Calculation | Fare |
|---|---|---|
| 5 km, 21 min with 6 min estimated delay, Tuesday 21:30 | 5,900 + 60 × 200 + 6 × 300 | 19,700 |
| To José María Córdova airport, 24.4 km, Sunday 21:30 | Fixed price; nothing else calculated | 132,000 |
| The first trip to an airport on a holiday (Monday 12 July 2027) at 21:30, with a test fare that has surcharges (airport 2,000, night 1,000, Sunday 1,500, also on holidays) | 19,700 + 2,000 + max(1,000, 1,500) | 23,200 |
| 1 km, no traffic, Tuesday 10:00 | 5,900 + 12 × 200 = 8,300; minimum 8,300 | 8,300 |

### 6.2 Booking

- One live booking per passenger. An active account may book an eligible cash ride despite older debt. A card or Nequi booking pays older unpaid fares first ([6.5](#65-payments)).
- Family members are saved per customer (name, phone, type ADULT, TEEN, OLDER_ADULT), added by hand or from the phone's contacts.
- The booker always sees the PIN, driver and live map in the app. Once a driver is assigned the booker can **share the trip** from the app with a ready message: driver name, vehicle, plate and a live-map link (`/t/{token}`, valid until 1 hour after the trip ends). The PIN is included only when a family member travels. Inredi sends no SMS for this. If the driver changes, the link shows the new one and the PIN stays the same.
- Reject teen creation and booking while disabled, including existing contacts.
- Customers can cancel before the trip starts, free. The driver can release the ride before pickup; restart without that driver only if the category is active, otherwise cancel without charge. The new driver and the rider get an empty chat; nobody sees the first driver's messages but Superadmin.
- Each side can rate once within 7 days of COMPLETED or ENDED_EARLY. The booker rates the ride, including on family trips. That score counts once toward the final driver's average. Keep vehicle feedback linked through the booking.
- Localize the rider's tag labels (friendly driver, safe driving, clean vehicle, rude behaviour, unsafe driving, dirty vehicle, poor vehicle condition). Send stable string codes from API #36. Typed comments are independent of tags at every star level.
- A driver's rating of a family member's ride stays on that ride; it doesn't change the booker's average.

### 6.3 Dispatch

| Wave | Starts | Radius | Drivers |
|---|---|---|---|
| 1 | 0 s | 1.5 km | Up to 5 nearest |
| 2 | 15 s (or sooner) | 3.5 km | Up to 5 next |
| 3 | 30 s (or sooner) | 6 km | Up to 5 next |
| End | 45 s | — | Search again or Cancel for 30 s |

Radii, drivers per wave and seconds are in config ([6.9](#69-numbers-in-config)). Offers last 15 s; a driver holds at most 3. Only On Duty drivers assigned to a vehicle of the booking's city with the vehicle type confirmed, a fresh GPS position and no blockers get offers. Future teen service only: driver rating 4.5 or more and 20 or more completed trips. Older adult: rating 4.0 or more. New drivers without 5 ratings pass the older-adult filter. The first valid acceptance wins and closes the rest: the booking and the driver are locked while everything is checked again, so two drivers can never get the same ride.

- A position counts for offers for 30 seconds. After 10 minutes without GPS a driver without a trip goes Off Duty.
- Every new search has its own number. A timer of an older search or wave does nothing.
- A search that nobody continues closes after its 30 seconds, also after a server restart.
- At booking save the selected category and type UUIDs, routing mode, route and fare version. At assignment freeze applicable company details and agreed shares. Later edits never reprice the booking.

### 6.4 Trip and tolls

- Arrived within 150 m (GPS accuracy 50 m or better). PIN: 4 digits, 5 wrong tries lock it for 1 minute.
- Normal end, also when Superadmin closes a stuck trip: the locked price, whatever route was driven. Early end asked by the rider: [6.1](#61-cities-vehicle-types-and-fares). Safety stops and no-shows: COP 0.
- Stuck: 3× planned time + 60 minutes, or 30 minutes without GPS → "Did your trip end?" to the driver; Superadmin can close it.

#### Toll handling

1. **Choose one mode.** Use the active fare version. A fixed destination marked tolls included always wins. Otherwise inherit the fare setting. NONE and INCLUDED add zero. ACTUAL requires explicit booker acceptance. Decline unsupported routes. Never require a separate booth payment. Preview the effective mode and rider notice. Log changes with the Superadmin, time, city, vehicle type and old and new modes. Requote if terms change before booking. Once booked, keep the agreed mode even after fare edits.
2. **Explain before booking.** For ACTUAL show “Toll detected. Actual tolls will be added” when flagged, “No tolls expected. Actual tolls may still apply” for a supported negative result, or “Tolls may apply” when unknown. Show “Base fare + actual tolls with receipts” and record consent. Google provides an optional advisory only. Do not promise a count or booth alert. Show “Tolls included” for INCLUDED and “No extra toll charge” for NONE.
3. **Add toll.** When parked, enter the amount in COP and attach one receipt photo per expense. Capture server time and available GPS with permission. Notify the booker, who can view the amount and privacy-protected proof and dispute each item. Check ownership and duplicates. Send suspicious, disputed or late items to review. No routine manual approval.
4. **Finish ride.** Prompt once before drop-off. Preview the base plus eligible receipts and confirm the current breakdown before taking cash or initiating one card or Nequi payment. Only normal ACTUAL completion may add undisputed, clean, unique proof received before cutoff. A missing upload never blocks completion. Exclude late, disputed or flagged items. Preserve the charged amount after closure and resolve later disputes through support and #161. Never debit the rider a second time.

**Driver recovery.** A closed trip can have cash pending without blocking another ride. Show “Confirm amount received” on the trip detail. Restore the last result on reconnect. If no report arrives within 30 minutes, open one follow-up case. A missing report is neither a refusal nor a confirmed payment. No commission posts while pending.

**Example in COP.** A 30,000 base plus receipts for 12,000 and 8,000 gives 50,000. A 15% commission on the base is 4,500. The digital payee receives 45,500 before offsets. For cash the driver collects 50,000 and owes 4,500. An inclusive fare of 30,000 stays at 30,000, with no additional toll earning.

### 6.5 Payments

**Until Wompi is ready**, payments and payouts run on a **temporary development mock**: approved, declined, error, no balance, pending, no answer, repeated messages, Nequi refused, payout failed and low balance can all be tested. The app shows test cards and never asks for a real one. Once access arrives, replace the mock with Wompi in code for payments and payouts. Remove the mock from the application build. Keep test fixtures isolated. Verify separate collection and payout credentials, webhooks and sandbox tests before activation. The server refuses to start in production with the mock.

The ride and the payment have separate statuses. Trip completion never waits for payment, and the driver can take the next ride whatever the payment status.

| Payment status | Meaning | Rider | Driver |
|---|---|---|---|
| PROCESSING | Charge sent to Wompi at drop-off | "Procesando pago" | Next ride allowed |
| PAID | Charged | Receipt | Earning counted |
| UNPAID | Card or Nequi declined, or the charge failed at Wompi | Push and banner with **Pay now**: card or Nequi. Collected with the next card or Nequi ride (below) | Guaranteed after 7 days (below) |
| UNKNOWN | No answer from Wompi | "Procesando pago" | Checked every 5 minutes; never charged twice |

| Rule | Detail |
|---|---|
| Saving a payment method | **Card:** the app sends the card to Wompi and gets a token; the server saves it as a Wompi payment source, ACTIVE at once. **Nequi:** the rider types the Nequi phone; Wompi sends a request to the rider's Nequi app; the account is PENDING until the rider approves it there, then ACTIVE (or DECLINED). Both ask the rider to accept Wompi's terms and personal-data authorization |
| Before search | Card or Nequi: an ACTIVE payment source saved through Wompi, and an old unpaid fare paid first (next row). Cash: only if permitted for this option |
| Unpaid fare at the next booking | The app shows it on its own line, never inside the new fare: "This ride 20,000 · Pending from 12 March 30,000 · Total 50,000". **Card or Nequi:** the old fare is charged after the rider explicitly confirms the separate debt amount; if it works, the search starts and the new ride is charged at its end. If it is declined, the rider picks another eligible digital source or chooses cash for the new ride only if allowed. **Cash:** the ride goes ahead; the driver collects only this ride and the old fare stays pending. Several old fares are paid one by one, oldest first. If their payment has no answer after 20 seconds, the app offers cash for the new ride when the category allows it. If the quote expired meanwhile, the rider confirms a new one |
| Reminders | The banner until it is paid, and a polite push 1, 3 and 6 days after the trip. No fines, no interest |
| Charge | One Wompi transaction on the saved card or Nequi account for the frozen final total including eligible tolls once, reference `{payment id}-{attempt}`. The rider doesn't need to approve it. A new attempt only with another payment method, one at a time, never a blind retry. **Every attempt is kept** with its result. An attempt without an answer after 30 minutes opens a case that is reviewed every day. If money still arrives twice, a ticket opens by itself and Superadmin returns it with a manual refund of the original payment |
| Declines | A card or Nequi account declined twice is marked RIDES_BLOCKED |
| Unpaid guarantee | On day 7 Inredi pays the driver or company once, if the PIN was used, the trip finished, its route is plausible, the payment source was valid at booking and there is no sign of fraud. Any other case goes to support within 24 hours and is checked again when it is resolved. An attempt without an answer is never treated as declined. If the rider pays later, no second earning is created |
| Cash | Goes straight to the driver (notes, or a transfer to the driver's own Nequi, DaviPlata or bank account, outside the app). The driver confirms the final total collected; short, refused or disputed: amount recorded, ticket opened, the rider's card or Nequi is never charged. Dues follow the cash confirmed, without separate tolls. On COP 20,000: paid in full → 3,000; 15,000 confirmed → 2,250; refusal confirmed → 0. No dues while the case is open. Superadmin decides it in the ticket (#155); a note alone changes nothing |

Show only methods allowed by the signed quote. Recheck current availability and the selected active source before dispatch. Require renewed consent when adult passenger details change. If a method becomes unavailable, return to selection without starting a search.

### 6.6 Money

- Commission 15 % of the final fare (tolls not), IVA included. A fixed price counts in full, also when it includes tolls. The % is in config and saved on each booking, so a later change never touches old rides. The payee gets 85 % of the fare and 100 % of separately priced tolls. Card COP 30,000 → driver 25,500. Cash COP 20,000 → dues 3,000.
- COP 30,000 generates a COP 4,500 commission, which includes about COP 718 of IVA (19%). Wompi's fees come out of Inredi's part.
- Direct payouts run Monday at 09:00 Bogotá time, fleets on the first weekday monthly at 09:00. Minimum COP 20,000 except final settlement. Cleared earnings mature after 48 hours. Payouts that wait for funds are tried again every day.
- When a payout account changes, every unsent transfer waits until the new account is approved and 48 hours have passed since it was added. If it is rejected, the previous one must be verified again before it is used. A transfer already sent keeps its destination.
- Weekly example: card ride 30,000 (+25,500), cash ride 20,000 (−3,000 dues) → Monday transfer 22,500.
- Use every unpaid, unreserved earning available at cutoff, including late-clearing rides from earlier weeks or months. Deduct open commission oldest first. A period filter changes the history shown, never the amount due.
- **Pay dues** collects only the uncovered amount from a direct driver or organization admin. The payer confirms the exact amount in Inredi and uses a one-time card token or approves the request in Nequi. Never debit a payout account automatically. Show payments, offsets and transfers separately with dates, amounts, status and reference.
- At settlement, a positive net below the minimum stays available for the next run. Keep its matching dues available for offset and show only the net carry. A zero or negative net sends no money. Record any full offset once and ask for the remainder in-app. If there are no earnings, leave the debt open without creating a payout.
- Notify on the first uncovered balance after settlement, or immediately if over the cap. Block new duty when still uncovered seven days after that notice or above COP 100,000 (company limit multiplied by active drivers). Reminders and retries never reset the deadline. Recheck after payment or offset and remove only the resolved blocker. Never interrupt an active ride.

| Eligible earnings (COP) | Open dues | Transfer | Carried forward | Pay dues |
|---:|---:|---:|---:|---:|
| 100,000 | 20,000 | 80,000 | 0 | 0 |
| 30,000 | 20,000 | 0 | 10,000 | 0 |
| 20,000 | 20,000 | 0 | 0 | 0 |
| 20,000 | 35,000 | 0 | 0 | 15,000 |
| 0 | 25,000 | 0 | 0 | 25,000 |

- **No wallet**: no top-ups, no spendable balance, no transfers between users, no instant withdrawals, shown as "Pagos pendientes". The money sits with Wompi.

### 6.7 Timers

| What | Value |
|---|---|
| Quote | 5 minutes |
| No-show wait | 5 minutes after arrival |
| Chat | Assignment to trip end |
| Live-map link | Until 1 hour after trip end |
| SMS and email codes | 10 minutes; at most 1 per minute and 5 per hour for each phone or email |
| Wrong password | 5 wrong tries lock the sign-in for 15 minutes |
| Search again | 30 seconds, then the booking closes |
| Driver without GPS | No offers after 30 seconds, Off Duty after 10 minutes |
| Route of a trip | A point every 15 seconds, kept 90 days |
| Rating | 7 days |
| Unpaid fare guarantee | 7 days after the trip |
| Unpaid fare reminders | 1, 3 and 6 days after the trip |
| Dues grace period | 7 days from first notice of uncovered dues |
| New payout account | Used 48 hours after it is added, once approved |
| Document alerts | 30 and 7 days before the expiry date, and on that day |
| New required document | 30 days before it blocks duty |
| Payouts waiting for funds | Tried again every day at 09:00 |

### 6.8 Notification channels

- **Onurix SMS (+57 only)** delivers a single OTP for sign-in or registration, requested resends and new-number verification. No welcome, approval, pickup PIN or routine ride SMS. Only customer SOS also sends SMS to up to five saved emergency contacts.
- **Customer and driver apps** save inbox items and send FCM push to active mobile sessions. A driver without a device token can read the inbox after sign-in.
- **Organization Admin and Superadmin** receive SMTP email for their events below, account setup and recovery. Only Superadmin receives a sign-in code by email. Neither portal uses mobile push or the inbox.
- **SOS** from either app immediately updates the Superadmin live view with sound and queues email independently. Driver SOS has no contact SMS. Operational records remain available through the portal even when email fails.

| Who | When |
|---|---|
| Customer | Driver assigned, driver arrived, toll updated, trip ended (receipt), payment declined (fare unpaid) and its reminders, Nequi account approved or declined, ticket updated, rating request |
| Family member | Nothing from Inredi: the booker shares the trip |
| Driver | Review result in app (initial fleet onboarding instructions go via the organization admin), document expiring or expired, new document asked, uncovered dues notice and payment result, duty blocked, payout paid, payout failed, payout waiting for an account, payout account changed, ticket updated, rating request |
| Company admin | Activation, review result (drivers, vehicles, bank account), documents expiring, new document asked, uncovered dues notice and payment result, payout paid, payout failed, bank account changed, a driver who deleted the account, ticket updated. Include the temporary password in the activation email only once |
| Superadmin | SOS opened (with sound), application revisions waiting, new contact request, uncertain payments requiring action, payouts failed or waiting for funds |

### 6.9 Numbers in config

These have a default in the code and can be changed in `.env` ([keys](backend_codebase_plan.md#31-envexample)), then `api`, both workers and `beat` are restarted. They are not in the Superadmin portal. Prices are never here: they are in the Fares tab.

| Number | Default |
|---|---|
| Search waves | 1.5, 3.5 and 6 km |
| Drivers per wave | 5 |
| Time to answer an offer | 15 seconds |
| Commission, IVA included | 15 % |
| IVA | 19 % |
| Minimum payout | COP 20,000 |
| Cash dues limit | COP 100,000 |
| Pin suggestion radius | 200 m. It never makes an outside point allowed |

### 6.10 Deleting an account

Start deletion in either app or the web flow. Stop new bookings on acceptance, preserve access to settlement status and erase eligible data as soon as dependencies clear.

| | |
|---|---|
| Pending | Finish live rides, reconcile uncertain payments and debts, and settle balances. Show each reason and next action |
| Small balance | Create a final settlement below the normal threshold. If the provider minimum prevents transfer, open a manual case and retain proof. No forfeiture |
| Erased | Name, phone, email, birth date, ID and licence numbers, address, photo, saved places, contacts, family members, saved payment methods, documents and their files; the family member's name and phone on past rides |
| Kept | Only what accounting, disputes and logs need, with as little location and contact data as possible. Nothing of an open case is erased |
| Direct driver's taxi | Deleted with its documents; the plate is free |
| Fleet driver | Leaves the company, which is notified. The driver's own documents are erased too |
| Afterwards | The phone can sign up again as a new account |

### 6.11 What keeps it reliable

| If this happens | What the system does |
|---|---|
| The rider or driver taps twice, or the connection drops | Each action has its own key. A repeat gets the first answer; nothing is booked, charged or added twice |
| The server stops right after End Ride | The charge was saved in the same step as the trip. It is sent when the server is back |
| Wompi doesn't answer | The try is marked as sent and only looked up, every 5 minutes. Never charged again blindly |
| Wompi sends its message twice, late or in another order | Every message is saved first; the result is the same |
| Ten drivers accept at once | The ride is locked; one wins, the others see that it was taken |
| The same plate, phone or ID number is sent twice at once | The database keeps the first; the other gets "already registered" |
| Two drivers of one company taxi go On Duty at once | The taxi is locked; one goes On Duty, the other sees that it is in use |
| Redis or a worker restarts during a search | The search goes on within 10 seconds |
| A big payout run on Monday | Ride search and SOS have their own worker and don't wait |
| A driver releases the ride | The full history stays: every driver, time and reason |
| Safe nonfinancial work keeps failing | It is tried again for up to 24 hours, then the team gets an error alert. Pushes and SMS only for 10 minutes: an old "your driver arrived" helps nobody |

### 6.12 Support and coverage

- Each role has help in Spanish. A ticket is a chat with Inredi: both sides write, with up to 5 images per message, until Superadmin closes it. A closed ticket can be read but never opened again; for anything else the user opens a new one. Only the people in it can see it.
- Switching a city or a destination Off stops new bookings there. Trips in progress, support, unpaid fares and payouts continue.

---

## 7. Seed

Run migrations and then `python -m app.cli seed`. Use stable, predefined UUIDs for the Taxi category and both seeded vehicle types. Match Superadmin by email. Create the 12 checklist defaults only with the first Taxi insert. Reruns preserve edits, names and removals. Log seed counts and stop on invalid rows.

| What | Seeded |
|---|---|
| Superadmin | From `.env`: `SUPERADMIN_EMAIL`, `SUPERADMIN_PASSWORD` (min 12 characters), `SUPERADMIN_NAME` (default "Superadmin"). Created only if the email doesn't exist; the password is never changed, logged or printed |
| Vehicle category | Taxi, public plate, car routing, affiliation required, licences C1–C3, 4–6 passenger seats, cash allowed, active |
| Category checklists | The 12 [Taxi defaults](#56-category-checklists). Seed once without restoring or duplicating renamed or removed rows |
| Vehicle types | InRedi Taxi (4+ seats, active) and InRedi Taxi XL (6+ seats, inactive). EV only defaults off. Superadmin may add Taxi EV |

Cities and fares are not seeded. **First setup in the portal**, once:

1. Add Medellín, its outside places (all Off) and test addresses inside, on the edge and outside.
2. Enter the fare of [6.1](#61-cities-vehicle-types-and-fares). The airport's fixed price does nothing while the airport is Off.
3. Switch Medellín On and try a few quotes.

---

## 8. Technology

- Python 3.13 (uv), FastAPI, SQLAlchemy (async), Alembic, PostgreSQL 16 with PostGIS, Redis (driver positions GEO, SMS and email codes, WebSocket tickets, realtime events), two Celery workers and beat. Details in [backend_codebase_plan.md](backend_codebase_plan.md).
- REST at `/api/v1`, grouped by app (`/rider`, `/driver`, `/organization`, `/superadmin`), and the WebSocket in the same FastAPI app, sharing one service layer.
- Providers: Google Maps SDK, Places and Routes; OpenStreetMap search (city and airport areas, used only by Superadmin); Onurix (Colombian OTP and emergency SMS); SMTP (portal emails); FCM (push to Android and iOS); Wompi (cards, Nequi, in-app dues, payouts); AWS S3 (documents and receipts).
- Personal data: ID, licence and bank account numbers are encrypted, passwords use bcrypt, and card and Nequi details stay at Wompi. Opening someone's documents is logged.
- Money in integer centavos; times in UTC, business rules (night, Sunday, holidays, payout days) in `America/Bogota`.
- Duplicates are prevented by request keys, unique indexes and statuses that only move forward: every handler, including the Wompi webhook, is safe to run twice. A Wompi timeout is not a failure: check the result later.
