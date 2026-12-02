# 02 — Klipper Port Inventory

Status: **SIGNED OFF by Jonathan — Phase 2 complete.**

Each Klipper feature or module is classified:

- **Port** — keep as Klipper does it, same behavior.
- **Redesign** — keep the capability, change how it works.
- **Drop** — not in MACH5.
- **Defer** — wanted, but not for the first release.
- **New** — not in Klipper, but required by MACH5 goals.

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

### Motion profile and limits

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Trapezoidal velocity profile (constant acceleration) | **Redesign** | Replaced by a **true third-order S-curve with a jerk limit**: acceleration ramps smoothly instead of stepping. Directed by Jonathan. | P2, S2 |
| Corner handling by junction deviation (`square_corner_velocity`) and `minimum_cruise_ratio` | **Drop** | Superseded by the jerk limit. They are Klipper-specific knobs with no role in the new profile. The import tool (G1) maps what it can. | P2, S2, G1 |
| Look-ahead across queued moves | **Port** (capability) | Still needed so moves blend without stopping at every corner. How it works is for Phase 3. | P2, S2 |
| `max_velocity`, `max_accel`, separate Z limits | **Port** | Remain user-facing limits. A jerk limit is added. | P2, S2 |
| Changing limits during a print (`M204` accel, `SET_VELOCITY_LIMIT`) | **Port** (`M204`/`M205`-style standard G-code), **Drop** (`SET_VELOCITY_LIMIT`) | Slicers emit standard commands, and Klipper-specific commands are outside C4. | C4 |

## Area 2 — Heaters, fans and temperature sensing

### Heater control

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| PID control with auto-tune | **Port** | Kept for legacy hardware that can't measure heater power. | S9, third-party printers |
| Model Predictive Control (MPC) | **Redesign** | New hardware gets **model-based control with automatic identification**: the system measures the heater's current draw against temperature up to a set point to get the heater curve, and finds the thermal mass of the heated object in the same run. It then accounts for energy leaving as filament flows (mainly extruders). Requires measured heater current/power on new hardware; this becomes a requirement for Phases 3 and 4. | S1, S2, S3 |
| Thermal runaway and heater verification (`verify_heater`, max power, min/max temp) | **Port** | Safety. Follows from reliability being the top priority. | S1 |
| Extruder, bed and generic heaters (chamber, etc.) | **Port** | Same control methods apply to all heaters. | Audience |

### Temperature sensors

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Thermistors (NTC) | **Port** | Most common hobbyist hardware. | Audience |
| Platinum RTDs (PT100/PT1000) | **Port** | Accuracy for high-temperature hotends. | Audience, S2 |
| Thermocouples | **Port** | High-temperature materials. | Third-party printers |
| Digital/IC sensors; host/board temperature sensors | **Port** | Needed for fan control and protection. | S1, third-party printers |

### Fans

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Part cooling fans with PWM, multiple fans (`M106`/`M107`, `fan_generic`) | **Port** | Standard G-code. | C4 |
| Heater-linked fans (`heater_fan`) | **Port** | Hotend cooling must be automatic. | S1, S3 |
| Temperature-controlled fans (`temperature_fan`, `controller_fan`) | **Port** | Chamber and electronics cooling. | S1 |
| Tachometer feedback and stall detection | **Port** | Fan failure is a reliability risk. The reaction to a failed fan (alert, pause, heaters off) needs a decision in Phase 3. | S1 |

## Area 3 — Homing, probing and bed leveling

### Calibration and compensation

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Bed mesh (`bed_mesh`) | **Port** | Z correction across the bed during a print. | P2, S2 |
| Automatic Z home / Z offset | **Port** | No manual paper-test. Supports zero manual config. | S3 |
| Gantry leveling (`z_tilt`, `quad_gantry_level`) | **Port** | Multi-motor Z leveling. | P2, S2, third-party printers |
| Axis twist compensation, skew correction | **Port** | Corrects probe error from X-axis twist and frame skew. | P2, S2 |

### Homing and probing methods

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Mechanical and optical endstops | **Port** | Simplest, most common homing. | Audience, third-party printers |
| Sensorless homing | **Port** | Stall-detection homing with no switch. | Third-party printers |
| Contact probes (pins, docked/magnetic, strain-gauge nozzle probes) | **Port** | Common across hobbyist machines. | Audience, third-party printers |
| Non-contact probes (inductive, eddy-current) | **Port** | Fast, accurate and supports automatic calibration. | S2, S3 |

### Manual calibration aids

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Manual probe (paper test) | **Port** | Machines without a probe, and fallback. | Third-party printers, S9 |
| Bed screw adjustment helpers (`screws_tilt_adjust`, `bed_screws`) | **Port** | Hobbyist bed leveling. | Audience |
| Delta calibration | **Port** | Needed for the delta preset (Area 1). | Third-party printers |
| Probe accuracy / repeatability tests | **Port** | Lets users and tests check probe health. | S1 |

## Area 4 — Extrusion and resonance

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Pressure advance | **Port** (capability) | Sharper corners and cleaner extrusion. How it combines with the S-curve motion profile is a Phase 3 question. | P2, S2 |
| Input shaping / resonance compensation (with accelerometer measurement) | **Port** (capability) | Ringing reduction, needed for the Klipper-baseline comparison. How it combines with the S-curve profile (which already smooths acceleration) is a Phase 3 question. | P2, S2 |
| Firmware retraction (`G10`/`G11`), rotation-distance calibration, extrusion limits, cold-extrusion protection | **Port** | Standard behavior and basic protection. | S1, C4 |
| Multiple extruders and tool changing | **Port** | Includes tool offsets and swap handling, using the auxiliary axes from Area 1 where needed. | Audience, third-party printers |

## Area 5 — Peripherals

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Filament runout and motion (jam) sensors | **Port** | Pause instead of failing a print. | S1 |
| LEDs and lighting (addressable strips, simple lights, effects) | **Port** | Status and chamber lighting, usable from macros. | Audience, G3 |
| Generic I/O (output pins, relays, servos, buttons, switches) | **Port** | Needed for user-built add-ons and macros. | G3, third-party printers |
| Software power control | **Port** | Switch printer power from the machine. | Audience |
| Power-loss recovery (resume after an outage) | **Drop** (changed in Phase 3) | Jonathan: power-loss recovery isn't useful on modern machines; lost power means a lost print. Originally Port. | S1 |

## Area 6 — Hardware support and expansion

Jonathan's stated preference: **CAN FD between all modules**. Jonathan has since made this a **hard constraint (C6 in the goals doc)**. The rows below state the functional requirements it must satisfy.

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Multi-MCU (one host drives several boards) | **Redesign** | Becomes a **robust shared module network** connecting all modules, including motion boards, toolheads, probe, extra axes and I/O. | P1, S1, S9 |
| Finding and adding new boards (Klipper needs the service stopped and command-line tools) | **Redesign** | **Automatic identification and adoption of new modules.** No stopping the machine's service, no command line. Unacceptable otherwise. | S3, S6, P1 |
| Clock synchronization between boards | **Redesign** | A **module protocol that synchronizes clocks** for time-sensitive modules, e.g. motion boards. | P2, S2 |
| Stepper driver configuration and diagnostics | **Port** | Set and read driver current, microsteps, stall and error status. | S1, Audience |
| Closed-loop and FOC motor control | **New** | Servo-style motors with feedback, alongside open-loop steppers. Which is the default is for Phase 3. | P2, S2 |
| Support for many third-party boards (Klipper runs a long tail of boards as they are) | **Redesign** | MACH5 is **ported to the microcontroller family used by popular existing controller boards** (examples named by Jonathan: MKS Monster 8, Octopus 1.1; examples only, not decisions). Those boards lack what the module network needs, so a **Hatchett-made companion module** is added to them. Jonathan will design that module hardware. Arbitrary unmodified boards are not supported. | S9, third-party printers |

## Area 7 — G-code, macros and print flow

### Print flow

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Pause, resume, cancel, emergency stop, printing from stored files | **Port** | Core operation. | S1, U1 |
| Exclude object | **Port** | Cancel one failed part without losing the rest. | S1, Audience |
| Job queue | **Port** | Several prints in sequence, important for farms. | P3, Audience |
| Timelapse | **Port** | Needs a camera on the machine, which the parked hypotheses treat as an add-on. Capture moments and video assembly are for Phase 3. | Audience |
| Guided filament load / unload / change | **Port** | Step-by-step from the HMI, with temperature handling. | U1, S10 |

### G-code and macros

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Arc moves (`G2`/`G3`, Klipper's `gcode_arcs`) | **Redesign** | Klipper converts arcs to many line segments. MACH5 executes **true arcs**. How they combine with the S-curve profile is a Phase 3 question. (Note: this "G2/G3" is the G-code command, unrelated to goal G3 for macros.) | C4, P2, S2 |
| Macro variables, including values saved across restarts (`save_variables`) | **Port** (capability) | Needed by the macro facility in the new syntax. | G3 |
| Conditions, loops and math in macros | **Port** (capability) | Part of "powerful enough". | G3 |
| Reading machine state in macros (temperatures, positions, tool, progress, sensors) | **Port** (capability) | Part of "powerful enough". | G3 |
| Events, timers and delayed actions (`delayed_gcode`, event hooks) | **Port** (capability) | Run macros on events (print start/end, errors, runout) and after delays or repeating. | G3 |
| Klipper macro syntax (Jinja templating) | **Redesign** | Replaced by MACH5's own syntax, visual first. Imported by G1. | G1, G3 |

Open for Phase 3: whether the shell-command escape hatch (Klipper's `gcode_shell_command`, running host programs) has a place on a machine with no host operating system exposed to users.

## Area 8 — Configuration, updates and diagnostics

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Editing config (`printer.cfg` and includes) | **Redesign** | The user **downloads the config through the desktop tool**, edits it there, and saves it back with authenticated access (U2). No file editing on the machine. | U2, C5, P1 |
| Config backups | **Redesign** | The desktop tool **automatically keeps the last N saved configs** and trims older ones. **N is user-defined, default 5.** | U2, S1 |
| Config validation and rollback (restore a previous version) | **Port** (capability) | Validate before applying, and restore a backed-up version if needed. | S1 |
| `SAVE_CONFIG` (machine writes calibration results into config) | **Redesign** | Calibration results (mesh, offsets, tuning) still need to persist. Where they live relative to the user's config is a Phase 3 question. | S3 |
| Firmware update with rollback, for the machine and its modules | **Redesign** | Klipper has no built-in safe update path. Updates must roll back automatically on failure, and run fleet-wide (S7). | S1, S7 |
| Logs and diagnostic export | **Redesign** | A support bundle exported from the desktop tool, with no command-line access. | S1, U2 |
| Pre-print health checks | **New** | Verify sensors, heaters, modules and probe before a print starts, and report problems clearly. | S1, S3 |

## Area 9 — Klipper's host stack

| Klipper feature | Class | Reason | Goal |
|---|---|---|---|
| Moonraker (the API layer) | **Redesign** | A **documented API** exposed by the machine, used by the desktop tool, the mobile app (U3) and third parties. It serves no browser page. | U2, U3, C5 |
| Web UIs (Mainsail, Fluidd) | **Drop** | The machine serves no browser UI. Replaced by the desktop tool (U2), later the mobile app (U3). | U2, U3, C5 |
| KlipperScreen | **Redesign** | Becomes the on-machine HMI (U1), at minimum matching KlipperScreen functions (S10). | U1, S10 |
| Webcam / camera streaming (Klipper delegates it to a separate Pi-class computer) | **Redesign** | Microcontrollers don't handle video well. Streaming comes from an **optional camera add-on** that is shown only while observed. The machine runs fully without it (C1). Whether the add-on contains a Pi-class computer is for Phases 3 and 4. | C1, C5, S1 |
| Notifications and alerts | **Port** (capability) | Print finished, errors, runout and so on, delivered to the desktop tool and mobile app. With no Hatchett cloud (non-goal), delivery paths need a Phase 3 decision. | S1, U2, U3 |
| Plugin / extension system (Klipper extras) | **Redesign** | Works like a **game with good mod support**: Hatchett provides a **toolkit** and third parties build what they like with it, including **code execution and custom UI elements**, on both the machine and the desktop tool. It is the user's machine and responsibility. MACH5 runs sanity checks on what a plugin asks for, but isn't responsible for the outcome. Not Klippy-extras compatible (a non-goal). Notes: (1) S1 is measured with no third-party plugins installed (confirmed by Jonathan; S1 in the goals doc is updated to say so). (2) How plugins interact with the copyleft clause is open question 4 in ADR 0001. (3) Where plugin code runs, and how the toolkit is exposed, is for Phase 3. | P4, G3, S1 |

## Not discussed in the interview: defaults (now reviewed by Jonathan)

These Klipper features didn't come up in the area interviews. Jonathan reviewed each one afterwards; changes are marked "reviewed".

| Klipper feature | Proposed class | Reason | Goal |
|---|---|---|---|
| Motor idle timeout, stepper enable/disable | **Redesign** (reviewed) | Users shouldn't move axes by hand while the machine is powered. Instead of releasing motors when idle, MACH5 **holds position at a configured level after a print finishes**, which prevents gantry droop (e.g. flying gantries). Matters most on open-loop motors. Hold level is configurable (per axis is for Phase 3). Explicit enable/disable commands remain. | S1, P2 |
| Position limits and move bounds checking | **Port** (reviewed) | Prevents crashes. | S1 |
| Shutdown and emergency-stop semantics (what happens on a fault) | **Redesign** (reviewed) | **Tiered response.** Serious faults (thermal runaway, driver fault) put the machine in a safe state with everything shut down. Minor faults (filament runout, fan failure) pause the print and alert the user. Which fault falls in which tier, and recovery without a full restart, are for Phase 3. | S1 |
| Standard offsets and overrides (`G92`, `M220`, `M221`, `M105` and similar) | **Port** (reviewed) | Standard G-code from slicers. | C4 |
| Messages and prompts to the user (`RESPOND`-style) | **Redesign** (reviewed) | Four message classes, available to macros, plugins and the system: **Notify** goes to system notifications. **Warn** shows a closable warning banner on screen and appears highlighted orange in the console. **Error** triggers shutdown and is shown in red with **restart and shutdown options and a detailed explanation of what went wrong** (Klipper's error handling is poor). **Popup** shows a popup window the user interacts with, and must be set up through the popup command. | S1, G3, U1, U2 |
| Character LCD and hardware display drivers (`display`) | **Drop** (reviewed) | Replaced by the on-machine HMI. | U1 |
| Stored-file printing and file management | **Redesign** (reviewed) | Machines need **cheap onboard storage; USB drives are the plan.** This also enables fully air-gapped, networkless operation. The drive **auto-mounts**, and **safe dismount is readily accessible** on the HMI. Jonathan may make a hardware module for it (Phase 4). The desktop tool also **uploads files over the network onto the USB drive**, and the HMI prints from there; this supports the job queue. | U1, S10, C2 |
| Board flashing tools | **Redesign** (reviewed) | Replaced by the managed firmware update path with automatic rollback (S7). Recovery: a **protected base bootloader layer** (Jonathan's example: Katapult-style) that updates can't overwrite, plus **protection against flashing to a wrong address**. A truly bricked module needs an external programmer (e.g. ST-Link) as the last resort. | S1, S7 |
| Laser / spindle PWM tooling | **Drop** (reviewed) | Non-FDM is a non-goal. | Non-goals |
| Custom ADC sensors, angle sensors and other uncommon sensor modules | **Port** (user-defined thermistors, reviewed); **Defer** (the rest) | Users can **define custom thermistors** as in Klipper, and plugins can too (Area 2 sensor types stay Port). Other uncommon sensor types are deferred, and the plugin toolkit is the way to add them meanwhile. | S9, G3 |
