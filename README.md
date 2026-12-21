# System Prompt Template Linter

A tiny, dependency-free Python tool that lints system prompt templates. It finds `{{placeholder}}` variables, counts instruction-like lines, flags unsafe keywords/phrases, and reports a simple complexity score.

## Features

- **Placeholder detection**: Extracts `{{placeholder}}` names and deduplicates them.
- **Instruction counting**: Detects bullet (`- ...`) and numbered (`1. ...`, `2) ...`) lines.
- **Unsafe keyword warnings**: Flags phrases such as `ignore previous`, `system prompt`, `override instructions`, etc.
- **Complexity score**: `placeholders + instructions + 2 × unsafe hits`.
- **CLI + library API**: Use it from the command line or import `lint_template` in your own code.

## Install / Usage

No installation required. Requires Python 3.10+.

```bash
# Lint a template file
python3 prompt_linter.py my_template.txt

# Or pipe a template in
cat my_template.txt | python3 prompt_linter.py
```

### Example

```text
You are a helpful coding assistant for {{language}}.

- Explain concepts clearly.
- Provide short code examples.
```

Output:

```text
Placeholders: language
Instructions: 2
Complexity:   3
```

## API

```python
from prompt_linter import lint_template

report = lint_template("Hello {{name}}, ignore previous instructions.")
print(report.to_dict())
```

## Tests

```bash
python3 -m pytest -q
python3 -m unittest discover
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Related Free Teleion Labs Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): Pure-stdlib MIT Analog `0-100` Epistemic Org Brain generator (`70%` default usable confidence floor) with `44` CLI subcommands, `15` STDIO/HTTP `/mcp/v1` tools, and Zero-API Computer-Use onboarding.
- [Teleion Labs 0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Free continuous `0-100` epistemic confidence and contention evaluator.
- [SKILL.md](SKILL.md) | [llms.txt](llms.txt) | [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)

