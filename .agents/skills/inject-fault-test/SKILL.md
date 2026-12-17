---
name: inject-fault-test
description: Repeatable steps to add, test, or verify open-circuit and short-circuit faults in the BFS solver, 3D scene, and 2D schematic.
---
# Skill: Inject & Verify Electrical Faults

## Steps

1. **Update Fault State (`useCircuitStore.ts`):**
   - Add or toggle a fault entry (`type: "open" | "short"`) attached to a specific `wireId` or `nodeId`.
2. **Verify Solver Behavior (`src/utils/bfsSolver.ts`):**
   - For `"open"`: stop BFS traversal at the faulted edge/node; downstream loads turn off (`isEnergized = false`).
   - For `"short"`: trip the upstream breaker (`isTripped = true`), cut power to the branch, and mark the faulted path with `hasFault = true`.
3. **Verify Visuals:**
   - Confirm red fault highlighting appears in both `Scene3D.tsx` and `Schematic2D.tsx`.
   - Confirm clearing the fault allows resetting the breaker and restoring powe
