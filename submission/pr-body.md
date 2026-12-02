# Pull request — Cortensor Hackathon #5 submission

**Title:** Issue Radar — issue triage and release notes on the OpenMinion 0.1 SDK

## Summary

Issue Radar is a repeatable maintainer agent built on `openminion==0.1.22`. It
triages a repository's open issues into category/severity/area with duplicate
candidates and suggested replies, stores every decision in SQLite keyed by issue
revision, and drafts release notes from merged pull requests.

- Public repo: https://github.com/hhddyhiid/issue-radar
- Demo video (1 min 32 s): https://check.amerb.com/issue-radar/demo.mp4
- Building blocks tested: `docs/BUILDING_BLOCKS_TESTED.md`
- What we learned: `docs/WHAT_WE_LEARNED.md`
- Patch proposal (argument tolerance for `task_update`): `docs/PATCH_PROPOSAL.md`

## OpenMinion SDK workflow

1. `APIRuntime.from_config_path` creates one runtime per process.
2. `Agent(agent_id="default", tools=[submit_triage], session_id=...)` runs one
   bounded turn per batch.
3. The model receives compact issue briefs with deterministic TF-IDF duplicate
   candidates and calls `submit_triage(decisions=[...])` once.
4. The workflow reconciles the batch with the store, retries missing issues once,
   then records an explicit deterministic fallback for anything left.
5. `ReleaseNotes` is produced by a second agent with `output_type`; a
   `subagent()` auditor and a `Handoff` peer are available for duplicates.

## Building blocks tested (short)

| Block | Result |
|---|---|
| Tools / `@tool` | `task_update` contract collision (P07) and invalid-value discard (P10) |
| `forced_tools` | silently shortlists the toolset (P08) |
| Sessions | failed turn binds the session to channel `''` (P03) |
| `output_type` | schema never sent to the model (P09, #853) |
| Channel policy | SDK turns need `default_channel` even in `warn` (P02, #874) |
| Memory / diagnostics / approvals | exercised; notes in the docs |

## Checklist

- [x] Public source repository and README with setup and run instructions
- [x] Short explanation of the SDK workflow (this PR + README)
- [x] One working example (`make demo`, no API key required)
- [x] 1–5 minute demo script (`docs/DEMO_SCRIPT.md`)
- [x] `Building Blocks Tested` note with reproduction steps
- [x] `What We Learned` note with actionable product feedback
- [x] Secrets kept out of the repository (config uses env vars; evidence redacted)
- [x] Recording of the demo attached (https://check.amerb.com/issue-radar/demo.mp4)
- [ ] Portal / Gemma4 run (no access; documented honestly)
