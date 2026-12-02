[Hackathon #5] feat(apps): add issue-radar (v0.1.0, MIT, OpenMinion 0.1.22 / verified 0.1.24)

Adding **Issue Radar** for Cortensor Hackathon #5 under MIT, built on the OpenMinion 0.1 Python SDK.

Issue Radar turns a repository's open issues into a maintained triage table — category, severity, area, duplicate candidate, and a ready reply — in one bounded SDK turn, records every decision in SQLite keyed by `(repo, issue, issue.updated_at)`, and renders a Markdown report. A second agent drafts release notes from merged PRs with `output_type`. The next run only looks at issues that changed.

**Links**
- Public repository (source, tests, probes, evidence): https://github.com/hhddyhiid/issue-radar
- Demo video (1 min 32 s, one unedited free-tier run + the report it wrote + the probe suite): https://check.amerb.com/issue-radar/demo.mp4
- Building Blocks Tested: `apps/issue-radar/docs/BUILDING_BLOCKS_TESTED.md`
- What We Learned: `apps/issue-radar/docs/WHAT_WE_LEARNED.md`
- Patch proposal for the `task_update` collision: `apps/issue-radar/docs/PATCH_PROPOSAL.md`

**SDK workflow**
`APIRuntime.from_config_path` → `Agent` + `run()` → one `@tool` (`submit_triage`) with nested Pydantic arguments → store reconciliation, one narrow retry, explicit deterministic fallback → `render_triage_report`. Plus `output_type` (release notes), `subagent()` (duplicate auditor), sessions per repository, runtime + project memory, an approval-gated `propose_label`, `runtime_posture` / `tool_inventory_report` diagnostics and `AgentRunResult.stats`.

**Building-block findings (top 5 of 10 probes)**
1. `task_update` is required by the entry contract and forbidden by `@tool` (`extra="forbid"`); an invalid value silently discards the call, and declaring the argument is refused as reserved (P07/P10, critical, new). Workaround shipped, patch proposed.
2. `forced_tools` also shortlists the toolset — 7 registered tools become 1 in the request (P08).
3. A missing `default_channel` fails the turn even in `warn` mode (P02).
4. A rejected turn binds that session id to an empty channel for good (P03).
5. The `output_type` schema is never described to the model (P09).

Also measured: six model calls for a one-tool turn, and the tool schemas counted twice in the prompt.

**Checks run**
- `pytest -q` → 18 offline tests pass (no model, no network).
- `probes/run_probes.py` → 10 probes in ~10 s, six confirmed defects; same verdicts on `openminion==0.1.24`.
- `make demo` → real model-backed triage on the bundled 2026-12-02 snapshot (12 issues, 8 merged PRs) with no API key.

**Notes**
- Portal / Gemma4 were not available to this builder: the preset is included and explicitly marked untested.
- The free tier caps a prompt at 16,000 characters, so the demo triages one issue per turn; `--limit 8 --batch-size 5` works unchanged on a larger-context provider.
- Everything in `apps/issue-radar/` is documentation; the source lives in the linked public repository.
