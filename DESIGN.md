# hipol design notes

These design notes explain why hipol keeps its export stats report sorted, small and free of runtime dependencies.

Goals: export stats for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Secrets end up in .env files that get committed, so the parser treats that case explicitly.
