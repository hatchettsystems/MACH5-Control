# 0002 — Motion planning ownership (host plans, modules execute)

Status: **PROPOSED** (direction chosen by Jonathan; split confirmed in Phase 3)

File name kept from an earlier draft that chose module-side planning.

Traces to: P2 / S2 (print quality at least equal to Klipper), C6 (CAN FD between all modules), S1 (reliability), S9 (third-party boards), Area 1 and Area 6 of the inventory.

## Context

MACH5 uses a third-order S-curve (jerk-limited) motion profile, with motion on separate modules joined by a CAN FD network. Klipper has the host compute every step time and the controller replay it, which needs a lot of bus traffic at high step rates.

## Options

1. **Host plans; modules execute compact trajectory segments** against a shared clock.
2. **Host sends timestamped step events** (Klipper's approach).
3. **Modules plan their own moves**, kept in sync.

## History

Jonathan first chose option 3, then reversed it: "Host should own planning. Redistribute responsibilities as you see best fit." Claude's redistribution is option 1.

## Decision

Option 1. The host owns kinematics, look-ahead, the S-curve, true arcs, input shaping and pressure advance. Modules execute per-axis trajectory segments against the shared clock, run closed-loop control locally, and own the behaviors that cannot wait for the host (queue starvation, link loss, controlled stop).

## Consequences

- **One planner** on the host. There is no risk of modules disagreeing on corner speeds, and no shared-planner problem.
- **Simple modules**: each needs only its own limits, not the machine's kinematics. This helps third-party boards (S9) and reliability (S1).
- Low bus traffic: compact segments, not step lists.
- Execution depends on clock sync (≤ 10 µs).
- Modules must still protect themselves: starvation and confirmed link loss (50 ms) each trigger a controlled stop. Queue depth ~200 ms.
- **Open:** how a pause keeps all axes on the path (module-side stop primitive vs a host-prepared stop trajectory in the queue); stopped-position feedback to the host.
- **Resolved:** a pause keeps all axes on the path because the host sends a **precomputed stop trajectory with every segment**, and modules switch to it on a stop command. Modules stay pure executors. Bus traffic roughly doubles, which the bandwidth budget must cover. Pause then ends with a host-planned park move at reduced speed.
- **Revised later in Phase 3:** the stop trajectory is **not** sent with every segment. The host computes and sends it only when pause is requested, with a ≤ 50 ms budget from the pause command to deceleration start. This removes the standing doubling of bus traffic mentioned above.
- **Revision (Phase 4):** the compact trajectory segments become **timestamped setpoint batches** (position plus velocity) from a bridge chip on the host board, with **compressed steps** for step/dir legacy modules. Modules declare which they accept. Planning ownership is unchanged. See `docs/04-hardware.md`.
