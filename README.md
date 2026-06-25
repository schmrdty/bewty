# bewty — Rock 5B grow-tent add-ons

Build guides for two DIY add-ons to a **Radxa ROCK 5B** (RK3588 single-board computer)
that's being moved into a **grow tent** alongside a set of 3D printers. Ambient in that
tent averages about **100 °F (≈38 °C)**, so the goal is to keep the board happy and keep
it from losing power when the wall supply hiccups.

This repo is **documentation only** — no CAD files and no firmware. It tells you what to
buy, what to print, and how to wire and assemble each piece.

## What's covered

| Guide | What it is |
| --- | --- |
| [docs/ups-build-guide.md](docs/ups-build-guide.md) | A **near-instant (offline) UPS / power pass-through** so the ROCK 5B keeps running through a power blip and can shut down cleanly on a longer outage. |
| [docs/fan-build-guide.md](docs/fan-build-guide.md) | A **scratch-built cooling fan, smaller than a 40 mm fan** — motor, 3D-printed impeller, printed housing, and how to drive it. |
| [docs/parts-list.md](docs/parts-list.md) | A combined, vendor-neutral **bill of materials** for both builds. |

## TL;DR recommendations

- **UPS:** The fastest, safest path is an off-the-shelf **seamless 5 V / 5 A UPS module**
  (Geekworm X1200/X1202, Waveshare UPS HAT (B), DFRobot, etc.) feeding the ROCK 5B's 5 V
  rail. Build one from an ideal-diode MOSFET + boost converter only if you specifically
  want to. **Either way, feed the board a clean ≤5.2 V** — the ROCK 5B can be damaged
  above ~5.2 V.
- **Fan:** Building a *good* fan from scratch is genuinely hard — the motor and blade
  balancing are the real work, and a $2 off-the-shelf 30/25/20 mm fan usually outperforms a
  homemade one. The guide shows how to do the scratch build anyway, and keeps the
  off-the-shelf option on the table as Plan B.
- **Filament:** Print everything in **PETG, ABS, or ASA — not PLA.** PLA starts to soften
  around 55–60 °C; in a 38 °C tent next to running printers, anything load-bearing or near
  the motor in PLA will creep and warp.

## Safety first (read before building)

- **Lithium cells are a fire risk**, especially in a warm, enclosed tent with plants,
  soil, and other electronics. Use cells with protection / a proper BMS, fuse the battery,
  charge at sane currents, and never leave a first charge unattended.
- **Don't exceed ~5.2 V into the ROCK 5B.** Bench-test your UPS output voltage with a
  meter *before* it ever touches the board.
- **Mechanical:** a spinning printed impeller can shed a blade. Cage it and keep fingers
  clear during spin-up tests.

See each guide's own Safety section for specifics.

## Status

These are design/build guides, not a tested reference build. Numbers are grounded in the
sources cited at the bottom of each guide, but **verify voltages and fit against your
exact parts before you power anything on.**
