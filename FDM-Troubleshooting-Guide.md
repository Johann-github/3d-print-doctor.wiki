# FDM Troubleshooting Guide

This page explains how to get the most useful diagnostic results from
3D Print Doctor for FDM print failures.

---

## Getting Good Answers

The more context you provide upfront, the more specific the diagnosis.
Useful context for almost any FDM problem:

- **Material**: PLA, PETG, ABS, PA6-CF, etc.
- **Printer type**: Cartesian, CoreXY, delta
- **Extruder type**: Direct drive or Bowden, extruder model if Klipper
- **Firmware**: Klipper, Marlin, Bambu
- **Slicer and key settings**: Retraction distance, print speed, temperatures
- **When it happens**: All the time, only at high speed, only on certain geometry

You don't need all of this — the skill will ask for what it needs.

---

## Symptom Categories

### Extrusion Problems

**Stringing / oozing**
Ask about: material, retraction distance and speed, travel speed, print
temperature, extruder type (Bowden vs direct drive), combing mode.

Common causes ranked by frequency:
1. Retraction too low for the extruder type
2. Print temperature too high
3. Travel speed too slow (ooze during travel)
4. Wet filament (stringing + popping sounds = dry it first)
5. Pressure advance not tuned (blobs at line start, strings at line end)

**Under-extrusion**
Ask about: how the failure progresses (immediate vs gets worse over time),
grinding sounds, filament dust at extruder, speed at which it occurs.

Gets-worse-over-time = heat creep. Immediate = clog, grip, or calibration.

**Over-extrusion / blobs**
Usually flow rate or pressure advance. Rarely a hardware issue.

---

### Thermal Problems

**Warping**
Most common cause by material:
- PLA: bed temp too low, no brim, or adhesion surface wrong
- PETG: bed temp slightly low, no release agent on PEI
- ABS/ASA: no enclosure, draft, or insufficient bed adhesive
- Nylon: always needs brim + enclosure + compatible adhesion surface

**Heat creep**
Symptom: extrusion becomes progressively worse during a print, often
combined with a jam after stopping. Cause: heat migrating up from the
heater block through the heater break.

Common with: stock Creality and similar hotends at temperatures above
220°C, clogged hotend cooling fan, too-slow print speed (filament sits
in melt zone too long).

Fix: verify hotend fan is running, switch to all-metal heatbreak or
upgrade hotend for high-temp materials.

---

### Mechanical Problems

**Layer shifting**
Eliminate in order: belt tension → stepper current → print speed → pulley
set screws → thermal shutdown of drivers.

Belt tension is the most common cause and is checked with a phone app
(Gates Carbon Drive or Spectroid). Target frequency depends on belt
span length and printer model — typically 110–130 Hz at 150mm free span
for CoreXY.

**Ghosting / ringing**
Ripples after sharp corners, symmetric on both sides. Almost always
resonance — run input shaper calibration. If input shaper is already
configured and ringing persists: check belt tension and frame rigidity
first, then re-run calibration.

**Z-banding**
Regular horizontal banding visible in side walls. Most common cause:
lead screw not straight or not well-supported. Flexible coupler between
stepper and lead screw is the correct fix (not a rigid coupler).

---

### Adhesion Problems

**First layer not sticking**
Check in order: Z offset (most common) → bed temperature and soak time
→ adhesion surface cleanliness → print speed for first layer → material
compatibility with surface.

Fingerprints on PEI destroy adhesion. Clean with IPA before every print.

**Parts releasing mid-print**
If first layer looks good but parts detach later: enclosure temperature
(ABS/ASA), draft, or insufficient brim.

---

## Providing Photos

If you can share a photo of the failed print, describe what you see in
terms of location (top/bottom/side walls), pattern (regular/irregular),
and when it appears (specific layer height, specific geometry). This is
more useful than just "it looks bad."

---

## When the Fix Doesn't Work

If the primary fix doesn't resolve the issue, come back and say so.
The skill will move to the next most likely cause. Most print problems
have 2-3 plausible causes — the first fix is the most likely, not the
only possibility.
