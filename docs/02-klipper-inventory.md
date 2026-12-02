# 02 — Klipper Port Inventory

Status: **IN PROGRESS** (interview by area; Phase 1 goals are signed off)

Each Klipper feature or module is classified:

- **Port** — keep as Klipper does it, same behavior.
- **Redesign** — keep the capability, change how it works.
- **Drop** — not in MACH5.
- **Defer** — wanted, but not for the first release.

Every row traces to a goal in `docs/01-goals.md` (P1–P4, S1–S10, C1–C5, G1–G3, U1–U3). No chip, bus or board names here.

## Area 1 — Kinematics and motion

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Fixed list of kinematics types (cartesian, corexy, corexz, hybrids, delta, polar, winch, rotary delta, deltesian) | **Redesign** | Replace the fixed list with a **generic axis description**: the user states which motors move which carriages and how. Supports new layouts without new firmware code. | P2, third-party printers (S9) |
| Cartesian (bed slinger) | **Port** | Shipped as a preset on the axis description. | Audience |
| CoreXY, CoreXZ and hybrid variants | **Port** | Shipped as presets. | Audience |
| Delta | **Port** | Shipped as a preset, including its calibration needs. | Audience |
| Polar, winch/cable winch, rotary delta, deltesian | **Redesign** | You asked for these. They must be expressible through the axis description. Whether each gets a dedicated preset is open. | Third-party printers (S9) |
| Dual carriage / IDEX | **Port** | Must be expressible and shipped as a preset. | Audience |
| Auxiliary axes (Klipper's `manual_stepper`/`extra_stepper`) | **Redesign** | First-class in the axis description: toolchanger lift bar, moving vent, MMU shuttle, etc. Each auxiliary axis is declared per axis as either **command/macro-driven** or **coordinated with the toolpath**. | Third-party printers, G3 |
