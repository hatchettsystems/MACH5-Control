# 01 — Goals

Status: **DRAFT — awaiting sign-off by Jonathan**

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

## Priorities

Ranked. When goals conflict, the higher one wins.

1. **Reliability**
2. **Performance**
3. **Ease of setup**
4. **Cost**

## Success criteria

| ID | Priority | Criterion | How measured |
|----|----------|-----------|--------------|
| S1 | Reliability | ≥ 99% of physically sound prints complete with no MACH5-attributable failure (crash, disconnect, bad update, lost state). | Soak testing on a test fleet; failures triaged and attributed. |
| S2 | Performance | On a Hatchett reference machine, print quality (ringing, dimensional accuracy) is equal to or better than Klipper at equal or higher acceleration. | A/B benchmark prints against a Klipper baseline on the same machine. |
| S3 | Ease of setup | Hatchett machines require zero manual configuration. | Unbox-to-first-print with no file edits or terminal. |
| S4 | Cost | No numeric target. Cost is a tiebreaker only. | — |

Open: no measurable criteria were set yet for fleet management (P3), third-party onboarding, or "no SBC" (P1). These are covered as constraints below but may need numeric targets. See Open questions.

## Hard constraints

- **C1. No SBC / no external Linux computer.** The machine runs fully without a Pi-class computer attached.
- **C2. Offline / local network only.** Core printing and management never require a cloud service or internet connection.
- **C3. Open source.** License TBD (see Open questions).
- **C4. Klipper G-code compatibility.** Existing slicer output and common G-code macros keep working without changes.

## Non-goals

- Non-FDM machines (CNC, laser, resin, etc.).
- Slicing or CAM. MACH5 consumes G-code and never generates it.

## Open questions

1. **License** for C3 (e.g. GPLv3, MIT/Apache-2.0, other)?
2. **Klipper config/plugin compatibility** (`printer.cfg`, Klippy extras): not chosen as a non-goal. In scope, out of scope, or deferred? C4 covers G-code only.
3. **Cloud/remote access service:** not chosen as a non-goal. Does Hatchett ever host one, or is remote access always user-provided? C2 only says it can't be required.
4. **Numeric targets** for fleet management (e.g. fleet size supported, time to onboard a printer) and third-party onboarding.
5. **Scope of "G-code compatibility"** in C4: which commands/macros define "common"?
6. Timeline, budget and team-size constraints were offered but not given.
