# Inredi • Phase 1 seed data

**Version 1.0**

What the backend loads on deploy. Prices are in the [fares document](Inredi_Fares_v1.md). Superadmin has no screens for this data in Phase 1; changing it is a release. Values marked **(confirm)** need the client's confirmation.

## 1. How seeding runs

| Item | Rule |
|---|---|
| Command | `alembic upgrade head`, then `python -m app.cli seed`, once per deploy |
| Order | Superadmin → `vehicle_categories` → `ride_options` → `cities` |
| Repeatable | Rows are matched by `code` (`dane_code` for cities, `email` for the Superadmin); a second run changes nothing and keeps IDs |
| Files | `app/seed/vehicle_categories.json`, `ride_options.json`, `cities.json`, `geo/*.geojson` |
| Failure | Any invalid row stops the release; nothing is saved |
| Log | One `superadmin_logs` row `SEED_APPLIED` with the row counts |

## 2. Superadmin from `.env`

| Variable | Use |
|---|---|
| `SUPERADMIN_EMAIL` | Email of the first Superadmin |
| `SUPERADMIN_PASSWORD` | Its password (min 12 characters) |
| `SUPERADMIN_NAME` | Optional, default "Superadmin" |

The seed creates the `admins` row (role SUPERADMIN, bcrypt hash) only if that email doesn't exist. It never changes an existing password and never prints it.

## 3. `vehicle_categories`

One row per kind of vehicle, with its rules. Every driver also gives ID_FRONT, ID_BACK, SELFIE and DRIVER_LICENCE.

| code | name | Plate service | Seats | Licences | Driver documents | Vehicle documents | Active |
|---|---|---|---|---|---|---|---|
| TAXI | Taxi | PUBLIC | 4 | C1, C2, C3 | CONTROL_CARD | VEHICLE_REGISTRATION, SOAT, RTM, OPERATING_CARD, LIABILITY_INSURANCE, VEHICLE_PHOTO ×2 | yes |
| PRIVATE_CAR | Carro particular | PRIVATE | 2–8 | B1, B2, B3, C1, C2, C3 | — | VEHICLE_REGISTRATION, SOAT, RTM, VEHICLE_PHOTO ×4 | yes |
| MOTORCYCLE | Moto | PRIVATE | 1 | A1 (125 cc or less), A2 | — | VEHICLE_REGISTRATION, SOAT, RTM, VEHICLE_PHOTO ×2 | yes |
| MOTOCARRO | Motocarro | PUBLIC | 1–3 | C1 **(confirm)** | — | As TAXI | **no** (opened by a release if the client asks) |

RTM is required only once the vehicle is old enough (taxi and motorcycle 2 years, private car 5 years). Ownership documents (OWNER_AUTHORIZATION, OWNER_ID, LEASING_CONTRACT) depend on `vehicles.owned_by`, not on the category ([onboarding](Inredi_Onboarding_v1.md#ownership)).

```json
{"code": "TAXI", "name": "Taxi", "plate_service": "PUBLIC", "seats_min": 4, "seats_max": 4,
 "licence_categories": ["C1", "C2", "C3"], "driver_documents": ["CONTROL_CARD"],
 "vehicle_documents": [
   {"type": "VEHICLE_REGISTRATION", "required": true, "count": 1, "has_valid_until": false},
   {"type": "SOAT", "required": true, "count": 1, "has_valid_until": true},
   {"type": "RTM", "required": "WHEN_DUE", "count": 1, "has_valid_until": true},
   {"type": "OPERATING_CARD", "required": true, "count": 1, "has_valid_until": true},
   {"type": "LIABILITY_INSURANCE", "required": true, "count": 1, "has_valid_until": true},
   {"type": "VEHICLE_PHOTO", "required": true, "count": 2, "has_valid_until": false}],
 "sort_order": 1, "is_active": true}
```

## 4. `ride_options`

| code | name | description | capacity | pricing_model | match_category_codes | match_min_seats |
|---|---|---|---|---|---|---|
| TAXI | InRedi Taxi | Taxi amarillo, tarifa oficial | 4 | TAXI_METER | TAXI | — |
| GO | InRedi Go | Carro particular, económico | 4 | PRIVATE_SIMPLE | PRIVATE_CAR | 4 |
| XL | InRedi XL | Carro particular para 6 | 6 | PRIVATE_SIMPLE | PRIVATE_CAR | 6 |
| MOTO | InRedi Moto | Moto para 1 pasajero | 1 | PRIVATE_SIMPLE | MOTORCYCLE | — |

The server suggests the options a vehicle fits; Superadmin confirms them into `vehicles.ride_option_codes`.

## 5. `cities`

| dane_code | name | department | service_area | ride_option_codes |
|---|---|---|---|---|
| 11001 | Bogotá | Bogotá, D.C. | `geo/11001_bogota.geojson` | TAXI |
| 05001 | Medellín | Antioquia | `geo/05001_medellin.geojson` | TAXI |
| 76001 | Cali | Valle del Cauca | `geo/76001_cali.geojson` | TAXI |

- Service area: DANE urban area, GeoJSON MultiPolygon (longitude first). Metropolitan municipalities (Soacha, Envigado, Bello, Jamundí…) are not included **(confirm)**.
- GO, XL and MOTO are added to `ride_option_codes` by a release once the client confirms the legal, tax and payment position. Their fares are already in code ([fares](Inredi_Fares_v1.md#4-private-constants-placeholders-same-in-every-city-confirm)).
