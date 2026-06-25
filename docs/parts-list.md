# Parts list (BOM) — UPS + scratch-built fan

Vendor-neutral. Sizes/specs matter more than brands. Quantities assume one of each build.

---

## UPS / power pass-through

### Path A — buy a seamless module (recommended)

| Item | Spec / why | Notes |
| --- | --- | --- |
| Seamless 5 V UPS module | **5.1 V, ~5 A** output, **seamless/no-drop switchover**, 18650-based | Geekworm X1200 (2-cell) / X1202 (4-cell), Waveshare UPS HAT (B), DFRobot high-current UPS. **Must claim "seamless/uninterrupted."** |
| 18650 Li-ion cells | Match the module (2 or 4), **protected** or with the module's BMS | Buy quality cells (~3000–3500 mAh); avoid no-name "9900 mAh" fakes. |
| 5 V output cabling | Short, thick (4–5 A) USB-C cable **or** Dupont to 40-pin pins 2 (5 V) / 6 (GND) | Keep it short to avoid droop. |
| Inline fuse | 3–5 A, on battery + | Many modules include protection; add one if not. |

### Path B — build it from parts

| Item | Spec / why |
| --- | --- |
| Power-path / load-sharing charger **or** ideal-diode controller | e.g. **LM66100**, **LTC4412**, or back-to-back MOSFETs for source OR-ing |
| Boost converter | Li-ion → **regulated 5.0–5.1 V, ≥5 A**; set target **just below** wall 5 V; **must stay ≤5.2 V** |
| Li-ion cell(s) | ≥1000 mAh; 18650 recommended for runtime |
| Battery protection / BMS | Over-charge / over-discharge / short protection |
| Bulk hold-up capacitor | A few hundred–thousand µF (or small supercap) across the 5 V rail |
| Fuse | 3–5 A on battery + |
| Meter | To verify output ≤5.2 V before connecting the board |

> ⚠️ Do **not** rely on the salvaged micro-USB (TP4056-class) charger boards for the UPS —
> they're charge-only, no load-sharing. Reuse them only to charge loose cells off-board.

---

## Scratch-built fan

| Item | Spec / why | Notes |
| --- | --- | --- |
| Motor | **Brushed coreless DC** (e.g. 0716/0820/1020) for easy drive, **or** small **BLDC** for life/airflow | Note shaft Ø (often 0.8/1.0 mm) for the hub bore. |
| ESC | Only if using BLDC | Tiny ESC sized to the motor. |
| MOSFET + flyback diode | Logic-level N-ch MOSFET (e.g. AO3400-class) + diode | For PWM-driving a brushed motor. |
| Ball bearing (optional) | e.g. MR63 / 3×6×2.5 mm | Only if you build a separate shaft instead of using the motor's bearing. |
| Filament | **PETG / ABS / ASA** — **not PLA** | PLA softens ~55–60 °C; too soft for a 38 °C tent + warm motor. |
| Fasteners | Small self-tappers / M2 + heat-set inserts for the shroud | |
| Wire | Thin silicone-insulated hookup wire | |

---

## Shared / wiring

| Item | Spec |
| --- | --- |
| Level shifter | If a 5 V UPS status signal feeds a **3.3 V** ROCK 5B GPIO |
| Dupont / JST leads, heat-shrink | General wiring |
| Multimeter | **Mandatory** — verify UPS output ≤5.2 V and polarity before powering the board |

---

## Things you already have (per the photos)

- ~40 mm axial fan — keep as the **off-the-shelf fallback** if the scratch fan underperforms.
- Small fan-driver PCB (JRS40-class) — usable as a simple on/off fan switch, not for the UPS.
- Micro-USB charger boards (TP4056-class) + harvested LiPo — **charging loose cells only.**

See [ups-build-guide.md](ups-build-guide.md) and [fan-build-guide.md](fan-build-guide.md)
for how each part is used, and their **Sources** sections for the specs behind these picks.
