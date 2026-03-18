# Supported Printers and Firmware

## FDM Firmware

### Klipper (Primary)

Full support including config generation, validation, macro patterns,
TMC driver setup, input shaper workflow, pressure advance tuning, and
CAN bus toolheads.

Minimum tested version: 2023-01 (some features like `SHAPER_CALIBRATE`
require 2023-04+).

Notable Klipper boards in scope:
- BTT: Octopus, Manta M4P/M8P, SKR series, EBB36/EBB42 (CAN toolhead)
- MKS: Monster8, Robin Nano
- Fysetc: Spider, Cheetah
- Raspberry Pi: 3B+, 4B, Zero 2W as host
- BTT CB1, BTT Pi as Raspberry Pi alternatives

### Marlin (Secondary)

Troubleshooting and parameter guidance supported. Config generation
is not in scope (Marlin config files differ significantly from Klipper).
E-step calibration, temperature settings, and feature flags are covered.

Supported versions: Marlin 2.x (1.x has limited coverage).

### Bambu (Secondary)

Print parameter guidance and failure diagnosis supported via Bambu Studio
settings. Firmware-level configuration (not user-accessible) is out of scope.

### RepRapFirmware (RRF)

Basic troubleshooting coverage. Config generation not in scope.

---

## FDM Printer Types

The skill is printer-agnostic for FDM — works for any printer running
supported firmware. Common printer architectures with known coverage:

| Architecture | Examples | Notes |
|-------------|---------|-------|
| Cartesian (bed-slinger) | Ender 3 series, Prusa MK4 | Full support |
| CoreXY | Voron 2.4, Voron Trident, RatRig, BambuLab X1/P1 | Full support |
| CoreXZ | Voron Switchwire | Full support |
| Delta | Kossel, Anycubic Kossel | Klipper delta kinematics covered |
| Cantilever | Bambu A1, Bambu A1 Mini | Covered via Bambu support |

---

## Resin Printers

### MSLA (Mono LCD) — Primary

Full coverage: exposure settings, calibration workflow, FEP maintenance,
failure diagnosis.

Common printer families with known starting points:
- Elegoo: Saturn series, Mars series
- Anycubic: Photon Mono series, M3/M5 series
- Phrozen: Sonic Mini/Mega series
- Bambu: not applicable (no Bambu resin printer)

### DLP — Primary

Same coverage as MSLA. Projector-based printers have different exposure
dynamics (uniform light, no LCD hotspot). Exposure calibration still required.

### SLA (laser) — Out of scope

Form Labs and similar laser SLA printers are not covered. Different
technology with different failure modes and calibration requirements.

---

## Slicers

See [Supported Slicers](Supported-Slicers) for full details.
