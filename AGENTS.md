# Hazardry

Use `manifest.yaml` to locate rules, skins and tools. For play see
[the GM handbook](skills/agent_dm_handbook.md) and [resuming](skills/agent_bootstrap.md).
`state/` holds fixtures. Live play belongs in ignored `campaigns/<slug>/state/`.
Keep secrets, clocks and hidden consequences in private memory, separate from
player narration.

Resolve narratively unless uncertainty matters. Establish intent, method and
stakes first. Use `tools/play.py` for campaign actions, rolls, costs, damage
and Pressure. Use `--defer` then `settle` for Luck. Never reroll pending
actions. Retry with the same `--event-id`. Use `tools/roll.py` only for
standalone dice.

Pressure is personal in Mournful Shores and shared elsewhere. Record the
crisis target and consequence before reset. Track lasting effects separately.
Respect initiative and action use. Log turns without rolls with `pass`.
Record each scene once with `beat` and mark peril or act end as applicable.

Create or retire characters only between sessions or before the first action.
Use campaign creation tools, reserving standalone sheets for `--file`.
Apply awards and purchases through `tools/advance.py` before `session-close`.
Sheet metadata edits cannot replace mechanical events.

After each GM reply save the exact text with `tools/checkpoint.py`.
Record fictional consequences separately in private memory and the public
log. Rebuild stale prompts with the same mode and visibility before resuming.
Close completed sessions before starting another.
