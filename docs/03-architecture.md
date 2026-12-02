# 03 — Functional Architecture

Status: **DRAFT — interview finished; remaining open items filled with Claude's recommended defaults (see the last section); awaiting sign-off by Jonathan**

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

**The host owns all planning. Modules execute.** (Jonathan first chose module-side planning, then reversed it and delegated the redistribution; this is Claude's split, pending confirmation of the open items below. See `docs/decisions/0002-distributed-motion-planning.md`.)

| Responsibility | Owner | Notes |
|---|---|---|
| Kinematics (axis description to per-axis motion) | **Host** | Modules need only their own limits, not the machine's kinematics. |
| Look-ahead and corner speeds | **Host** | Sees the whole queue and all axes. |
| S-curve (jerk-limited) profile | **Host** | Produces compact per-axis trajectory segments. |
| Arcs (`G2`/`G3`) | **Host**, as true arcs | Turned into per-axis trajectories, not line segments. |
| Input shaping | **Host** | Applied once, consistent across axes. |
| Pressure advance | **Host**, as part of the extruder trajectory | |
| Executing a trajectory (step or commutation timing) against the shared clock | **Module** | Includes closed-loop control on modules that support it. |
| Move queue and queue-starvation behavior | **Module** | If the queue runs dry, decelerate safely to a stop on its own. |
| Link-loss detection and response | **Module** | See below. |
| Switching to the stop trajectory on a stop command | **Module** | Not planning: the host supplies the stop trajectory. See pause below. |
| Clock synchronization | **Module and host protocol** | Modules share a time base. |

### Data flow (host to module)

Compact **per-axis trajectory segments** with start timestamps in the shared time base, kept ~200 ms ahead. Not step lists. Segment format and encoding are for the interfaces section later.

### Timing budget

| Budget | Value | Why |
|---|---|---|
| Clock agreement between any two motion modules, during a print | **≤ 10 µs** | At 500 mm/s a 10 µs error is about 5 µm of position difference, well below print resolution (S2). Chosen by Jonathan. |
| Move queue depth (how far ahead the host keeps each module) | **~200 ms** | Rides through short network hiccups. Pause no longer waits for the queue, since it flushes it. |
| Confirmed link loss (no host messages) | **50 ms** | Shorter than the ~200 ms queue, so a module starts its safe stop with the queue still full. Risk: a busy host or network glitch beyond 50 ms stops a print, which counts against S1; watch this in soak testing. |
| Pause/cancel: pause command received by the host to deceleration start on every module | **≤ 50 ms** | Relaxed from 20 ms (Jonathan). The host now computes the stop trajectory on pause and sends it, so this includes compute and bus time. Still imperceptible to a user. Physically the carriage decelerates within its jerk and acceleration limits. |

### Link failure

**Tiered by cause.** A brief loss (a few missed messages) rides through on the queued segments. A confirmed loss (50 ms with no host messages) makes the module decelerate to a stop under controlled deceleration and hold.

### Pause, cancel and emergency stop

- **Pause/cancel:** A broadcast stop command flushes every module's queue, and all modules decelerate together so the path is kept. The host remembers where every axis stopped, so **resume continues exactly from the stopped point**. Klipper's multi-second pause latency is not acceptable.
- **After the stop, a park move.** On pause, the toolhead then moves to a **predetermined pause location at a reduced speed**, as in Klipper. This is an ordinary host-planned move. On resume, the toolhead returns to the stopped point and the print continues (Jonathan).
- **Stopping on the path:** The host **computes the stop trajectory only when pause is requested** and sends it to every module (Jonathan; this replaces the earlier design of sending a stop trajectory with every segment). Each module switches to it, so all axes decelerate together along the path. Budget: ≤ 50 ms from the pause command to deceleration start. Modules stay pure executors. Because plugins share the host's environment, the pause path must have scheduling priority over plugin code.
- **Stopped position:** The host **computes the stop point from the stop trajectory** and the stop time. No position reporting is needed for resume (Jonathan's choice). Trade-off: a missed step or tracking lag in a module isn't seen by the host at that point. This is covered by whatever step-loss detection a module has (Layer 5 interview).
- **Emergency stop:** Separate from pause. Immediate, with no planned deceleration. What it does to motors and heaters follows the tiered fault response (inventory Area 7 review).
  - **Two paths:** a highest-priority **network broadcast**, plus an **independent hardware stop line** shared by all modules so they all see it at the same time. The line is a simple level (high or low means stop).
  - **Not every module supports the line** (a hardware limit, e.g. third-party boards with a companion module). Modules without it rely on the network broadcast and the 50 ms confirmed-link-loss rule.
  - **Outcome:** on an emergency stop, **heaters go off and motors go off at once** (like Klipper's shutdown). Axes may drop or drift under load. This is accepted; only the stop line and the serious-fault tier trigger it.
  - **Any module with line support may assert it**, and a physical e-stop button can too. The line's resting state is "run", and a **broken or unplugged line reads as stop (fail-safe)**.

### Open for this layer

- Bus bandwidth budget (see Bandwidth).
- Segment format and the interface (interfaces section).

## Layer 5 — Drivers and sensors

### Heaters

- **The heater control loop and thermal runaway protection run on the module that owns the heater.** The module runs the control (PID on legacy hardware; model-based on new hardware, per the Area 2 inventory) and the protection locally. The host sends **targets** and reads **temperatures**.
- A host or network failure can't leave a heater running unchecked: on **confirmed link loss** the module turns the heater off by itself (heater-specific timing: see below).
- **Heater link-loss timeout: ~2 s** (not the 50 ms motion rule). Heaters are slow, and a 2 s outage is safe given thermal inertia and the module's own over-temperature cutoff. After 2 s without the host, the module turns the heater off. A short glitch therefore doesn't ruin a print (S1).
- **Sensor fault** (open, shorted or wildly out of range): the module turns that heater **off at once** and raises a **serious fault**, so the whole machine goes to its safe state like thermal runaway. Applies to every heater (Jonathan's choice).
- Open: the control loop rate; how model-based identification (Area 2) is started and where its result is stored.

### Motor drivers

- **Any driver stall or fault during a print is a serious fault**: everything shuts down and the user sees a detailed Error message with restart and shutdown options (Jonathan's choice). Because the host computes stop positions rather than reading them back, driver stall and fault detection on the module is the **step-loss safeguard** (resolves the Layer 4 trade-off).
- Open: whether sensorless homing stalls (expected, during homing) are excluded from this rule; closed-loop modules' tracking-error threshold.

### Probes and accelerometers

- **Timestamped streams over the module network.** Probe and accelerometer modules send readings stamped with the shared clock (≤ 10 µs agreement). The host matches readings to motion by time. No dedicated trigger line (Jonathan's choice; consistent with the parked "talks to host over bus" idea).
- Consequence: a probe touch is found by the host from the stream, so the stop on contact depends on host reaction time plus the stop trajectory (pause/stop path, ≤ 50 ms). The probing speed must be chosen with that in mind.
- Open: how a module itself can trigger an immediate stop on probe contact without waiting for the host (a module-side rule, if needed for probing accuracy); stream rates and bandwidth.

## Layer 3 — Host

### Plugin code

- **Plugin code runs in the same environment as the host**, with full access, as Klipper extras do (Jonathan's choice). It is the user's machine and responsibility, consistent with the Phase 2 extension row and with S1 being measured without plugins.
- **Consequence:** a plugin can crash or stall the host, including the planner. The protections that don't depend on the host are the module-side rules already decided: the 50 ms motion link-loss stop, the ~2 s heater timeout, the stop line, and local thermal runaway and driver fault protection. A host crash therefore ends in a safe state, but the print is lost.
- **Host crash or restart mid-print:** the host restarts to a clean idle state and **the print is lost** (Jonathan's choice). **Power-loss recovery is dropped** (Jonathan: lost power means a lost print; the Phase 2 inventory row is updated from Port to Drop). So the host saves no print state for resumption, and nothing in this phase needs a continuous state-saving requirement.
- Open: how the toolkit exposes capabilities (the "sanity checks" on what a plugin asks for); whether a plugin must declare what it touches; how a crashed or stalled host is detected and restarted.

### Feeding G-code to the planner

- **The host pre-processes the whole job before the print starts** (Jonathan's choice). The file is converted into planned moves up front, so a slow or failing drive can't starve the planner during the print. Cost: a start delay for large files, and space for the result.
- **Run-time changes use a rolling re-plan** (Jonathan's choice). The host keeps a planned window ahead of the machine (a few seconds). Speed and flow overrides (`M220`/`M221`), exclude object, macros that read machine state, and plugins cause a **re-plan from the end of what's already queued**, using the pre-processed path as the source. A change takes effect after the ~200 ms queue. Pause is still instant, through the stop trajectory.
- Open: the size of the rolling window; where the pre-processed result is stored; how big a start delay is acceptable (a target, e.g. for a typical file); progress and estimate display while processing.

## Layer 2 — API

### Access control

- **A single shared secret per machine** (Jonathan's choice). Anyone holding it can do everything: run prints, edit config, update firmware, install plugins. There are **no roles and no view-only access**.
- Consequences: sharing a machine means sharing full control. Fleet use (S5–S7) means the desktop tool stores one secret per machine. Rotating a secret means re-entering it everywhere it is stored.

### First setup and adoption

Not every machine has a screen, so adoption can't depend on confirming at the machine. Supported methods (Jonathan's choices):

- **Key file on the USB drive.** The desktop tool writes a key file to a drive, which is plugged into the machine. Works air-gapped. The key file also acts as an **override on the machine** if the secret is wrong or lost, so **physical access to the machine is enough to take it over or recover it**.
- **First-claim window after power-on.** For a few minutes after first power-on, an unclaimed machine accepts the first client that claims it. Easy, but whoever reaches the machine first on the network wins, so this suits private networks. **The window stays open until the machine is claimed** (Jonathan's choice), so an unclaimed machine on a shared network can be claimed by anyone indefinitely. Setup guidance should say to claim a new machine straight away.
- **On-screen confirmation** where the machine has a screen (U1).

Not selected: a code printed on the machine, and a physical button press.

- Open: transport protection of the secret; how a secret is rotated or reset.

### Discovery

- **Machines announce themselves on the local network** (Jonathan's choice). Each machine broadcasts a small announcement **without secrets**: name, machine type, and whether it is claimed. The desktop tool lists what it hears, which is how adoption (S6, ≤ 1 minute) and the fleet view start with no cloud (C2).
- Limits: works on one local network. Machines on other networks or behind a user-managed tunnel (G2) can't be found by announcement alone; manual address entry was not selected, so reaching them is **open**.
- The announcement answers the earlier open question about what the API serves without a secret: discovery information only.

### Telemetry and observation

- **Coarse state** (online, printing, faulted, progress) is relayed by each printer on its own (C5).
- **Live high-rate telemetry** is sent only to a client that **subscribes**, and **continues until the client cancels** (Jonathan's choice). A client that crashes or loses the network can leave a stream running, which uses bandwidth (C5) until something stops it.
- Open: whether the machine should end a stream when the client's connection drops (even without a keep-alive scheme); stream rates and what counts as "live" data; a cap on simultaneous subscribers per machine.

### Applying configuration

- The machine **validates a config on upload** and rejects a bad one with a detailed explanation (the Error-style detail from Phase 2). A **valid config applies when the machine is idle** (not printing), and it may restart parts of itself if needed (Jonathan's choice).
- Config backups (last N saved, default 5) are kept by the desktop tool (Phase 2, Area 8). Rollback restores a previous version through the same validate-then-apply path.
- Open: what "idle" means for a queued job; how the new config reaches module-side limits (Layer 4); what happens if a config is valid but the machine can't reach its modules.
- **Calibration results live inside the config file** (bed mesh, offsets, heater models, tuning), as Klipper does (Jonathan's choice). Machine-written and hand-written settings share one file.
- **Conflict risk:** the desktop tool downloads the config, the user edits it, and the machine may write new calibration results in the meantime. Saving the stale copy back could overwrite them. **Rule:** the machine **rejects a save if the config changed since it was downloaded**. The tool re-downloads, shows what changed, and the user merges or confirms (Jonathan's choice).

## Layer 1 — Management interfaces

### On-machine HMI (U1)

- **The HMI uses a local interface with direct access to the host**, separate from the network API (Jonathan's choice). It works even if the network service is down, which suits no-network operation (U1) and USB-only machines.
- **Cost:** two interfaces to keep in sync (the HMI's local interface and the network API). Both must offer the same capabilities where it matters, such as print control, files, messages and popups.
- Open: how drift between the two is prevented (e.g. both generated from one definition of operations); how the HMI shows the Phase 2 message classes (Notify, Warn, Error, Popup); the HMI's own timing needs (screen update rates).

### Plugin UI

- Plugins can add custom UI to **all three surfaces**: the desktop tool (U2), the on-machine HMI (U1), and the mobile app (U3, later).
- Consequence: the toolkit needs a **UI description that all three can render**, not code tied to one surface. A plugin's UI can't depend on a browser (the machine serves none) or on one operating system.
- Open: how a plugin's UI reaches the desktop tool and phone (shipped with the machine, installed separately, or both); whether plugin UI on the HMI can block or slow core screens; how UI built for a big screen adapts to the HMI and phone.

### Desktop tool (U2)

#### Firmware updates

- **The tool pushes the update package to each machine; the machine stages it, then switches** (Jonathan's choice). The machine stores the package on its USB drive, checks it, updates the host and modules, and **switches over only if every step passes**. Any failure rolls the machine back on its own (S7). A protected base bootloader layer remains as the last resort (Phase 2, Area 8).
- Budget: 50 printers updated in ≤ 30 minutes (S7). Updates run in parallel across the fleet, so the tool-to-machine transfer and each machine's staging time set the limit.
- Open: what is updated "targeted" versus whole (the parked idea of flashing only the parts that changed); whether an update can start while a print is running (assumed no); update order for modules within one machine.
- **Fleet rollout is staged, and stops on failure** (Jonathan's choice). A small group goes first (group size is open, e.g. 2 machines). After they pass, the rest update in parallel. Any failure stops the rollout and reports. This protects against a package that is bad in a new way, and it must still fit S7's 30 minutes for 50 printers (the staged first group counts against that budget).

#### Fleet view

At launch the fleet view offers (Jonathan's choices):

- **Grid of printer cards:** name, state, progress, temperatures, and a camera thumbnail if available. Selecting a card starts observing that printer in detail (C5 live telemetry).
- **Fleet-wide actions:** select several printers and pause, cancel, preheat, send a job, or update firmware.
- **Alerts and attention list:** printers needing attention (faulted, runout, finished), sorted by urgency.
- **Job distribution:** send a job to the next free printer or a chosen group (the Phase 2 job queue).
- Open: camera thumbnails need a low-rate image even when a printer isn't observed, which C5 and the camera-add-on rule (shown only while observed) don't cover; how the card refresh relates to coarse state relay; the load of 50 cards at once (S5).

#### Job queue

- **Each machine runs its own queue, and the desktop tool schedules** (Jonathan's choice). The tool decides which machine gets which job and may reorder, and the machine starts the next queued job itself. **Closing the tool doesn't stop printing**, and a machine still works through jobs already on its drive when air-gapped.
- Flow: the tool uploads the file to a machine's USB drive (Phase 2), adds it to that machine's queue, and the machine pre-processes and runs it.
- Open: what the machine does between jobs (bed clearing, cooldown, wait for the user); who decides a machine is "free"; behavior if a queued file is missing from the drive.

### Bandwidth (module network)

- The stop trajectory no longer adds standing traffic: it is sent only on pause. Normal print traffic is trajectory segments, heater and sensor data, clock sync and probe streams.
- Rough estimate (unverified): 8 axes at ~100 segments/s each is on the order of 1 Mbit/s including overhead, well within CAN FD capacity. Probe and accelerometer streams are the heaviest bursts.
- **Budget (confirmed by Jonathan):** normal print traffic ≤ **50%** of bus capacity, with short bursts (probe or accelerometer capture) up to ~**80%**.
- **Message priority, highest first:** e-stop; stop and pause; clock sync; heater and fault messages; trajectory segments; probe and accelerometer streams; bulk transfers (e.g. updates).
- Open: the bus bit rates and topology (C6 gives CAN FD; rates are for Phase 4); verify the percentages against real segment sizes; how a burst during a print is limited so it can't starve trajectory segments.

#### Macros

- **The tool edits macros and saves them to the machine, which runs them on the host** (Jonathan's choice). Macros work with the tool closed and when called from G-code mid-print.
- A saved macro is stored on the machine (location open: part of the config file, or alongside it) and uses the same validate-then-apply rule as config: validated on upload, applied when idle.
- Open: whether the visual form and the text form are both stored or one is generated from the other; how a macro running on the host interacts with the rolling re-plan (a macro that waits for a condition); fleet-wide macros run from the tool (like preheat all) are just API calls, not saved macros.

## Recommended defaults for the remaining open items

Jonathan was tired of questions and said to **use Claude's recommendations for the remaining items**. Everything in this section is **a Claude default, not a decision Jonathan made**. Review and overrule any of it at sign-off. Every item here is one of the "Open" lines above.

### Motion and drivers

| Open item | Default | Reason |
|---|---|---|
| Segment format (Layer 4 interfaces) | Fixed-size, versioned **per-axis trajectory segments**, each with a start timestamp, duration and sequence number. Modules detect a gap from the sequence number and treat it as a starvation. | Compact and checkable; supports third-party modules (S9). |
| How a burst can't starve trajectory segments | Priority order above, plus **rate limits on streams and bulk transfers**. Accelerometer capture for input shaping runs **only during calibration, not mid-print**. | Protects S1 and the 50% steady budget. |
| Probe contact stop | **Host handles it from the stream** (as decided). Probing speed is chosen so the stop distance within the ≤ 50 ms budget stays inside the accuracy needed. If Phase 4 tests show this isn't accurate enough, add a module-side contact stop then. | Keeps modules simple; revisit with real measurements. |
| Sensorless homing stalls vs the driver-fault rule | Stalls are **expected and excluded only while a homing move is active**. Any stall outside homing is a serious fault. | Needed for sensorless homing (Phase 2). |
| Closed-loop tracking-error threshold | **Configurable per axis**, with a machine-preset default. Exceeding it is a serious fault, like a driver fault. | Same step-loss safeguard. |
| Heater control loop rate | At least **10 Hz**. | Slow plants; fast enough for model-based control. |
| Model-based heater identification | **Started by the user** from the tool or HMI (guided), and the result is **stored in the config** with other calibration results. | Consistent with "calibration lives in the config". |

### Host

| Open item | Default | Reason |
|---|---|---|
| Plugin capability checks | Each plugin ships a **manifest of what it touches**. The user sees it at install, and the sanity checks compare it with what the plugin actually requests. Full access remains once approved. | Fits "user's responsibility" with a basic sanity check. |
| Detecting a stalled or crashed host | A **watchdog** restarts the host. Modules reach safe states on their own in the meantime (link-loss rules). | Reliability (S1). |
| Rolling re-plan window | About **5 s** of planned motion ahead. | Long enough for smooth planning, short enough that overrides respond soon. |
| Pre-processed job storage and start delay | Stored **on the USB drive next to the job**. Target start delay **≤ 30 s for a typical 100 MB file**, with progress shown on the HMI and tool. | Keeps the machine light; numbers to be verified in Phase 4 testing. |

### API and configuration

| Open item | Default | Reason |
|---|---|---|
| Transport protection of the secret | The connection is **encrypted**. The secret is **never sent in the clear**. | Basic protection even with one shared secret. |
| Rotating or resetting the secret | Rotate **from the tool with the current secret**. Reset by the **USB key file** (already the override). | Matches the adoption design. |
| Reaching machines on other networks or behind a tunnel | **Manual address entry** in the tool, in addition to announcements. | Needed for G2 (user-supplied tunnel). |
| Ending a telemetry stream | A stream **ends when the client's connection drops**, as well as on cancel. Cap of **4 simultaneous subscribers** per machine. | Protects C5 bandwidth when a client crashes. |
| What "idle" means for config apply | **No job running**. A config waiting to apply takes effect between jobs, before the next queued job starts. | Keeps the print safe. |
| Valid config but modules unreachable | **Reject the apply** with a detailed Error and keep the old config. | Never leave a machine half-configured. |
| Where macros are stored; visual vs text | **Alongside the config** as a separate file, with the same validate-then-apply and conflict rules. The **visual form is the source**, text is generated from it and edits convert back (G3 equivalence). | Keeps config readable; one source of truth. |
| A macro that waits for a condition during re-plan | A waiting macro **holds the job at a defined point**. The rolling window doesn't plan beyond it. | Predictable. |

### Interfaces and UI

| Open item | Default | Reason |
|---|---|---|
| Keeping the HMI interface and network API in sync | **One shared definition of operations** generates both. | Prevents drift. |
| HMI display of Notify, Warn, Error, Popup | As specified in the Phase 2 message-classes row, with **core screens always available** even if a plugin UI is slow or broken. | Reliability of the on-machine HMI. |
| How plugin UI reaches the tool and phone | **Shipped in the plugin package on the machine**. The tool and phone fetch it from the machine. | No separate install path. |
| Plugin UI slowing core screens | Plugin UI **runs separately from core screens** and can't block them. | Reliability. |
| Adapting plugin UI to HMI and phone | The **UI description is layout-flexible**, and the HMI and phone each pick a suitable layout. | One description, three surfaces. |

### Desktop tool

| Open item | Default | Reason |
|---|---|---|
| Camera and fleet cards | **Live video only while observed**, plus a **low-rate snapshot (about every 30 s)** for fleet cards from machines with a camera. Snapshots can be switched off. This is a deliberate small exception to C5's "live only while observed". | Keeps the fleet view useful. |
| Card refresh and load of 50 cards | Cards use the **coarse state relay**: changes sent as they happen, plus a **5 s heartbeat**. | Low bandwidth; fits S5. |
| Targeted vs whole firmware updates | **Component-level updates** (host, each module type): only components whose package changed are updated. | Matches the parked targeted-update idea and S7's time budget. |
| Updating during a print | **Not allowed.** | Reliability. |
| Module update order within a machine | Stage everything, then switch **modules first, then the host**. If any step fails, **roll back all of it**. | Keeps versions consistent. |
| Size of the first rollout group | **2 machines or 5% of the fleet**, whichever is larger. | Meets staged rollout inside S7's 30 minutes. |
| Between jobs | The machine **waits for the user to confirm the bed is clear**, unless the user has defined a bed-clearing macro to run. | Safe default. |
| Who decides a machine is "free" | **Idle, queue empty, and bed marked clear.** | Matches the line above. |
| A queued file missing from the drive | **Skip it**, raise a Warn, and continue with the next job. | Keeps the queue moving. |
