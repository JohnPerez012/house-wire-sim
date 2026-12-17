---
name: add-room-zone
description: Repeatable steps to add, resize, or reconfigure a room zone and its walls while keeping anchored wires synced.
---

# Skill: Add or Resize a Room Zone

## Steps
1. **Update Data Schema (`src/data/clientHouse.json`):**
   - Add or modify the zone object with `id`, `name`, `width` (m), `depth` (m), `height` (m, default `2.8`), and `origin: { x, y, z }`.
   - Confirm scale matches `1 unit = 1 meter`.
2. **Anchor Mounted Devices:**
   - Ensure switches (`y = 1.37`), outlets (`y = 0.30`), and ceiling bulbs (`y = height`) reference the zone boundaries parametrically so resizing the zone shifts the devices automatically.
3. **Recalculate Wire Waypoints:**
   - Re-route any wire whose `fromNodeId` or `toNodeId` belongs to the modified zone so paths remain snapped along walls/ceiling.
   - Preserve any explicit `lengthOverrideMeters` already set by the user.
4. **Verify:**
   - Confirm `Scene3D.tsx` renders the updated wall dimensions cleanly in X-ray mode.
   - Confirm the BOM wire meter estimator updates live for all affected wire sizes.
