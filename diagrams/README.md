# Inredi Phase 1 — Application Flow Diagrams

Updated from the latest Phase 1 specifications (`Inredi_Master_v1.md`, `Inredi_API_v1.md`, `Inredi_Database_Schema_v1.md`, and `backend_codebase_plan.md`): 45 tables, 164 REST endpoints, 16 WebSocket events, and 2 Wompi webhooks.

## Diagrams

1. **Entire App Flow** (`01_entire_app_flow.mmd`) — End-to-end architecture across Seed & Medellín setup, Customer App (18+ only), Driver App (1 phone session), Organization Portal (8 screens), and Superadmin Portal (14 tabs).
2. **Customer App Flow** (`02_customer_app_flow.mmd`) — Adults 18+, filters, cash/card/Nequi, toll consent, prior debt check, Share Trip (`/t/{token}`), ratings with tags, and immediate account deletion.
3. **Driver App Flow** (`03_driver_app_flow.mmd`) — Direct & fleet onboarding, whole-revision reviews, Change Taxi, 17 duty blockers, multi-driver lock, tolls, preview+commit end trip, cash recovery, and in-app Pay dues.
4. **Organization Portal Flow** (`04_organization_portal_flow.mmd`) — Public contact form, Superadmin Create & Activate, temporary password first sign-in, and 8 screens including Logs and in-app Pay dues.
5. **Superadmin Portal Flow** (`05_superadmin_portal_flow.mmd`) — 2-step email code sign-in, persistent alerts, 14 tabs (including Vehicle categories/checklists, Vehicle types, Cities, Fares, Contact requests, and Finance).
6. **Booking, Dispatch, Tolls & Money Flow** (`06_booking_dispatch_and_money_flow.mmd`) — Booking lifecycle (no pre-auth hold), 3-wave dispatch, category-off cancellation, tolls, async outbox settlement, 7-day guarantee, in-app dues, payouts, and manual Finance refunds.

> **Note:** Existing `.svg` files in this folder reflect the previous flowchart version and were not re-rendered because `mmdc` (Mermaid CLI) is not installed in this environment.

---

## 1. Entire App Flow

```mermaid
flowchart TB
    %% Entire Inredi Phase 1 Application Architecture & End-to-End Flow
    subgraph INTERFACES["4 Interfaces & Roles"]
        direction LR
        CA["Customer App\n(Android / iOS)\nAdults 18+ Only (Teens Disabled)\nPhone + Onurix SMS OTP"]
        DA["Driver App\n(Android / iOS)\nDirect & Fleet Drivers\nPhone + Onurix SMS OTP\n(1 Active Phone Session)"]
        OA["Organization Portal\n(Web - 8 Screens)\nFleet Company Admin\nEmail + Password + SMTP Email"]
        SA["Superadmin Portal\n(Web - 14 Tabs)\nInredi Operations Team\nEmail + Password + 6-digit Email Code"]
    end

    subgraph CATALOG["0. Seed & Superadmin Setup (Medellin Launch)"]
        SEED["Deploy Seed\nSuperadmin (.env), Taxi Category,\n12 Editable Checklists,\nInRedi Taxi (on) & Taxi XL (off)"] --> CFG["Superadmin Setup Tabs\n- Vehicle Categories & Checklists\n- Vehicle Types (EV / Seats)\n- Cities (OSM Search + Test Addresses)\n- Fares (Versioned, Toll Mode, Fixed Prices)"]
        CFG --> READY_CITY["Medellin Active\nOutside Places (e.g. JMC Airport)\nStart Off (Toggleable)"]
    end

    subgraph ONBOARDING["1. Onboarding & Whole-Revision Reviews"]
        CONTACT["Public Contact Form\n(Web - No Sign-In)\nCompany or General Inquiry"] --> SA_ORG["Superadmin Calls & Enters Details\nCreate & Activate\n(DRAFT -> APPROVED)\nEmails Temporary Password"]
        SA_ORG --> OA_FIRST["Org Admin First Sign-In\nSets New Password + Accepts Terms\nEnters Fleet Drivers & Vehicles\n(Multi-Driver per Vehicle)"]
        DRV_APP["Direct Driver Self-Applies\n+ Registers Own Vehicle\n(or Change Taxi)"] --> SA_REV["Superadmin Whole-Revision Review\nSeparate Driver & Vehicle Decisions\nDRAFT -> PENDING -> APPROVED / REJECTED\n(Payout Account Reviewed Separately)"]
        OA_FIRST --> SA_REV
        SA_REV --> DRV_RDY["Driver Ready for Duty\n(1 Driver On Duty per Vehicle)"]
    end

    subgraph BOOKING["2. Quote, Payment Eligibility & Booking"]
        Q_REQ["Rider: Pins + Optional Filters\n(Vehicle Type, Min Rating)\nInside Active City / Allowed Place"] --> FARE_CALC["Server Fare Engine\nGoogle Routes (1 Call per Mode)\nCITY_STEPS / DISTANCE_TIME / FIXED\n5-min Signed Quote Token + Toll Notice"]
        FARE_CALC --> RIDER_SEL["Choose Rider & Payment\nMe or Consenting Adult Family Member\nCash (if Category Allows) / Card / Nequi\nAccept ACTUAL Tolls if Required"]
        RIDER_SEL --> DEBT_CHK{"Card / Nequi with\nPrior UNPAID Fare?"}
        DEBT_CHK -->|Yes| SETTLE_OLD["Confirm & Pay Old Debt First\n(Oldest First; 20s Timeout Offers\nCash if Category Allows)"]
        SETTLE_OLD -->|Paid| DISPATCH
        DEBT_CHK -->|No / Cash Eligible| DISPATCH["Create Booking (Idempotency-Key)\nNo Pre-Auth Hold — Immediate Search"]
    end

    subgraph DISPATCH["3. 3-Wave Dispatch (worker-dispatch + Redis GEO)"]
        W1["Wave 1: 0-15s\nUp to 5 drivers <= 1.5 km"] --> W2["Wave 2: 15-30s\nUp to 5 drivers <= 3.5 km"]
        W2 --> W3["Wave 3: 30-45s\nUp to 5 drivers <= 6.0 km"]
        W3 -->|No Winner in 45s| RETRY["Retry Available (30s)\nor Close as NO_DRIVER"]
        W1 & W2 & W3 -->|Locked First Accept Wins| ASSIGNED["Driver Assigned\n4-digit PIN + Live-Map Link /t/{token}\nBooker Shares Trip (No SMS from Inredi)"]
    end

    subgraph TRIP["4. Trip Execution, Tolls & Safety"]
        ASSIGNED --> ARR["Driver Arrived (<= 150 m, acc <= 50 m)\n5-min No-Show Timer"]
        ARR -->|Valid 4-digit PIN| IN_PROG["Trip In Progress\nLive GPS (4s) + Route Saved (15s, 90d)\nPer-Driver Chat + Stuck Monitor"]
        ARR -->|5 min elapsed| NOSHOW["NO_SHOW (COP 0)"]
        IN_PROG -->|Parked - ACTUAL Mode| TOLL_ADD["Driver Adds Toll + Clean Receipt Photo\nBooker Notified (Can Dispute)"]
        IN_PROG -->|SOS Button| SOS_FLOW["SOS Alert (outbox_events)\nCall 123 + Customer Contact SMS\n+ Superadmin Live Sound & Email"]
        IN_PROG --> END_TRIP["Preview & Commit End Trip (end_token)\nNormal: Locked Base + Eligible Tolls\nEarly: Re-priced <= Quote (or REVIEW)\nSafety: COP 0 + Ticket"]
    end

    subgraph MONEY["5. Async Settlement, Guarantee, Dues & Payouts"]
        END_TRIP -->|Card / Nequi| OUTBOX_CHG["Outbox CHARGE_PAYMENT -> Worker\n1 Attempt After Drop-Off (Mock / Wompi)\nUNKNOWN Reconciled Every 5 min"]
        OUTBOX_CHG -->|PAID| SPLIT["85% Fare + 100% Digital Tolls\n(Available After 48 h)\n15% Commission (incl. 19% IVA)"]
        OUTBOX_CHG -->|UNPAID| GUAR["Reminders Days 1, 3, 6\nDay 7 Guarantee Check\n(If PIN + Valid Trip -> Credit Once)"]
        END_TRIP -->|Cash| CASH_CONF["Confirm Cash Total\n(PENDING Allowed for ACTUAL/Early;\n30-min Follow-Up Ticket)"]
        CASH_CONF -->|FULL| DUES["15% Commission on Base Fare\n-> Open Dues (No Tolls)\nOffset Oldest First or In-App Pay Dues"]
        CASH_CONF -->|SHORT / REFUSED / DISPUTED| TKT["Support Ticket (No Dues Yet)"]
        SPLIT --> PAYOUT["Daily Payout Run (09:00 Bogota)\nDirect: Mon (Bank / Nequi)\nOrg: 1st Weekday (Bank Only)\nMin COP 20,000 + 48 h Account Hold"]
        DUES --> PAYOUT
        GUAR --> PAYOUT
        END_TRIP --> POST["Ratings (7d + Tags) + Chat Tickets\nFinance: Manual Refunds & Disputes"]
    end

    CA --> Q_REQ
    CA --> SOS_FLOW
    DA --> DRV_APP
    DA --> DRV_RDY
    DA --> TOLL_ADD
    DA --> END_TRIP
    OA --> OA_FIRST
    SA --> CFG
    SA --> SA_ORG
    SA --> SA_REV
    SA --> SOS_FLOW
    SA --> POST

    classDef iface fill:#1e3a8a,stroke:#1e40af,color:#ffffff,stroke-width:2px;
    classDef gate fill:#b45309,stroke:#92400e,color:#ffffff;
    classDef success fill:#047857,stroke:#065f46,color:#ffffff;
    classDef alert fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class CA,DA,OA,SA iface;
    class DEBT_CHK gate;
    class ASSIGNED,PAYOUT,READY_CITY success;
    class SOS_FLOW,NOSHOW alert;
```

---

## 2. Customer App Flow (Adults 18+ Only, Teens Disabled)

```mermaid
flowchart TD
    %% Customer App Flow (Android & iOS) - Adults 18+ Only (Teens Disabled)
    START(["Launch Customer App"]) --> AUTH["Sign In / Sign Up\nPhone (+57) + 6-digit Onurix SMS OTP\n(Name, Email, Birth Date 18+, Terms & Privacy)"]
    AUTH --> HOME["Home Screen\nMap + Current Location\n'Where to?' + Notification Bell"]

    HOME -->|Profile Menu| PROF["Profile & Settings\n- Saved Places (max 10)\n- Emergency Contacts (max 5)\n- Family Members (Adults / Older Adults)\n- Payment Methods (Cards & Nequi)\n- Sign Out / Delete Account"]
    PROF -->|Add Nequi| NEQUI_WAIT["Approve in Nequi App\n(PENDING -> ACTIVE / DECLINED)"]
    PROF -->|Delete Account| DEL_ACCT["Immediate Request (DELETE /rider/me)\n202 PENDING if Obligations Remain\n200 ERASED Once Settled"]

    HOME -->|Help Menu| HELP["Help & Support\nSpanish Manuals + Chat Tickets\n(Up to 5 Images per Message;\nClosed Tickets Never Reopen)"]
    HOME -->|Unpaid Fare Banner| UNPAID["Pay Unpaid Fare\nSaved Card or Nequi\n(Reminders Days 1, 3, 6;\nNever Blocks Eligible Cash)"]

    HOME -->|Enter Pins + Filters| QUOTE["Request Quote (POST /rider/quotes)\nVehicle Type & Min Rating Filters\nPickup in Active City; Drop-off in City/Allowed Place\n(200 m Pin Suggestion Only)"]
    QUOTE -->|Outside Area / Unpriced| ERR_CITY["Error: CITY_NOT_AVAILABLE /\nTOLL_UNPRICED / ROUTE_UNAVAILABLE"]
    QUOTE -->|Eligible Options| SHEET["Choose a Ride\nETA, Base Fare, Allowed Methods\n(Cash Only if Category Allows)\nToll Notice (NONE / INCLUDED / ACTUAL)"]

    SHEET --> WHO{"Who Travels?"}
    WHO -->|Me| CONFIRM
    WHO -->|Family Member| FAM["Select / Add Adult Contact\nSaved List or Phone Contacts\nConfirm Consent (No App / No SMS)\nTeen Option Hidden & Disabled"]
    FAM --> CONFIRM

    CONFIRM["Confirm Screen\nSelect Payment Method (Cash / Card / Nequi)\nAccept ACTUAL Tolls Notice if Required"] --> PAY_CHK{"Card / Nequi with\nPrior UNPAID Fare?"}
    PAY_CHK -->|Yes| PAY_OLD["Confirm & Pay Separate Old Debt\n(Oldest First; If 20 s No Answer\nOffer Cash if Category Allows)"]
    PAY_OLD -->|Declined / Error| SWITCH_SRC["Pick Another Active Source\nor Cash (If Allowed)"] --> CONFIRM
    PAY_OLD -->|Paid| BOOK
    PAY_CHK -->|No / Cash| BOOK["Book Ride (POST /rider/bookings)\nIdempotency-Key; No Pre-Auth Hold"]

    BOOK --> SEARCH["Searching Drivers (45 s)\nWaves 1 (1.5 km) -> 2 (3.5 km) -> 3 (6 km)\nCan Cancel Free"]
    SEARCH -->|Category Turned Off| CAT_OFF(["Cancelled Free (SYSTEM)\nCATEGORY_INACTIVE"])
    SEARCH -->|No Driver in 45 s| RETRY{"Search Again\nwithin 30 s?"}
    RETRY -->|Yes| SEARCH
    RETRY -->|No / Timeout| NO_DRV(["Booking: NO_DRIVER"])

    SEARCH -->|Driver Accepted| ASSIGNED["Driver Assigned\nName, Photo/Avatar, Rating, Plate, Brand\n4-digit PIN + Live Map + Share Trip (/t/token)\n(Auto-Open Share Menu for Family Member;\nPIN Shared Only for Family)\nChat + SOS + Cancel (Free)"]
    ASSIGNED -->|Driver Arrived <= 150 m| ARRIVED["Driver Arrived\nShare 4-digit PIN\n(5-min No-Show Window)"]
    ARRIVED -->|Driver Enters PIN| TRIP["Trip In Progress\nLive Map + Share Trip + Chat\nToll Added Alerts (Redacted Proof + Dispute)\nProvisional Total Updates"]
    ARRIVED -->|5 min No-Show| NOSHOW(["Trip Cancelled: NO_SHOW\nFare COP 0"])

    ASSIGNED & TRIP -->|Emergency| SOS["SOS Screen\nCall 123 + Alert Superadmin\n& Onurix SMS to Emergency Contacts"]

    TRIP -->|Trip Ended| RECEIPT["Receipt Screen\nFrozen Base + Eligible Tolls + Total\nPayment Status ('Procesando pago' if Card/Nequi)\nTax Note"]
    RECEIPT -->|Digital Charge Declined| UNPAID
    RECEIPT --> RATE["Rate Driver (within 7 days)\n1-5 Stars + Optional Tags + Comment\n(Submit or Skip)"]
    RATE --> HOME

    classDef screen fill:#0f766e,stroke:#115e59,color:#ffffff;
    classDef decision fill:#b45309,stroke:#92400e,color:#ffffff;
    classDef alert fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class HOME,SHEET,CONFIRM,ASSIGNED,TRIP,RECEIPT,PROF screen;
    class WHO,PAY_CHK,RETRY decision;
    class SOS,ERR_CITY,NOSHOW,CAT_OFF,SWITCH_SRC alert;
```

---

## 3. Driver App Flow (Direct & Fleet Drivers)

```mermaid
flowchart TD
    %% Driver App Flow (Android & iOS) - Direct & Fleet Drivers
    START(["Launch Driver App"]) --> OTP["Sign In with Phone (+57) + Onurix SMS OTP\n(1 Active Phone Session; New Phone\nEnds Old Session & Keeps Live Trip)"]
    OTP --> TYPE{"Existing Fleet\nRecord Found?"}

    TYPE -->|Yes: Approved Fleet Driver| FLEET_TERMS["Accept Terms & Privacy\n(Org Admin Entered All Details\n& Uploads Renewals; No Payout Account)"] --> HOME
    TYPE -->|No: New Direct Driver| DIR_APP["Apply as Independent Driver\n1. City & Vehicle Category (Fixed)\n2. Personal Data, ID, Licence\n3. Category Driver Documents\n4. Own Vehicle + Category Docs (+ Owner Permission)\n5. Payout Account (Optional: Bank / Nequi)"]

    DIR_APP --> SUBMIT["Submit Complete Revision\nStatus: PENDING"]
    SUBMIT --> REV{"Superadmin Reviews\nDriver & Vehicle Separately"}
    REV -->|REJECTED + Note| FIX["Correct & Resubmit\nFresh Revision"] --> SUBMIT
    REV -->|APPROVED| HOME

    HOME["Driver Home\nOn Duty / Off Duty Toggle\nDocuments & Vehicle (Change Taxi),\nRatings, Help (Chat Tickets), Inbox"]
    HOME -->|Direct Driver| EARN["Pagos Pendientes & Dues\n- Weekly Earnings (Mon 09:00, min COP 20,000)\n- 48 h Maturity & Bank Change Hold\n- Open Dues & In-App Pay Dues (Card / Nequi)"]

    HOME -->|Tap Go On Duty| DUTY_CHK{"All 17 Eligibility\nChecks Pass?"}
    DUTY_CHK -->|Failed| BLOCKERS["Duty Blocked (403)\nLists All Blockers:\nExpired Required Doc / Missing New Doc (>30 d) /\nDues >7 d or >100k / VEHICLE_IN_USE /\nCATEGORY_INACTIVE / Stale GPS"]
    BLOCKERS -->|Upload Renewal or Pay Dues| HOME

    DUTY_CHK -->|Passed| ON_DUTY["ON DUTY (Vehicle Row Locked)\nGPS Every 10 s (Off Duty After 10 m No GPS)\nMax 3 Open Offers"]
    ON_DUTY -->|Offer Received| OFFER{"Offer Card (15 s)\nRoute, Total, Pickup Distance,\nPassenger Type, Rating, Payment Method"}
    OFFER -->|Decline / 15 s Expired| ON_DUTY
    OFFER -->|Accept: Locked First Wins| ASSIGNED["Assigned to Booking\nNavigate + Per-Driver Chat + SOS\nRelease Before Pickup"]

    ASSIGNED -->|Release Ride| ON_DUTY
    ASSIGNED -->|Within 150 m & Accuracy <= 50 m| ARRIVE["Tap Arrived\n5-min No-Show Timer Starts"]

    ARRIVE -->|5 min Passed, No Rider| NOSHOW["Tap No Show\nFare COP 0 -> Back to Duty"]
    ARRIVE -->|Rider Gives PIN| PIN_CHK{"Enter 4-digit PIN\n(5 wrong -> 1 min lock)"}
    PIN_CHK -->|Valid PIN| IN_PROG["Trip In Progress\nGPS Every 4 s (Route Point Every 15 s, 90 d)\nChat + SOS (No Contact SMS)"]

    IN_PROG -->|Parked - ACTUAL Mode| TOLL["Add Toll (POST /driver/bookings/id/tolls)\nAmount + Clean Receipt Photo\n(Checksum Deduped; Provisional Total Updates)"] --> IN_PROG
    IN_PROG -->|Stuck Check: 3x Time+60m or 30m No GPS| PROMPT["'Did your trip end?'\nEnd Ride or Still on Trip"]
    PROMPT -->|Still on Trip| IN_PROG
    PROMPT -->|End Ride| END_CHOICE
    IN_PROG -->|Tap End Ride| END_CHOICE{"Preview & Commit\n(end_token for ACTUAL / Early)"}

    END_CHOICE -->|Normal End| FARE_NORM["Locked Base + Eligible ACTUAL Tolls\n(No Tolls Added for NONE / INCLUDED)"]
    END_CHOICE -->|Rider Asked Early| FARE_EARLY["Re-priced on Actual GPS Distance\n(Capped at Quote; No Tolls;\nIncomplete Route -> REVIEW)"]
    END_CHOICE -->|Safety Stop| FARE_SAFE["Fare COP 0\n+ Auto Safety Ticket"]

    FARE_NORM & FARE_EARLY --> PAY_TYPE{"Payment Method?"}
    PAY_TYPE -->|Card / Nequi| CARD_DONE["'Cobro en proceso'\nOutbox Queues 1 Wompi Charge\nNext Ride Allowed At Once"]
    PAY_TYPE -->|Cash| CASH_UI["Cash at Drop-Off\nFixed: Confirm Inline\nACTUAL / Early: Close PENDING,\nRelease Driver & Report Total Once\n(30-min Follow-Up if Missing)"]
    CASH_UI -->|FULL| DUES_REC["15% Commission on Base Fare\n-> Open Dues (No Tolls)"]
    CASH_UI -->|SHORT / REFUSED / DISPUTED| TICKET["Support Ticket Opened\n(No Dues Until Superadmin Decides)"]

    CARD_DONE & DUES_REC & TICKET & FARE_SAFE --> RATE["Rate Rider (Optional 1-5 Stars,\nComment <= 300 chars, 7 days)"] --> ON_DUTY

    classDef screen fill:#1d4ed8,stroke:#1e40af,color:#ffffff;
    classDef decision fill:#b45309,stroke:#92400e,color:#ffffff;
    classDef alert fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class HOME,ON_DUTY,ASSIGNED,IN_PROG,TOLL,CASH_UI,EARN screen;
    class TYPE,REV,DUTY_CHK,OFFER,PIN_CHK,END_CHOICE,PAY_TYPE decision;
    class BLOCKERS,NOSHOW,FARE_SAFE alert;
```

---

## 4. Organization Portal Flow (8 Screens)

```mermaid
flowchart TD
    %% Organization Portal Flow (Web) - Fleet Company Admin (8 Screens)
    START(["Public Website: Contact Form"]) --> FORM["Submit Company Inquiry\n(POST /contact-inquiries)\nName, Email, Phone, Company,\nCity, Vehicle Count, Privacy Consent"]
    FORM --> CALL["Superadmin Reviews in Contact Requests\nCalls Company & Marks Contacted / Closed"]
    CALL --> CREATE["Superadmin: Add Company\nEnters All Details, Bank (Bank Only) & Docs\nClicks 'Create and activate'\n(DRAFT -> APPROVED)"]
    CREATE --> EMAIL["SMTP Email Sent to Admin\nPortal Link + Temporary Password"]
    EMAIL --> FIRST["Screen 1-2: Sign In & First Sign-In\n(Forgot Password via Email Code)\nSet New Password (>=12 chars)\n+ Accept Terms & Privacy"]

    FIRST --> PORTAL["Organization Portal (8 Screens + SMTP Emails)"]

    PORTAL --> T_DRV["Drivers\n- Add Fleet Driver (ALL Details + Docs)\n- Submit Complete Revision -> Email Outcome\n- View Docs, Vehicle, Rides/Month, Ratings\n- Deactivate or Remove (Frees Phone)"]

    PORTAL --> T_VEH["Vehicles\n- Register Fleet Vehicle (is_ev, Category Docs)\n- Assign / Unassign Multiple Drivers Any Day\n  (Same City & Category; 1 On Duty at a Time)\n- Deactivate or Delete (Not on Live Trip)"]

    PORTAL --> T_RIDES["Rides\n- Fleet Rides by Month & Driver\n- Fare, Tolls, Payment Method & Status"]

    PORTAL --> T_EARN["Earnings & Payouts\n- Card/Nequi Earnings, Tolls, Cash Dues, Net\n- Monthly Bank Payout (1st Weekday 09:00, min 20k)\n- In-App Pay Dues (Card / Nequi Exact Amount)\n- Update Bank Account (New Row, Review + 48 h Hold)"]

    PORTAL --> T_SUP["Support Tickets\n- Chat with Inredi (Up to 5 Images)\n- Until Closed (RESOLVED)"]

    PORTAL --> T_LOGS["Logs\n- Own Admin & Fleet Driver Actions\n- Scoped to Membership Period\n- Filter by Person, Action & Date"]

    T_DRV -->|Approved & Emailed to Admin| DRV_APP["Driver Signs In via Onurix OTP\n(No Form — Accepts Terms Only)"]
    DRV_APP --> T_VEH
    T_EARN -->|Uncovered > 7 d or > 100k x Active Drivers| DUTY_BLK["All Fleet Drivers Blocked\nfrom Going On Duty"]

    classDef tab fill:#4338ca,stroke:#3730a3,color:#ffffff;
    classDef setup fill:#0f766e,stroke:#115e59,color:#ffffff;
    classDef alert fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class T_DRV,T_VEH,T_RIDES,T_EARN,T_SUP,T_LOGS tab;
    class FORM,CALL,CREATE,EMAIL,FIRST setup;
    class DUTY_BLK alert;
```

---

## 5. Superadmin Portal Flow (14 Tabs)

```mermaid
flowchart TD
    %% Superadmin Portal Flow (Web) - Inredi Operations Team (14 Tabs)
    SEED[".env Seed\nSuperadmin, Taxi Category,\n12 Editable Checklists,\nInRedi Taxi (on) & Taxi XL (off)"] --> LOGIN["Sign In (POST /auth/login)\nEmail + Password + 6-digit Email Code\n(5 Wrong Tries -> 15 min Lock)"]
    LOGIN --> PORTAL["Superadmin Portal (14 Tabs + Persistent Alerts)\nOpens to Bookings; Email Alerts (No Mobile Push/Inbox)"]

    PORTAL --> T1["1. Contact Requests\nGeneral & Company Inquiries\nNote, Contacted/Closed, Add Company"]
    PORTAL --> T2["2. Organizations\nCreate & Activate (DRAFT -> APPROVED)\nTemp Password, Bank Review, Dues History"]
    PORTAL --> T3["3. Drivers\nComplete Revision Review (APPROVE / REJECT)\nPayout Account Review, Upload, Sign Out All Phones"]
    PORTAL --> T4["4. Vehicles\nComplete Revision Review + Vehicle Types\nChange-Taxi Comparisons, Assignments"]
    PORTAL --> T5["5. Vehicle Categories\nCash Toggle, Affiliation, Routing Mode\nEmbedded Driver & Vehicle Document Checklists"]
    PORTAL --> T6["6. Vehicle Types\nName, Category, Seats, EV-Only\nAdd to Fitting Vehicles"]
    PORTAL --> T7["7. Cities\nOpenStreetMap Search, GeoJSON Backup\n'Rides Can Also End In' (Off by Default)\nMin 3 Test Addresses"]
    PORTAL --> T8["8. Fares\nVersioned (CITY_STEPS / DISTANCE_TIME)\nWaiting Policy, Toll Mode, Fixed Prices,\nPreview & Copy to Cities (ACTUAL -> NONE)"]
    PORTAL --> T9["9. Customers\nSearch, Family Members, Unpaid Fares\nSafety Ban (Deactivate), Lost Phone, Sign Out"]
    PORTAL --> T10["10. Bookings (Default Landing)\nTimeline, Route, Tolls, Payment Attempts,\nCommission/IVA, Close Stuck Trip"]
    PORTAL --> T11["11. Finance\n4 Summary Cards + Balance\nAll Transactions, Rider Payments (Manual Refunds & Disputes),\nDriver Payouts, Organization Payouts, Retry"]
    PORTAL --> T12["12. SOS (Live Sound + Email)\nOpen Cases, Last GPS on Map\nAcknowledge -> Resolve with Note"]
    PORTAL --> T13["13. Support Tickets\nChat with Images, Resolve Cash / Early Stop\nRead-Only Refund Links"]
    PORTAL --> T14["14. Logs (Audit Trail)\n4 Append-Only Tables\n(incl. DOCUMENTS_VIEWED)"]

    classDef tab fill:#7c2d12,stroke:#9a3412,color:#ffffff;
    classDef cfg fill:#1e3a8a,stroke:#1e40af,color:#ffffff;
    classDef fin fill:#047857,stroke:#065f46,color:#ffffff;
    classDef sos fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class T1,T2,T3,T4,T9,T10,T13,T14 tab;
    class T5,T6,T7,T8 cfg;
    class T11 fin;
    class T12 sos;
```

---

## 6. Booking, Dispatch, Tolls & Money Flow

```mermaid
flowchart LR
    %% Core Booking, Dispatch, Tolls & Money Settlement Flow (Updated Phase 1)
    subgraph BOOKING_STATE["Booking & Toll Lifecycle"]
        Q["Quote (5 min)\n1 Route Call per Mode\nFilters + Toll Notice"] --> B["POST /rider/bookings\n(Idempotency-Key)"]
        B --> DEBT{"Digital Method &\nOld UNPAID Fare?"}
        DEBT -->|Yes| PAY_OLD["Confirm & Settle Old Debt\n(Oldest First)"]
        PAY_OLD -->|Paid| SRCH
        PAY_OLD -->|Declined / 20s Timeout| CASH_ALT(["Another Source or Cash\n(If Category Allows)"])
        DEBT -->|No / Cash Allowed| SRCH

        SRCH["SEARCHING (45 s)\nW1: 1.5 km | W2: 3.5 km | W3: 6.0 km\n(Outbox + worker-dispatch)"]
        SRCH -->|Category Turned Off| CAT_CANC(["CANCELLED Free\n(CATEGORY_INACTIVE)"])
        SRCH -->|No Accept in 45 s| RETRY["RETRY_AVAILABLE\n(30 s Window)"]
        RETRY -->|Retry| SRCH
        RETRY -->|Timeout| NODRV(["NO_DRIVER"])
        SRCH -->|Customer Cancels| CANC(["CANCELLED Free"])

        SRCH -->|Locked 1st Accept| ASG["ASSIGNED\n4-digit PIN + /t/token\nPer-Driver Chat"]
        ASG -->|Driver Releases| SRCH
        ASG -->|<= 150 m, Accuracy <= 50 m| ARR["ARRIVED\n5-min Wait"]
        ARR -->|5 min No Rider| NS(["NO_SHOW (COP 0)"])
        ARR -->|Valid PIN| INP["IN_PROGRESS\nGPS 4 s + Route 15 s (90 d)\nACTUAL Toll Receipts"]
        INP -->|Preview + end_token| COMP["COMPLETED\n(Base + Eligible Tolls)"]
        INP -->|Early / Safety| EAR["ENDED_EARLY\n(Re-priced <= Quote /\nREVIEW / COP 0)"]
    end

    subgraph MONEY_STATE["Async Settlement, Guarantee, Dues & Payouts"]
        COMP & EAR -->|Card / Nequi| OUTBOX["Outbox CHARGE_PAYMENT\nAttempt Saved SENT First\n(Mock / Wompi)"]
        OUTBOX -->|APPROVED| PAID["PAID\n85% Fare + 100% Tolls\n(Mature After 48 h)"]
        OUTBOX -->|TIMEOUT| UNK["UNKNOWN\nReconcile Every 5 min\n(Case After 30 min)"]
        OUTBOX -->|DECLINED / ERROR| UNPAID["UNPAID Fare\nReminders Days 1, 3, 6\n(2 Declines = RIDES_BLOCKED)"]
        UNPAID -->|Day 7 Valid Trip| GUAR["Guarantee Credit Once"]
        UNPAID -->|Rider Pays Later| PAID

        COMP & EAR -->|Cash| CASH_CHK{"Cash Report\n(PENDING Allowed)"}
        CASH_CHK -->|FULL| DUES["15% Base Commission\n(OPEN Due - No Tolls)"]
        CASH_CHK -->|SHORT / REFUSED / DISPUTED| TKT["Support Ticket\n(No Dues Until Resolved)"]

        PAID & GUAR --> NET["Daily Payout Run 09:00 Bogota\nDirect: Mon (Bank / Nequi)\nOrg: 1st Weekday (Bank Only)"]
        DUES --> NET
        NET -->|Net >= COP 20,000| OUT["Wompi Payout\n(48 h Account Hold;\nWAITING_FUNDS Retried Daily)"]
        NET -->|0 < Net < COP 20,000| CARRY["CARRIED_FORWARD"]
        NET -->|Uncovered Remainder| PAY_DUES["In-App Pay Dues\n(One-Time Card / Nequi)\n>7 d or >100k Blocks Duty"]
        PAID --> ADJ["Finance: Manual Refunds\n& Adjustments (REQUESTED ->\nPROCESSING -> VERIFIED)"]
    end

    classDef state fill:#0f766e,stroke:#115e59,color:#ffffff;
    classDef money fill:#1d4ed8,stroke:#1e40af,color:#ffffff;
    classDef stop fill:#b91c1c,stroke:#991b1b,color:#ffffff;
    class SRCH,ASG,ARR,INP,COMP,EAR state;
    class OUTBOX,PAID,GUAR,DUES,NET,OUT,CARRY,ADJ money;
    class CAT_CANC,NODRV,CANC,NS,UNK,UNPAID,PAY_DUES,CASH_ALT stop;
```
