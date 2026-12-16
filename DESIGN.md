# sozat design notes

These design notes explain why sozat keeps its bool parse report sorted, small and free of runtime dependencies.

Goals: bool parse for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Secrets end up in .env files that get committed, so the parser treats that case explicitly.
