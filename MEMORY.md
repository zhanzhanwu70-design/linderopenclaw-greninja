# Long-Term Memory


## Promoted From Short-Term Memory (2026-11-04)

<!-- openclaw-memory-promotion:memory:claim:7fd505ae5b55 -->
- Status: Operational. No open work items. [score=0.805 signals=6 recalls=0 avg=0.620 source=memory/2026-11-01.md:8-8] <!-- trigger: status, operational, open --> <!-- importance: 8 -->

## Promoted From Short-Term Memory (2026-11-26)

<!-- openclaw-memory-promotion:memory:claim:5878f4a7eee1 -->
- Daily health probes: 03:04 — Jormungand ping received; agent operational, no pending tasks or blockers. <!-- project: github.com/zhanzhanwu70-design/linderopenclaw-greninja --> [score=0.771 signals=5 recalls=0 avg=0.620 source=memory/2026-11-24.md:4-4] <!-- trigger: health, probes, jormungand --> <!-- importance: 8 -->

## Lessons (2026-12-03)

- Listing automations: the CLI flag to include disabled jobs is `openclaw cron list --all`. Plain `openclaw cron list` / `automations list` omits them (`includeDisabled: false`), which makes disabled jobs look deleted. `--json` output carries per-job `state.lastError`, `state.consecutiveErrors`, `state.lastDurationMs` — far more diagnostic than `status` alone.
- Jobs get **auto-disabled** after repeated failures (PTCGP jobs hit `consecutiveErrors: 7` and were disabled). A shrinking enabled-fleet count is a symptom, not deletion — always diff with `--all`.
- The `automations` MCP tool's `record_result` / `run` / `remove` actions are **blocked on system-started (unattended) turns**; only `list`, `get`, `runs` are allowed. Record unattended results in `memory/heartbeat-state.json` instead.
- `openclaw` CLI calls are slow and often exceed the 10s inline exec window — they get backgrounded and must be collected with `process poll`, not re-issued.
