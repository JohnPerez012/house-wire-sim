
---
name: update-bom-export
description: Repeatable steps to update wire length math, slack buffer %, and CSV / Copy List BOM exports.
---
# Skill: Update BOM & Quote Export

## Steps

1. **Edit Pure Utility (`src/utils/wireLength.ts`):**
   - Compute 3D Manhattan/Euclidean waypoint distance (`1 unit = 1 meter`).
   - Use `lengthOverrideMeters` when defined; otherwise apply the configurable slack buffer (default `+10%`).
2. **Group Totals:**
   - Separate totals by `sizeMm2` (`2.0`, `3.5`, `5.5`) and `status` (`existing` vs. `proposed`).
3. **Update Export (`src/utils/exportCsv.ts`):**
   - Ensure both `Copy List` and `Export CSV` output clean rows: `Size (mm²), Status, Total Meters (with slack)`.
4. **Verify:**
   - Run unit tests in `src/utils/` and confirm the drawer totals match the exported CSV values.
