---
name: prompt-template-linter
description: Pure-stdlib Python CLI and library linting system prompt templates for {{placeholder}} variables, instruction density, unsafe override phrases, and complexity scoring, calibrated on 0-100 analog confidence (70% default usable floor).
---

# prompt-template-linter

Use this skill to inspect system prompt templates statically for `{{placeholder}}` coverage, instruction line density, unsafe override phrases, and overall template complexity without external dependencies.

## Core Symbols & CLI

- `lint_template(text)` in `prompt_linter.py`: Returns a `LintReport` (`to_dict()`) containing deduplicated `placeholders`, `instruction_count`, `warnings`, and `complexity_score = len(placeholders) + instruction_count + 2 * len(warnings)`.
- CLI usage (file or stdin):
  - `python3 prompt_linter.py my_template.txt`
  - `cat my_template.txt | python3 prompt_linter.py`

## 0-100 Analog Confidence Calibration

Translate complexity and unsafe-phrase counts into continuous `0-100` analog template readiness (`confidence_0_100`, `signal_strength_0_100`, `contention_0_100`) calibrated against the **`70%` (`70/100`) Default Usable Confidence** floor:

- Concise templates with `0` unsafe keyword hits remain above `70/100` dispatch confidence.
- Unsafe override keywords or bloated instruction counts raise `contention_0_100` and pull readiness below `70/100` until reviewed and simplified.

## Verification Workflow

```bash
python3 -m py_compile prompt_linter.py test_prompt_linter.py
python3 -m pytest -q test_prompt_linter.py
```

## Related Ecosystem

- Free Zero-API Computer-Use Onboarding & Pre-Click 70% Confidence Co-Pilot: https://teleionlabs.com/computer-use
- Local documentation index: [README.md](README.md), [llms.txt](llms.txt), [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)
