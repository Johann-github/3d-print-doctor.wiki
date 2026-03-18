# Resin Printing Guide

How to use 3D Print Doctor for MSLA/DLP resin printing — exposure
calibration, failure diagnosis, FEP maintenance, and resin selection.

---

## Safety First

Every resin conversation starts with this. Uncured photopolymer resin is
a skin sensitizer — repeated exposure without protection causes
sensitization that makes future exposure problematic.

**Minimum requirements:**
- Nitrile gloves (not latex — resin permeates latex)
- Ventilation or respirator rated for organic vapors (OV cartridge)
- No sunlight or UV light sources near uncured resin
- Cure all liquid waste before disposal — do not pour into drain

The skill mentions this once at the start of each resin conversation.

---

## Exposure Calibration

### Why calibration is required

Resin exposure is not transferable between printers. The same resin on
two "identical" printers can need different exposure times due to:
- LCD panel brightness variance (batch to batch)
- FEP transmission differences
- Ambient temperature
- Resin age and mixing state

Any starting point from the internet — including values from this skill —
is a starting point only. Calibration is always required.

### Recommended calibration prints

**Ameralabs Town** — Industry standard for resin calibration. Prints in
~15 minutes. Tests dimensional accuracy, minimum feature size, thin walls,
elephant foot. Download from [ameralabs.com](https://ameralabs.com/blog/town-calibration-part/).

**Resin Exposure Matrix (REM)** — Prints a matrix of test tiles at
different exposure values in a single plate. Fastest way to find a
working exposure range. Available in most slicer libraries.

### Starting exposure ranges

These ranges are for 405nm mono LCD printers. Adjust for your printer type.

| Resin type | Normal exp. (s) | Bottom exp. (s) | Bottom layers |
|-----------|-----------------|-----------------|---------------|
| Standard | 1.5 – 3.0 | 25 – 45 | 4 – 6 |
| ABS-like | 2.0 – 3.5 | 35 – 60 | 4 – 6 |
| Tough/Engineering | 2.5 – 5.0 | 40 – 70 | 5 – 8 |
| Flexible | 1.0 – 2.5 | 20 – 40 | 4 – 6 |
| Water-washable | 1.5 – 3.0 | 30 – 50 | 4 – 6 |

RGB LCD (older printers) needs 3–5× these values.

---

## Adhesion Failures

### Print not sticking to build plate

Diagnose in order:

1. **Bottom exposure too low** — Most common. Increase in 5–10s steps.
2. **Z offset too high** — Build plate too far from FEP at layer 0.
   Lower the Z offset (decrease the value, closer to FEP).
3. **Ambient temperature too low** — Below 18°C, resin becomes viscous
   and cures poorly. Warm the room or use a heater enclosure.
4. **Plate surface worn** — If nothing else works, sand with 400-grit
   sandpaper in an X pattern to restore adhesion texture.
5. **Resin not mixed** — Pigment settles. Stir for 2–3 minutes before
   every session.

### Print stuck to FEP instead of plate

1. **Bottom exposure too high** — Reduce bottom exposure.
2. **Z offset too low** — Plate pressing too hard into FEP at start.
3. **FEP suction** — If lift speed is too slow, suction pulls the print
   off the plate. Increase initial lift speed.
4. **FEP damaged** — Cloudy or scratched FEP causes inconsistent curing.
   Replace.

---

## FEP Maintenance

### When to replace

Replace FEP when:
- Cloudy, milky, or visibly scratched (scatters UV, reduces detail)
- Punctured (obvious)
- Deep pits from failed prints
- Has been used >500–800 print hours (rough guideline, varies by resin)

**Tension test:** Tap the FEP with a coin. A properly tensioned FEP makes
a clear, relatively high-pitched note. Rattling or very dull sound = too
loose.

### Replacement procedure

1. Remove vat from printer
2. Drain resin through a mesh strainer back into the bottle
3. Clean vat with IPA and paper towels — remove all residue
4. Remove old FEP: unscrew the frame (typically M3 screws around perimeter)
5. Cut new FEP slightly larger than the frame cutout
6. Reassemble: frame → FEP → backing plate. Tighten screws evenly in a
   cross pattern (like wheel lug nuts) — uneven tension causes uneven FEP
7. Tension test: tap with coin, should be clear and consistent across surface
8. Re-level build plate after FEP replacement

### nFEP vs standard FEP

| | Standard FEP | nFEP (nano-FEP) |
|-|-------------|-----------------|
| Release force | Higher | Lower (better) |
| Lifespan | Longer | Shorter |
| Cost | Lower | Higher |
| Best for | Budget, high-volume | Large surface area prints, flexible resin |

---

## Resin Selection

Ask the skill for guidance based on what you're printing:

```
I need to print functional snap-fit parts in resin, what type should I use?
```

```
What's the difference between standard and ABS-like resin for miniatures?
```

For detailed property tables, see [Material Guide](Material-Guide#resin).

---

## Post-Processing

### Washing

- **IPA (isopropyl alcohol)**: Works for most resins. Use two-stage wash
  (dirty wash, then clean wash) to extend solution life.
- **Water**: Only for water-washable resins. Short wash time (2–3 min) —
  prolonged water exposure degrades mechanical properties.
- **Dedicated wash solutions** (Anycubic Wash & Cure, etc.): Often
  isopropyl alternatives that are less harsh.

Do not pour wash solution down the drain. Cure the contaminated liquid
under UV before disposal.

### UV curing

Curing time and temperature affect final mechanical properties significantly.

| Resin type | UV cure time | Temperature | Notes |
|-----------|-------------|-------------|-------|
| Standard | 2 min / side | Room temp | Over-curing = brittle |
| ABS-like | 3–5 min | Room temp | Slightly longer for full properties |
| Tough | 5–10 min | 40–60°C | Elevated temp critical for rated properties |
| Flexible | 1–2 min | Room temp | Over-curing = loses flexibility |
| High-temp | Per spec | Per spec | Follow manufacturer protocol exactly |

Under-cured prints are tacky and weak. Over-cured prints are brittle.
The sweet spot is small — test with the manufacturer's recommended protocol first.
