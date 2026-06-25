# Scratch-built cooling fan (smaller than 40 mm)

Goal: build a working cooling fan **smaller than the ~40 mm fan** you already have —
motor, 3D-printed impeller, printed housing — to move air over the ROCK 5B (or its
heatsink) in a hot tent.

---

## 0. Honest reality check (read this first)

Building a *good* small fan from scratch is harder than it looks. The hard parts aren't the
plastic — they're:

- **The motor.** A fan is basically a motor with a printed blade on it. You can't easily
  3D-print a good motor; you reuse one.
- **Balance.** A printed impeller spinning at thousands of RPM will **buzz, walk, and wear
  its bearing** if it isn't balanced. Off-the-shelf fans are balanced at the factory.
- **Tip clearance & efficiency.** Small gains in blade/shroud geometry make big differences,
  and FDM layer roughness costs you airflow.

A **$2 off-the-shelf 25/30 mm 5 V fan will almost certainly out-cool a homemade one** and
plug straight into the ROCK 5B's PWM fan header. **Plan B is: just buy a smaller fan.** If
you want the build for the fun/learning/fit reasons, read on — it's absolutely doable.

> **Material note up front:** print every fan part in **PETG, ABS, or ASA**. PLA softens
> around 55–60 °C; in a 38 °C tent, right next to a warm motor and your printers, PLA blades
> and shrouds will creep and go out of balance. [1]

---

## 1. Pick a fan type

| Type | Looks like | Good for | Notes |
| --- | --- | --- | --- |
| **Axial** | classic PC fan — blades on a hub, air flows along the axis | **high airflow, low back-pressure** — blowing across an open board/heatsink | Easiest to print; impeller presses onto the motor shaft. |
| **Centrifugal / blower** | "squirrel cage" — air in the side, out a scroll | **higher static pressure** — pushing air *through* a dense heatsink or a duct | More parts (scroll housing), but better if there's restriction. |

For an open ROCK 5B with a finned heatsink in moving tent air, **axial is the simpler,
sensible default.** Choose blower only if you're ducting air through a tight fin stack.

---

## 2. Choose the motor

You reuse a motor; pick based on how much you want to deal with.

- **Brushed coreless DC motor** (the tiny cylindrical motors in drones/toys, e.g. 0716,
  0820, 1020 sizes): **easiest to drive** — just a transistor/MOSFET + PWM, no ESC. Lower
  top RPM/torque, but fine for a small fan. **Recommended for a first build.**
- **Small brushless (BLDC)** (whoop/gimbal motors): more airflow and far longer life
  (no brushes to wear), **but needs a tiny ESC** and a bit more wiring/tuning.

Match the motor's **rated voltage to your rail** — driving from the ROCK 5B's **5 V** fan
header or your UPS 5 V rail is convenient; many coreless motors are 3.7 V parts, so either
pick a 5 V-capable motor or PWM it down so you don't cook it.

**Note the shaft diameter** (often 0.8 / 1.0 mm on coreless) — your impeller's hub bore is
designed around it for a **press fit**.

---

## 3. Design the impeller

You don't have to model from scratch — start from a known-good parametric model (search
"parametric fan impeller" on Thingiverse/Printables, or the Instructables "3D Printed
Cooling Fan" build) and adapt the hub bore to your motor. [2]

Key parameters:

- **Hub bore:** size for a **press fit** on the motor shaft (e.g. ~0.05 mm under nominal,
  then test — printers vary). Add a tiny set-screw or a drop of thread-lock/CA if it slips.
- **Blade count:** ~5–9 for axial. More blades = more pressure, less peak flow.
- **Blade pitch/angle:** ~25–45°. Steeper moves more air but needs more torque.
- **Outer diameter:** your target (e.g. 25 or 30 mm) **minus** tip clearance.
- **Tip clearance:** leave **~0.3–0.5 mm** between blade tips and the shroud. Too tight =
  rubbing; too loose = recirculation and lost airflow.

Printing:

- Orient with the **hub axis vertical** so blades print as cleanly angled surfaces; expect
  to clean up supports/strings on the blade undersides.
- Thin blades need good cooling and decent layer adhesion — slow exterior walls a bit.

**Balancing (don't skip this):**

1. Deburr every blade edge and the bore.
2. Press onto the shaft, spin it up *slowly* by hand / low PWM, and watch/feel for wobble.
3. If it's lopsided, sand the heavy blade slightly or add a dot of tape to the light side,
   and re-test. Iterate until it spins smoothly with no buzz. This is the difference
   between a fan and a noisemaker. [1][2]

---

## 4. Housing / shroud

- A **venturi ring** (rounded inlet, straight bore around the blade tips) noticeably
  improves airflow over a flat hole.
- Integrate a **motor mount** (a center boss or spider arms holding the motor) and
  **screw bosses** to attach to the heatsink/board standoffs.
- Keep the shroud bore matched to the impeller OD + your tip clearance.
- Add a **finger guard / grille** on the exhaust — a printed impeller *can* throw a blade.

---

## 5. Bearings

- If you use the **motor's own bearings** (typical for small coreless/BLDC) you need
  nothing extra — the impeller just rides on the shaft. Simplest, recommended.
- If you build a separate shaft, you'll need a small **ball bearing** (e.g. **MR63 /
  3×6×2.5 mm** or similar) pressed into the housing — more parts, more precision. Only go
  here if your motor has no usable bearing.

---

## 6. Driving the fan

- **Coreless (brushed):** a **logic-level N-channel MOSFET** low-side, gate driven by a PWM
  pin, with a **flyback diode** across the motor. Drive PWM from the ROCK 5B's fan header or
  a GPIO. The ROCK 5B fan header is **5 V PWM with no tach feedback**, so you won't get RPM
  readout unless you add a Hall/optical tach yourself. [3]
- **Brushless:** feed it from a **small ESC**; send the ESC a PWM/servo or DShot signal.
- Keep the motor's supply on the **5 V rail** (or its rated voltage via a buck), not raw
  battery, unless the motor is rated for it.

---

## 7. Test & install

1. Bench-spin at low PWM, confirm smooth/balanced, then ramp up.
2. Check airflow **direction** (axial fans are directional — flip if it's pulling the wrong
   way).
3. Mount over the ROCK 5B heatsink, fingers clear, and watch SoC temps (e.g. the thermal
   zones under `/sys/class/thermal/`) under load to confirm it's actually helping.

---

## Sources

- [1] [cadenkraft.com — coreless/axial-flux motor build (PETG for heat, balancing notes)](https://cadenkraft.com/designing-a-coreless-axial-flux-motor-part-1/)
- [2] [Instructables — 3D Printed Cooling Fan using a small DC motor](https://www.instructables.com/3D-Printed-Cooling-Fan/)
- [3] [Radxa ROCK 5B product brief / GPIO + 2-pin 5 V PWM fan header](https://wiki.radxa.com/Rock5/hardware/5b/gpio)
