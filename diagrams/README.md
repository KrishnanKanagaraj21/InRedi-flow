# Inredi Phase 1 — Application Flow Diagrams

This directory contains the Mermaid source files (`.mmd`) and rendered SVG images (`.svg`) for the entire Inredi Phase 1 application, as well as each individual role and interface.

## Diagrams

1. **Entire App Flow** (`01_entire_app_flow.mmd` / `01_entire_app_flow.svg`) — End-to-end architecture across all 4 interfaces (Customer App, Driver App, Organization Portal, Superadmin Portal).
2. **Customer App Flow** (`02_customer_app_flow.mmd` / `02_customer_app_flow.svg`) — Adult 18+ and Teen 14–17 customer journeys.
3. **Driver App Flow** (`03_driver_app_flow.mmd` / `03_driver_app_flow.svg`) — Direct and Fleet driver onboarding, duty gates, dispatch offers, trip execution, and payouts/dues.
4. **Organization Portal Flow** (`04_organization_portal_flow.mmd` / `04_organization_portal_flow.svg`) — Fleet company public request and 6-tab web portal.
5. **Superadmin Portal Flow** (`05_superadmin_portal_flow.mmd` / `05_superadmin_portal_flow.svg`) — Inredi operations 10-tab web portal.
6. **Booking, Dispatch & Money Flow** (`06_booking_dispatch_and_money_flow.mmd` / `06_booking_dispatch_and_money_flow.svg`) — Core booking state machine, 3-wave dispatch, Wompi card holds/captures, cash dues, and 85%/15% payouts.

---

## 1. Entire App Flow

```mermaid
flowchart TB
    subgraph INTERFACES["4 Interfaces & Roles"]
        direction LR
        CA["Customer App\n(Android / iOS)\nAdults 18+ & Teens 14-17\nPhone + SMS OTP"]
        DA["Driver App\n(Android / iOS)\nDirect & Fleet Drivers\nPhone + SMS OTP"]
        OA["Organization Portal\n(Web)\nFleet Company Admin\nEmail + Password"]
        SA["Superadmin Portal\n(Web)\nInredi Operations Team\nEmail + Password"]
    end

    subgraph ONBOARDING["1. Onboarding & Approval"]
        ORG_REQ["Org Request Form\n(Public Web)\nCompany, Bank, Docs"] --> SA_REV["Superadmin Review\nPENDING -> APPROVED /\nON_HOLD / REJECTED\n(+ valid_until dates)"]
        DRV_APP["Direct Driver Apply\nor Fleet Driver Invited\n(+ Vehicle & Docs)"] --> SA_REV
        SA_REV -->|Org Approved| OA_ACT["Org Admin Active\nAdds Fleet Drivers & Vehicles\nMaps Driver to Vehicle"]
        SA_REV -->|Driver & Vehicle Approved\nRide Options Confirmed| DRV_RDY["Driver Ready\nfor Duty"]
        OA_ACT --> DRV_RDY
    end

    subgraph BOOKING["2. Quote, Booking & Payment Hold"]
        Q_REQ["Rider: Set Pickup & Dropoff\n(Same Active City: BOG/MED/CLO)"] --> FARE_CALC["Server Fare Engine\nGoogle Routes + Code Constants\n(TAXI_METER / PRIVATE_SIMPLE)\n5-min Signed Quote Token"]
        FARE_CALC --> RIDER_SEL["Choose Rider & Payment\nMe / Guest / Teen\nCash or Saved Card"]
        RIDER_SEL -->|Teen Ride| TEEN_APP["Adult Approves in 3 min\nwith Adult's Card"]
        TEEN_APP -->|Approved| PAY_CHK
        RIDER_SEL -->|Self or Guest| PAY_CHK{"Payment Method?"}
        PAY_CHK -->|Card| WOMPI_HOLD["Wompi Card Hold\n(Blocks if Unpaid Fare\nor Card Blocked)"]
        PAY_CHK -->|Cash / Nequi / Transfer| DISPATCH
        WOMPI_HOLD -->|Hold Authorized| DISPATCH
    end

    subgraph DISPATCH["3. 3-Wave Dispatch (Server + Redis GEO)"]
        W1["Wave 1: 0-15s\nUp to 5 drivers <= 1.5 km"] --> W2["Wave 2: 15-30s\nUp to 5 drivers <= 3.5 km"]
        W2 --> W3["Wave 3: 30-45s\nUp to 5 drivers <= 6.0 km"]
        W3 -->|No Winner in 45s| RETRY["Retry Available (30s)\nor Cancel"]
        W1 & W2 & W3 -->|First Valid Accept| ASSIGNED["Driver Assigned\n4-digit PIN Generated\n(SMS PIN to Guest if Guest)"]
    end

    subgraph TRIP["4. Trip Execution & Safety"]
        ASSIGNED --> ARR["Driver Arrived (<= 150m)\n5-min No-Show Timer"]
        ARR -->|Valid 4-digit PIN| IN_PROG["Trip In Progress\nLive GPS (4s) + Chat\nStuck Trip Monitor"]
        ARR -->|5 min elapsed| NOSHOW["NO_SHOW (Fare COP 0)"]
        IN_PROG -->|SOS Button| SOS_FLOW["SOS Case Opened\nCall 123 + Alert Contacts\n+ Superadmin Sound Alert"]
        IN_PROG -->|End / Early End| END_TRIP["Trip Ended\nNormal: Locked Fare\nEarly: Re-priced <= Quote\nSafety: COP 0 + Ticket"]
    end

    subgraph MONEY["5. Settlement, Split & Payouts"]
        END_TRIP -->|Card Ride| CAPTURE["Wompi Capture\n(or Direct Charge / Link)\nAvailable after 48h"]
        END_TRIP -->|Cash Ride| CASH_CONF["Driver Confirms Cash\n15% Commission -> Dues\n(Shortfall -> Ticket)"]
        CAPTURE --> SPLIT["85% Driver / Org Earning\n15% Inredi (incl. 19% IVA)"]
        CASH_CONF --> DUES["Dues Netted at Payout\nor 7-day Payment Link\n(>7d or >100k Blocks Duty)"]
        SPLIT --> PAYOUT["Scheduled Wompi Payouts\n(Min COP 20,000)\nDirect: Mon 09:00\nFleet Org: 1st Bus. Day 09:00"]
        DUES --> PAYOUT
        END_TRIP --> POST["Ratings (7 days)\nSupport Tickets & Refunds"]
    end

    CA --> Q_REQ
    CA --> TEEN_APP
    CA --> SOS_FLOW
    DA --> DRV_APP
    DA --> DRV_RDY
    DA --> END_TRIP
    OA --> ORG_REQ
    OA --> OA_ACT
    SA --> SA_REV
    SA --> SOS_FLOW
    SA --> POST
```

## 2. Customer App Flow (Adults 18+ & Teens 14–17)

```mermaid
flowchart TD
    START(["Launch Customer App"]) --> AUTH["Sign In / Sign Up\nPhone + 6-digit SMS OTP\n(Name, Email, Birth Date, Terms & Privacy)"]
    AUTH --> HOME["Home Screen\nMap + Current Location\n'Where to?' + Notification Bell"]

    HOME -->|Profile Menu| PROF["Profile & Settings\n- Saved Places (max 10)\n- Emergency Contacts (max 5)\n- Saved Guests & Cards\n- Family Links (Invite Teen 14-17)\n- Delete Account (30-day grace)"]
    HOME -->|Help Menu| HELP["Help & Support\nRaise Ticket: Refund Request,\nLost Item, Payment, Other"]
    HOME -->|Unpaid Fare Banner| UNPAID["Pay Unpaid Fare\nWompi Payment Link\nor Another Saved Card"]

    HOME -->|Enter Destination| QUOTE["Request Quote (POST /quotes)\nSame Active City (BOG / MED / CLO)\nFixed Fare + 5-min Quote Token"]
    QUOTE -->|Outside City| ERR_CITY["Error: CITY_NOT_AVAILABLE"]
    QUOTE -->|Valid Options| SHEET["Ride Sheet\nSelect Ride Option (InRedi Taxi)\nView Fare Breakdown"]

    SHEET --> WHO{"Who Travels?"}
    WHO -->|Me| PAY_SEL
    WHO -->|Someone Else| GUEST["Select / Add Guest\nSaved List, Phone Contacts,\nor New Name + Phone"]
    WHO -->|My Teen 14-17| TEEN_WAIT["Teen Requests Ride\n3-min Countdown\nWaiting for Adult Approval"]

    TEEN_WAIT -->|Adult Phone Notification / SMS| ADULT_APP{"Adult Approves\n& Picks Card?"}
    ADULT_APP -->|Declined / 3-min Timeout| TEEN_END(["Booking Declined / Expired"])
    ADULT_APP -->|Approved| HOLD

    GUEST --> PAY_SEL{"Payment Method?\n(Blocked if Unpaid Fare)"}
    PAY_SEL -->|Cash / Nequi / Transfer| SEARCH
    PAY_SEL -->|Saved Card| HOLD{"Wompi Card Hold\n(up to 10 min)"}
    HOLD -->|Hold Declined| CARD_FAIL["Card Blocked for Rides\nPrompt: Pay Cash Instead"]
    HOLD -->|Hold Authorized| SEARCH

    SEARCH["Searching Drivers (45s)\nWaves 1 (1.5km) -> 2 (3.5km) -> 3 (6km)\nCan Cancel Free"]
    SEARCH -->|No Driver in 45s| RETRY{"Search Again\nwithin 30s?"}
    RETRY -->|Yes| SEARCH
    RETRY -->|No / Timeout| NO_DRV(["Booking: NO_DRIVER"])

    SEARCH -->|Driver Accepted| ASSIGNED["Driver Assigned\nDriver Name, Photo, Rating, Plate, Make, Colour\n4-digit Pickup PIN (SMS to Guest if Guest)\nLive Map + Chat + Cancel (Free)"]
    ASSIGNED -->|Driver Arrived <= 150m| ARRIVED["Driver Arrived\nShare 4-digit PIN\n(5-min No-Show Window)"]
    ARRIVED -->|Driver Enters PIN| TRIP["Trip In Progress\nLive Map + Trip Chat\n(Adult gets Teen Updates)"]
    ARRIVED -->|5 min No-Show| NOSHOW(["Trip Cancelled: NO_SHOW\nFare COP 0"])

    ASSIGNED & TRIP -->|Emergency| SOS["SOS Screen\nCall 123 + Alert Inredi\n& Emergency Contacts"]

    TRIP -->|Trip Ended| RECEIPT["Receipt Screen\nFare Breakdown, Payment Status\nTax Note"]
    RECEIPT -->|Card Capture Failed| UNPAID
    RECEIPT --> RATE["Rate Driver (within 7 days)\n1-5 Stars + Optional Comment"]
    RATE --> HOME
```

## 3. Driver App Flow (Direct & Fleet Drivers)

```mermaid
flowchart TD
    START(["Launch Driver App"]) --> OTP["Sign In with Phone + SMS OTP"]
    OTP --> TYPE{"Existing Fleet\nInvite Found?"}

    TYPE -->|Yes: INVITED| FLEET_APP["Complete Fleet Application\nPersonal Data, Licence, Selfie\n(No Payout Account needed)"]
    TYPE -->|No: New Direct| DIR_APP["Apply as Independent Driver\n1. City & Vehicle Category (Fixed)\n2. Personal Data, ID, Selfie, Licence\n3. Vehicle Details & Ownership Docs\n4. Payout Account (Optional at sign-up)"]

    FLEET_APP & DIR_APP --> SUBMIT["Submit for Review\nStatus: PENDING"]
    SUBMIT --> REV{"Superadmin Review"}
    REV -->|ON_HOLD| FIX["Fix Noted Issues\n& Resubmit"] --> SUBMIT
    REV -->|REJECTED| REJ(["Application Rejected"])
    REV -->|APPROVED| HOME

    HOME["Driver Home\nOn Duty / Off Duty Toggle\nDocs, Vehicle, Ratings, Help, Notifications"]
    HOME -->|Direct Driver| EARN["Pagos Pendientes & Dues\n- Weekly Card Earnings (Mon 09:00, min 20k)\n- 48h Settlement Hold\n- Open Cash Dues & Pay Now Link"]

    HOME -->|Tap Go On Duty| DUTY_CHK{"All Eligibility\nChecks Pass?"}
    DUTY_CHK -->|Failed| BLOCKERS["Duty Blocked (403)\nLists All Blockers:\nExpired Docs / Dues >7d or >100k /\nNo Mapped Vehicle / Stale GPS"]
    BLOCKERS -->|Upload Renewal or Pay Dues| HOME

    DUTY_CHK -->|Passed| ON_DUTY["ON DUTY\nSending GPS every 10s\nMax 3 Open Offers"]
    ON_DUTY -->|Offer Received| OFFER{"Offer Card (15s)\nPickup, Distance, Fare,\nPayment Method, Rider Rating"}
    OFFER -->|Decline / 15s Expired| ON_DUTY
    OFFER -->|Accept: First Wins| ASSIGNED["Assigned to Booking\nNavigate to Pickup\nChat + SOS + Release Before Pickup"]

    ASSIGNED -->|Release Ride| ON_DUTY
    ASSIGNED -->|Within 150m & GPS <= 50m| ARRIVE["Tap Arrived\n5-min No-Show Timer Starts"]

    ARRIVE -->|5 min Passed, No Rider| NOSHOW["Tap No Show\nFare COP 0 -> Back to Duty"]
    ARRIVE -->|Rider Gives PIN| PIN_CHK{"Enter 4-digit PIN\n(5 wrong -> 1 min lock)"}
    PIN_CHK -->|Valid PIN| IN_PROG["Trip In Progress\nGPS every 4s + Chat + SOS"]

    IN_PROG -->|Stuck Check: 3x Time+60m or 30m No GPS| PROMPT["'Did your trip end?'\nEnd Ride or Still on Trip"]
    PROMPT -->|Still on Trip| IN_PROG
    PROMPT -->|End Ride| END_CHOICE
    IN_PROG -->|Tap End Ride| END_CHOICE{"How did trip end?"}

    END_CHOICE -->|Normal End| FARE_NORM["Locked Quoted Fare"]
    END_CHOICE -->|Rider Asked Early| FARE_EARLY["Re-priced on Actual GPS Distance\n(Capped at Quoted Fare)"]
    END_CHOICE -->|Safety Stop| FARE_SAFE["Fare COP 0\n+ Auto Safety Ticket"]

    FARE_NORM & FARE_EARLY --> PAY_TYPE{"Payment Method?"}
    PAY_TYPE -->|Card| CARD_DONE["Server Captures Card\n85% Added to Pending Earnings\n(Available after 48h)"]
    PAY_TYPE -->|Cash / Nequi / Transfer| CASH_UI["Cash at Drop-off Screen\nConfirm Payment Received\nor Report Shortfall/Refusal"]
    CASH_UI -->|Full Cash| DUES_REC["15% Commission Added to Dues"]
    CASH_UI -->|Short / Refused / Disputed| TICKET["Support Ticket Opened\n(No Dues until Resolved)"]

    CARD_DONE & DUES_REC & TICKET & FARE_SAFE --> RATE["Rate Rider (1-5 Stars, 7 days)"] --> ON_DUTY
```

## 4. Organization Portal Flow (Fleet Company Admin)

```mermaid
flowchart TD
    START(["Public Web: Request Access"]) --> FORM["Fill Organization Request (POST /organizations)\n- Company Data, NIT, City, Taxi Y/N\n- Legal Rep & Transport Auth (if Taxi)\n- Admin Account (Email + Password)\n- Bank Account (Company Name)\n- Docs: RUT, Chamber (<=30d), Rep ID, Bank Cert, etc."]
    FORM --> PENDING["Status: PENDING\n'We will review your request'"]
    PENDING --> SA_REV{"Superadmin Review"}
    SA_REV -->|ON_HOLD| FIX["Correct & Resubmit"] --> PENDING
    SA_REV -->|REJECTED| REJ(["Request Rejected"])
    SA_REV -->|APPROVED| LOGIN["Sign In to Organization Portal\nEmail + Password (POST /auth/login)"]

    LOGIN --> PORTAL["Organization Portal (6 Tabs + Notifications)"]

    PORTAL --> T_DRV["Tab 1: Drivers\n- Add Fleet Driver (INVITED + SMS)\n- View Status, Docs, Mapped Vehicle, On Duty\n- Rides by Month, Fares, Ratings\n- Deactivate or Remove from Fleet (not on trip)"]

    PORTAL --> T_VEH["Tab 2: Vehicles\n- Register Fleet Vehicle + Ownership Docs\n- View Suggested/Confirmed Ride Options\n- Map / Unmap Approved Driver\n  (Same City & Kind, Driver Off Duty)\n- Deactivate Vehicle"]

    PORTAL --> T_RIDES["Tab 3: Rides\n- View Fleet Rides\n- Filter by Month & Driver\n- Fare, Payment Method, Status"]

    PORTAL --> T_EARN["Tab 4: Earnings & Payouts\n- Monthly Card Earnings (85%)\n- Open Cash Dues (15%)\n- Net Payout (1st Business Day 09:00, min 20k)\n- Pay Dues (7-day Wompi Link)\n- Update Bank Account (48h hold)"]

    PORTAL --> T_SUP["Tab 5: Support Tickets\n- Raise Ticket\n- Follow Resolution Status"]

    PORTAL --> T_COMP["Tab 6: Company\n- Read-Only Company Profile\n- Review & Bank Status"]

    T_DRV -->|Fleet Driver Signs In| DRV_APP["Driver Completes App & Gets Approved"]
    DRV_APP --> T_VEH
    T_EARN -->|Dues > 7d or > 100k x Active Drivers| DUTY_BLK["All Fleet Drivers Blocked\nfrom Going On Duty"]
```

## 5. Superadmin Portal Flow (Inredi Operations Team)

```mermaid
flowchart TD
    SEED[".env Seed\nFirst Superadmin Created"] --> LOGIN["Sign In (POST /auth/login)\nEmail + Password"]
    LOGIN --> PORTAL["Superadmin Portal (10 Tabs + Live Alerts)"]

    PORTAL --> T1["1. Dashboard\n- Live Searches & Trips\n- Open SOS Count\n- Pending Reviews Count\n- Next Payout & Wompi Balance Alert"]

    PORTAL --> T2["2. Organizations\n- Review Requests: Approve / Hold / Reject\n- Review Bank Account\n- Activate / Deactivate (with reason)"]

    PORTAL --> T3["3. Drivers\n- Verification Queue & All Drivers\n- Approve (enter valid_until dates) / Hold / Reject\n- Review Payout Account\n- Record Bank Transfer Dues Payment\n- Update Lost Phone / Activate / Deactivate"]

    PORTAL --> T4["4. Vehicles\n- Verification Queue & All Vehicles\n- Approve (valid_until dates + Confirm Ride Options)\n- Edit Ride Options Later\n- Activate / Deactivate"]

    PORTAL --> T5["5. Customers\n- Search by Phone or Name\n- Review Teen Family Links (Approve / Hold / Reject)\n- View Guests, Bookings, Tickets\n- Update Lost Phone / Safety Ban (Deactivate)"]

    PORTAL --> T6["6. Bookings\n- Filter: City, Status, Date, Live, Stuck\n- View Timeline, Fare, Payment, Cash, Chat\n- Close Stuck Trip (COMPLETED + reason)"]

    PORTAL --> T7["7. Payouts\n- View Weekly & Monthly Cycles\n- Monitor Status: PENDING / SUBMITTED /\n  PAID / FAILED / WAITING_FUNDS"]

    PORTAL --> T8["8. SOS (Live Sound Alert)\n- View Open Cases + Last GPS on Map\n- Acknowledge -> Resolve with Note"]

    PORTAL --> T9["9. Support Tickets\n- Filter by Category & Status\n- Resolve with Note\n- Initiate Card Refund (Full or Partial:\n  85% Driver Earning / 15% Inredi)"]

    PORTAL --> T10["10. Logs (Audit Trail)\n- superadmin_logs, admin_logs,\n  customer_logs, driver_logs\n- Filter by Actor, Action, Date"]
```

## 6. Booking, Dispatch & Money Flow

```mermaid
flowchart LR
    subgraph BOOKING_STATE["Booking Lifecycle"]
        Q["Quote (5 min)\nSigned Token"] --> B["POST /bookings"]
        B -->|Teen| PA["PENDING_APPROVAL\n(3 min Adult Timer)"]
        PA -->|Declined / Expired| END_DEC(["DECLINED / EXPIRED"])
        PA -->|Approved| PP
        B -->|Self / Guest| PP{"Payment Method?"}
        PP -->|Card| HOLD["PAYMENT_PENDING\nWompi Hold"]
        HOLD -->|Declined| PFAIL(["PAYMENT_FAILED\n(Pay Cash)"])
        HOLD -->|Authorized| SRCH
        PP -->|Cash| SRCH

        SRCH["SEARCHING (45s)\nW1: 1.5km (0-15s)\nW2: 3.5km (15-30s)\nW3: 6.0km (30-45s)"]
        SRCH -->|No Accept in 45s| RETRY["RETRY_AVAILABLE\n(30s Window)"]
        RETRY -->|Retry| SRCH
        RETRY -->|Timeout| NODRV(["NO_DRIVER"])
        SRCH -->|Customer Cancels| CANC(["CANCELLED"])

        SRCH -->|1st Driver Accepts| ASG["ASSIGNED\n4-digit PIN + Chat"]
        ASG -->|Driver Releases| SRCH
        ASG -->|Driver <= 150m| ARR["ARRIVED\n5-min Wait"]
        ARR -->|5 min No Rider| NS(["NO_SHOW (COP 0)"])
        ARR -->|Valid PIN| INP["IN_PROGRESS\nGPS 4s + Stuck Check"]
        INP -->|Normal / Stuck Close| COMP["COMPLETED\n(Locked Fare)"]
        INP -->|Early End| EAR["ENDED_EARLY\n(Re-priced or COP 0)"]
    end

    subgraph MONEY_STATE["Settlement, Commission & Payouts"]
        COMP & EAR -->|Card| CAP{"Hold Valid?"}
        CAP -->|Yes| W_CAP["Wompi Capture\n(or Partial / Refund Diff)"]
        CAP -->|Expired| W_DIR["Direct Card Charge"]
        W_DIR -->|Fails| UNPAID["UNPAID Fare\n7-day Payment Link\n(Blocks New Bookings)"]
        UNPAID -->|Paid| EARN_REC
        W_CAP & W_DIR -->|Captured| EARN_REC["85% Earning Created\n(Available after 48h)"]

        COMP & EAR -->|Cash| CASH_CHK{"Driver Cash\nConfirmation"}
        CASH_CHK -->|FULL| DUES_REC["15% Dues Created\n(OPEN)"]
        CASH_CHK -->|SHORT / REFUSED / DISPUTED| TKT["Support Ticket\n(Dues Paused)"]

        EARN_REC --> NET["Scheduled Payout Run\nDirect: Mon 09:00\nOrg: 1st Bus. Day 09:00"]
        DUES_REC --> NET
        NET -->|Net >= COP 20,000| WOMPI_OUT["Wompi Payout\n(48h Bank Change Hold)"]
        NET -->|Net < 0: Remaining Dues| DUES_LNK["7-day Wompi Link\n(>7d or >100k Blocks Duty)"]
    end
```
