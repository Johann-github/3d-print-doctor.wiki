# Supported Slicers

## FDM Slicers

### OrcaSlicer (Primary)

Full coverage: profile creation, parameter tuning, Klipper integration
(PA replaces linear advance, input shaper integration via slicer speed limits).

OrcaSlicer-specific features covered:
- Built-in calibration prints (flow rate, PA, temp tower, max volumetric speed)
- Multi-plate workflow
- Variable layer height
- Fuzzy skin, seam painting
- Support painting

### PrusaSlicer (Primary)

Full coverage. Note: PrusaSlicer and OrcaSlicer share significant UI
ancestry — most parameter names are identical.

### Cura (Primary)

Full coverage. Parameter names differ from PrusaSlicer/OrcaSlicer in some
cases — the skill accounts for these differences (e.g., "Outer Wall Speed"
vs "Perimeter Speed").

### Bambu Studio (Primary)

Full coverage for Bambu-specific workflow including AMS profiles and
Bambu-proprietary settings.

### SuperSlicer

Covered via its PrusaSlicer lineage. SuperSlicer-specific settings
(volumetric speed, external perimeter extrusion) are recognized.

---

## Resin Slicers

### Chitubox (Primary)

Full coverage: exposure settings, support generation, hollow + drain hole
workflow, anti-aliasing, resin profiles.

### Lychee Slicer (Primary)

Full coverage. Lychee-specific features (magic supports, auto-support
tuning) are covered.

### OrcaSlicer Resin Mode

Basic coverage. OrcaSlicer's resin mode is less mature than dedicated
resin slicers — common limitations and workarounds are known.

---

## Parameter Name Mapping

Common parameters named differently across slicers:

| Parameter | OrcaSlicer / PrusaSlicer | Cura |
|-----------|--------------------------|------|
| Outer wall speed | Perimeter speed | Outer Wall Speed |
| Inner wall speed | External perimeter speed | Inner Wall Speed |
| Infill speed | Infill speed | Infill Speed |
| Support interface | Support interface | Support Interface |
| First layer height | First layer height | Initial Layer Height |
| First layer speed | First layer speed | Initial Layer Speed |
| Extrusion multiplier | Extrusion multiplier | Flow |
| Retraction distance | Retraction length | Retraction Distance |

When asking about slicer settings, mention which slicer you use — the
skill will use the correct parameter names for your workflow.
