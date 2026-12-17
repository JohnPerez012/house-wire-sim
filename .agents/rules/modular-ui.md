---
trigger: always_on
---
# Modular UI & Code Hygiene Rules

1. **File-Size Limit:** Keep `.ts` and `.tsx` files under ~200 lines (hard cap: 300 lines). Split large components into sub-components immediately.
2. **UI Organization:** Place controls inside `src/components/ui/` (`Toolbar.tsx`, `InspectorPanel.tsx`, `BomDrawer.tsx`, `FaultPanel.tsx`). Never mix simulation math inside UI components.
3. **Existing vs. Proposed Filter:** Respect the global visibility filter (`Show All` | `Existing Only` | `Proposed Only`) in both 3D meshes and 2D nodes/edges without altering standard Philippine wire colors.
4. **Error Boundary:** Always keep `Scene3D.tsx` wrapped in a React Error Boundary so WebGL hiccups never crash the 2D schematic or BOM panel.
