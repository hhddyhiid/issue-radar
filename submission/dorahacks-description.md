# DoraHacks submission — Issue Radar

**Hackathon:** Cortensor Hackathon #5 — OpenMinion 0.1 Python SDK
**Project:** Issue Radar — a repeatable issue-triage and release-notes agent for maintainers

## One line

Issue Radar turns OpenMinion's 179 open GitHub issues into a maintained triage
table — category, severity, area, duplicate candidate, and a ready reply — in one
bounded SDK turn, then remembers every decision so the next run only looks at what
changed.

## What it does

- Fetches open issues (public GitHub API, cached), filters out pull requests, and
  keys every decision by `(repo, issue, issue.updated_at)` in SQLite.
- Gives an OpenMinion agent one typed tool, `submit_triage`, whose arguments are a
  list of `TriageDecision` Pydantic models. The agent gets compact briefs plus
  deterministic TF-IDF duplicate candidates, and calls the tool once per batch.
- Verifies the batch after the turn: missing issues get one narrow retry, and only
  then a transparent deterministic fallback (`source=fallback`, confidence 0.15).
- Renders `artifacts/triage-<run>.md` (severity table, P0/P1 replies, duplicates,
  run statistics) and a JSON artifact with the full tool-call log.
- Drafts release notes from merged PRs with a second agent (`output_type`).
- Offers a bounded `subagent()` duplicate auditor and an approval-gated
  `propose_label` tool (never writes to GitHub).

## Why it is useful to OpenMinion / Cortensor builders

The repository it triages is the SDK under test. The labels it suggests
(`bug/feature/docs`, `P0–P3`, `runtime/providers/tools/config/brain`) match the
maintainers' own taxonomy, and the run report is designed to be read with coffee.
The same pattern applies to any Cortensor builder maintaining a repo: the agent is
a template for “read a queue, decide, record, report”.

## OpenMinion 0.1 usage

`APIRuntime.from_config_path` · `Agent` · `@tool` with nested Pydantic args ·
`output_type` (`ReleaseNotes`, `DuplicateVerdict`) · sessions (stable per repo,
isolated per batch) · runtime memory + project memory · `subagent` · `Handoff` ·
action policy and `approval_callback` · `runtime_posture` / `tool_inventory_report`
diagnostics · `AgentRunResult.stats` for the run record.

## Building-block findings (top 5 of 10 probes)

1. **`task_update` is required and forbidden (critical, new).** The runtime injects
   `task_update` into entry tool schemas and tells the model to send it; `@tool`
   uses `extra="forbid"`, so the call fails. Declaring the argument is refused as
   reserved, and an invalid value silently discards the whole call (P07, P10).
   Workaround shipped; patch proposed.
2. **`forced_tools` also shortlists the toolset (P08).** Seven registered tools →
   one in the request; the model cannot look anything up after the forced call.
3. **Missing `default_channel` fails the turn even in `warn` mode (P02, #874).**
4. **A rejected turn poisons the session id (P03, new).** After fixing the config,
   the same `session_id` raises “belongs to channel '', not 'console'”.
5. **`output_type` schema is never sent to the model (P09, #853).**

Plus: 6 model calls for a one-tool turn, 2× tool-schema cost in the prompt, and
opaque provider errors. Full detail: `docs/BUILDING_BLOCKS_TESTED.md`,
`docs/WHAT_WE_LEARNED.md`.

## Demo

- **Video (1 min 32 s):** https://check.amerb.com/issue-radar/demo.mp4 — one unedited
  `./scripts/demo.sh --limit 1` run on the free tier (model waits compressed on
  screen), the report it wrote, and the probe suite. The 413 in the middle is the
  free tier's 16,000-character cap hitting the post-turn self-check after the
  decision was already stored; the report says so.
- **Public repository:** https://github.com/hhddyhiid/issue-radar

## Reproducibility

```bash
python3.11 -m venv .venv && .venv/bin/pip install -e .
make demo            # no API key: free OpenAI-compatible endpoint + throttle proxy
.venv/bin/pytest -q  # 18 offline tests
PYTHONPATH=src:probes .venv/bin/python probes/run_probes.py   # 10 probes, ~10 s
```

The bundled `examples/snapshot.json` contains 12 real issues and 8 merged PRs
captured on 2026-12-02, so the demo runs offline and deterministically. Any
OpenAI-compatible provider (Cortensor Portal, OpenAI, Groq, Ollama) can replace the
free endpoint by editing `config/agents.json`.

## Honest limitations

- **Cortensor Portal / Gemma4 were not available** to this builder; the preset and
  config are included and the integration is a two-line change for someone with a
  key. No claim of Portal testing is made.
- The free tier caps a request at 16,000 characters, so the demo batch is two
  issues per turn. With a larger-context provider, `--limit 8` and
  `--batch-size 5` work unchanged.
- Post-turn self-checks (judge/reflect) can hit that cap after the decisions are
  stored; the report says so instead of hiding it.

## Links

- Public repository: https://github.com/hhddyhiid/issue-radar
- Demo video (1 min 32 s): https://check.amerb.com/issue-radar/demo.mp4
- Building blocks tested: https://github.com/hhddyhiid/issue-radar/blob/main/docs/BUILDING_BLOCKS_TESTED.md
- What we learned: https://github.com/hhddyhiid/issue-radar/blob/main/docs/WHAT_WE_LEARNED.md
- Patch proposal for the `task_update` collision: https://github.com/hhddyhiid/issue-radar/blob/main/docs/PATCH_PROPOSAL.md
