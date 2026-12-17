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

## 6. Modularization & File-Size Rules (Strict)

- **Target File Size:** Keep every `.ts` / `.tsx` file short and focused—aim for under **150–200 lines**, with a hard limit of **300 lines**. If a file grows past that, split it into smaller modules immediately.
- **One Responsibility Per File:**
  - `src/types/` — Shared TypeScript interfaces (`circuit.ts`, `house.ts`, `bom.ts`).
  - `src/constants/` — PEC presets, wire colors, mounting heights (`pecStandards.ts`).
  - `src/utils/` — Pure logic functions (`bfsSolver.ts`, `wireLength.ts`, `exportCsv.ts`).
  - `src/store/` — Thin Zustand store (`useCircuitStore.ts`) calling `utils/`.
  - `src/components/scene3d/` — Split 3D objects (`Scene3D.tsx`, `HouseWalls.tsx`, `WireTube.tsx`, `DeviceMesh.tsx`, `BulbLight.tsx`).
  - `src/components/schematic2d/` — Split 2D nodes (`Schematic2D.tsx`, `CustomNodes.tsx`, `WireEdge.tsx`).
  - `src/components/ui/` — Split panels (`Toolbar.tsx`, `InspectorPanel.tsx`, `BomDrawer.tsx`, `FaultPanel.tsx`).

## 7. Quality, Safety & Reliability Rules

- **Strict TypeScript:** Enable `strict: true`. Avoid `any` types across `src/` (especially in Three.js refs, Zustand actions, and React Flow custom nodes/edges).
- **Performance & WebGL Hygiene:** Never call React `setState` inside `useFrame()`. Use refs or lightweight shader/material updates for live wire pulse animations, and dispose custom Three.js geometries/materials on unmount.
- **Error Resilience:**
  - Wrap `Scene3D.tsx` in a React Error Boundary so WebGL errors never crash `Schematic2D.tsx` or `BomDrawer.tsx`.
  - Validate `clientHouse.json` on load (check for missing `fromNodeId`/`toNodeId`, duplicate IDs, or invalid `sizeMm2`). Show a readable warning banner instead of a blank screen.
- **Local Storage Versioning:** Namespace auto-save keys (e.g., `house-wire-sim:v1`) and always provide a one-click **Reset to Default JSON** button in the toolbar.
- **Logic Testing (Pure Utils):** Keep `src/utils/bfsSolver.ts` and `src/utils/wireLength.ts` as pure functions with zero React/Three.js imports so they can be verified with unit tests (`Vitest`).
- **Git-Friendly Defaults:** Include a clean `.gitignore` (`node_modules`, `dist`, `.env`, `*.local`) and a brief `README.md` with local run commands (`npm run dev`, `npm run build`, `npm test`).
