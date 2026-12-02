# 01 — Goals

Status: **SIGNED OFF by Jonathan — Phase 1 complete.** Open item carried forward: license text (ADR 0001, awaiting counsel).

## Purpose

MACH5 is a full-stack control system for FDM 3D printers, replacing Klipper for the Hatchett printer line. It exists because we want:

- **P1. No SBC, appliance feel.** One integrated system with no separate Linux computer to maintain, and fewer failure modes and config files.
- **P2. Better print quality and motion** than Klipper delivers on Hatchett machines.
- **P3. Fleet management.** Operate and monitor many printers as one fleet.
- **P4. Own the whole stack.** Firmware, host, API and UI are under our control, with no dependence on an upstream project.

## Audience

**Printers:** Hatchett machines and third-party printers, from day one. Hardware abstraction is therefore a core requirement, not a later add-on. Hatchett machines are the reference platform.

**People (primary):**
- Hobbyists / makers
- Print farms / small businesses

Not primary audiences: industrial/professional users (traceability, audit), and printer builders/integrators as a distinct persona. Third-party printers are still in scope as machines (see above); this line is about who we optimize workflows for.

## User interfaces

MACH5 has two user-facing surfaces now (U1, U2) and a third later (U3):

- **U1. On-machine HMI.** Everything needed to operate the machine lives on the machine's own display: at minimum everything KlipperScreen can do (print selection, temperature control, etc.). It works with no network and no desktop tool.
- **U2. Desktop management tool.** Run on a desktop machine, with proper authenticated access. The machine serves its configuration as a file for this tool to edit, and the tool is the fleet management interface (P3). It receives live telemetry over the network.
- **U3. Mobile app (Android and iOS), later.** A future companion app for the same remote role as U2. Not part of the first release; nothing should prevent it.

The machine serves **no browser page**: the desktop tool and, later, the mobile app are the only remote interfaces. The machine does not host a web UI. Serving is kept to the minimum, to save the main controller's resources.

## Priorities

Ranked. When goals conflict, the higher one wins.

1. **Reliability**
2. **Performance**
3. **Ease of setup**
4. **Cost**

## Success criteria

| ID | Priority | Criterion | How measured |
|----|----------|-----------|--------------|
| S1 | Reliability | ≥ 99% of physically sound prints complete with no MACH5-attributable failure (crash, disconnect, bad update, lost state). | Soak testing on a test fleet; failures triaged and attributed. Measured with **no third-party plugins** installed. |
| S2 | Performance | On a Hatchett reference machine, print quality (ringing, dimensional accuracy) is equal to or better than Klipper at equal or higher acceleration. | A/B benchmark prints against a Klipper baseline on the same machine. |
| S3 | Ease of setup | Hatchett machines require zero manual configuration. | Unbox-to-first-print with no file edits or terminal. |
| S4 | Cost | No numeric target. Cost is a tiebreaker only. | — |
| S5 | Fleet (P3) | One management instance supports at least 50 printers without degradation. | Load test with 50 real or simulated printers. |
| S6 | Fleet (P3) | A new printer is discovered and adopted into the fleet in ≤ 1 minute. | Timed from power-on to adopted. |
| S7 | Fleet (P3) | Fleet-wide firmware update of 50 printers completes in ≤ 30 minutes, with automatic rollback of any printer that fails. | Timed update run, with injected failures. |
| S8 | Fleet (P3) | Printer state shown in the desktop tool is ≤ 1 second stale for printers being observed. | Measured end to end under the S5 load. |
| S9 | Ease of setup | A competent builder gets a non-Hatchett printer printing in ≤ 1 hour using a guided config tool. | Timed trial with builders who have not seen MACH5 before. |
| S10 | Ease of setup | The on-machine HMI covers every function KlipperScreen offers. | Feature checklist built from KlipperScreen in Phase 2; 100% of items Ported or consciously Dropped. |

Open: "No SBC" (P1) is covered as constraint C1. See Open questions.

## Hard constraints

- **C1. No SBC / no external Linux computer.** The machine runs fully without a Pi-class computer attached.
  - **Revision (Phase 4, Jonathan's decision):** the host is an **Orange Pi Zero 2W 1GB mounted directly on the mainboard** (flip-mounted on its pin headers and screws). It is part of the machine's assembly and managed by MACH5: the user never installs, updates or configures a separate Linux system. C1 now forbids a user-managed or externally attached computer, not an integrated compute module. P1's "appliance feel" is tested by that standard.
- **C2. Offline / local network only.** Core printing and management never require a cloud service or internet connection.
- **C3. Source-available, open forks, no manufacturer redistribution.** Intent (license text to be settled in an ADR with legal review):
  - Anyone may use, modify and run it, including to make money (print farms, small businesses, hobbyists selling prints).
  - Forks and derivatives must be published openly, not closed.
  - A manufacturer may not sell machines that ship with MACH5 without a commercial license from Hatchett. Hatchett offers it as either a perpetual license or a per-machine fee. Pricing and terms are for an ADR.
  - Note: because of the manufacturer restriction this is *not* OSI "open source"; call it source-available in public materials. Third-party **printers** are supported (users and hobbyist builders), but commercial machine vendors need a commercial license from Hatchett (perpetual or per-machine).
- **C5. Light network footprint.** The machine serves only its configuration file and state/telemetry. Printers relay their state to the management tool on their own; the tool can also query a printer whose state it doesn't know. *Live* (high-rate) telemetry is sent only while a printer is actively being observed, to save network bandwidth and machine resources.
- **C4. Standard G-code compatibility.** Standard motion/temperature G-code as emitted by common slicers (G0/G1/G2/G3, G28, G90/G91, M104/M109/M140/M190, M106/M107 and similar) works unchanged. Built-in Klipper-specific commands (e.g. `SET_VELOCITY_LIMIT`) are not covered. User-defined macros such as `PRINT_START` are not part of Klipper itself; MACH5 supports them through its own macro facility (G3).
- **C6. CAN FD between all modules.** Fixed by Jonathan during Phase 2 (previously a parked hypothesis). Phase 3 may assume its limits (bandwidth, frame size, latency); Phase 3 requirements still stay functional.

## Non-goals

- Non-FDM machines (CNC, laser, resin, etc.).
- A browser-accessible UI served by the machine.
- Slicing or CAM. MACH5 consumes G-code and never generates it.
- A Hatchett-hosted cloud or remote-access service. Remote access is always user-supplied and user-managed.
- Runtime compatibility with Klipper `printer.cfg` files or Klippy extras (Python plugins). MACH5 has its own configuration model. A **one-time import tool** converting `printer.cfg` to MACH5 config is a goal (G1); runtime compatibility is not.

## Secondary goals

- **G1.** One-time Klipper `printer.cfg` import tool, to ease migration.
- **G3.** User-defined macros: users can define their own named macros (e.g. `PRINT_START`, `PRINT_END`) and call them from G-code, as they can in Klipper. Authoring happens in the desktop tool (U2) and is **visual and node-based first**, so non-programmers can build them (serves hobbyist audience and ease of setup). A text form is optional for power users and must stay equivalent to the visual form. The text form uses **MACH5's own syntax**, not Klipper's Jinja templating. The syntax must be **highly readable, simple to learn, and powerful enough** for what macros need to do. The Klipper import tool (G1) translates Klipper macros into it.
- **G2.** Let the user point MACH5 at a tunnel or gateway they supply and manage (configuration support only; Hatchett provides and operates no such service).

## Open questions

1. **License text** for C3: intent is recorded above. A preliminary draft for legal review is in `docs/decisions/0001-license.md`. Awaiting counsel.
2. ~~Klipper config/plugin compatibility~~ Resolved: import tool only (G1); no runtime compatibility.
3. ~~Cloud/remote access service~~ Resolved: non-goal for Hatchett to host; user-supplied tunnel/gateway pointer is a goal (G2).
4. ~~Numeric targets~~ Resolved: fleet (S5–S8) and third-party onboarding (S9).
5. ~~Scope of G-code compatibility~~ Resolved: standard G-code only (C4).
6. ~~Timeline, budget, team size~~ Resolved: none to record.
7. ~~Macro text form~~ Resolved: own syntax; highly readable, simple to learn, powerful enough (G3). What "powerful enough" requires is a Phase 2 question, answered from Klipper's real macro usage.
8. ~~Telemetry vs fleet overview~~ Resolved: printers relay their state; the tool can query when it doesn't know (C5).
9. ~~Macro editor location~~ Resolved: desktop tool (U2).
10. ~~Web page vs desktop tool~~ Resolved: no browser page; desktop tool now, mobile app (iOS/Android) later (U3).
