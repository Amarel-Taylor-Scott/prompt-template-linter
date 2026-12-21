# Attribution and Prior Art

`prompt-template-linter` is released under the [MIT License](LICENSE) by Amarel Taylor Scott.

## Technical Prior Art

- **Template Variable & Complexity Auditing**: Combines Mustache/Jinja `{{placeholder}}` static inspection with software complexity heuristics (McCabe-style instruction budgeting) adapted for LLM system prompts.
- **Prompt Safety Heuristics**: Unsafe override phrase detection builds on public OWASP LLM01 prompt-injection taxonomies, kept strictly deterministic and stdlib-only for offline CI checks.

## Licensing

All code and documentation in this repository are original MIT-licensed work with zero runtime dependencies.
