---
trigger: always_on
---

# Three.js / R3F & React Flow Visual Rules

## 3D Scene (`Scene3D.tsx`)
1. **Scale Consistency:** Always maintain `1 Three.js unit = 1 meter`.
2. **X-Ray Walls:** Expose a wall opacity slider (`0.0` to `1.0`) so conduits, junction boxes, and wire runs inside walls remain clearly visible.
3. **Wire Rendering:** Render wires using `TubeGeometry` along anchored 3D waypoints.
   - Keep standard Philippine wire colors consistent regardless of `existing`/`proposed` status:
     - Line / Hot: Red or Black
     - Neutral: White
     - Ground: Green
     - Switch Leg / Traveler: Yellow or Blue
   - Animate energized wires with a subtle glowing pulse or scrolling dash; render de-energized wires solid/matte; highlight short-circuit paths in red.
4. **Dynamic Lighting:** Attach a `PointLight` to each `bulb` mesh. Enable it only when `bulb.isEnergized === true`.
5. **No Business Logic in Meshes:** 3D components only read state from `useCircuitStore` and call store actions (`toggleSwitch`, `toggleBreaker`, `toggleFault`).

## 2D Schematic (`Schematic2D.tsx`)
1. **Strict Sync:** Render nodes and edges directly from `useCircuitStore` using `@xyflow/react`.
2. **Bidirectional Interaction:** Clicking a switch or breaker in 2D must update the 3D scene immediately, and vice versa.
3. **View Modes:** Support `3D Only`, `2D Schematic Only`, and `Split Screen (50/50)` without losing camera or simulation state.
