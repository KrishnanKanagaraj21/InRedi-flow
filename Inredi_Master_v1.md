# Inredi • Phase 1 master plan

**Version 1.0 · Colombia: Bogotá, Medellín and Cali**

Inredi is a ride-booking platform in Colombia. Riders pick a **ride option** (InRedi Taxi at launch; InRedi Go, XL and Moto later) and get a fixed price. Drivers, independent or with a fleet company, drive a **taxi** (public plate) or a **private vehicle** (car or motorcycle). Both can be approved in Phase 1; private ride options stay off until the client confirms the legal and tax position.

Phase 1 builds the core working application. Hardening (MFA, sessions, encryption of personal data) comes next ([section 8](#8-before-production-and-next-phase)).

| File | What it contains |
|---|---|
| **Inredi_Master_v1.md** (this file) | Scope, apps and screens, rules, decisions |
| [Inredi_Onboarding_v1.md](Inredi_Onboarding_v1.md) | Fields and documents for organizations, drivers and vehicles, by kind and owner |
| [Inredi_Database_Schema_v1.md](Inredi_Database_Schema_v1.md) | The 30 tables |
| [Inredi_API_v1.md](Inredi_API_v1.md) | 68 REST endpoints, realtime events, Wompi webhook, background jobs |
| [Inredi_Bootstrap_Seed_v1.md](Inredi_Bootstrap_Seed_v1.md) | Seeded data: Superadmin from `.env`, vehicle categories, ride options, cities |
| [Inredi_Fares_v1.md](Inredi_Fares_v1.md) | Price calculation: formulas, constants per city and option, early end, worked examples |
| [Inredi_Commercial_Model_v1.md](Inredi_Commercial_Model_v1.md) | How money comes in and goes out; why no wallet licence is needed |
| [Inredi_Booking_and_Payout_Flows_v1.pdf](Inredi_Booking_and_Payout_Flows_v1.pdf) | Flow diagrams: vehicle types, fares, ride and driver lifecycles, booking, payouts |

---

## 1. Phase 1 at a glance

### Included

- **Riders** book for themselves, for a guest (saved guest or a phone contact), or for their teen (14–17, with the adult's approval and card).
- **Payment** by Cash or a saved card. Cash includes Nequi, DaviPlata or a transfer straight to the driver. A card is held before any driver is contacted.
- **Fare** fixed at booking. Taxi: the city's official tariff. Private options: base + per km + per minute, with a minimum. Fares are constants in code.
- **Dispatch** in 3 waves: up to 5 nearest drivers within 1.5 km, then 3.5 km, then 6 km, 15 seconds each. First to accept wins.
- **Drivers**: independent or fleet. Superadmin reviews every organization, driver, vehicle and payout account, and confirms each vehicle's ride options. Expired documents block duty automatically.
- **Money**: Inredi keeps 15 % of the fare, IVA included. Direct drivers are paid weekly (Monday); companies monthly. Commission on cash rides is netted from card earnings, then collected by payment link.
- **Safety and support**: pickup PIN, SOS with "Call 123", emergency contacts, two-way ratings, trip chat, support tickets, in-app notifications.
- **Cities**: Bogotá, Medellín and Cali, seeded. No admin screens for cities, fares, categories or ride options.

### Not in Phase 1

| Left out | When |
|---|---|
| Private ride options for riders (InRedi Go, XL, Moto); seeded but off | A release, after the legal and tax position is confirmed |
| Women-drivers ride option (driver gender is already collected) | When the client asks for it |
| Motocarro (registration closed) | When the client asks for it |
| Screens for cities, fares, categories, ride options; zone and airport surcharges | Management module, next phase |
| MFA, sessions and devices, recovery codes, encrypted personal data, idempotency keys, webhook inbox | Next phase (before production) |
| Commission export, invoicing integration, municipal tax logic | Next phase; the accountant works from the Bookings list |
| Rider penalties (cancellation or no-show fees, strikes) | Next phase |
| Trips between municipalities, destination changes, extra stops | Next phase |
| Instant withdrawals, tips, in-app PSE or Nequi | Next phase |
| Live fleet map, duty history | Next phase |

---

## 2. The apps

| App | Who | Sign-in | Main jobs |
|---|---|---|---|
| Customer app (Android, iOS) | Adults 18+, teens 14–17 linked to an adult | Phone + SMS code | Book, pay, approve a teen's ride, chat, rate, SOS, support |
| Driver app (Android, iOS) | Direct and fleet drivers | Phone + SMS code | Apply, documents, On/Off Duty, offers, trips, cash confirmation, earnings, dues |
| Organization portal (web) | Fleet company admin | Email + password | Drivers, vehicles, rides, earnings, payouts, support |
| Superadmin portal (web) | Inredi team | Email + password | Reviews, customers, bookings, payouts, SOS, support, logs |

---

## 3. How a ride works

1. The rider sets pickup and destination. The app shows a fixed fare for each ride option the city offers.
2. The rider chooses who travels: **Me**, **Someone else** (a saved guest, a phone contact, or a new name and phone) or **My teen**.
3. The rider picks Cash or a card and taps **Book Ride**.
4. Teen ride: the adult gets the request, picks their card and approves within 3 minutes.
5. Card: Wompi holds the fare. A decline stops the booking (pay cash instead).
6. Search: wave 1, 2, 3, only vehicles of that city with that ride option confirmed. Nobody in 45 seconds: the rider can search again or cancel within 30 seconds.
7. A driver accepts. The rider (or the guest by SMS) gets the driver, plate and a 4-digit PIN.
8. The driver taps Arrived within 150 m. The rider gives the PIN and the trip starts. No rider after 5 minutes: No Show, fare 0.
9. The driver taps End Ride. Cash: the driver confirms the amount. Card: the fare is captured.
10. Both can rate within 7 days. Issues go to support tickets.

The [PDF](Inredi_Booking_and_Payout_Flows_v1.pdf) shows every branch.

---

## 4. Onboarding

Organizations request access through a public form; drivers apply in the driver app (direct) or are added by their company (fleet); vehicles are registered by the direct driver or the company. Every record is reviewed as a whole: PENDING → APPROVED, ON_HOLD (correct and resend) or REJECTED. Full field and document lists: [onboarding document](Inredi_Onboarding_v1.md).

---

## 5. Screens

Keep every screen minimal: one list, filters on top, a detail panel, few buttons. Every app and portal has a notification bell with the inbox.

### 5.1 Superadmin portal (10 tabs)

| Tab | What it shows and does |
|---|---|
| Dashboard | Live searches and trips, open SOS, reviews waiting, next payout, Wompi balance alert |
| Organizations | **Requests** (PENDING, ON_HOLD) and **Companies**. Detail: data, documents, drivers, vehicles, bank, dues. Approve, put on hold, reject; review the bank; activate or deactivate (reason) |
| Drivers | **Verification** (drivers waiting for review) and **Drivers** (all). Filters: type, city, status, documents expired or expiring in 30 days, dues open or overdue, blocked, on duty. Detail: profile, documents with dates, vehicle, blockers, rides by month, rating, cancellation rate, payout account, dues with **Record payment**. Approve (enter valid-until dates), put on hold, reject; review the payout account; activate or deactivate |
| Vehicles | **Verification** and **Vehicles**, same filters. Approve (dates and ride options, suggested ones pre-ticked), put on hold, reject; change ride options later; activate or deactivate |
| Customers | Search by phone or name. Profile, guests, family links (review teen links), bookings, tickets. Activate or deactivate (also safety bans) |
| Bookings | Filters: city, status, date, live, stuck. Detail: rider, driver, vehicle, timeline, fare breakdown, payment (hold, capture, refunds), cash result, chat. **Close trip** for a stuck trip |
| Payouts | Transfers by cycle and status; waiting-for-funds alert |
| SOS | Live list with sound. Detail: who, booking, last point on a map, contacts alerted. Acknowledge, resolve with a note |
| Support tickets | Raised by customers, drivers, company admins or the system. Filters: category, status. Resolve with a note; refund on a card ride (full or partial) |
| Logs | Superadmin, company admin, customer and driver logs; filters by actor, action and date |

### 5.2 Organization portal (6 tabs)

| Screen | What it shows and does |
|---|---|
| Request access (public) | Company, representative, admin account, bank and documents ([onboarding](Inredi_Onboarding_v1.md#2-organization-fleet-company)). Then "We will review your request" |
| Sign in | Email and password (after approval) |
| Drivers | List: name, phone, kind, status, on duty, dues. **Add driver** (name, phone, ID, kind). Detail: documents status, mapped vehicle, **rides by month** with fares, ratings. Deactivate or remove from the fleet |
| Vehicles | List: plate, kind, city, status, ride options, documents. **Register vehicle**. Map or unmap a driver. Deactivate |
| Rides | The fleet's rides: date, driver, vehicle, fare, payment method, status. Filters: month, driver |
| Earnings and payouts | This month: card earnings, cash dues, net, next payout; payout history; **Pay dues** (link); bank account |
| Support tickets | Raise and follow tickets |
| Company | Read-only company data and review status |

### 5.3 Customer app

| Screen | Fields and actions |
|---|---|
| Sign up / sign in | Phone, SMS code; name, email, birth date; accept terms and privacy |
| Home | Map, current location, "Where to?" |
| Ride sheet | Pickup, destination, ride option cards with fixed fare and time, fare breakdown, who travels, payment (Efectivo / Nequi / transferencia al conductor, or a card), **Book Ride** |
| Who travels | Me · Someone else: saved guests, **Pick from contacts**, **Add guest** (name, phone) · My teen |
| Waiting for the adult (teen) | Route, fare, 3-minute countdown, cancel |
| Approval (adult's phone) | Teen name, route, fare, card, Approve or Decline |
| Searching | Progress, Cancel. After 45 s: **Search again** or **Cancel** |
| Driver assigned | Driver name, photo, rating, plate, make, colour, PIN, chat, SOS, cancel with reason |
| Trip | Live map, chat, SOS |
| Receipt | Fare breakdown, payment method and status, tax note |
| Rate | 1–5 stars and a comment |
| Unpaid fare banner | Amount, **Pay now** (link) or **Use another card** |
| Profile | Name, email, photo, phone, saved places, emergency contacts (up to 5), guests, cards, family (invite a teen, list, end), **Delete account** |
| Help | Support tickets: refund request (card rides), lost item, other |
| Notifications | Inbox |
| SOS | **Call 123**; alert to Inredi and emergency contacts |

### 5.4 Driver app

| Screen | Fields and actions |
|---|---|
| Start | Phone, SMS code. A fleet driver's record is found by phone; others choose **Apply as independent driver** |
| Application | City, what you drive, personal data, licence, taxi data, vehicle (direct), payout account (direct). Status: draft, in review, on hold (with note), approved, rejected |
| Home | **On Duty / Off Duty**. Blockers with an action each ("SOAT expired on 3 March – Upload", "Dues COP 120,000 – Pay now") |
| Offer card | Ride option, pickup, distance to pickup, trip distance, fare, payment method, rider rating, 15-second countdown, **Accept** / **Decline** |
| Trip | Navigate, **Arrived**, enter PIN, **No Show** (after 5 minutes), **Start**, **End Ride**, end early (rider asked, safety), release the ride before pickup, chat, SOS |
| Cash at drop-off | Fare to collect; **Payment received** or **Report payment issue** (amount received, reason) |
| "Did your trip end?" | **End Ride** or **Still on trip** |
| Pagos pendientes (direct) | This week: card earnings, dues, net, next Monday payout; history. Without an account: "En espera: agrega tu cuenta" |
| Dues | Amount, due date, **Pay now** |
| Documents and vehicle | Status and valid-until dates; upload a renewal; ride options the vehicle can take |
| Ratings, Help, Notifications | Own average; support tickets; inbox |

---

## 6. Key rules

### 6.1 Cities, ride options and fares

- Cities, categories, ride options and fares are seeded or in code; a change is a release.
- Launch: InRedi Taxi on in all three cities. InRedi Go, XL and Moto are ready but off.
- Pickup and drop-off must be in the same active city. A vehicle gets offers only in its city and only for ride options confirmed on it.

| | Taxi (TAXI_METER) | Private (PRIVATE_SIMPLE) |
|---|---|---|
| Source | City's official tariff | Inredi's rate (placeholder) |
| Distance | Whole steps × price | Per km, pro-rated |
| Time | Only time lost in traffic | Whole trip, per minute |
| Then | Minimum; night or Sunday/holiday, door to door; round to 100 | Minimum; round to 100 |

Examples (5 km, 21 minutes with 6 in traffic, weekday 21:30): Bogotá Taxi **COP 20,000**, Medellín **19,700**, Cali **16,600**, InRedi Go **12,200**. No surge, discounts or fees. Detail: [fares document](Inredi_Fares_v1.md).

### 6.2 Booking

- One live booking per rider (self, guest or teen). An unpaid fare blocks new bookings.
- The quote is a signed token valid 5 minutes; the fare can't be changed by the app.
- Guests are saved per customer (name and phone). The guest gets the driver, plate and PIN by SMS; the booker pays and rates.
- Teens pay only with the adult's card; the adult approves every ride (3 minutes) and is told at assignment, start and end. The link must be APPROVED.
- Customers can cancel before the trip starts, free. The driver can release the ride before pickup; the search restarts and that driver is excluded.

### 6.3 Dispatch

| Wave | Starts | Radius | Drivers |
|---|---|---|---|
| 1 | 0 s | 1.5 km | Up to 5 nearest |
| 2 | 15 s (or sooner) | 3.5 km | Up to 5 next |
| 3 | 30 s (or sooner) | 6 km | Up to 5 next |
| End | 45 s | — | Search again or Cancel for 30 s |

Offers last 15 s; a driver holds at most 3. Only On Duty drivers mapped to a vehicle with the ride option confirmed, a fresh GPS position and no blockers get offers. The first valid acceptance wins and closes the rest.

### 6.4 Trip

- Arrived within 150 m (GPS accuracy 50 m or better). PIN: 4 digits, 5 wrong tries lock it for 1 minute.
- End types: normal (locked fare); rider asked to stop early (re-priced on actual distance, never above the quote); safety (fare 0 and a safety ticket); stuck trip closed by Superadmin (locked fare).
- Stuck: 3× planned time + 60 minutes, or 30 minutes without GPS → "Did your trip end?" to the driver; Superadmin can close it.

### 6.5 Payments

| Situation | What happens |
|---|---|
| Card can't take a hold | "Pay cash" for that booking; the card is marked for rides blocked |
| Hold expired before capture | The saved card is charged as a normal payment |
| That fails | Fare UNPAID; no new bookings until paid by link or another card |
| Final fare lower than the hold | Partial capture, or capture and refund the difference |
| Wompi result unknown | Checked every 15 minutes; never retried blindly |
| Cash short, refused or disputed | Amount recorded, ticket opened; the rider's card is never charged |

### 6.6 Money

- Commission 15 % of the fare, IVA included; the driver always gets 85 %. Card COP 30,000 → driver 25,500. Cash COP 20,000 → dues 3,000. Weekly transfer for both: 22,500.
- Direct drivers paid Monday 09:00; companies the first business day at 09:00. Minimum COP 20,000; card money counts 48 h after capture (and 48 h after an account change).
- Dues are netted at each payout; the rest gets a 7-day link. Unpaid after 7 days, or over COP 100,000 (companies: × active drivers), blocks duty.
- No wallet: no top-ups, no spendable balance, no instant withdrawals. Detail: [commercial model](Inredi_Commercial_Model_v1.md).

### 6.7 Timers

| What | Value |
|---|---|
| Quote | 5 minutes |
| Adult approval (teen ride) | 3 minutes |
| Card hold check | Up to 10 minutes |
| No-show wait | 5 minutes after arrival |
| Chat | Assignment to trip end |
| Rating | 7 days |
| Fleet driver and teen invitations | 48 hours |
| Account deletion grace | 30 days |
| Dues and unpaid-fare links | 7 days |
| Document alerts | 30 and 7 days before valid-until |

### 6.8 In-app notifications

Each is saved in `notifications` (inbox) and sent as push; some also by SMS.

| Who | When |
|---|---|
| Customer | Driver assigned, driver arrived, trip ended (receipt), fare unpaid, refund issued, ticket updated, rating request, teen invitation |
| Adult (teen rides) | Approval request (also SMS), assignment, start and end of the teen's trip, family link reviewed |
| Guest | SMS only: driver, plate and PIN |
| Driver | Review result, document expiring or expired, dues link, duty blocked, payout paid, payout waiting for an account, ticket updated, rating request |
| Company admin | Review result (organization, drivers, vehicles), documents expiring, dues link, payout paid, ticket updated |
| Superadmin | SOS opened (with sound), new reviews waiting |

---

## 7. Decisions

| # | Topic | Decision |
|---|---|---|
| 1 | Coverage | Bogotá, Medellín, Cali, seeded. Adding a city is a release |
| 2 | Fares | Constants in code per city and option, with a label saved on each booking. No fare tables, no zones, no airport surcharge |
| 3 | Vehicles | Categories TAXI, PRIVATE_CAR, MOTORCYCLE (MOTOCARRO inactive), each holding its own rules. The system suggests ride options; Superadmin confirms them |
| 4 | Reviews | One status per organization, driver, vehicle or family link (PENDING, ON_HOLD, APPROVED, REJECTED). Documents carry only `valid_until` |
| 5 | Dispatch | 3 waves (1.5, 3.5, 6 km), 5 drivers each, 15 s offers, 3 open offers at most, first acceptance wins |
| 6 | Commission | 15 % including IVA, taxi and private. Taxi fare excluded from IVA; on private rides Inredi is an intermediary (tax advisor to confirm) |
| 7 | Cash commission | Dues netted at each payout, then a 7-day link, then duty block; COP 100,000 cap |
| 8 | Guests | Saved per customer; picked from the list or the phone's contacts |
| 9 | Teens | Adult's card only; adult approves every ride; link reviewed by Superadmin |
| 10 | Fleet drivers | Added by the company (no invitation table); the driver signs in with that phone. No membership history |
| 11 | Organizations | Request form with documents; Superadmin approves; the admin then signs in. No invitation or activation link |
| 12 | Sign-in | Customers and drivers: phone + SMS code. Admins: email + password, no MFA in Phase 1. First Superadmin from `.env` |
| 13 | Personal data | Plain text in Phase 1; passwords hashed; cards only at Wompi |
| 14 | Soft delete | `is_active` and `is_deleted` on people, vehicles and other records; account deletion anonymizes after 30 days |
| 15 | Rider abuse | No-show costs 0; no fees or strikes in Phase 1 |
| 16 | Early end | Rider request re-priced, capped at the quote; safety = 0 plus a ticket |
| 17 | Driver gender | Collected and checked against the ID; not used for dispatch in Phase 1 |
| 18 | Logs | Four tables: superadmin, company admin, customer, driver. Superadmin only |
| 19 | Accounting | Commission and IVA saved on each booking; invoices issued outside the app |
| 20 | Superadmin scope | No screens for cities, fares, categories or ride options |

---

## 8. Before production and next phase

| Gate | Who | Notes |
|---|---|---|
| Wompi production access | Inredi and Wompi | Holds, payment links, third-party payouts, and Wompi's written authorization to collect for drivers and fleets |
| Fare check | Client and counsel | Each city's constants match the current decree; worked examples pass |
| Private ride options | Client, counsel, tax advisor, Wompi | Legal position (bill 430/2026 pending), IVA treatment, receipt wording, Wompi acceptance |
| Transport and teen service | Counsel | Platform role with taxi companies; teen consent wording; privacy notices (Law 1581/2012) |
| Security hardening | Engineering | MFA for portals, session and device control, encryption of ID numbers, phones and bank accounts, idempotency keys, webhook inbox, audit of document views |

### Open decisions (default used until changed)

| # | Decision | Default |
|---|---|---|
| 1 | Dues on a short, refused or disputed cash ride | None until the ticket is resolved |
| 2 | Superadmin closing a stuck cash trip | Records what the driver reports |
| 3 | Payouts to a deactivated organization | Continue for money already earned |
| 4 | Driver or customer loses their phone number | Support ticket; Superadmin updates the phone |
| 5 | Balance under COP 20,000 when a driver deletes the account | Paid out anyway |
| 6 | Company dues cap | COP 100,000 × active drivers |
| 7 | Guest name and phone kept with the booking | Kept 10 years; privacy review |
| 8 | Bogotá's app-booking tariff instead of the meter | Meter tariff |
| 9 | Airports outside the city | Not supported |
| 10 | Private ride options and their rates | Placeholders, off |
| 11 | Medellín night surcharge; Cali waiting charge | None; COP 150 per 30 s |
| 12 | Launch cities | Bogotá, Medellín, Cali |

---

## 9. Technology

- Python, FastAPI, SQLAlchemy (async), Alembic, PostgreSQL with PostGIS, Redis (GEO for driver positions, SMS codes, rate limits), Celery worker and scheduler.
- REST at `/api/v1` and a WebSocket service sharing one domain layer.
- Providers: Google Maps SDK, Places and Routes; Twilio (SMS); FCM and APNs (push); Wompi (cards, payment links, payouts); file storage for documents.
- Money in integer centavos; times in UTC, business rules in Colombia time.
