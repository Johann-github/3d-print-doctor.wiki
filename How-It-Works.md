# How It Works

## Skill Architecture

3D Print Doctor is a Claude skill — a structured prompt that teaches Claude
to behave as a domain expert rather than a general assistant. It consists of:

```
SKILL.md              ← Core behavior definition
  └── Interaction mode
  └── Diagnostic workflow
  └── 5 capability modules
  └── Constraint rules
  └── References to read when needed

references/           ← Data Claude reads on demand
  ├── filament-reference.md
  ├── resin-types.md
  ├── klipper-sections.md
  └── common-pitfalls.md

scripts/              ← Executable tool Claude can run
  └── validate_klipper_config.py
```

Claude reads `SKILL.md` at the start of relevant conversations, then
reads specific reference files when needed for the task (e.g., reads
`filament-reference.md` when you ask about PETG settings, reads
`klipper-sections.md` when generating a printer.cfg section).

---

## Interaction Modes

The skill has two modes depending on how specific your question is:

### Direct mode — for specific, clear questions

When the problem description has an obvious diagnosis path, Claude answers
directly without asking clarifying questions.

**Example:**
```
What is the rotation_distance for a BMG extruder with a 5:1 gear ratio?
```
→ Claude answers immediately with the calculation.

### Interview mode — for vague or ambiguous problems

When the symptom has 3+ plausible root causes, Claude asks targeted
questions first. Maximum 3 questions per round. The questions are chosen
to eliminate the most hypotheses at once.

**Example:**
```
My print looks bad.
```
→ Claude asks: Which symptom exactly (stringing, layer adhesion, surface
quality), which material, which printer/firmware.

This prevents the "here are 15 possible causes" anti-pattern.

---

## Diagnostic Workflow

For print failures, the skill follows this internal process:

```
1. Classify symptom
   → Which category? (Extrusion / Thermal / Mechanical / Adhesion /
     Slicer / Resin Adhesion / Resin Surface / etc.)

2. Rank root causes by likelihood
   → Based on symptom pattern + provided context

3. Structure the response
   → Most likely cause first
   → Fix with specific values
   → How to verify the fix worked
   → Fallback if primary fix doesn't help
```

---

## Capability Modules

The skill is organized into 5 modules. Claude uses them based on what
you ask — there is no explicit mode switching needed.

| Module | Activates when... |
|--------|------------------|
| FDM Slicer Profiles | You ask about slicer settings, print profiles, or parameter values |
| Klipper Configuration | You mention Klipper, printer.cfg, macros, or config sections |
| Resin Printing | You ask about resin, MSLA, DLP, FEP, or exposure settings |
| Hardware Maintenance | You ask about physical maintenance, cleaning, or part replacement |
| Material Guide | You ask about filament or resin properties, drying, or storage |

---

## The Validator

When Claude generates a Klipper config snippet, it runs
`validate_klipper_config.py` on the output before presenting it. This
catches configuration errors before you apply them to your printer.

You can also run the validator yourself on any `.cfg` file. See
[Validator Reference](Validator-Reference) for the full list of checks.

---

## Safety Constraints

The skill enforces three hard constraints:

**No single-fix answers for vague problems.** If a symptom has multiple
plausible causes, Claude asks first.

**No config output without safety context.** Thermistor mismatches, TMC
overcurrent, and heated bed wiring risks are flagged whenever relevant.
These warnings appear once per conversation, not on every message.

**No resin handling guidance without safety notice.** UV and VOC hazards,
skin sensitization, and disposal requirements are stated upfront.

**No purchase recommendations unless explicitly asked.** The skill
describes functional requirements ("you need a hardened steel nozzle")
without recommending brands.
