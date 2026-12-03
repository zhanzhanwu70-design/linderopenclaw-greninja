# HEARTBEAT.md — Greninja

Routine checklist for the `heartbeat-greninja` cron job (every 30 min).

## Steps (run in order, stay silent unless something is wrong)

1. **Context** — read `memory/YYYY-MM-DD.md` for today + yesterday, `MEMORY.md` if present. Do NOT reuse tasks from older sessions.
2. **Workspace state** — `git status --short` in the workspace. Uncommitted `DREAMS.md` + `memory/dreaming/*` output is normal (dreaming plugin). Anything else needs a look.
3. **Automation health** — `automations({action:"runs", jobId:"7d633ff4-ee32-41bc-8c28-7557eaec2de8", limit:5})`.
   - `status:"skipped"` / `heartbeat skipped: no-route` = normal quiet path, not an incident.
   - `status:"error"` (timeout, crash) = real incident; report it.
4. **Backup snapshots** — the daily `backup snapshot` git commit should appear in `git log --oneline -3`. Missing snapshot = report.
5. **Blockers** — if an open task is blocked for >24h and still unreported, report it once.
6. **State** — update `memory/heartbeat-state.json` with check timestamps; append notable findings to `memory/YYYY-MM-DD.md`.

## Output rule

- Nothing notable → reply exactly `NO_REPLY` (and optionally `automations({action:"record_result", outcome:"no_change"})`).
- Notable finding → one short user-facing message: what broke, what was checked, what's needed.

## Quiet hours

23:00–08:00 local: stay silent unless an active incident.


## Known failure modes
- **'This model was not found'** in run status = model binding cannot be resolved. CONFIRMED root cause 2026-12-02 18:51: minimax-portal provider catalog lost MiniMax-M3 (only M2.7 and M2.7-highspeed remain), minimax provider catalog is empty, yet all 9 agents plus defaults still point at minimax-portal/MiniMax-M3 with fallback#1 minimax/MiniMax-M3 also unresolvable. Fix = owner edits openclaw.json (primary/fallbacks/agent entries to a resolvable id, or re-add MiniMax-M3 to the provider). Read the config before re-diagnosing. Agent model minimax-portal/MiniMax-M3 is known-good; check the job model override or gateway default. Reported to owner 2026-12-02 13:25 local - do not repeat every run; re-report only if consecutiveErrors grows or a new class appears.
- **'Discord recipient is required'** = job delivery (announce / channel 'last') resolves to Discord with no target, so announcements are never delivered. Same one-time-report rule.


- **429 'Token Plan usage limit reached'** = the MiniMax account quota is exhausted; both minimax-portal and minimax providers return it, so every agent is down until the owner upgrades the token plan / buys credits or repoints the agents to another provider. Seen 2026-12-02 11:55Z-14:25Z - alerted owner once, do not repeat each run.
