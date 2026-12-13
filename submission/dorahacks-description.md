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
- Drafts release notes from merged PRs with a second agent and a typed
  `submit_release_notes` tool.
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

## Building-block findings (10 probes, re-verified on 0.1.22 / 0.1.24 / 0.1.25 / 0.1.26)

Five confirmed-bug verdicts on 0.1.22 and 0.1.24; three still reproduce on 0.1.25 and on
0.1.26, because two were fixed upstream in 0.1.25. Every result is stored with the
release it came from.

1. **An imperfect optional `task_update` throws away a correct tool call (P10, #719).**
   The model volunteers `task_update` (`operation: start` without a resolved
   `objective`, or a `user_quote` that does not match the latest message); the runtime
   validates it before the tool, answers "I could not safely update the task
   conditions…", and the tool never runs. Measured with three variants of one turn:
   omitted → tool ran, valid → tool ran, invalid → dropped.
2. **`output_type` schema is never sent to the model (P09, #853).**
3. **Two `@tool`s may share one name and silently shadow each other (P04, #918).**

Fixed in 0.1.25, kept in the record with the failing verdicts on 0.1.22/0.1.24:
missing `default_channel` refused the turn even in `warn` (P02, #874 — PR #864), and a
rejected turn poisoned the session id for good (P03).

Rough edge, not a defect: the `task_update` contract is stated three ways (the entry
instruction asks for it, `@tool`'s `extra="forbid"` excludes it, declaring it is
refused as a reserved argument). A real turn carrying a valid `task_update` runs fine —
the runtime repairs the payload — so the cost is diagnoseability.

Plus: 6 model calls for a one-tool turn, 2× tool-schema cost in the prompt, opaque
provider errors, a 1,600-character memory capsule that truncates silently. Full
detail: `docs/BUILDING_BLOCKS_TESTED.md`, `docs/WHAT_WE_LEARNED.md`.

## Demo

- **Video (1 min 32 s):** https://check.amerb.com/issue-radar/demo.mp4 — one unedited
  `./scripts/demo.sh --limit 1` run on the free tier (model waits compressed on
  screen), the report it wrote, and the probe suite. The 413 in the middle is the
  free tier's 16,000-character cap hitting the post-turn self-check after the
  decision was already stored; the report says so.
- **Public repository:** https://github.com/hhddyhiid/issue-radar

## Reproducibility

```bash
python3.11 -m venv .venv && .venv/bin/pip install -e ".[dev]"
make demo-offline    # ~10 s, no network, no key: scripted model + bundled snapshot
make demo            # 4-6 min, no API key: free OpenAI-compatible endpoint + throttle proxy
.venv/bin/pytest -q  # 23 offline tests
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
- The free tier caps a request at 16,000 characters, so on it the workflow runs one
  issue per turn — the recorded demo is `--limit 1`. With a larger-context provider,
  `--limit 8` and `--batch-size 5` are the intended settings; that configuration has
  not been run here.
- Post-turn self-checks (judge/reflect) can hit that cap after the decisions are
  stored; the report says so instead of hiding it.

## Links

- Public repository: https://github.com/hhddyhiid/issue-radar
- Demo video (1 min 32 s): https://check.amerb.com/issue-radar/demo.mp4
- Building blocks tested: https://github.com/hhddyhiid/issue-radar/blob/main/docs/BUILDING_BLOCKS_TESTED.md
- Security boundary / threat model: https://github.com/hhddyhiid/issue-radar/blob/main/docs/SECURITY.md
- What we learned: https://github.com/hhddyhiid/issue-radar/blob/main/docs/WHAT_WE_LEARNED.md
- Patch proposal for the `task_update` discard: https://github.com/hhddyhiid/issue-radar/blob/main/docs/PATCH_PROPOSAL.md
