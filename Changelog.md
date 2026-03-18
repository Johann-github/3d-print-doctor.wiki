# Changelog

All notable changes to 3D Print Doctor are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2025

### Added
- Initial release
- `SKILL.md` with full diagnostic workflow, 5 capability modules, interaction
  mode logic (vague → interview, specific → direct answer)
- `references/filament-reference.md` — 17 filament types with temperature,
  moisture, abrasion, enclosure, and adhesion surface data
- `references/resin-types.md` — 8 resin types with exposure ranges,
  mechanical properties, wash/cure protocols, and storage guidelines
- `references/klipper-sections.md` — Section reference for all common
  printer.cfg sections with full examples, rotation_distance calculation,
  PA tuning workflow, ADXL345 input shaper workflow, TMC UART/SPI setup,
  PRINT_START/PRINT_END macro patterns
- `references/common-pitfalls.md` — Diagnostic tables for ~40 known FDM,
  resin, and Klipper configuration failure patterns
- `scripts/validate_klipper_config.py` — Klipper config validator with
  checks for deprecated syntax, thermistor safety, TMC overcurrent,
  sensorless homing compatibility, bed mesh algorithm, input shaper
  plausibility, and missing required fields
- Safety constraints for thermal runaway risks, TMC current, and resin
  UV/VOC hazards
- GitHub repository structure: README, LICENSE (CC BY-NC-SA 4.0),
  CHANGELOG, CONTRIBUTING, issue templates, wiki
