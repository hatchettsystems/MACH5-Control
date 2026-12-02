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

## Host class: deliberation (Jonathan wants more before deciding)

Jonathan's inputs: an Allwinner or Rockchip chip is appealing, but he is unsure about the complexity and cost, has never routed a BGA, and doesn't know how powerful a chip is needed. **Part-number facts below are from Claude's general knowledge and must be verified against datasheets before use.**

### What the safety design already does

The Phase 3 architecture puts safety on the modules (link-loss stops, heater protection, stop line). So the host class does **not** decide whether the machine is safe. It decides **reliability of uptime, boot time, cost and how hard the board is to build**.

### Routes to a Linux-capable host

| Route | What you design | Difficulty | Notes |
|---|---|---|---|
| **A. Microcontroller-class host** (RTOS) | Simple 4-layer board, no BGA needed for common parts | Lowest | Pre-processing time is the risk (~35 s estimated vs 30 s). |
| **B. System-on-module (SoM) on our mainboard** | A carrier board with a connector or edge pads. The module holds the chip, RAM, storage and power parts. | Moderate. **No BGA or DDR routing by you.** | Costs more per unit and depends on the module vendor staying in supply. **Jonathan confirmed this fits C1**: a module that is part of our mainboard is allowed. |
| **C. Chip with RAM inside the package** (some small Allwinner and Rockchip parts) | A 4-layer board with the chip, power parts and storage. The RAM is already in the package, so **no DDR routing**. | Moderate. Some of these come in leaded or QFN-style packages, which are easier than BGA (**verify per part**). | Limited RAM (tens to ~256 MB), and long-term supply and documentation vary. |
| **D. Application processor with external DDR** (typical BGA) | BGA fanout, DDR length matching and impedance control, power sequencing, usually 6+ layers | **Highest** | The "never routed BGA" route. Doable, but a real learning project and a likely respin or two. |

### How powerful a chip is needed?

Estimate only. Pre-processing is the heaviest job. A single entry-level Cortex-A-class core around 1 GHz should be several times faster than a few-hundred-MHz microcontroller core, roughly **10 s instead of ~35 s** for the 100 MB case. So **one small, entry-level core with ~128–256 MB of RAM is plenty**. Dual-core or faster parts aren't needed for the planner. RAM matters more for plugins and the HMI than for pre-processing, which streams.

### Costs of going Linux-capable (any route)

- Needs a **read-only system image** and careful storage design to survive frequent unclean power-offs (power loss is a lost print, so it will happen).
- **Boot time** of several seconds, and slower watchdog restarts than an RTOS.
- Ongoing work: kernel and security updates for the chip, plus supply and documentation risk for small vendors.
- Plugins are no longer limited to scripts, which is a benefit.

### Claude's suggested path

1. **Measure first.** Run the planner and pre-processing on a cheap microcontroller dev board with a realistic 100 MB file. This answers "is A enough?" with real numbers, not estimates.
2. In parallel, look at **B or C** to see whether a Linux-capable host is acceptable without BGA work. **B (a SoM)** is the lowest-risk way to try Linux without learning DDR routing.
3. Choose after the measurement. Avoid D unless a part forces it.

## Open

- **Host class: provisionally the ESP32-P4 class** (Jonathan: comfortable with it if it can do the job). Still to verify: the CAN FD path (see below), USB host, and a pre-processing benchmark. Fallback is a Linux-capable module with the same connector.
- Network side (Wi-Fi/Ethernet, camera add-on) and how it relates to the host.
- Motion module hardware (controller, drivers, closed-loop/FOC support, heater power stage with current measurement).
- Module connectors, cabling and the stop-line wiring.
- Companion module for existing boards.
- USB storage module.
- Power and safety hardware.

## Direction: the AP board as its own module (Jonathan, provisional)

**The application-processor (AP) board is its own module**, with a standard connector, as Bambu splits its AP and MC boards. Jonathan's reasons: flexibility to use other hardware with it, including legacy hardware, and swapping the host class without redesigning the rest. Contents of the AP module (Claude's proposal, to confirm):

- Host chip (provisionally ESP32-P4 class) with PSRAM, USB host for the drive, and a display output for the HMI.
- A **CAN FD bridge**, because search results describe the P4's TWAI controllers as CAN 2.0 only, **not CAN FD** (C6 needs CAN FD). **Unverified: check the datasheet.** A bridge microcontroller or an external CAN FD controller fills the gap. This matches the parked "Motion Bridge" idea.
- A network chip for Wi-Fi (the parked "Network Bridge" idea), unless Ethernet only. The P4 itself has an Ethernet MAC but, from Claude's memory, no built-in Wi-Fi (**verify**).
- Connector carrying: CAN FD, power, the stop line, USB, display.

The same connector lets a Linux-capable module replace it later if the benchmark fails.

## Reference: Bambu Lab (from web results, partly unconfirmed)

- Bambu splits an AP board (compute, Wi-Fi) from an MC board (motion) and a toolhead board. The P1/A1 line's AP board uses an ESP32-S3, which is why the P1S has no USB host. A spec sheet for another model lists a quad A7 application processor (probably X1; unconfirmed). Chip names for the motion side weren't confirmed. This shows both host classes ship at scale.

## Note: why the host looks overloaded (Claude's analysis, for Jonathan's decision)

The ~35 s estimate comes from the Phase 3 choice to **plan the whole job before the print starts**. Planning at the pace of the print needs only a few percent of the host, because a 100 MB print takes hours. Bambu's host-side split isn't confirmed by the sources found; our host also owns all planning (Phase 3), so it does the motion controller's planning job as well.

**Option (not applied):** start printing once the first few seconds are planned and keep planning ahead in the background with a read-ahead buffer. This keeps the drive-starvation protection, removes the start delay, and needs no tool offload. It would change the Phase 3 line "pre-process the whole job before starting", which Jonathan has signed off, so it needs his approval. A tool-side pre-plan remains a later optimisation for fleets.
