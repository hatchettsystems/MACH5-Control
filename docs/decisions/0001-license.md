# 0001 — Software license

Status: **PROPOSED — preliminary draft for legal review. Not legal advice. No license text exists yet.**

Traces to: C3 (source-available, open forks, no manufacturer redistribution), P4 (own the whole stack), audience (hobbyists, print farms, third-party printers).

## Context

Jonathan's intent, as recorded in `docs/01-goals.md` C3:

1. Anyone may use, modify and run MACH5, **including to make money** (print farms, small businesses, hobbyists selling printed parts).
2. **Forks and derivatives must be published openly**, never closed.
3. A **manufacturer may not sell machines that ship with MACH5** without a commercial license from Hatchett.
4. Hatchett offers that commercial license as either a **perpetual license** or a **per-machine fee**.

Scope questions for counsel: which parts does this cover (firmware, host software, desktop tool, mobile apps, API, docs, hardware designs)? The intent above is written for the software; the rest is undecided.

## Why no standard license fits

| Option | Meets 1 | Meets 2 | Meets 3 | Notes |
|--------|---------|---------|---------|-------|
| GPLv3 / AGPLv3 | Yes | Yes | **No** | A manufacturer may ship MACH5 in machines they sell, if they publish their changes. GPL also forbids adding further restrictions, so a manufacturer clause can't be layered on. |
| MIT / Apache-2.0 | Yes | **No** | **No** | Closed forks and commercial redistribution are allowed. |
| PolyForm Noncommercial / CC BY-NC-SA | **No** | Partly | Yes | Bars all commercial use, which would block print farms. |
| Business Source License 1.1 (BSL) | Yes (via Additional Use Grant) | **No** | Yes | The gate structure fits: production use is allowed under a grant, and other use needs a commercial license. But BSL has no share-alike clause, and it converts to an open license on a change date (at most 4 years), after which manufacturers could ship it freely. |
| PolyForm Shield / Fair Source family | Yes | No | Partly | Similar gate idea. Verify each against 1–4. |
| **Custom license** | Yes | Yes | Yes | Needs counsel. Highest legal cost, and not OSI open source, so contributors and companies will review it carefully. |

No existing license satisfies 1–4 together. This is an inference from the standard license texts; counsel should confirm it.

## Proposed direction (for review, not decided)

A **custom source-available license**, modeled structurally on two existing ideas:

- **A BSL-style "grant plus commercial gate":** a broad grant covering all use except the one forbidden thing (shipping MACH5 in machines sold by a manufacturer), with that use available under a separate commercial license. No automatic conversion to an open license (or counsel's chosen alternative, if conversion is required for community acceptance).
- **A copyleft clause:** modified versions that are distributed (or made available) must be published with source under the same license.

Plus a **commercial license** from Hatchett with two options: perpetual, or per-machine.

Public materials should describe this as **source-available**, not "open source".

## Questions for counsel

**Scope of the restriction**
1. How should "manufacturer" and "sells a machine that ships with MACH5" be defined? Edge cases:
   - A hobbyist who builds and sells a handful of machines.
   - A reseller or refurbisher of Hatchett machines.
   - A print farm that builds its own machines for internal use only.
   - A service bureau that sells prints, not machines.
   - A kit seller where the user flashes MACH5 themselves.
2. Is the "making money" grant (item 1) clear enough that print farms are never in doubt?
3. Does the restriction cover pre-installed software only, or also instructions/tools that help buyers install it?

**Copyleft**
4. How does the "forks must be open" clause interact with a manufacturer's own proprietary code running next to MACH5 (separate processes, drivers, board support code)? Where's the boundary?
5. Does network use (a fork run as a service, e.g. a fleet tool) count as distribution?

**Contributions and dual licensing**
6. To sell commercial licenses, Hatchett must own or hold broad rights to every contribution. Is a **CLA** or copyright assignment required? This affects whether outside contributors will participate.
7. How do we vet incoming dependencies? Copyleft or noncommercial-incompatible components (e.g. GPL libraries) can conflict with the commercial license. Hatchett needs a dependency license policy.

**Commercial licensing**
8. Terms for the perpetual and per-machine options: reporting, auditing, enforcement, pricing structure. (Pricing itself is a business decision, not for this ADR.)
9. Does a per-machine license need a technical enforcement or verification mechanism? (Not decided here; if yes, it becomes a requirement for later phases.)
10. What happens to an existing commercial license if Hatchett is sold or ceases to exist?

**Other**
11. Patent grant and defense terms.
12. Trademark policy (MACH5 and Hatchett names) for forks and manufacturers.
13. Whether the desktop tool and the mobile apps (iOS/Android) follow the same license, and compatibility with app-store terms. App stores can conflict with copyleft requirements.
14. Whether hardware designs, documentation and slicer/macro profiles need separate licenses.
15. Jurisdiction and governing law.

## Consequences

- C3 stays as written in the goals doc until counsel's wording replaces it.
- Contributors will see a non-OSI license. Some will decline to contribute, and some companies will refuse to use it. This is a known tradeoff of the stated intent.
- A **CLA** is probably needed to sell commercial licenses. It should exist before accepting outside contributions.
- Dependency choices in later phases are constrained by the license. Phase 2 and Phase 3 should flag any dependency with an incompatible license.
- If per-machine licensing needs enforcement (question 9), that adds a requirement to later phases.

## Next steps

1. Jonathan has this reviewed by counsel.
2. Replace this ADR's status with the reviewed decision and attach the license text.
3. Update `docs/01-goals.md` C3 to point at the final license.
