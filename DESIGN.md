# hemeb design notes

These design notes explain why hemeb keeps its jitter count report sorted, small and free of runtime dependencies.

Goals: jitter count for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
