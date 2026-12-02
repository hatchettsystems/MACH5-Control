# 04 — Hardware Spec

Status: **SIGNED OFF** (Jonathan). Phase 3 signed off earlier; verification items listed at the end carry into prototyping and Phase 5.

Fixed by earlier phases: **CAN FD between all modules (C6)**, **no user-managed computer (C1, reworded in Phase 4)**, optional camera add-on, shared hardware stop line with fail-safe, companion module for existing boards. Storage is the Pi SD card with optional USB (Phase 4 change to the Phase 2 USB-drive decision).

## Current spec (consolidated; supersedes anything below that disagrees)

The sections below are the working history. This block is the state of the decisions as of now. Items marked **(unverified)** need the prototype or a datasheet check.

**Block diagram**

```
 [Orange Pi Zero 2W 1GB]  host: planner, API, plugins, HMI, Wi-Fi (dual-band), SD card
        | SPI + IRQ + heartbeat (flip-mounted on the AP board's pin headers)
 [AP board: STM32H723]    motion bridge, CAN FD time master, stop-line owner, 2-3 CAN FD buses
        | CAN FD (1 Mbit/s / 5 Mbit/s), broadcast setpoints, hardware-timestamped sync
 [Modules]  APEX FOC (axes) | heater/temperature | toolhead | probe | accelerometer | companion (legacy boards)
        + shared fail-safe stop line (hardware, wired-AND, active-low) + e-stop button
```

| Area | Decision | Source |
|---|---|---|
| Host | Orange Pi Zero 2W 1GB, flip-mounted on the AP board | Jonathan |
| Host storage | SD card: system image, config, print storage; external USB optional | Jonathan |
| HMI | HDMI display and USB input on the Pi | Jonathan |
| Network | Pi's onboard dual-band Wi-Fi; no separate Wi-Fi chip | Consequence of host choice |
| Bridge | STM32H723 on the AP board, SPI to the Pi | Jonathan / Claude |
| Motion data | Option D (broadcast timestamped setpoint batches), option B (compressed steps) for step/dir modules | Jonathan |
| Bus | CAN FD, 1 / 5 Mbit/s, two buses for a machine with more than ~6 motors | Claude estimate |
| Axis modules | APEX FOC (Jonathan states it can handle the CAN load; to be confirmed in the prototype) | Jonathan |
| Stop | Hardware stop line, fail-safe, plus the network stop message | Phase 3 |
| Legacy boards | Companion firmware port; the only user of compressed steps | Phase 2 |

**Revision after sign-off (Jonathan): one FOC module per motor.** Every motor runs on its own small FOC board (APEX FOC class). Several cheap, small, replaceable boards instead of a few multi-motor boards.
- **Consequences:** the 11-motor traffic estimate already assumed this (11 modules, broadcast setpoints, per-module status), so it stands. The machine has about 15-20 CAN nodes (11 axes plus heater, toolhead, probe, accelerometer). Independent Z motors give gantry leveling and per-motor tuning with no extra mechanism.
- **Step/dir and compressed steps (option B)** are now only for third-party and legacy boards through the companion module (S9), not for MACH5's own hardware. Multi-motor modules remain possible through the capability declaration, but are not the default.
- **Becomes more important:** firmware update fan-out for ~15-20 nodes (S7, staged rollout), automatic node discovery and axis assignment (zero manual config for Hatchett machines), per-board 24 V distribution and protection, stop-line wiring to every board, and CAN FD wiring at 5 Mbit/s (trunk with short drops; maximum drop length and node count to be verified in the prototype).
- **Cost and failure view:** one board failing takes one axis, and it is a cheap swap; but more connectors means more places to fail. Connector choice matters for S1.

**Not changed by the host decision:** Phase 3 stays as signed off. C1 was reworded in `docs/01-goals.md` to allow an integrated, MACH5-managed compute module.

**Module hardware defaults (Claude; not user-decided; unverified)**

| Module | Minimum hardware requirements |
|---|---|
| Axis (APEX FOC) | FDCAN with hardware timestamps; encoder input; current sensing; driver-fault input to the stop line; temperature sensing; local safe-stop (coast/brake choice per axis); bootloader with a staged image slot |
| Heater/temperature | Heater output with current measurement (needed for model-based control and flow estimation); thermistor/RTD/thermocouple inputs (custom curves supported); independent over-temperature cut-off; stop-line input and output; ~2 s host-loss timeout in firmware |
| Toolhead | Part fans, hotend fan, filament sensor, optional accelerometer, optional probe; one CAN FD connection |
| Probe | Timestamped sample stream; module tags each sample with the shared clock |
| Accelerometer | Streams 3-axis data with timestamps for input shaping (calibration only) |
| Companion | Runs a port of the module firmware on a legacy board (MKS Monster 8, Octopus-class), accepts compressed steps |
| AP board | H723, SPI header for the Pi, 2-3 CAN FD transceivers, stop-line driver, power-good/shutdown lines to the Pi, USB for debug/firmware |

**Power and safety defaults**

- Main supply 24 V (design target); each module regulates its own logic power.
- Pi fed by a dedicated 5 V regulator with a power-good line and a shutdown-request line from the bridge.
- Power loss loses the print (decided); the Pi runs a read-only root filesystem to survive it.
- Stop-line state is visible to the bridge and to every module; any fault asserts it.
- No heater is enabled unless its module holds a recent valid host/bridge heartbeat.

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

## Motion data: options compared (Jonathan asked to see all of them against the setpoint stream)

**All numbers are Claude's rough estimates, not measurements.** Assumptions: 8 active axes, 500 mm/s, 80 steps/mm (so 40,000 steps/s per axis, 160,000 steps/s for four busy axes), CAN FD **data phase assumed 5 Mbit/s** and arbitration phase 1 Mbit/s (neither chosen yet), frames of up to 64 bytes.

**Correction:** the earlier chat estimate that step compression needs "several times" the traffic of segments was too high. Recomputed, they are similar in payload. Small frames waste more bus time per byte, which is what makes steps costlier.

| | **A. P4 makes compressed steps** | **B. Bridge chip makes compressed steps** | **C. Modules make the S-curve and steps** | **D. Setpoint stream (EtherCAT-style)** |
|---|---|---|---|---|
| What travels on the bus | Klipper-style step commands | Same | Move descriptors | Timestamped batches of position + velocity per axis (~1 kHz), a few tens of ms ahead |
| Who computes the motion | P4 | Bridge chip | Each module, from descriptors | Bridge (or P4): one evaluation per axis per cycle |
| Compute load on that chip | 160,000 steps/s at ~1–5 µs each = **16–80% of a P4 core** | Same work on an H7-class core at ~0.5–2 µs per step = ~8–32% | Spread across modules | ~8,000 evaluations/s at ~3–5 µs = **a few percent of one core** |
| Bus time (at 5 Mbit/s data) | ~20–40% (about 500–1,000 small messages/s per axis) | Same | Lowest | ~15–20% (payload about 64 kB/s, about 1,000 frames/s). About 30% if the data phase is only 2 Mbit/s |
| Module complexity | Replay only | Replay only | **High**: S-curve math on every chip | Low-medium: interpolate between setpoints |
| Legacy step-only boards (e.g. Octopus 1.1) | Fine | Fine | Harder (bit-exact math on weak chips) | Fine: convert setpoints to steps locally, a simple local job |
| FOC modules | Poor fit (steps instead of setpoints) | Poor fit | OK | **Best fit**: position plus velocity feedforward, as in industrial drives |
| Risk of modules disagreeing | None (one generator) | None | **Highest** (duplicate math) | **Low** (one generator, modules only interpolate) |
| Pause and stop | Host regenerates steps | Bridge regenerates | Local on modules | Bridge replaces queued setpoints with a decelerating set. Modules also need a small local stop for link loss. |
| Consistent with signed-off Phase 3 | Yes | Yes | **No** (reopens ADR 0002) | **Yes** (the host board plans everything, sends compact timed data) |
| Extra chip | No | Yes | No | Yes, for CAN FD in any case (P4 TWAI is CAN 2.0) |

Where **D** differs from Phase 3's wording: the "compact trajectory segments" become timestamped setpoint batches. The planning split is the same.

## Can we actually do this?

**Yes in principle.** The setpoint-stream approach is how industrial multi-axis drive systems work, and its compute and bus loads are small. These are the real risks, in priority order:

1. **Clock sync of ≤ 10 µs needs hardware timestamps.** Sources report sub-microsecond to ~120 ns accuracy on CAN FD with hardware timestamping, against roughly 100–400 µs for software-only. So every module's CAN FD controller and the master need a hardware timestamp, which becomes a chip requirement. ST documents a per-message hardware Rx timestamp on the H7 FDCAN. Verify the same for the module chips (e.g. the G4).
2. **Bus capacity.** About 15–20% at an assumed 5 Mbit/s data phase, but the actual bit rate depends on cable length, topology and node count. Prove it on the bench.
3. **Multiple CAN FD lines on an H7.** The H7 family has several FDCAN modules that share one 10 KB message RAM, which must be partitioned by hand, and a related part has an erratum about reading that RAM with two modules. **Check the exact H7 part's datasheet for how many modules it has**, because the search couldn't confirm it for the H723. Several lines would work with the bridge as the one time master, but confirm all lines use the same timestamp time base.
4. **Interpolation error.** Modules interpolate between 1 kHz setpoints. With position plus velocity this should be tiny, but quantify it against the 500 mm/s S-curve and the step resolution.
5. **Physical layer reliability.** Termination, cabling, connectors and bus-off recovery need careful design; a bus fault must reach the safe states already specified.
6. **Pre-processing (parsing and look-ahead) is unchanged**, so the background-planning option remains useful.

## Recommendation

**Adopt D** (setpoint-stream) with the **bridge chip on the AP module** carrying the CAN FD controllers. Keep **B** (compressed steps) in reserve for step-only boards if local conversion turns out to be hard. D needs far less computing than step generation, so the bridge doesn't need to be large. An H7-class part gives headroom and several CAN FD lines, but a smaller part may suffice. Decide after the benchmark.

### Verify before committing

- CAN FD data and arbitration bit rates achievable on the real cable and topology.
- Hardware timestamp support and timestamp time-base sharing on each candidate chip (bridge and module).
- How many FDCAN modules the chosen H7-class part really has.
- Interpolation error at full speed.
- Whether the P4 can run geometry, look-ahead, UI and plugins alongside the setpoint feed.

## Decision (Jonathan): explore D, with B as the fallback for step/dir modules

- **Direction: option D (timestamped setpoint stream)** from the bridge chip, **with option B (compressed steps) for legacy modules that need STEP/DIR**. Each module declares at discovery what it accepts: **setpoints** (FOC and capable modules) or **steps** (legacy step/dir boards, which then only replay). The bridge produces whichever format the module declared. Status: **provisional**, until the verification list above is done.
- **Bridge chip candidate (Jonathan): ST STM32H723ZET6**, which Jonathan says has **3 CAN FD lines**. Claude's web search could not confirm the instance count for the H723, so verify against the datasheet before relying on it. The bridge is the single time master across all its lines.
- **AP module contents (provisional):** the P4-class host, the bridge chip with the CAN FD lines, network chip, and the standard connector (CAN FD, power, stop line, USB, display).
- Changes made to earlier docs after Jonathan's go-ahead: `docs/03-architecture.md` data-flow wording and `docs/decisions/0002-distributed-motion-planning.md` (see their revision notes).

### Next steps for this decision

1. Benchmark plan: clock sync across two real modules (hardware timestamps), bus load at the real bit rate, interpolation error at full speed, step-rate limits on a legacy board.
2. Define the setpoint batch format and the module capability declaration (a Phase 3 interfaces item, now with hardware input).
3. Confirm FDCAN instance count, timestamp time-base sharing and message-RAM partitioning on the H723.

## Host chip: change of direction (Jonathan: P4 not in stock)

Jonathan reports the ESP32-P4 and most ESP32 parts are not in stock anywhere (not verified by Claude). He asked whether STM32 can be the host and whether the H7 can handle a lot of work.

**Claude's assessment (chip facts are from memory and must be verified against datasheets).**

| Point | Finding |
|---|---|
| Package | The STM32H723ZET6 is, I believe, a 144-pin LQFP: no BGA, suited to a first board. |
| CAN FD | Built in (3 lines per Jonathan, unverified), so the P4's CAN FD gap disappears. |
| Compute | Double-precision FPU and a fast Cortex-M7. Under option D the motion load is a few percent of one core. Pre-processing a 100 MB file is in the same ballpark as the P4, so background planning still matters. |
| **USB drive speed** | Full-speed USB is about 1 MB/s, so a 100 MB read would take about 100 s. High speed needs an external ULPI PHY on the H723 (I believe). **This must be solved**: add the PHY, or choose a part with a built-in high-speed PHY. |
| RAM | About 564 KB internal on the H723. A colour HMI, plugin runtime and job buffers need an external SDRAM or PSRAM chip (a simple 16-bit bus, no DDR). |
| Wi-Fi | None built in. Ethernet is built in (add a PHY). Wi-Fi becomes an optional module on the AP module's connector (Claude's default assumption, not Jonathan's decision). |
| Rust | STM32 Rust support is, I believe, mature (relevant to the parked "Rust wherever possible" idea). Verify for the H723. |
| Supply | STM32 had shortages in 2021–23. Check stock and alternates for the exact part. |

**Proposal (provisional): two STM32s on the AP module.**
- **Host:** an H7-class chip with external SDRAM, USB high speed and Ethernet. It runs geometry, the UI, the API and plugins.
- **Bridge:** a separate chip (the H723 Jonathan proposed, or a smaller part) for the setpoint feed, clock sync, CAN FD and stop behavior. Reason: plugins share the host's environment and can crash it (Phase 3), so keeping the bridge separate means timing and stop behaviour survive a host crash and plugin jitter can't hurt the 10 µs sync.
- **Linux fallback:** stays in ST's family (the STM32MP line), using the same AP module connector.

Open: pick the host part (check high-speed USB, RAM and supply); confirm the bridge part; confirm Ethernet-only plus an optional Wi-Fi module.

## Ideal plan to make the STM32 host work (Claude's recommendation after checking sources)

**New facts from web results (secondary sources; verify against ST datasheets):**
- The H723's USB block has a full-speed PHY on chip. High-speed needs an **external ULPI PHY**, and ST community answers say LQFP packages may not expose the ULPI DIR and NXT pins, so the **H723ZET6 (LQFP144) may not be able to do high-speed USB at all**. An STM32H7S-family part is said (community statement) to have an integrated high-speed PHY.
- The H723ZET6: LQFP144 (20x20), 512 KB flash, 564 KB RAM, 100 Mbit Ethernet, **3 FDCAN confirmed on ST's product page**. FMC (external RAM) and display-interface availability on that package are **not confirmed**.

**Key insight:** The need for high-speed USB and lots of RAM comes only from the Phase 3 choice to read and plan the **whole 100 MB job before the print starts**. A 100 MB print lasts hours, so the average read rate is tens of KB/s, and even full-speed USB (about 1 MB/s) has about 30x headroom.

**Plan:**
1. **Plan the job as it prints** (the background-planning option noted earlier): start when the first moments are planned, with a read-ahead buffer. **This changes the signed-off Phase 3 line "pre-process the whole job before starting" and needs Jonathan's approval.**
2. **The desktop tool does whole-file analysis at upload** (thumbnails, time estimate, validation), so the host only streams.
3. **Bridge: STM32H723ZET6** (3 CAN FD lines confirmed). It needs no USB or large RAM.
4. **Host: a second H7-class STM32** (possibly another H723, for one part and one toolchain), with Ethernet and **full-speed USB host** for the drive. Confirm the package variant has what we need.
5. **HMI as its own module** with a small processor and display controller, rendering the declarative UI from Phase 3. The host then needs no display pins or framebuffer RAM.
6. **Ethernet at launch**; Wi-Fi as an optional module on the AP connector (sidesteps the ESP shortage).
7. **Linux fallback** in ST's family (STM32MP line) through the same AP module connector.

### Verify before committing
- Sustained full-speed USB read and write speeds with real drives; time to upload a 100 MB job over Ethernet to the drive.
- H723 package options: FMC, display, USB; which LQFP or BGA variant, and what is in stock with alternates.
- Time to plan a dense file as it prints (does planning keep ahead of the machine).
- Everything in the earlier verification list (hardware timestamps, CAN FD bit rate, interpolation error).

## Network side: Wi-Fi (Jonathan: native Wi-Fi is more useful than Ethernet)

**Direction (provisional): a pre-certified Wi-Fi coprocessor module on the AP module.** Ethernet becomes optional (the MAC is on the host chip; the PHY is only populated if wanted). Reasons: Wi-Fi is the more useful connection for a printer; a module spares radio certification (the antenna is a separate design item); it also avoids the ESP shortage.

| Candidate | Interface | Notes (from web results; verify) |
|---|---|---|
| **ST67W611M1** (ST) | SPI, up to 18 Mbps | Wi-Fi 6 and Bluetooth LE coprocessor, pre-certified, ST driver software for STM32, 10-year longevity program. **Dual-band not confirmed.** |
| Silicon Labs WFM200S | SDIO or SPI | Pre-certified (FCC, IC, CE, Japan). **2.4 GHz only.** |
| Infineon / Murata modules | Not researched | A follow-up search is needed to compare. |

**Open questions:**
- Dual-band? A farm of 50 printers on 2.4 GHz may congest.
- Where do TLS and the network stack run (module or host)? This sets host load and whether the module's firmware update joins the S7 update path.
- Stock and alternates for each candidate.
- Antenna type and placement on the machine (a metal enclosure hurts range).
- Throughput is expected to be enough: even ~8–10 Mbit/s uploads a 100 MB job in about 90 s, and Wi-Fi is not on the real-time motion path.

### Update: Wi-Fi must be dual-band (2.4 and 5 GHz) — Jonathan

- **ST67W611M1: fails.** ST's product page lists it as a **2.4 GHz** RF transceiver (Wi-Fi 6). The datasheet (DS14784) could not be opened to confirm. **Silicon Labs WFM200S: fails** (2.4 GHz only).
- **Dual-band leads (from web results; verify):**

| Part | Radio | Host interface | Notes |
|---|---|---|---|
| Murata Type 1MW (Infineon CYW43455) | 2.4/5 GHz, Wi-Fi 5, Bluetooth 5.0 | SDIO v3.0 | ETSI and FCC/IC certified; widely used (same family as the Raspberry Pi's Wi-Fi chip). |
| **Murata Type 2GF (Infineon CYW43022)** — current lead | 2.4/5 GHz, Wi-Fi 5, Bluetooth 5.4 | **SDIO and SPI** | Both host interfaces, which gives the STM32 pin flexibility. |

- **Not researched:** Infineon CYW55513 (no results found), other Murata modules.
- **Consequences of a host-driven part:** the STM32 host runs the network stack (and probably TLS) using the vendor's host driver, which costs host RAM and CPU (keep the external RAM option). Updates of the Wi-Fi firmware file join the S7 update path.
- **Open (verify):** exact certification regions; STM32 driver support; **whether the firmware file can be redistributed under MACH5's source-available license** (a question for counsel alongside ADR 0001); stock and alternates; antenna design.

## Decision (Jonathan): the host is a Linux-capable application processor in BGA

Jonathan looked at the Creality K1 mainboard and the Bambu AP board (photos) and decided to use a **BGA application processor with DRAM beside it on our own board**, since both products use a host that is not a pure microcontroller. Claude did not identify the chips from the photos and does not guess part numbers.

**Supersedes** (earlier host options): the ESP32-P4 host, the two-STM32 host proposal (host H7 plus bridge H7), and the "plan as it prints" change to Phase 3. **The Phase 3 line "pre-process the whole job before starting" stays as signed off**, because a Linux-class host handles 100 MB comfortably.

**What stays:** the bridge chip (STM32H723ZET6, 3 CAN FD lines confirmed) for CAN FD timing, clock sync and stop behaviour, kept independent of Linux, which is not real-time; the AP module concept; option D with B for step/dir modules; a dual-band Wi-Fi module (Murata 2GF or 1MW leads); the stop line and e-stop design.

**What this simplifies:** built-in high-speed USB for the drive; plentiful RAM; the SoC can drive the display directly; native-code plugins (closer to "full access"); no 35 s pre-processing risk.

**What it makes harder:** reliability moves to software (read-only system image, storage design for frequent unclean power-offs, watchdog, boot time); long-term kernel and board-support maintenance; a first BGA board (expect a respin or two).

### Selection criteria for the application processor

- Mainline Linux support and open documentation.
- **DRAM inside the package** where possible (avoids DDR routing; only the BGA fanout remains).
- Long-term supply (Jonathan has seen stock problems) and an extended longevity commitment.
- Built-in high-speed USB, direct display output, SDIO for Wi-Fi, Ethernet.
- BGA pitch of 0.8 mm or wider (avoids exotic PCB processes), and a reasonable layer count (assume 6 layers).
- Price, and temperature grade.

Families to evaluate (from Claude's memory, **unverified**): TI Sitara, NXP i.MX, ST STM32MP, Microchip SAMA, and the smaller Allwinner and Rockchip parts with in-package DRAM.

### Next

1. Shortlist candidates against the criteria above (research needed, with stock checked).
2. Reliability design for frequent power loss (read-only image, storage, watchdog).
3. Prototype on an evaluation board or system-on-module from the chosen family while the custom board is designed.

### Update: STM32MP and the "do I really want this route" question (Jonathan is undecided)

Jonathan finds the STM32MP family interesting and is unsure whether the Linux/BGA route is the only way to get what he wants.

**Findings (web results; verify):**
- **Octavo OSD32MP1 system-in-package:** the STM32MP1 processor, a power-management chip, up to 1 GB DDR3, and passives in one **18×18 mm BGA, 302 balls, 1 mm pitch**. DDR layout and power sequencing are done inside the package, so the first BGA board involves **no DDR routing**. Sources are vendor and press material from 2019 onward: check current part numbers and stock. OpenSTLinux and CubeMX compatibility reported.
- **ST MP13:** described by ST as low-power and fitting a simple four-layer PCB. Core counts and figures in a garbled flyer are unconfirmed. The MP25 is a newer family (Cortex-A35 plus M33, DDR4 support).
- **Not found:** the 10-year longevity commitment, built-in high-speed USB and CAN FD on the MP parts, mainline Linux status per part.

**Honest comparison (Claude):**
- Needs Linux: native-code mod-style plugins, a rich touch HMI at KlipperScreen parity without extra work, a mature Wi-Fi/TLS/USB/filesystem stack, Phase 3's whole-job pre-processing as written.
- MCU host does better: reliability (priority 1), near-instant boot, simple power-loss behaviour, cost, less maintenance. Bambu's P1/A1 ships an MCU-class host at scale.
- The Linux route is **not the only way**; it is the way to get all of the above without compromise.

**Way to reduce the risk (Claude's suggestion):** keep the AP module's standard connector (host class swappable) and **prototype the software on an ST evaluation board (an STM32MP13 or MP15 discovery board)** before committing to a custom BGA board. Run the benchmark list on real hardware first.

### Jonathan's idea: use an off-the-shelf compute module/SBC on our board (route B)

Jonathan: "take an off the shelf SBC and smash it into the board through its IO." This is the system-on-module route (route B above) approached from a new direction.

**Claude's assessment**
- **Prefer a compute-module form factor over a retail SBC.** A retail board on a 40-pin header is not built for printer vibration and wastes its side connectors. A compute module uses board-to-board connectors made for embedding.
- **C1 and P1:** C1 reads "no SBC / no external Linux computer" and P1 is "no SBC, appliance feel". Jonathan already confirmed a module that is part of our mainboard is fine. A compute module permanently on our carrier fits; a user-swappable retail SBC would contradict C1 as written. **C1 has not been changed.** If adopted, suggested wording: "No user-managed SBC. A compute module may be a permanent part of the mainboard assembly, managed by MACH5."
- **Benefits:** no BGA or DDR design by us; a simple carrier board (possibly four layers); fast prototype; the AP module connector keeps the host swappable; the H723 bridge stays separate so timing and stops don't depend on Linux.
- **Families to compare (unverified, from memory):**
  - Raspberry Pi Compute Module class: cheapest and biggest community; wireless variants reportedly include pre-certified dual-band Wi-Fi (which could replace the separate Murata module); Broadcom's proprietary documentation and bootloader; stock has swung.
  - Industrial SoMs on STM32MP, NXP i.MX or similar (Phytec, Digi, Variscite, Toradex and others): long supply commitments and open documentation; higher unit cost (cost is the lowest priority).
- **To verify:** stock, prices, longevity commitments, mainline Linux status, Wi-Fi certification scope, vibration rating of the connectors, and how the module talks to the bridge (link type is open).

**Status:** working plan is the compute-module route unless Jonathan objects; C1 wording not yet changed.

### Jonathan: RAM prices are high; considering the Orange Pi Zero 2W (1 GB)

**Board facts (web results):** Allwinner H618 (quad Cortex-A53, up to 1.5 GHz), 1/1.5/2/4 GB LPDDR4, dual-band Wi-Fi 5 plus Bluetooth 5.0 with an external antenna, microSD slot, 16 MB SPI flash, 40-pin Raspberry Pi header plus a 24-pin function connector. **No eMMC found; mainline Linux support not confirmed.**

**Can the host run lean enough?** Yes, probably in 512 MB and comfortably in 1 GB. Claude's estimates (not measurements):

| Piece | Rough RAM |
|---|---|
| Minimal Linux (Buildroot or Yocto, no desktop) | 40–70 MB |
| Host software (planner, look-ahead queue, job streaming) | 20–40 MB |
| API, TLS, Wi-Fi, discovery | 10–30 MB |
| On-machine HMI | 40–100 MB |
| Plugins | a few MB each |
| **Total** | **~150–350 MB** |

CPU is not a concern: four A53 cores at 1.5 GHz exceed the entry-level core sized earlier (pre-processing 100 MB well under 30 s, estimated).

**Proposed design rule:** the host software must fit in **512 MB**, with 1 GB as headroom.

**Risks with this board:**
1. System storage is a microSD card: power loss is common, so the root image must be **read-only**, with writes only to a small separate partition using atomic saves, on a high-endurance card.
2. Vendor kernels are often old; check mainline support for USB host, the Wi-Fi chip, the display and the serial link to the bridge.
3. Retail hobby board: stock and silent revisions are a risk for manufacturers shipping under the commercial license; **conflicts with C1 as written** (C1 unchanged).
4. Mechanical mounting for vibration; consider the HMI as its own module so the SBC's display pins don't matter.
5. Certification: product-level EMC testing at least; the radio's certification scope is unknown.

**Suggestion:** prototype on the Zero 2W now (cheap, fast); treat the production choice separately. Compute-module versions from the same vendors (Orange Pi CM, Radxa CM lines; not researched) may fit better at similar cost.

### Jonathan: prefers more MCUs to achieve the same results (ESP-WROOM-32 dev boards are cheap)

**ESP-WROOM-32 against the requirements (web results plus Claude's knowledge):**
- **Dual-band Wi-Fi: fails** (2.4 GHz only; confirmed).
- **CAN FD (C6): probably fails** (the chip's TWAI controller is CAN 2.0; not confirmed by the search).
- **USB host for the drive: probably fails** (no native USB on the original ESP32; not confirmed by the search).
- **Status:** the datasheet listing marks the WROOM-32 **Not Recommended For New Designs**.
- Dev boards from Amazon can be counterfeit or inconsistent; not a production supply. Suited to prototyping and non-core pieces such as the parked **wireless accelerometer module** (2.4 GHz is enough).

**ESP32-C5 (found while checking):** dual-band Wi-Fi 6 plus BLE, in mass production since about April 2025; its module datasheets list a **CAN FD controller** (verify in the driver docs). Single-core, no confirmed USB host, so not a host. Sourcing was reported as requiring Espressif sales; stock not confirmed. A candidate for the network/Wi-Fi role.

**All-MCU architecture (Claude's proposal):**

| Role | MCU | Notes |
|---|---|---|
| Host | STM32H7-class with external RAM | Geometry, look-ahead, API, plugins |
| Bridge | STM32H723 | CAN FD timing, setpoints, stops |
| Wi-Fi | ESP32-C5 or Murata Type 2GF | Dual-band |
| HMI | Small display module | Renders the declarative UI |

**What the all-MCU design requires (Jonathan's approval pending; both change signed-off decisions):**
1. **Plan the job as it prints**, replacing "pre-process the whole job before starting" (Phase 3). This is what makes full-speed USB, internal RAM and an H7-class host sufficient.
2. **Plugins are scripts in a sandbox**, not native code. (Mod-style access through the toolkit is retained.)

**Tradeoff:** more MCUs means more firmware images to update (S7), more links to design and more integration work. A Linux board has fewer chips but more software to keep reliable. The all-MCU design fits the stated priorities (reliability first) if both changes above are accepted.

**Status:** both the Linux-compute-module route and the all-MCU route remain open until Jonathan decides.

### Jonathan: ESP32-C5HR8-V1.2 has lots of stock on LCSC at about $3

**Part decode and facts (web results; stock and price not verified by Claude):**
- **ESP32-C5HR8:** H = -40 to 105 °C grade; R8 = 8 MB PSRAM in package; **no embedded flash** (external flash chip needed); 6×6 mm QFN48; 29 GPIO; 384 KB SRAM; DigiKey lists it active. A v1.2 chip datasheet was not found (module datasheets are v1.0/v1.1/v0.5): confirm the current revision.
- Single RISC-V core, up to 240 MHz; **dual-band Wi-Fi 6** (2.4 and 5 GHz); **two CAN FD controllers** (ISO 11898-1:2015; whether they correspond to the driver's TWAI naming is not confirmed); SDIO slave; SPI; **USB Serial/JTAG only** (no confirmed USB host).

**Caution:** the bare chip means designing the RF layout and antenna and getting the finished machine through **FCC and CE radio certification**, which likely costs far more than the chip saves. The **WROOM-1 or MINI-1 modules are the pre-certified route**; use a module for anything sold, and treat chip-down as a later optimisation with Espressif's reference layout.

**Roles:**
- **Network/Wi-Fi coprocessor** (dual-band, SPI or SDIO to the STM32 host); the 8 MB PSRAM gives room for TLS and discovery.
- **Cheap CAN FD module MCU** for peripheral modules (toolhead I/O, etc.) if its CAN FD and timestamps check out. **Hardware timestamp support is unverified, so not for motion timing yet.**
- **Not the host** (single core, no confirmed USB host).

### Jonathan: decision — Orange Pi Zero 2W 1GB, flip-mounted on the AP board

**Decision (Jonathan, to move past the host debate):**
- Host = **Orange Pi Zero 2W 1GB**, mounted upside-down on the AP (mainboard) via its **pin headers and mounting screws**.
- **SD card** holds the system image, config and print storage. **External USB drive optional.**
- **HDMI and USB** serve a simple HMI (display, plus keyboard or touch over USB).
- This settles the host route: Linux, native plugins and whole-job pre-processing (Phase 3) stay as signed off. The all-MCU route and its two Phase 3 changes are **dropped**.
- **C1 reworded** in `docs/01-goals.md`: the board is integrated and managed by MACH5, not user-managed. This amends a signed-off constraint on Jonathan's instruction; confirm the wording.

**Resulting layout:**

| Part | Role |
|---|---|
| Orange Pi Zero 2W | Host: planning, services, plugins, HMI, Wi-Fi (onboard dual-band) |
| AP board STM32H723 | Motion bridge, CAN FD time master, stop line |
| Modules | Execute; heaters and FOC on their own boards |

The separate Wi-Fi chip (ESP32-C5 / Murata) is **no longer needed**: the Zero 2W has onboard dual-band Wi-Fi. The C5 remains a candidate for cheap peripheral modules only.

**Items to settle (Claude's flags; facts from memory or web and unverified):**
1. **Host-to-bridge link.** Probably SPI or UART on the 40-pin header; rate, framing and who initiates are open. Jitter and host crashes must not disturb the bridge (the bridge owns the queue, stop and time).
2. **Flip-mount geometry.** Pin 1 and header mirroring: the AP board footprint must be the mirror of the Pi's. Connector clearance (mini HDMI, USB-C, SD slot) must stay reachable. Use the official pin-out and mechanical drawing, not memory.
3. **Power.** Whether the Zero 2W is fed 5 V through the header and the current budget; brownout behaviour (S1); a clean shutdown signal.
4. **SD card as print storage vs S1.** SD cards wear out and corrupt on power loss. Mitigations to design: read-only root filesystem, separate data partition, journaled filesystem, industrial/high-endurance card, and a documented replacement procedure. This replaces the Phase 2 "USB drive storage" decision for the default case; USB stays optional. Jonathan to confirm.
5. **Boot and recovery.** Image build, A/B or recovery partition for failed updates (S7), and what happens when the card is missing or full.
6. **Resource budget.** 1 GB RAM shared by OS, host software and plugins. The 512 MB design rule from earlier stays as the target; measure it on a prototype first.
7. **Supply and lifecycle.** A retail SBC can change revision or go out of stock; plan a second source (another Zero-class board or a CM) with the same footprint where possible, and decide whether a manufacturer licensee builds with it or substitutes a module.
8. **Longevity under heat.** Enclosure temperature near heaters.

**Next:** record these as the Phase 4 open list, then continue with the remaining hardware (bridge detail, module hardware, connectors, power and safety).

### Claude: motion bridge sizing (does it need an H723?)

**Why the H723 was picked earlier:** 3 FDCAN, Ethernet, a large RAM, and the possibility of being the host. With the Pi as host, **Ethernet, big RAM and USB high-speed are no longer reasons**. What is left is CAN FD capacity, ISR headroom and timestamps.

**Bridge workload (estimates, not benchmarked):**

| Task | Load |
|---|---|
| Receive planned segments from the Pi (SPI or UART), ~200 ms queue | Kilobytes of RAM, low rate |
| Evaluate segments into position+velocity setpoints, ~1 kHz × up to ~10 axes | ~10k evaluations/s; a few percent of a 170 MHz M4F core |
| Emit timestamped setpoint batches, one frame per module per ms | ~1–3k CAN FD frames/s per bus |
| Compressed steps for step/dir modules (only if done here, not on the Pi) | The one unknown; keep on the Pi if the bridge is tight |
| Time master, clock sync messages | Light, but must be hardware-timestamped |
| Relay discovery, telemetry, probe streams, firmware images host↔CAN | Moderate, bursty |
| Host watchdog, stop line, pause fast-path | Tiny but safety-critical |

Conclusion: the compute is modest. **A G4-class part (170 MHz, FPU) is probably enough.** The H723 is overkill for compute.

**What could break a smaller part:**
1. **FDCAN message RAM.** It is small on the G4 and shared between instances; the sources I found disagree on the size (about 0.8 KB to 3 KB, versus up to 10 KB addressable on other STM32 FDCAN parts). A 64-byte frame takes 18 words, so only a handful fit in hardware buffers. The ISR must drain the FIFO within one frame time (~100 µs at 5 Mbit/s). Checkable with a datasheet read and a bus stress test.
2. **Bus count.** G473/G474 have 3 FDCAN; G431 has 1; G0B1 has 2. Peak bus load (≤50% steady) decides how many buses are needed, and how many modules per bus.
3. **Timestamps.** The FDCAN peripheral has a timestamp counter; whether it gives the ≤10 µs sync accuracy we need, and how to share a time base across buses, is unverified.
4. **Flash/RAM for the bootloader, firmware image relay, and dual-image safety.**

**Recommendation:**
- **Prototype on an H723 Nucleo** (everything fits, no surprises) with the firmware written for portability.
- **Target production on an STM32G474** (or G473) if the stress test passes: ~half the cost (estimate), the same family as the FOC modules (one toolchain, one bootloader, fewer image types for S7).
- **Do not go below G4** (no M0+ parts: FPU and CAN FD buses matter).
- **Pass/fail test:** sustained 3-bus load with maximum telemetry and probe streams, measure worst-case ISR latency, dropped frames, timestamp jitter. Defined in the benchmark plan below.

### Claude: defaults for the remaining Phase 4 items (Jonathan: go with recommendations)

Revised by the Pi-host decision; all unverified until a prototype exists.

| Item | Default |
|---|---|
| Host↔bridge link | **SPI**, Pi as master, plus a bridge→Pi interrupt line and a heartbeat in both directions. UART/USB only for debug. |
| Bridge failure on host loss | Bridge keeps time and runs the controlled stop itself (50 ms confirmed link loss, ~2 s heater timeout on modules). |
| CAN FD bus | 1 Mbit/s arbitration, ~5 Mbit/s data phase (design target); 120 Ω termination at both ends; twisted pair. Confirm the rate with the bus budget and cable length. |
| Module hardware | Standard module = STM32G4 (G431 for single-motor FOC; G474 for multi-axis/heater). Heater current sense on the module. Stepper driver module for legacy motors. |
| Legacy boards (Octopus, MKS Monster 8) | Companion firmware port first (Katapult-style bootloader plus STLink), accepts compressed steps. |
| Connectors | One locking 4-pin (CAN H/L, 24 V, GND) trunk for modules; a separate dedicated **stop line** pair. Pick a connector family in the prototype stage (not decided here). |
| Stop line | Fail-safe: normally held high; any module or the bridge pulling it low cuts heaters and motors in hardware. Active-low, pulled up, wired-AND. |
| Power | 24 V main; module-local regulation; Pi fed by a dedicated 5 V buck with a power-good line and a shutdown request line to the bridge. Power loss = lost print (decided); Pi filesystem protection by read-only root. |
| USB storage module | **Dropped**: the Pi's SD slot and USB port cover it. |
| Time/clock | Bridge is the single time master; modules disciplined by sync frames with hardware timestamps. |
| Setpoint batch format | Defined in Phase 5 (software). Hardware assumes a ≤64-byte frame, ~1 kHz per module. |
| Module capability declaration | Each module declares: axis count, setpoint vs step/dir, max rate, limits, sensors. Phase 5. |

**Benchmark/prototype plan (to produce the numbers above):**
1. H723 Nucleo as bridge + Orange Pi Zero 2W as host over SPI.
2. Two G4 modules (one FOC axis, one heater) on a CAN FD bus.
3. Measure: sync jitter, worst-case ISR latency, dropped frames at peak load, SPI queue depth, Pi planning load at 3,000 segments/s, Pi RAM with an example plugin.
4. Repeat the bridge test on a G474 to decide the production part.

### Jonathan: H7 is cheap insurance (about $6 more); estimate CAN traffic for 11 motors (4 Y, 2 X, 1 E, 4 Z)

**Decision (Jonathan):** the production bridge is the **STM32H723**, not the G474. Reasons that support it: larger and configurable FDCAN message RAM, 3 FDCAN, ISR headroom, room to generate compressed steps on the bridge, and one fewer risk before the prototype. The G474 stays a possible later cost-down, only if the stress test passes. This supersedes the earlier G474 production recommendation.

**CAN FD bus traffic estimate (Claude's calculation; not measured):**

*Assumptions:* 11-bit IDs, 1 Mbit/s arbitration phase, 5 Mbit/s data phase, bit rate switching on. Fixed overhead ≈ 30 bits at the arbitration rate (30 µs) per frame. Data phase = 5 + 8·bytes + 4 + CRC (17 or 21 bits) + fixed stuff bits. "Worst" adds 20% dynamic bit-stuffing on the data phase and 3 bits on the header. Setpoint = int32 position + int32 velocity = 8 bytes per motor, 1 kHz, plus a 4-byte timestamp and 4 bytes sequence/flags. Status feedback = 12 bytes per motor at 100 Hz.

**Frame times:**

| Payload | Typical | Worst |
|---|---|---|
| 8 B | 49 µs | 55 µs |
| 12 B | 56 µs | 63 µs |
| 48 B | 114 µs | 133 µs |
| 64 B | 140 µs | 164 µs |

**Setpoint traffic, 11 motors at 1 kHz (share of one bus):**

| Scheme | 2 Mbit/s data | 5 Mbit/s data | 8 Mbit/s data |
|---|---|---|---|
| A. One frame per motor (11 frames/ms) | 103–118% (**fails**) | 61–69% (**fails 50% budget**) | 51–57% (**fails**) |
| B. Broadcast all 11 motors in 2 frames (64 B + 48 B) | 55–64% (fails) | **25–30%** | 18–21% |
| C. Broadcast, two buses (6 motors + 5 motors) | 30–36% / 24–28% | **14–16% / 11–13%** | 10–12% / 8–10% |

**Key finding:** per-motor frames are the wrong design. The fixed ~30 µs overhead per frame dominates small payloads. Because every module on a bus hears every frame, the bridge sends setpoints for all axes in a few large **broadcast frames** at the same instant, and each module filters by ID to the frame carrying its axes. This also keeps the setpoints for all axes sample-aligned. The frame count does not change if we use 6-byte setpoints (int16 velocity), so the saving would be small.

**Total on one bus at 5 Mbit/s (11 motors):**

| Item | Share |
|---|---|
| Setpoint broadcast, 1 kHz | 25–30% |
| Motor status feedback, 11 × 100 Hz | 6–7% |
| Sync frame at 100 Hz | 0.5% |
| Heater temps, fans, commands, config, heartbeats (estimate) | ~1.5% |
| **Steady total** | **~34–39%** |
| Probe stream while probing (1 kHz, 8 B) | +5–7% |
| **During probing** | **~41–46%** |
| Input-shaper accelerometer stream (calibration only, not printing) | +~4–5% |

This fits the Phase 3 budget (≤50% steady, ~80% bursts) on one bus, but with **thin margin**: it depends on reaching 5 Mbit/s, on 1 kHz status feedback not being requested (10× the status rate would add ~60%), and on firmware updates never running during a print.

**Recommendation:**
1. **Design the 11-motor machine for two buses** (for example Y and X on one, Z and E on the other). Each bus then runs about 20% steady. A smaller machine (≤6 motors) fits one bus with ~14–16% setpoint load.
2. Keep the setpoint design as **broadcast frames with ID filtering**, not per-motor frames.
3. Treat **5 Mbit/s as a requirement**, not a hope: 2 Mbit/s fails for 11 motors on one bus. Bus length, stub length and termination must be designed for it (a cable-length limit to be set in the prototype stage).
4. Message priority order (Phase 3) holds: stop > sync > setpoints > feedback > telemetry > bulk. Bulk transfers (firmware, config) are disallowed while printing.
5. **Open:** confirm that the module hardware (FOC G4 parts) can receive and decode a 64-byte frame every ms alongside its own control loop; and whether 1 kHz setpoints are even necessary for slow axes (Z could take 500 Hz, which saves ~5% on its bus).


## Open items before sign-off (Claude's list)

These are verification and prototype items, not new decisions:
1. Host↔bridge SPI: rate, framing, latency, and behaviour when the Pi stalls.
2. FDCAN hardware timestamps and cross-bus time-base sharing on the H723 (≤10 µs target).
3. Orange Pi Zero 2W: pin-out, flip-mount mirroring, 5 V feed current, shutdown signalling (from the official documentation, not memory).
4. SD card endurance, partition layout, and the recovery path on failed updates.
5. Pi RAM headroom with plugins (1 GB, 512 MB target).
6. APEX FOC: 64-byte broadcast reception at 1 kHz alongside the control loop.
7. Connector family, cable length and termination at 5 Mbit/s.
8. Supply and second-source plan for the Pi.
9. Interpolation error of position+velocity setpoints at 1 kHz (Phase 5 may fix by sending acceleration).
10. CAN FD at 5 Mbit/s with ~15-20 nodes: maximum trunk length, drop length and termination; one-board-per-motor wiring harness design.
11. Per-board power distribution, fusing and stop-line wiring for ~11 axis boards.
