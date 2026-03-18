# Contributing

Contributions are welcome — bug reports, reference data corrections,
new pitfall patterns, and skill improvements.

---

## What's Most Useful

### High-value contributions
- **Reference data corrections** — Wrong temperature range, outdated
  Klipper syntax, incorrect filament drying time: open an issue or PR
  with a source
- **New pitfall patterns** — Failure modes not covered in
  `references/common-pitfalls.md` with clear symptom → cause → fix
- **Validator improvements** — New checks for `validate_klipper_config.py`
  that catch real-world config mistakes
- **Resin coverage** — More resin types, brand-specific exposure starting
  points, printer-specific calibration notes

### Lower priority
- Style or wording changes without functional improvement
- Adding materials with very limited user base
- Feature requests without a clear use case

---

## How to Contribute

### Reporting a bug or data error

Open an issue using the **Bug Report** template. Include:
- Which file and section is wrong
- What the current content says
- What the correct information is
- A source or reasoning (datasheet, official docs, personal measurement)

### Suggesting a new feature

Open an issue using the **Feature Request** template. Describe:
- The gap in current skill coverage
- A concrete example of when this would help
- Rough idea of where it would live in the skill structure

### Submitting a pull request

1. Fork the repository
2. Create a branch: `git checkout -b fix/thermistor-list` or
   `git checkout -b feat/marlin-config-module`
3. Make your changes
4. Test the validator if you changed `validate_klipper_config.py`:
   ```bash
   python scripts/validate_klipper_config.py --snippet tests/test_good.cfg
   python scripts/validate_klipper_config.py --snippet tests/test_bad.cfg
   ```
5. Update `CHANGELOG.md` under `[Unreleased]`
6. Open a PR with a clear description of what changed and why

---

## Reference Data Standards

For filament or resin data contributions:
- Provide temperature ranges, not single values
- Note if data is manufacturer-spec vs community-tested
- For obscure materials: link to a primary source (datasheet, manufacturer page)
- Do not add brand-specific values to the generic reference tables —
  brand comparisons belong in wiki pages, not the core reference files

For Klipper config contributions:
- Test snippets against the validator before submitting
- Note the minimum Klipper version if a feature was added after 2023-01
- Safety-relevant sections (heater, TMC, probe) must include the
  appropriate warning comment

---

## License

By contributing, you agree that your contributions will be licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/),
the same license as this project.
