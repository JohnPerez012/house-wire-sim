# House Wire Simulator (PH / PEC Edition) — Project Blueprint

## 1. Tech Stack & Constraints
- **Platform:** Local-only, zero-cost web application (runs in browser via Vite dev server).
- **Stack:** TypeScript, React 19, Vite, Tailwind CSS, Zustand (state + BFS circuit engine), Three.js (`@react-three/fiber`, `@react-three/drei`) for 3D, `@xyflow/react` for 2D schematics, `lucide-react` for icons.
- **Storage:** Local `src/data/clientHouse.json` (single source of truth) + browser `localStorage` auto-save. No external database required.

## 2. Electrical Standard (Philippines — PEC)
- **System:** 230V, 60Hz, Single-Phase (Line, Neutral, Ground), 600V THHN/THWN-2 copper conductors in PVC conduit.
- **Standard Circuit Presets:**
  - Lighting: `2.0 mm²` THHN / `15A` breaker
  - Convenience Outlets (CO): `3.5 mm²` THHN / `20A` breaker
  - ACU / Heavy Load: `5.5 mm²` THHN / `30A` breaker
- **Mounting Heights:** Switches `1.37 m`, Convenience Outlets `0.30 m` (floor) / `+0.15 m` above counters, Ceiling height `2.80 m`.

## 3. House Layout & Coordinate Rules (V1 Starter)
- **Scale:** `1 Three.js unit = 1 meter`.
- **Starter Template:** 1-story rectangular block (`9.0 m` W × `6.0 m` D × `2.8 m` H), divided into 3 equal zones (`3.0 m × 6.0 m` each).
- **Parametric Anchoring:** Store wire routes as anchored waypoints along walls/ceiling so resizing a zone stretches wires and recalculates meter lengths automatically. Support an optional `lengthOverrideMeters` field per wire for real-world obstacles.

## 4. Core Features Required (V1)
- **View Modes:** Toolbar toggle for `3D Only` | `2D Schematic Only` | `Split Screen`.
- **Existing vs. Proposed (Option B):** Tag every node/edge with `status: "existing" | "proposed"`. Keep standard PH wire colors consistent; filter visibility via `Show All` | `Existing Only` | `Proposed Only`.
- **Dynamic Switches:** Data-driven pole/terminal model supporting 1-way (SPST), 3-way (SPDT), and multi-gang switches inside one wall box.
- **Simulation & Fault Mode:** BFS graph traversal from panelboard; animated current flow on energized wires; real `PointLight` illumination on active bulbs; inject Open Wire / Short Circuit faults to trace breaks and trip upstream breakers.
- **BOM & Quote Export:** Live total meters per wire size separated by Existing vs. Proposed (+ configurable slack % buffer), with one-click `Copy List` and `Export CSV`.

## 5. Architecture Rule
- Never store electrical logic inside 3D meshes. Keep all `isEnergized`, `isTripped`, `watts`, and `wireType` states inside `src/store/useCircuitStore.ts`. Both `Scene3D.tsx` and `Schematic2D.tsx` only read from the store and dispatch actions.
