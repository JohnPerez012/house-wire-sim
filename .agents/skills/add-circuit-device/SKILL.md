---
name: add-circuit-device
description: Repeatable steps to add 1-way (SPST), 3-way (SPDT), multi-gang switches, outlets, bulbs, and PEC-compliant THHN wire runs.
---

# Skill: Add a Circuit Device & Wire Run

## Steps
1. **Select PEC Preset:**
   - Lighting (`bulb`, `switch`): `2.0 mm² THHN` / `15A` breaker
   - Convenience Outlet (`outlet`): `3.5 mm² THHN` / `20A` breaker
   - ACU / Heavy Load: `5.5 mm² THHN` / `30A` breaker
2. **Define Node in `src/data/clientHouse.json`:**
   - Set `id`, `type`, `status` (`"existing"` | `"proposed"`), `position: { x, y, z }` (using PEC heights: switch `1.37m`, outlet `0.30m`), and `watts` if load.
   - For **1-Way (SPST):** Define terminals `L`, `SW_OUT`.
   - For **3-Way (SPDT):** Define in pairs with terminals `COM`, `T1`, `T2`.
   - For **Multi-Gang:** Group independent switch poles inside one shared wall-box coordinate.
3. **Connect Edges (Wires):**
   - Add `line`, `neutral`, `ground`, and `switch_leg`/`traveler` edges with anchored waypoints along wall/ceiling.
   - Set `status` (`"existing"` | `"proposed"`) and leave `lengthOverrideMeters` null unless overriding for an obstacle.
4. **Verify in Both Views:**
   - Trigger `recalculateCircuit()` in `useCircuitStore.ts`.
   - Toggle the new switch in both `Scene3D.tsx` and `Schematic2D.tsx` to verify bulbs light up and `Show All` / `Existing Only` / `Proposed Only` filters behave properly.
