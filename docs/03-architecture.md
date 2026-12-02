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

Open for this layer (interview continues): what the host sends and how far ahead; who does look-ahead and corner blending across moves; how coordinated axes on different modules are kept consistent; timing budgets; fault behavior.
