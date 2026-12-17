
---
trigger: always_on
---
# Circuit Engine Rules (Zustand + BFS Graph Simulation)

## Core Principles

1. **Single Source of Truth:** All electrical nodes, edges, breaker states, switch states, faults, and BOM calculations live strictly in `src/store/useCircuitStore.ts`.
2. **Graph Representation:**

   - **Nodes:** `panel`, `breaker`, `switch` (1-way SPST, 3-way SPDT, or multi-gang container), `bulb`, `outlet`, `junction`.
   - **Edges (Wires):** `fromNodeId`, `toNodeId`, `wireType` (`line`, `neutral`, `ground`, `switch_leg`, `traveler`), `sizeMm2` (`2.0`, `3.5`, `5.5`), `status` (`existing` | `proposed`), `waypoints`, optional `lengthOverrideMeters`.
3. **Simulation Algorithm (BFS):**

   - Trigger `recalculateCircuit()` on every switch toggle, breaker toggle, fault injection, or node/edge edit.
   - Start from the main panelboard at `230V`. Traverse enabled, non-tripped breakers.
   - Respect switch pole states (`SPST`: open/closed; `SPDT`: `COM` routes to `T1` or `T2`).
   - A load (`bulb` / `outlet`) is energized only when it has both a live path from a breaker AND a valid return path to `neutral`.
4. **Fault & Overload Protection:**

   - Support injecting `open` faults (cut/loose splice stops traversal) and `short` faults (trips upstream breaker, marks fault path in red).
   - Compute branch current via `Amps = Total Active Watts / 230`. Trip breaker if `Amps > maxAmps`.
5. **BOM Meter Calculation:**

- Calculate 3D Manhattan/Euclidean waypoint distance in meters (`1 unit = 1m`).
- Apply `lengthOverrideMeters` if set; otherwise add configurable slack allowance (default `+10%`).
- Group totals by `sizeMm2` and `status` (`existing` vs. `proposed`).

6. **Unit Testing:** Write Vitest unit tests strictly for pure logic functions in `src/utils/` (`bfsSolver.ts`, `wireLength.ts`) with zero React or Three.js imports.
