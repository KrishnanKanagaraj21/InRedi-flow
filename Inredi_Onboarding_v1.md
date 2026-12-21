# Inredi • Phase 1 onboarding: drivers, vehicles and organizations

**Version 1.0**

This document lists what each person or company enters and uploads, and what Superadmin checks before approval. Field names match the [database schema](Inredi_Database_Schema_v1.md). Endpoints are in the [API document](Inredi_API_v1.md).

## 1. Rules for every review

| Rule | Detail |
|---|---|
| What is reviewed | The whole record: one organization, one driver, one vehicle (or one family link). There is no per-document decision |
| Statuses | DRAFT (being filled) → PENDING (sent) → APPROVED, ON_HOLD (needs correction, with a note) or REJECTED (final, with a note). After ON_HOLD the applicant corrects and sends again |
| Files | PDF, JPG or PNG, max 10 MB each, clear and complete. Stored in the `documents` table |
| Dates | Superadmin types the **valid-until** date of each dated document at approval. The system alerts 30 and 7 days before, and blocks On Duty when it passes |
| Renewal | The driver or company uploads the new file; Superadmin enters the new date. The old file is replaced |
| Where it's reviewed | Superadmin portal: **Organizations**, **Drivers → Verification**, **Vehicles → Verification**, **Customers** (family links) |
| Result | The applicant gets an in-app notification and push with the result and the note |

Documents with a valid-until date: DRIVER_LICENCE, CONTROL_CARD, SOAT, RTM, OPERATING_CARD, LIABILITY_INSURANCE.

## 2. Organization (fleet company)

A company fills the public request form (web). There is no invitation. Superadmin approves it, which activates the company admin's sign-in.

### Fields

| Section | Fields |
|---|---|
| Company | Legal name, trade name, NIT and check digit, legal form (SAS, SA, LTDA, other), address, main city, phone, email, "We operate taxis" yes/no |
| Legal representative | Full name, ID type, ID number |
| Transport authorization (taxi companies) | Authorization (habilitación) resolution number |
| Company admin | Full name, email, mobile phone, password. Signs in to the Organization portal after approval |
| Bank account (monthly payouts) | Bank, account type (savings or checking), account number, holder name, holder NIT. Must be in the company's name |

### Documents

| Document | Required | Valid until |
|---|---|---|
| RUT | Always | — |
| Chamber of commerce certificate (Cámara de Comercio), issued in the last 30 days | Always | — |
| Legal representative's ID | Always | — |
| Bank certificate, issued in the last 30 days | Always | — |
| Transport authorization (habilitación) | Taxi companies | — |
| Liability insurance policies (contractual and non-contractual) | Taxi companies | Yes |

### Superadmin checks

- NIT on the RUT, the chamber certificate and the bank certificate match the form.
- The representative named on the chamber certificate matches the representative's ID.
- Taxi companies: the authorization is for passenger taxi service in that city.

After approval, the company admin adds drivers and registers vehicles (sections 4 and 5).

## 3. Direct (independent) driver

Signs in to the driver app with their phone and SMS code, then chooses **Apply as independent driver**.

### Step 1: city and kind

| Field | Notes |
|---|---|
| City | Bogotá, Medellín or Cali. For a taxi it must match the city on the operating card |
| What you drive | Taxi, private car or motorcycle (`vehicle_category_id`). Decides the licence, documents and ride options. Fixed after the application is sent |

### Step 2: personal data (all kinds)

| Field | Notes |
|---|---|
| First names, last names | As on the ID |
| ID type, ID number | CC, CE or PPT |
| Birth date | 18 or older |
| Gender | Female, Male, Other. Checked against the ID; not used for dispatch in Phase 1 |
| Address, email | Email optional |
| Licence number, licence category | Must be accepted for the kind (table below) |

Documents: ID front, ID back, selfie, driving licence (valid until).

### Step 3: by kind of vehicle

| | Taxi | Private car | Motorcycle |
|---|---|---|---|
| Licence categories | C1, C2, C3 | B1, B2, B3, C1, C2, C3 | A1 (125 cc or less), A2 |
| Extra driver fields | Control card number; taxi company the driver works with (name, NIT) | — | — |
| Extra driver documents | Taxi control card (tarjeta de control), valid until | — | — |
| Vehicle | Section 5, taxi | Section 5, private car | Section 5, motorcycle |

### Step 4: payout account (optional at sign-up)

Not needed to start driving; earnings wait until it is approved. Always in the driver's own name.

| Method | Fields | Document |
|---|---|---|
| Bank | Bank, account type (savings or checking), account number, holder name | Bank certificate |
| Nequi or DaviPlata | Phone number registered to it, holder name | Account certificate from the Nequi or DaviPlata app |

### Superadmin checks

- Selfie matches the ID; name, ID number and birth date match the form.
- Gender matches the ID.
- Licence category is accepted for the kind, and the licence is in date.
- Taxi: the control card names this driver and the taxi company.
- Payout account holder is the driver.

## 4. Fleet driver (added by a company)

1. The company admin adds the driver in the Organization portal: first names, last names, mobile phone, ID type, ID number, what they drive. The driver row is created with status INVITED and an SMS is sent.
2. The driver installs the app and signs in with that phone. The app finds the row and opens the application.
3. The driver completes steps 2 and 3 of section 3. **No payout account**: the company is paid and pays its drivers outside Inredi.
4. Superadmin reviews it like a direct driver.
5. The company admin maps the driver to an approved company vehicle of the same city and kind.

The company can deactivate a driver or remove them from the fleet (not during a trip).

## 5. Vehicle

Registered by a direct driver (their vehicle) or a company admin (fleet vehicle). Bound to one city; gets offers only there.

### Fields (all vehicles)

| Field | Notes |
|---|---|
| Kind | Taxi, private car or motorcycle. A direct driver's vehicle must be the kind they signed up for |
| Plate | Upper case, no spaces. Unique |
| City | Where it works. Taxi: the city on the operating card |
| Make, line, model year, colour | As on the registration |
| Body type | Hatchback, sedan, SUV, van (cars); motorcycle |
| Passenger seats, doors | Seats without the driver: taxi 4, private car 2–8, motorcycle 1. Doors: cars only |
| Air conditioning | Yes or no (cars) |
| Fuel | Gasoline, diesel, natural gas (GNV), hybrid, electric |
| Engine number, chassis number or VIN | As on the registration |
| Owner | Driver, company, another person or company (third party), or leasing (see ownership below) |

### Documents by kind

| Document | Taxi | Private car | Motorcycle | Valid until |
|---|---|---|---|---|
| Vehicle registration (licencia de tránsito) | Yes | Yes | Yes | — |
| SOAT | Yes | Yes | Yes | Yes |
| Technical inspection (RTM) | From 2 years after registration | From 5 years after registration | From 2 years after registration | Yes |
| Operating card (tarjeta de operación) | Yes | — | — | Yes |
| Liability insurance (contractual and non-contractual) | Yes | — | — | Yes |
| Photos | 2: front with plate, side | 4: front, back, side, inside | 2: back with plate, side | — |
| Extra fields | Operating card number; taxi company on the operating card (name, NIT) | — | — | — |

### Ownership

The registration shows the owner. Extra documents depend on who that is:

| Owner on the registration | `owned_by` | Extra fields | Extra documents |
|---|---|---|---|
| The direct driver | DRIVER | — | — |
| The fleet company | ORGANIZATION | — | — |
| Another person or company (also an affiliated taxi owner) | THIRD_PARTY | Owner name, ID type, ID number or NIT | Owner's authorization, signed, letting the driver or the company use the vehicle on Inredi; owner's ID (or RUT for a company) |
| A leasing company | LEASING | Leasing company name, NIT | Leasing contract showing the driver or the company as lessee |

A vehicle with a pledge (prenda) to a bank is still owned by the person on the registration; no extra document.

### Ride options

When the vehicle is saved, the system suggests the ride options it fits:

| Kind | Suggested |
|---|---|
| Taxi | InRedi Taxi |
| Private car, 4 or more seats | InRedi Go |
| Private car, 6 or more seats | InRedi Go and InRedi XL |
| Motorcycle | InRedi Moto |

Superadmin confirms or changes them at approval and can change them later. Only confirmed options get offers.

### Superadmin checks

- Plate is the same on every document.
- Make, line, year, body type, seats, fuel and AC match the registration and photos.
- Owner on the registration matches `owned_by`, with the extra documents when needed.
- Taxi: operating card is for this plate, this city and the named taxi company; insurance covers this plate.
- Dates of SOAT, RTM, operating card and insurance entered at approval.

## 6. After approval: going On Duty

A driver can go On Duty only when all of these hold:

- driver APPROVED and active; vehicle APPROVED and active, with at least one confirmed ride option;
- driver mapped to that vehicle, same city and kind;
- no expired document on the driver or vehicle;
- fleet driver: the company is APPROVED and active;
- no dues blocked (link unpaid after 7 days, or dues over the cap);
- a fresh GPS position.

The app lists every reason that blocks, with a button to fix it (upload, pay dues).

## 7. Summary: what each applicant provides

| Applicant | Personal or company documents | Vehicle documents | Payout account |
|---|---|---|---|
| Organization | RUT, chamber certificate, representative's ID, bank certificate; taxi companies also authorization and insurance | Per vehicle (section 5) | Company bank account |
| Direct taxi driver | ID, selfie, licence C1–C3, control card | Taxi set + ownership documents | Bank, Nequi or DaviPlata |
| Direct private car driver | ID, selfie, licence B1–B3 or C1–C3 | Private car set + ownership documents | Bank, Nequi or DaviPlata |
| Direct motorcycle driver | ID, selfie, licence A1 or A2 | Motorcycle set + ownership documents | Bank, Nequi or DaviPlata |
| Fleet driver | Same as the direct driver of that kind | Registered by the company | None |

## 8. Customers and teens

| Who | Enters | Documents |
|---|---|---|
| Adult customer | Phone and SMS code; full name, email (optional), birth date (18+); accepts terms and privacy | None |
| Teen (14–17) | The adult invites with the teen's name and phone. The teen signs in with that phone, adds birth date and accepts | Uploaded by the adult: adult's ID, teen's ID (tarjeta de identidad), civil registry showing the relationship |

Superadmin reviews the family link in **Customers**. Teen rides need it APPROVED.
