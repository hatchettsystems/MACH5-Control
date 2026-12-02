# 0002 — Distributed motion planning

Status: **PROPOSED** (Jonathan chose the direction; consequences still being worked out in Phase 3)

Traces to: P2 / S2 (print quality at least equal to Klipper at equal or higher acceleration), C6 (CAN FD between all modules), S1 (reliability), Area 1 and Area 6 of the inventory (generic axis description, clock-synced module protocol).

## Context

MACH5 uses a third-order S-curve (jerk-limited) motion profile and runs motion on separate modules joined by a CAN FD network. Klipper's approach has the host compute every step time and the controller replay it, which needs a lot of bus traffic at high step rates and ties timing to host and network latency.

## Options

1. **Host sends compact trajectory segments**; modules generate step timing locally.
2. **Host sends timestamped step events** (Klipper's approach).
3. **Modules plan their own moves**, kept in sync. The host sends higher-level moves.

## Decision

Option 3. Modules plan their own moves and are clock-synchronized. (Chosen by Jonathan.)

## Consequences

- Bus traffic stays low, and motion timing doesn't depend on network latency during a move.
- Each motion module needs the part of the **axis description** (Area 1) that covers its own axes: kinematics, limits and jerk.
- Planning logic exists on the modules as well as on the host. Planner behavior must be identical across modules, so one definition is shared across all of them. Needs confirming in Phase 3.
- **Look-ahead is on the host.** Each move is sent with entry and exit speeds, so modules never disagree on corner speeds. A module that runs out of queued moves decelerates safely to a stop by itself.
- Coordination between axes on different modules still needs explicit rules (open in Phase 3).
- Reliability: a module reaches a safe state on its own if the network or host fails mid-move. **Tiered by cause:** a brief loss rides through on the queue, and a confirmed loss means controlled deceleration to a stop and hold. Thresholds are in the timing budget.
- Clock sync accuracy becomes a measurable requirement (timing budget, Phase 3).
