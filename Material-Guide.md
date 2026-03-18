# Material Guide

Filament and resin selection, preparation, and storage.

---

## Filament

### Choosing a material

| If you need... | Use |
|---------------|-----|
| Easy printing, prototypes | PLA |
| Better strength, food-safe, outdoor short-term | PETG |
| High heat resistance, acetone-smoothable | ABS or ASA |
| Outdoor and UV exposure | ASA (preferred over ABS) |
| Flexible parts, grips, gaskets | TPU (95A) or TPE |
| Very flexible, rubber-like | TPU 85A or softer |
| High impact + slight flex | Nylon (PA6 or PA12) |
| Maximum heat resistance | PC or PAHT-CF |
| Rigid + lightweight functional parts | PLA-CF or PETG-CF |
| Maximum strength-to-weight | PA6-CF |
| Soluble supports (with ABS) | HIPS (limonene wash) |
| Soluble supports (with PLA) | PVA (water wash) |

---

## Filament Drying

### Why drying matters

Filament absorbs moisture from the air — some materials significantly
faster than others. Wet filament causes:
- Popping and cracking sounds during printing
- Surface pitting and bubbling
- Stringing worse than expected
- Reduced mechanical strength in finished parts
- Jams (steam in the melt zone)

If you hear popping: dry the filament before diagnosing any other issue.

### Drying temperatures and times

| Material | Temp (°C) | Time | Priority |
|---------|-----------|------|---------|
| PLA | 45 | 4 – 6h | Low (1-2 days open is fine) |
| PETG | 65 | 4 – 6h | Medium (dry if stored >1 week unsealed) |
| ABS / ASA | 80 | 4h | Medium |
| TPU / TPE | 65 | 4h | Medium |
| Nylon PA6 | 80 | 12h+ | Critical (absorbs within hours in humidity) |
| Nylon PA12 | 80 | 8 – 12h | High |
| PC | 80 | 6 – 8h | High |
| PVA | 45 | 6h | Critical (degrades rapidly when wet) |
| PA6-CF | 80 | 12h+ | Critical |
| PETG-CF | 65 | 4 – 6h | Medium-high |
| PAHT-CF | 100 | 12h+ | Critical |

### Drying equipment

**Food dehydrator**: Best option. Adjustable temperature, good airflow.
Inexpensive. Works for all materials.

**Filament dryer boxes** (Sunlu, Polymaker): Convenient. Keep filament
dry during printing. Temperature range matters — cheap ones often can't
reach 80°C reliably.

**Oven**: Works but risky — temperature spikes can deform spools.
If using oven: verify temperature accuracy with a thermometer, set 10°C
below target, check every 30 min.

**Not recommended**: Microwave (uneven heating, can melt spool), open air
(only useful in desert climates), storage with silica gel alone (absorbs
some moisture but doesn't dry already-wet filament).

### Dry box printing for Nylon

PA6 and PA6-CF absorb moisture fast enough that a dried spool left on
the printer can be wet again within 1–2 hours in a humid environment.
If you're seeing moisture symptoms despite drying: print directly from
a sealed dry box with a PTFE tube feed-through.

---

## Filament Storage

**Short-term (< 2 weeks):** Reseal factory bag with silica gel.

**Long-term (months):** Vacuum seal bags or airtight containers
(Ikea SAMLA with gasket) with fresh silica gel. Replace silica when
color indicator shows saturation.

**Silica gel**: Rechargeable (orange → blue when saturated) is better
than single-use. Recharge in oven at 120°C for 2–3 hours.

**Temperature**: Store at room temperature. Avoid garages with temperature
extremes — heat accelerates moisture absorption, cold causes condensation.

---

## Abrasive Materials

All CF (carbon fiber), GF (glass fiber), and particle-fill materials
(metal, wood, glow, alumina) are abrasive. Brass nozzles wear within
100–300g of abrasive material. Signs of wear: over-extrusion at constant
settings, increasing nozzle diameter, poor detail retention.

**Nozzle recommendation for abrasive materials:**
- Hardened steel (e.g., Bondtech CHT hardened, E3D Revo Obxidian, Trianglelab): solid choice, widely available
- Tungsten carbide: maximum durability, very expensive
- Ruby tip (e.g., Olsson Ruby): excellent lifespan but fragile to impact

**Do not use brass nozzles with:** PA-CF, PETG-CF, PAHT-CF, PLA-CF,
GF variants, metal fill, wood fill, glow.

---

## Resin

For resin type selection, properties, and exposure guidance, see
[Resin Printing Guide](Resin-Printing-Guide).

### Quick selection guide

| Application | Resin type |
|------------|-----------|
| Miniatures, figurines, display models | Standard |
| Functional prototypes, enclosures | ABS-like or Tough |
| Snap fits, living hinges | Tough/Engineering |
| Gaskets, grips, soft parts | Flexible |
| Simple workflow, no IPA | Water-washable |
| Injection mold masters, casting | Castable |
| High heat applications | High-temp |
| Dental models, surgical guides | Dental/Medical (certified) |

### Resin storage

- Keep in original opaque bottle or UV-blocking container
- Store at 10–25°C, away from sunlight and windows
- Sealed shelf life: 12–24 months
- Once opened: 3–6 months, varies by formulation
- Stir before every use — heavy pigments (black, red, opaque white) settle fast
- Filter resin when returning to bottle (mesh strainer) — removes cured particles
  that cause print failures
