# Installation

## Requirements

- Claude with skills support (claude.ai or Claude API with computer use)
- Python 3.8+ for the Klipper config validator

---

## Installing the Skill

### Step 1: Download the repository

```bash
git clone https://github.com/Johann-github/3d-print-doctor.git
```

Or download the ZIP from the [latest release](../releases).

### Step 2: Copy to your skills directory

The skill must be placed where Claude can read it. The standard path for
user skills:

```
/mnt/skills/user/3d-print-doctor/
```

Copy the full folder:

```bash
cp -r 3d-print-doctor /mnt/skills/user/
```

Expected structure after installation:

```
/mnt/skills/user/3d-print-doctor/
├── SKILL.md                          ← Claude reads this
├── references/
│   ├── filament-reference.md
│   ├── resin-types.md
│   ├── klipper-sections.md
│   └── common-pitfalls.md
└── scripts/
    └── validate_klipper_config.py
```

### Step 3: Verify

Start a new Claude conversation and ask:

```
My PETG has bad stringing, what could cause this?
```

Claude should respond with targeted diagnostic questions rather than a
generic list of possible causes.

---

## Installing the Validator (Optional, Standalone)

The validator can be used independently of the Claude skill — for example
in a pre-commit hook or local config review workflow.

```bash
# No additional dependencies required beyond Python stdlib
python scripts/validate_klipper_config.py --snippet path/to/printer.cfg
```

For JSON output (useful in scripts):

```bash
python scripts/validate_klipper_config.py --snippet printer.cfg --json
```

---

## Updating

Pull the latest version and copy again:

```bash
cd 3d-print-doctor
git pull
cp -r . /mnt/skills/user/3d-print-doctor/
```

Check [CHANGELOG.md](../CHANGELOG.md) for what changed between versions.
