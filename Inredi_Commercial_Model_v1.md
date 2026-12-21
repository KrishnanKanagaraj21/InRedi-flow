# Inredi • Commercial model

**Version 1.0 · Phase 1 · Colombia (Bogotá, Medellín, Cali)**

> Riders pay a fixed fare. Inredi keeps 15 % of it, IVA included. Drivers and fleet companies get the rest on a fixed schedule. Inredi never stores money for anyone.

Figures are worked examples. Wompi fees are published rates, to be confirmed in the contract.

## 1. Who is involved

| Party | Role |
|---|---|
| Rider | Pays the fixed fare of the ride option, by Cash or card |
| Adult of a teen | Pays the teen's rides with their own card |
| Direct driver | Owns the fare. Gets card fares weekly minus commission; keeps cash fares and owes the commission (dues) |
| Fleet company | Owns its drivers' fares. Paid monthly the same way; pays its drivers outside Inredi |
| Fleet driver | Paid by the company, not by Inredi |
| Inredi | Earns 15 % commission. Collects card fares for the driver or company and pays them out |
| Wompi | Licensed gateway: card holds and captures, payment links, payouts |

## 2. Money in

**Card:** the card is saved in Wompi (Inredi keeps only brand and last 4). Booking places a hold for the fare; no driver is contacted until it succeeds. The fare is captured when the trip ends; the hold is released if the trip doesn't happen.

| If… | Then |
|---|---|
| The card can't take a hold | "This card can't be used for rides. Pay cash" |
| The hold expired before capture | The saved card is charged as a normal payment |
| That also fails | Fare unpaid; the rider can't book until they pay a payment link or use another card |
| Final fare is lower and partial capture isn't possible | Capture the hold and refund the difference at once |

**Cash:** goes straight to the driver (Nequi, DaviPlata or a transfer to the driver also count). The driver confirms the amount; a shortfall opens a ticket.

**Fares** are set per city and ride option ([fares document](Inredi_Fares_v1.md)):

| Options | Fare | Example (5 km, 21 min, 6 min traffic, 21:30) |
|---|---|---|
| InRedi Taxi | The city's official taxi tariff | Bogotá 20,000 · Medellín 19,700 · Cali 16,600 |
| InRedi Go, XL, Moto (seeded off) | Inredi's rate: base + per km + per minute, minimum | InRedi Go 12,200 |

No booking fee, surge, cancellation fee, no-show fee or discount. A no-show or safety stop costs COP 0.

## 3. The split

The commission is 15 % of the fare and **includes** the 19 % IVA on Inredi's service. The driver always gets 85 %. The same split applies to taxi and private rides.

| COP 30,000 card fare | COP |
|---|---:|
| Commission (15 %) | 4,500 |
| Commission before IVA (÷ 1.19) | 3,782 |
| IVA to DIAN | 718 |
| **Driver or company** | **25,500** |
| Wompi card fee (2.65 % + 700 + IVA), paid by Inredi | − 1,779 |
| **Inredi keeps** | **≈ 2,003** |

Cash rides have no card fee. Inredi also pays every payout fee.

**Refunds:** the rider asks in Help; Superadmin taps Initiate refund (full or partial) and the money returns to the card. 85 % comes from the driver's earning and 15 % from Inredi's commission; the original Wompi fee is not returned. Cash rides are never refunded in the app.

## 4. Money out

| Who | When |
|---|---|
| Direct driver | Every Monday 09:00 |
| Fleet company | First business day of the month, 09:00 |
| Fleet driver | Paid by the company |

| Rule | Value |
|---|---|
| Card money counts | 48 h after capture, and 48 h after a bank account change |
| Minimum transfer | COP 20,000; smaller amounts carry forward |
| Destination | Verified account in the payee's own name: bank, Nequi or DaviPlata (companies: bank) |
| No account yet | Driving is allowed; the transfer waits for the next run after the account is verified ("En espera: agrega tu cuenta") |
| Shown as | **Pagos pendientes**: never a wallet or balance; no withdraw button |
| Insufficient Wompi balance | The run waits, Superadmin is alerted, retry next day; never paid twice |

**Weekly example:** card ride 30,000 (+25,500) and cash ride 20,000 (−3,000 dues) → Monday transfer **22,500**. With the 20,000 cash, the driver has 42,500 = 85 % of 50,000.

**Monthly example (fleet):** card 3,000,000 → 2,550,000; cash 2,000,000 → −300,000 dues → transfer **2,250,000**.

## 5. Dues on cash rides

The 15 % on a cash ride is recorded as dues and netted against card earnings at each payout. Anything left gets a Wompi payment link valid 7 days (card, PSE, Nequi, cash agents if enabled; or a bank transfer recorded by Superadmin). Unpaid after 7 days, or above COP 100,000 mid-cycle (fleets: COP 100,000 × enabled drivers), blocks going On Duty until paid.

## 6. Why no wallet or payments licence

Taking deposits and issuing e-money need Superintendencia Financiera authorization. Inredi does neither:

| Wallet app | Inredi |
|---|---|
| Top-ups | None: a rider pays only for a specific trip |
| Stored balance | None for riders; drivers' earnings can't be spent or withdrawn on demand |
| Transfers between users | None |
| Own payment instrument | None: cards go through Wompi; Inredi is a merchant |
| Paying before money arrives | Never: earnings are paid only after Wompi confirms the money, plus 48 h |

**Legal basis:** drivers and companies appoint Inredi to collect fares for them (mandato, Código de Comercio art. 1262); the money sits with Wompi and is paid out by Wompi; earnings are a scheduled debt, and netting dues is set-off (Código Civil art. 1714). Counsel to confirm no separate payments registration is needed.

## 7. Taxes

| Item | Treatment |
|---|---|
| Taxi fare | Excluded from IVA (Estatuto Tributario art. 476); belongs to the driver or company |
| Private fare | Belongs to the driver; Inredi is a technology intermediary and charges IVA only on its commission. Receipt: "Viaje prestado por {driver}. Inredi actúa como plataforma tecnológica de intermediación. Este recibo no es una factura electrónica." Tax advisor to confirm before private options go on |
| Commission | 19 % IVA inside the 15 % |
| Records | Commission and its IVA saved on each booking, with the city |
| Invoices | The accountant issues DIAN e-invoices outside the app, working from the Bookings list (no export in Phase 1) |

## 8. Open items

| Item | Default | Owner |
|---|---|---|
| Wompi: holds, void, partial capture, payout fees and limits | Built to work either way (Master section 6.5) | Inredi with Wompi |
| Wompi authorization to collect for drivers and fleets | Card payments off until confirmed | Inredi with Wompi |
| Private ride IVA and receipt wording | Intermediary model | Client's tax advisor |
| Private rates | InRedi Go 2,500 + 1,100/km + 200/min, min 7,000 · InRedi XL 3,500 + 1,500/km + 250/min, min 10,000 · InRedi Moto 1,500 + 600/km + 100/min, min 4,500 | Client |
| Fleet mid-cycle dues cap | COP 100,000 × enabled drivers | Product |
| Payments registration | Not required, pending counsel | Counsel |

Later phases: instant withdrawals, tips, in-app PSE or Nequi, automatic DIAN invoices, rider cancellation fees if the tariff allows.
