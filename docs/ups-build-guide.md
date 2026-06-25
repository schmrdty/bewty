# Offline UPS / power pass-through for the ROCK 5B

Goal: when the wall supply drops, a battery takes over **within ~milliseconds** so the
ROCK 5B never browns out. Primary aim is to **ride through short blips** and, on a longer
outage, **trigger a clean shutdown** before the battery dies — protecting whatever is on
the eMMC/NVMe.

This is an **offline (a.k.a. standby) UPS**: the load normally runs from the wall, and the
battery path only takes over when the wall disappears. That's simpler than an "always run
from battery" (online) design and is plenty good for an SBC.

---

## 1. Reality check — how the ROCK 5B takes power

This matters because it decides your whole design.

- The ROCK 5B is normally powered over **USB-C using USB-PD**, and Radxa recommends a
  **PD 30 W** supply (it can negotiate 5 V / 9 V / 12 V / 15 V / 20 V). [1][2]
- It **can** run from a plain **5 V** supply — but it wants a **stiff 5 V at ≥3 A**, and
  critically: **if the input rises above ~5.2 V it can damage the board.** [2][3]
- You can also feed **5 V directly into the 40-pin header** (pin 2 / pin 4 = 5 V, pin 6 =
  GND). Radxa notes ~24 W is enough without an M.2 SSD, ~30 W with one. [3][4]

**Design consequence:** A homemade boost converter can't perform a USB-PD handshake, so
don't try to fake PD. Instead, **deliver a clean, regulated 5 V (≤5.2 V) at ~4–5 A** into
either the USB-C port (as a 5 V source) or the 40-pin 5 V pins. Every UPS option below
targets that 5 V rail. This is exactly what the Raspberry-Pi-style "5 V UPS HAT" modules
do, which is why they translate cleanly to the ROCK 5B.

> ⚠️ The single most important number in this guide: **keep the output ≤5.2 V.** Measure it
> with a meter on the bench before connecting the board.

---

## 2. Two ways to build it

### Option A — Buy a seamless 5 V UPS module (recommended)

Off-the-shelf modules already solve the hard part (seamless switchover + boost +
protection). Look for ones that explicitly advertise **"seamless"/"uninterrupted"
switching** and a **5.1 V / up to 5 A** output, such as the Geekworm **X1200** (2× 18650)
or **X1202** (4× 18650), the Waveshare **UPS HAT (B)** (2× 18650), or DFRobot's high-current
UPS HAT. [5][6][7][8]

- These output a regulated **5.1 V** (safely under the 5.2 V limit) at up to ~5 A — enough
  for a loaded ROCK 5B with NVMe.
- Feed the board from the module's USB-C/5 V output, **or** wire the module's 5 V/GND to the
  40-pin header pins 2/6.
- Most expose an **I²C fuel gauge and/or a "power-good / on-battery" status** you can read
  from the ROCK 5B for clean-shutdown logic (see §5).

> Watch out: a generic USB **"pass-through power bank" is not the same thing** — many of
> them briefly cut output when the input drops, which reboots the Pi/ROCK. Only trust
> modules that specifically claim seamless/no-drop switchover. [5]

### Option B — Build it from parts (ideal-diode + boost)

If you want to build rather than buy, the classic offline-UPS topology is:

```
        ┌─────────────── wall 5V (USB-C 5V PSU, ≥4A) ───────────────┐
        │                                                           │
        ▼                                                           ▼
   ┌─────────┐   charge    ┌───────────┐                    ┌───────────────┐
   │ Li-ion  │◀────────────│ 1S charger│                    │  OR-ing /      │
   │ cell(s) │   current   │ + BMS     │                    │  ideal-diode   │──▶ 5V out
   └────┬────┘             └───────────┘                    │  (auto-switch) │   to ROCK 5B
        │                                                   └───────▲───────┘   (≤5.2V)
        │  battery ── boost to ~5.0–5.1V (set just BELOW wall) ─────┘
        │                                                           ▲
        └───────────────────────────────────────────────────  bulk hold-up cap
```

How it switches over with no gap:

- The **boost converter is always on**, but its target output is set **just below** the
  wall's 5 V (e.g. 4.9–5.0 V). While the wall is present, the wall holds the rail above the
  boost's target, so the boost idles and the load runs from the wall. The instant the wall
  drops, the rail sags toward the boost target and the boost immediately picks up the
  load — **no diode-selector switching delay.** [5]
- An **ideal-diode MOSFET controller** (e.g. **LM66100**, **LTC4412**, or back-to-back
  MOSFETs) on each source prevents back-feeding the wall PSU or the battery and handles the
  hand-off cleanly. [5]
- A **bulk hold-up capacitor** (a few hundred–thousand µF, or a small supercap bank) across
  the 5 V rail bridges the few microseconds of transition so the rail never dips enough to
  matter.

Why the salvaged boards don't cut it: the little **micro-USB charger boards you harvested
are almost certainly TP4056-class — charge-only, with no load-sharing / power-path.** If
you draw the load from a TP4056's battery terminals while charging, you confuse its
charge-termination and stress the cell. Use a proper power-path charger or a module from
Option A; relegate the TP4056 boards to charging loose cells off-board.

---

## 3. Battery & runtime sizing

ROCK 5B power draw (measured by reviewers): **~2–5 W idle**, **~8–13 W under load**, higher
with NVMe + USB peripherals. [9] Convert to the 5 V rail and add boost loss (~85–90 %
efficient).

Rough runtime = `battery_Wh × 0.85 ÷ load_W`:

| Battery | Energy | @ ~5 W (light) | @ ~10 W (loaded) |
| --- | --- | --- | --- |
| 1× 1000 mAh Li-ion (3.7 V) | ~3.7 Wh | ~38 min | ~19 min |
| 1× 3500 mAh 18650 | ~12.9 Wh | ~2.2 h | ~1.1 h |
| 2× 3500 mAh 18650 | ~25.9 Wh | ~4.4 h | ~2.2 h |

Takeaways:

- Your **≥1000 mAh** cell is **plenty for the core goal** (ride a blip + clean shutdown).
- For real ride-through, **18650s** are the sweet spot — and the 18650 UPS modules in
  Option A are built around them.
- **Heat in the tent:** boost converters and chargers get warm, and **Li-ion loses cycle
  life fast above ~40 °C**. Keep the cells off the hottest surfaces, give the converter
  airflow (your DIY fan can help), and don't bury the pack against the printers.

---

## 4. Wiring, fusing, protection

- **Fuse the battery** close to the positive terminal (a 3–5 A blade or resettable PTC
  sized above your peak load but below the cell's max discharge).
- Use cells/packs with **protection (over-charge / over-discharge / short)** or add a **BMS**.
  Never run a bare Li-ion down to 0 V.
- Keep the **5 V output wiring short and thick** (it's 4–5 A) to avoid voltage droop.
- Double-check polarity into the 40-pin header — there's no keying there, and a reversed
  5 V will kill the board.

---

## 5. Clean-shutdown signaling (so a long outage doesn't corrupt storage)

The UPS rides short outages; for long ones you want the ROCK 5B to **shut itself down while
there's still charge.**

1. Take the module's **"on-battery" / "power-good" / low-battery** signal — either a GPIO-
   level pin or an I²C fuel-gauge reading (most Option-A modules expose one). [5][6][7]
2. Wire that into a **free 3.3 V GPIO** on the 40-pin header (level-shift if the signal is
   5 V — the ROCK 5B GPIO is **3.3 V tolerant only**).
3. Run a tiny watcher on the ROCK 5B that calls `shutdown` when it sees "on battery for N
   seconds" or "capacity < X %". Minimal sketch (firmware is out of scope, but the shape):

   ```bash
   # /usr/local/bin/ups-watch.sh  (pseudo-logic)
   while true; do
     if on_battery && [ "$(battery_pct)" -lt 15 ]; then
       /sbin/shutdown -h now "UPS low battery"
     fi
     sleep 5
   done
   ```

   Wrap it in a `systemd` service so it starts at boot. If your module is I²C, read capacity
   from its fuel gauge instead of a GPIO. (Many of these modules ship example scripts.)

---

## 6. Grow-tent hardening

- **Heat:** as above — cells and converters hate >40 °C. Position for airflow.
- **Humidity:** grow tents are damp. Keep the board and UPS in a vented enclosure, not
  exposed; consider a light conformal coat on the DIY board if you go Option B.
- **Dust:** 3D-printer and tent dust love fan inlets and hot converters. Add an intake
  filter and blow things out periodically.

---

## 7. Safety

- **First charge:** do it on a non-flammable surface, attended, away from the plants.
- **Fuse it. Protect it. Don't over-discharge it.**
- **Verify ≤5.2 V output** with a meter before connecting the ROCK 5B — every time you
  change the wiring.

---

## Sources

- [1] [Radxa Docs — ROCK 5B power supply options](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)
- [2] [Radxa Community — Powering ROCK 5B](https://forum.radxa.com/t/powering-rock-5b/10759)
- [3] [Radxa Wiki — Rock5/5b power supply](https://wiki2.radxa.com/Rock5/5b/power_supply)
- [4] [Radxa Docs — Power board via 40-pin GPIO](https://docs.radxa.com/en/rock5/rock5b/hardware-design/power_board_from_40pin)
- [5] [microfarad.de — Smart Raspberry Pi UPS (boost-below-wall + ideal-diode design)](https://www.microfarad.de/pi-ups/)
- [6] [Geekworm X1200 — seamless 5.1 V/5 A 2-cell 18650 UPS](https://geekworm.com/products/x1200)
- [7] [Waveshare UPS HAT (B)](https://www.waveshare.com/ups-hat.htm)
- [8] [DFRobot — high-current Raspberry Pi 5 UPS HAT](https://www.dfrobot.com/product-2840.html)
- [9] [bret.dk — Radxa ROCK 5B review (power measurements)](https://bret.dk/radxa-rock-5b-review-powerful-rk3588-sbc/)
