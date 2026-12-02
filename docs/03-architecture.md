# 03 — Functional Architecture

Status: **IN PROGRESS** (interview by layer, bottom up; Phases 1 and 2 are signed off)

Defined by responsibilities, data flows, timing budgets and interfaces. **No chip, board names or part numbers.** The module network is CAN FD (hard constraint C6), so that bus may be named; its limits are assumptions this phase may use.

Layers, top to bottom:

1. Management interface (desktop tool U2, mobile app U3, on-machine HMI U1)
2. API
3. Host / planner
4. Motion execution
5. Drivers and sensors

Interviewed bottom-up, because motion timing sets the budgets for everything above.

## Layer 4 — Motion execution

### Responsibility split

- **Modules plan their own moves.** A motion module does the S-curve planning for its own axes locally. It does not replay a host-computed step list.
- **Modules are clock-synchronized**, so separate modules driving coordinated axes stay aligned. (Inventory Area 6: module protocol with clock sync.)
- Decision recorded in `docs/decisions/0002-distributed-motion-planning.md`.

- **The host does look-ahead.** It sees the whole queue and all axes, and decides corner speeds. Each move is sent with **entry and exit speeds**, and the module plans the S-curve between them within its limits. Modules on different axes therefore never disagree on corner speeds. (Recommended by Claude, confirmed by Jonathan.)
- **Starvation rule:** if a module's move queue runs dry, it **decelerates safely to a stop on its own** without waiting for the host.
- **Link failure is tiered by cause.** A **brief loss** (a few missed messages) rides through on the queued moves. A **confirmed loss** of the host or network makes the module decelerate to a stop under controlled deceleration (within its jerk and acceleration limits) and hold. The thresholds ("brief" versus "confirmed") are set in the timing budget below.

### Where each motion feature is applied

| Feature | Applied by | Notes |
|---|---|---|
| Arcs (`G2`/`G3`) | **Host**, as true arcs | Arcs stay arcs in the path sent to modules, so modules must accept arc moves, not only straight segments. |
| Input shaping | **Host**, on the path | Output is consistent across modules because it is computed once. |
| S-curve profile (jerk-limited) | **Modules**, for their own axes | Between the entry and exit speeds the host provides. |
| Pressure advance | **Modules**, for the extruder axes | Local to the module driving the extruder. |

Open: how input shaping on the host interacts with entry/exit speeds and the S-curve (e.g. whether shaping changes corner speeds), and the module interface for arc moves.

### Timing budget

| Budget | Value | Why |
|---|---|---|
| Clock agreement between any two motion modules, during a print | **≤ 10 µs** | At 500 mm/s a 10 µs error is about 5 µm of position difference, well below print resolution (S2). Chosen by Jonathan. |
| Confirmed link loss (no host messages) | **50 ms** | Shorter than the ~200 ms queue, so a module starts its safe stop with the queue still full. Risk: a busy host or network glitch beyond 50 ms stops a print, which counts against S1; watch this in soak testing. |
| Pause/cancel: command to deceleration start on every module | **≤ 20 ms** | Pause should respond as fast as an e-stop (Jonathan). Physically the carriage still decelerates within its jerk and acceleration limits. |
| Move queue depth (how far ahead the host keeps each module) | **~200 ms** | Rides through short network hiccups. Pause no longer waits for the queue, since it flushes it. |

### Pause, cancel and emergency stop

- **Pause/cancel:** A broadcast **stop command** flushes every module's queue. All modules decelerate together along the same path at a shared stop time. The host remembers where every axis stopped, so **resume continues exactly from the stopped point**. Klipper's multi-second pause latency is not acceptable.
- **Emergency stop:** Separate from pause. Immediate, with no planned deceleration. What it does to motors and heaters follows the tiered fault response (inventory Area 7 review).

Open for this layer (interview continues): how input shaping on the host interacts with entry/exit speeds; the module interface for arc moves; how the host and modules agree on one definition of the planner.
