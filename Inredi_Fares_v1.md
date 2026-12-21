# Inredi • Phase 1 fares and price calculation

**Version 1.0**

How the server prices a ride. Fares are constants in code (`app/fares/constants.py`); there are no fare tables in Phase 1. A decree change is a code release with a new label. Amounts below are COP; code stores centavos (`_minor`).

## 1. When the price is calculated

| Step | What happens |
|---|---|
| Quote (`POST /quotes`) | The server finds the city from the pickup point and calls Google Routes once for `distance_m`, `duration_s` (with traffic) and `static_duration_s` (without traffic). It prices every ride option switched on in that city and returns each with a signed `quote_token` valid 5 minutes |
| Booking (`POST /bookings`) | The server checks the token's signature and expiry and locks the fare. Nothing is recalculated |
| Trip end | Normal end: the locked fare. Rider asked to stop early: recalculated (section 5). Safety end or no-show: 0 |
| Saved on the booking | `pricing_model`, `tariff_label`, `fare_breakdown`, `quoted_fare_minor`, `final_fare_minor` |

Pickup and drop-off must be in the same city. No surge, discounts or fees.

## 2. Formulas

```
TAXI_METER (InRedi Taxi): the city's official taxi tariff
  meter = starting + floor(distance_m / distance_step_m) × distance_price
                   + floor(max(0, duration_s − static_duration_s) / waiting_step_s) × waiting_price
  fare  = round_to_100(max(meter, minimum) + surcharges)

PRIVATE_SIMPLE (InRedi Go, XL, Moto): Inredi's own rate
  fare  = round_to_100(max(base + round(distance_m × per_km / 1000) + round(duration_s × per_min / 60), minimum))
```

| Rule | Detail |
|---|---|
| Taxi waiting | Only the time lost in traffic: duration with traffic minus without |
| Private time | The whole trip duration |
| Steps | Taxi counts whole steps only (`floor`); private is pro-rated |
| Surcharges | Taxi only. Night and Sunday/holiday apply once together (a Sunday night pays one). Door to door applies to every app booking in Bogotá. Time is the booking time in Colombia; holidays from the Python `holidays` library (CO) |
| Rounding | To the nearest COP 100; halves round up |

## 3. Taxi constants

| | Bogotá | Medellín | Cali |
|---|---|---|---|
| `tariff_label` | `BOG-TAXI-2026` | `MED-TAXI-2026` | `CLO-TAXI-2026` |
| Source | Decreto Distrital 042 de 2026 | Resolution 202650004167 de 2026 **(confirm)** | Decreto 1084 de 2025 |
| Starting | 4,500 | 5,900 | 3,700 |
| Distance | 159 per 100 m | 200 per 82 m | 150 per 80 m |
| Waiting | 159 per 24 s | 300 per 60 s | 150 per 30 s **(confirm)** |
| Minimum | 8,000 | 8,300 | 7,100 |
| Night 19:00–06:00 or Sunday/holiday | 3,800 | none **(confirm)** | 1,800 |
| Door to door (every trip) | 1,400 | — | — |

```python
TAXI = {
    "11001": {"label": "BOG-TAXI-2026", "starting": 450000, "distance_step_m": 100, "distance_price": 15900,
              "waiting_step_s": 24, "waiting_price": 15900, "minimum": 800000,
              "night_or_sunday": 380000, "door_to_door": 140000},
    ...
}
```

## 4. Private constants (placeholders, same in every city) **(confirm)**

| Option | `tariff_label` | Base | Per km | Per minute | Minimum |
|---|---|---|---|---|---|
| InRedi Go | `GO-2027` | 2,500 | 1,100 | 200 | 7,000 |
| InRedi XL | `XL-2027` | 3,500 | 1,500 | 250 | 10,000 |
| InRedi Moto | `MOTO-2027` | 1,500 | 600 | 100 | 4,500 |

These options are off at launch; the constants are in code and tested so a release can switch them on.

## 5. Early end (rider asks to stop)

Same formula and the same constants as the quote, on the actual trip:

- distance: `bookings.actual_distance_m` (added up from GPS updates);
- time: the quoted time scaled by actual ÷ planned distance;
- surcharges: those that applied in the quote;
- result: never above the quoted fare.

Example: InRedi Go, 2 km of a 5 km quote → 2,500 + 2,200 + 1,680 = 6,380 → minimum 7,000.

## 6. Worked examples (unit tests)

5 km, 21 minutes of which 6 are traffic (`distance_m` 5000, `duration_s` 1260, `static_duration_s` 900), weekday 21:30.

| City · option | Calculation | Fare |
|---|---|---|
| Bogotá · Taxi | 4,500 + 50 × 159 + 15 × 159 = 14,835 + night 3,800 + door to door 1,400 = 20,035 | 20,000 |
| Medellín · Taxi | 5,900 + 60 × 200 + 6 × 300 | 19,700 |
| Cali · Taxi | 3,700 + 62 × 150 + 12 × 150 = 14,800 + night 1,800 | 16,600 |
| Any city · Go | 2,500 + 5 × 1,100 + 21 × 200 | 12,200 |

`fare_breakdown` for Bogotá:
```json
{"starting": 450000, "distance": 795000, "waiting": 238500, "night_or_sunday": 380000, "door_to_door": 140000,
 "subtotal": 2003500, "total": 2000000}
```

## 7. Not supported in Phase 1

| Case | Default |
|---|---|
| Airports outside the city (José María Córdova in Rionegro, Alfonso Bonilla Aragón in Palmira) | Not bookable: drop-off must be in the pickup city |
| Airport surcharge at El Dorado, zone surcharges | Not charged |
| Bogotá's separate tariff for app-booked taxis (COP 1,625 per km + COP 500) | Street meter tariff used **(confirm)** |
