# Validator Reference

Complete reference for all checks performed by
`scripts/validate_klipper_config.py`.

---

## Usage

```bash
# Human-readable output
python scripts/validate_klipper_config.py --snippet path/to/printer.cfg

# JSON output (for scripting or CI)
python scripts/validate_klipper_config.py --snippet printer.cfg --json

# Full config mode (enables additional required-field checks)
python scripts/validate_klipper_config.py --snippet printer.cfg --full-config
```

**Exit codes:**
- `0` — Valid (no errors; warnings may be present)
- `1` — Invalid (one or more errors found)

---

## Output Levels

| Level | Meaning |
|-------|---------|
| ERROR | Must be fixed. Config will fail or cause unsafe behavior. |
| WARNING | Should be reviewed. Likely wrong or safety-relevant. |
| INFO | Informational. Not wrong, but worth knowing. |

---

## All Checks

### Global checks (run on raw content)

| Check | Level | Triggered by |
|-------|-------|-------------|
| `step_distance` present | ERROR | Deprecated in ~2021, use `rotation_distance` |
| `platform:` present | ERROR | Home Assistant syntax — wrong file pasted |

---

### [printer] section

| Check | Level | Condition |
|-------|-------|-----------|
| `kinematics` unknown value | ERROR | Value not in: cartesian, corexy, delta, corexz, hybrid_corexy, polar, winch, none |
| `max_velocity` missing | WARNING | Required field |
| `max_accel` missing | WARNING | Required field |
| `max_accel` > 20000 | WARNING | Likely requires input shaper validation first |
| `max_accel` < 500 | INFO | Conservative — input shaper may allow higher |
| `max_accel` not a number | ERROR | Parse error |

---

### [extruder] section

| Check | Level | Condition |
|-------|-------|-----------|
| `sensor_type` missing | ERROR | ⚠️ Safety — thermal runaway risk |
| `sensor_type` not in known list | WARNING | ⚠️ Safety — verify against physical thermistor |
| `max_temp` > 350 | WARNING | ⚠️ Likely defeats thermal runaway protection |
| `max_temp` not a number | ERROR | Parse error |
| `pressure_advance` > 1.5 | WARNING | Outside plausible range — likely tuning error |
| `pressure_advance` = 0.0 | INFO | Not tuned — PA tower recommended |
| `pressure_advance` not a number | ERROR | Parse error |
| `rotation_distance` missing | ERROR | Required field (unless deprecated `step_distance` used) |

Known `sensor_type` values accepted without warning:
```
EPCOS 100K B57560G104F
ATC Semitec 104GT-2
ATC Semitec 104NT-4-R025H42G
Generic 3950
Honeywell 100K 135-104LAG-J01
NTC 100K MGB18-104F39050L32
PT100 / PT1000 / AD8495
Slice Engineering 450
MAX6675 / MAX31855 / MAX31865
BME280 / HTU21D
temperature_host / temperature_mcu
```

---

### [heater_bed] section

| Check | Level | Condition |
|-------|-------|-----------|
| `sensor_type` missing | ERROR | ⚠️ Safety — thermal runaway risk |
| `sensor_type` not in known list | WARNING | ⚠️ Safety — verify against physical thermistor |
| `max_temp` > 140 | WARNING | Exceeds typical bed hardware ratings |

---

### [tmc2208 stepper_*] / [tmc2209 stepper_*] / [tmc5160 stepper_*] sections

| Check | Level | Condition |
|-------|-------|-----------|
| `run_current` > 2.0 | WARNING | ⚠️ Safety — exceeds typical NEMA17 rating |
| `run_current` < 0.2 | WARNING | Very low — likely to cause skipped steps |
| `run_current` not a number | ERROR | Parse error |
| `diag_pin` set + `stealthchop_threshold` ≠ 0 | WARNING | Incompatible: sensorless homing requires spreadcycle |

---

### [input_shaper] section

| Check | Level | Condition |
|-------|-------|-----------|
| `shaper_type` unknown value | ERROR | Not in: zv, mzv, zvd, ei, 2hump_ei, 3hump_ei |
| `shaper_freq_x` < 10 Hz | WARNING | Very low — likely mechanical looseness |
| `shaper_freq_x` > 150 Hz | WARNING | Very high — verify measurement reliability |
| `shaper_freq_y` < 10 Hz | WARNING | Very low — likely mechanical looseness |
| `shaper_freq_y` > 150 Hz | WARNING | Very high — verify measurement reliability |
| Frequency not a number | ERROR | Parse error |

---

### [bed_mesh] section

| Check | Level | Condition |
|-------|-------|-----------|
| `probe_count` any axis < 3 | WARNING | Too few points to be useful |
| `probe_count` any axis > 9 | INFO | Slows mesh probe; 5×5 or 7×7 usually sufficient |
| `algorithm: bicubic` with probe_count < 4 | ERROR | Bicubic requires ≥4 points per axis |

---

### [bltouch] section

| Check | Level | Condition |
|-------|-------|-----------|
| `sensor_pin` missing | WARNING | Required field |
| `control_pin` missing | WARNING | Required field |
| `x_offset` missing | WARNING | Required field |
| `y_offset` missing | WARNING | Required field |
| `z_offset` missing | INFO | Run PROBE_CALIBRATE to set |

---

### [stepper_*] sections

| Check | Level | Condition |
|-------|-------|-----------|
| `step_pin` missing | ERROR | Required field |
| `dir_pin` missing | ERROR | Required field |
| `rotation_distance` missing | ERROR | Required field |
| `microsteps` missing | ERROR | Required field |
| `microsteps` not a power of 2 | ERROR | Must be 1, 2, 4, 8, 16, 32, 64, 128, or 256 |

---

### Unknown sections

| Check | Level | Condition |
|-------|-------|-----------|
| Section not in known list | INFO | May be a plugin section or typo — informational only |

---

## Limitations

The validator checks for known patterns in individual sections. It does not:

- Verify pin assignments against actual MCU pinout
- Check section dependencies (e.g., `[safe_z_home]` requires `[probe]`)
- Parse Jinja2 macro content
- Validate G-code command syntax in macros
- Check moonraker.conf

For complex configs, use it as a first-pass filter, not a complete correctness check.
