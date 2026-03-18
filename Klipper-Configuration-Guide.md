# Klipper Configuration Guide

How to use 3D Print Doctor for Klipper printer.cfg generation, tuning,
and debugging.

---

## Generating Config Sections

Ask for any section by describing what you need:

```
Generate a Klipper extruder config for a Orbiter v2 extruder on a 
Voron 2.4 with a Revo hotend.
```

```
Give me a tmc2209 config for my stepper_x with sensorless homing.
```

```
I need a PRINT_START macro that takes bed and extruder temp from the slicer.
```

The skill always outputs:
- Full section context (not just the changed line)
- Inline comments explaining non-obvious values
- Safety warnings where relevant

---

## Pressure Advance

### Tuning workflow

**Step 1: Generate a PA tower**

Ask Claude to provide the tuning tower command:

```
What's the Klipper command to print a pressure advance tower?
```

The standard command:
```gcode
TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.005
```

Print at moderate speed (80–100 mm/s outer walls) with a simple tall
object (20×20 mm cube at 200%+ height works well).

**Step 2: Read the tower**

Look at the layer where corners look sharpest — not rounded (PA too low)
and not bulging (PA too high). The transition from round to sharp usually
happens over a 10-20 layer range.

Formula:
```
PA = START + (FACTOR × layer_height_from_bottom_in_mm)
```

If START=0 and FACTOR=0.005 and the best layer is at 15mm from the bottom:
```
PA = 0 + (0.005 × 15) = 0.075
```

**Step 3: Set the value**

```ini
[extruder]
pressure_advance: 0.075
pressure_advance_smooth_time: 0.04  # default, reduce if artifacts appear
```

Run `SAVE_CONFIG` to persist.

### Typical PA ranges

| Setup | PA range |
|-------|---------|
| Direct drive, standard hotend | 0.02 – 0.08 |
| Direct drive, high-flow (Volcano, CHT) | 0.01 – 0.04 |
| Bowden, short (<300mm) | 0.15 – 0.40 |
| Bowden, long (>400mm) | 0.40 – 0.80 |

---

## Input Shaper

### Hardware requirements

Input shaper calibration requires an accelerometer. Most common options:

| Accelerometer | Connection | Notes |
|--------------|-----------|-------|
| ADXL345 | SPI (Raspberry Pi GPIO) | Most common, cheap |
| ADXL345 | SPI (MCU) | Works if MCU has SPI pins |
| LIS2DW | I2C or SPI | Newer, on some toolhead boards |
| Built-in (Beacon, Cartographer) | CAN | No separate hardware needed |

### Calibration workflow

Ask Claude for the ADXL345 wiring for your specific setup, then:

```gcode
# 1. Verify accelerometer responds
ACCELEROMETER_QUERY

# 2. Measure resonances
TEST_RESONANCES AXIS=X
TEST_RESONANCES AXIS=Y

# 3. Auto-generate calibration
SHAPER_CALIBRATE
```

Or manually generate graphs and read recommended values:
```bash
~/klipper/scripts/calibrate_shaper.py /tmp/resonances_x_*.csv -o /tmp/shaper_x.png
```

### Choosing a shaper

| Shaper | When to use |
|--------|------------|
| MZV | Default choice — good vibration reduction, high accel |
| EI | When MZV leaves visible residual ringing |
| 2HUMP_EI | Complex resonance pattern, multiple peaks |
| ZV | Only if MZV significantly limits accel (unusual) |

The recommended `max_accel` from the calibration output is a safe upper
limit. You don't need to use the maximum — many users run at 60–70% of
the recommended max for better consistency.

### After calibration

Re-tension belts if resonance frequencies are below 30 Hz — that usually
indicates loose mechanics, not a shaper problem.

---

## Rotation Distance Calculation

Converting from Marlin E-steps to Klipper `rotation_distance`:

```
rotation_distance = full_steps_per_rotation × microsteps / steps_per_mm
```

Example: Marlin configured with 80 steps/mm, 200 step motor, 16 microsteps:
```
rotation_distance = 200 × 16 / 80 = 40
```

For extruders with a gear ratio (BMG, Orbiter, Galileo):
```
rotation_distance = (motor_full_steps × microsteps / steps_per_mm) / gear_ratio_decimal
```

Or specify `gear_ratio` separately in the config and use the raw motor value
for `rotation_distance`. Ask Claude which approach is correct for your extruder.

---

## TMC Driver Setup

### UART vs SPI

- **UART** (tmc2208, tmc2209): Single wire per driver, simpler wiring
- **SPI** (tmc5160, tmc2130): Shared bus with CS per driver, supports
  higher current and more diagnostics

When to use SPI/tmc5160: motors above 1.5A RMS, high-speed CoreXY with
heavy toolheads, printers with 48V supply.

### Current settings

Rule: `run_current` ≤ 80% of motor rated RMS current.

| Motor type | Typical rated current | Safe run_current max |
|-----------|----------------------|---------------------|
| NEMA17 standard (1A) | 1.0A | 0.8A |
| NEMA17 medium (1.5A) | 1.5A | 1.2A |
| NEMA17 high (2A) | 2.0A | 1.6A |
| NEMA23 | 2.5–4A | up to 2.0A with 2209 |

`hold_current`: typically 60% of `run_current`. Reduces heat when idle.

### Stealthchop vs spreadcycle

- **Stealthchop** (`stealthchop_threshold: 999999`): Quieter, but less
  accurate at high speeds. Not compatible with sensorless homing.
- **Spreadcycle** (`stealthchop_threshold: 0`): More accurate, better for
  fast motion. Louder. Required for sensorless homing.

For performance printing: use spreadcycle (threshold: 0). For a quiet
office machine: stealthchop at moderate speeds is fine.

---

## Debugging Klipper Configs

Paste a config section and describe the problem:

```
Here's my [probe] section, Klipper shows "probe triggered prior to movement" error:
[paste config]
```

```
My sensorless homing works in X but not Y, here's my TMC config:
[paste config]
```

The skill will identify the issue, explain why it's wrong, and provide
a corrected version with a diff-style explanation of what changed.

---

## Validator Integration

The validator is run automatically when Claude generates configs. You can
also run it manually on your full printer.cfg:

```bash
python scripts/validate_klipper_config.py --snippet ~/printer_data/config/printer.cfg
```

See [Validator Reference](Validator-Reference) for all checks.
