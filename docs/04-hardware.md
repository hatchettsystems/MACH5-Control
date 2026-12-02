# 04 — Hardware Spec

Status: **IN PROGRESS** (Phase 3 signed off). Chips, buses and boards are named here, chosen to satisfy `docs/03-architecture.md`.

Fixed by earlier phases: **CAN FD between all modules (C6)**, **no external SBC (C1)**, **USB drive storage (Phase 2)**, optional camera add-on, shared hardware stop line with fail-safe, companion module for existing boards.

## Hardware roles (from the architecture)

| Role | What the architecture asks of it |
|---|---|
| Host | Planner, pre-processing of ~100 MB jobs (≤ 30 s start delay), plugin code with full access, API (encrypted, announcements, up to 4 telemetry subscribers), USB drive, HMI display, watchdog restart. |
| Network side | Wi-Fi or Ethernet, discovery announcements, optional camera add-on. |
| Motion modules | CAN FD, clock sync ≤ 10 µs, ~200 ms trajectory queue, 50 ms link-loss stop, heater loop and protection, driver faults, stop line. |
| Other modules | Toolhead, probe, accelerometer, I/O, on CAN FD with automatic discovery. |
| Companion module | Lets popular existing controller boards join the module network. |
| Stop line and e-stop button | Shared, fail-safe: a broken or unplugged line reads as stop. |
| USB storage module | Possibly a hardware module by Jonathan. |

## Host sizing

Jonathan asked Claude to size the host and recommend. **All figures are first-principles estimates, not measurements. They need a prototype to confirm.**

| Workload | Estimate | Fits microcontroller-class (RTOS) | Fits Linux-capable chip |
|---|---|---|---|
| Planner (look-ahead, S-curve, input shaping), steady state | Dense G-code can reach ~1,000+ moves/s. Compiled code on a few-hundred-MHz core with hardware floating point should handle this, but it hasn't been measured. | Yes, with margin to verify | Yes, large margin |
| Job pre-processing, 100 MB (~3–4 M lines) | Reading from a USB drive takes ~5–10 s. Parsing and planning ~3.5 M moves at ~10 µs each is ~35 s on one microcontroller-class core. | **Marginal against the 30 s target** | Comfortable (several times faster) |
| HMI at KlipperScreen parity (touch UI, file thumbnails, graphs, popups, plugin screens) | A small touch display with a UI library is well within reach of display-capable microcontrollers. | Yes | Yes |
| Plugin runtime ("full access", code execution) | A sandboxed scripting or bytecode runtime with a toolkit API. Native binaries and existing libraries from other ecosystems wouldn't run. | Yes, but plugins are scripts, not arbitrary programs | Anything runs |
| Encrypted API, announcements, up to 4 subscribers | Modest rates. | Yes | Yes |
| Reliability: unclean power-off (power loss = lost print, so it's common) | An RTOS with a simple, power-safe storage design is straightforward. | **Strong fit** | Needs a read-only system image and care with the filesystem |
| Reliability: recovery from a host crash (watchdog restart) | Restarts in well under a second. | **Strong fit** | Typically many seconds to boot |
| Boot time and appliance feel (P1) | Near-instant. | **Strong fit** | Slower |
| Cost (lowest priority) | Lower. | Better | Higher |

## Recommendation

**A microcontroller-class host running an RTOS** (Jonathan's parked ESP32-P4-type idea), for these reasons: reliability is priority 1, power loss is common, restarts must be fast, and the plugin runtime can be a sandboxed script engine that still gives "mod-style" access through the toolkit.

**The one real risk is job pre-processing time** (about 35 s estimated against a 30 s target). Mitigations, in order: optimise the pre-processing (parse once, plan lazily in the background while the print starts, since the first moves are ready almost at once), then relax the start-delay target, then fall back to a Linux-capable chip on our own board.

**What this costs the plugin story:** plugins are scripts against the toolkit. Native code and libraries from other ecosystems aren't supported. That fits "like a game with good mod support", but it is narrower than "run any code".

Claude has not confirmed that any specific chip meets these needs (including CAN FD on the host side, display and USB support, and a hardware floating-point unit). That needs checking against datasheets when the part is chosen.

## Open

- Confirm the host class recommendation.
- Network side (Wi-Fi/Ethernet, camera add-on) and how it relates to the host.
- Motion module hardware (controller, drivers, closed-loop/FOC support, heater power stage with current measurement).
- Module connectors, cabling and the stop-line wiring.
- Companion module for existing boards.
- USB storage module.
- Power and safety hardware.
