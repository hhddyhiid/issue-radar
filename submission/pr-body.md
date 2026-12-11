[Hackathon #5] feat(apps): add issue-radar (v1.0.0, MIT, openminion 0.1.22–0.1.25 verified)

## Summary

Adds `apps/issue-radar` (`v1.0.0`, MIT, built on the OpenMinion 0.1 SDK; the 23 offline
tests and the ten probes were re-run on `0.1.22`, `0.1.24` and `0.1.25`, each result
recorded with the release it came from) for **Cortensor Hackathon #5**.

- **Public repository:** https://github.com/hhddyhiid/issue-radar
- **Demo video (1 min 32 s):** https://check.amerb.com/issue-radar/demo.mp4 — the
  same file is committed in this PR at `apps/issue-radar/demo/issue-radar-demo.mp4`
- **DoraHacks build:** https://dorahacks.io/build/52977
- **Building Blocks Tested:** `apps/issue-radar/docs/BUILDING_BLOCKS_TESTED.md`
- **What We Learned:** `apps/issue-radar/docs/WHAT_WE_LEARNED.md`
- **Security boundary / threat model:** `apps/issue-radar/docs/SECURITY.md`
- **Patch proposal for the `task_update` discard:** `apps/issue-radar/docs/PATCH_PROPOSAL.md`
- **Running it:** two commands, no key and no network — `pytest -q` (23 tests) and `PYTHONPATH=src:probes python probes/run_probes.py` (10 probes); both are green on Python 3.11/3.12 against openminion 0.1.22 and 0.1.25

The full source, tests, probes and recorded evidence are inside
`apps/issue-radar/`, so the app can be read and run from this repository without
leaving GitHub.

**Verifying in three steps (~2 minutes, no API key):** `git clone
https://github.com/hhddyhiid/issue-radar && cd issue-radar`, then
`python3.11 -m venv .venv && .venv/bin/pip install -e ".[dev]"`, then
`.venv/bin/pytest -q` and `PYTHONPATH=src:probes .venv/bin/python probes/run_probes.py`.
The probe command prints one verdict per building block and stores the `openminion`
version next to the results.

---

## What It Does

Issue Radar turns a repository's open issues into a maintained triage table —
category, severity, area, duplicate candidate and a ready reply — in one bounded
SDK turn, records every decision in SQLite keyed by
`(repo, issue, issue.updated_at)`, and renders a Markdown report a maintainer can
act on. A second agent drafts release notes from merged PRs. The next run only
looks at issues that changed.

1. Fetches open issues from the public GitHub API (cached, filters out PRs) and
   keys each decision by the issue revision.
2. Gives one agent one typed tool, `submit_triage`, whose argument is a list of
   `TriageDecision` Pydantic models; the prompt carries compact briefs plus
   deterministic TF-IDF duplicate candidates.
3. Reconciles the batch after the turn: missing issues get one narrow retry, then
   a transparent deterministic fallback (`source=fallback`, confidence `0.15`).
4. Renders `artifacts/triage-<run>.md` / `.json` (severity table, P0/P1 replies,
   duplicates, run statistics, tool-call log) and drafts
   `artifacts/release-notes-<version>.md`.
5. Offers a bounded `subagent()` duplicate auditor and an approval-gated
   `propose_label` tool; nothing writes to GitHub.

---

## OpenMinion 0.1 SDK Workflow

`APIRuntime.from_config_path` → `Agent(...)` + `run()` → one typed tool
(`submit_triage`) whose arguments are Pydantic models, built through the SDK's
`ToolDecl`/`ToolFamilySpec` contract with runtime control keys stripped → store
reconciliation, one narrow retry, explicit fallback → `render_triage_report`.

Plus `subagent()` (duplicate auditor), stable per-repository sessions, runtime +
project memory, action policy with `approval_callback`, `runtime_posture` /
`tool_inventory_report` diagnostics and `AgentRunResult.stats` for the run record.
`output_type` was probed (P09) and replaced by a typed tool argument, because the
schema is never described to the model (#853).

---

## Building Blocks Tested

Twelve blocks in the project's own table; the rows that carry findings are below.

| Block | What Issue Radar does | Verdict |
|---|---|---|
| `APIRuntime` + `Agent` loop | one runtime, two agents, per-batch sessions | works, but 6 model calls for a one-tool turn |
| `@tool` + typed args | triage/release tools with nested Pydantic args; `@tool` used directly for `propose_label` | **bug**: an invalid optional `task_update` discards the call (P10, #719); the contract is stated three ways (P07, rough) |
| `forced_tools` | evaluated, not used in production | **bug**: shortlists the whole toolset (P08) |
| `output_type` | attempted for release notes and duplicate verdict | **bug**: schema never sent to the model (P09, #853), so the app uses typed tool arguments instead |
| Sessions | stable per repo, isolated per batch | **bug on ≤0.1.24, fixed in 0.1.25**: a rejected turn poisoned the session id (P03) |
| Memory | SQLite decisions + runtime memory | rough: 1,600-char capsule, silent truncation |
| Action policy / approvals | `submit_triage` auto, `propose_label` asks a human | works |
| Delegation | `subagent()` duplicate auditor, verified live | rough: `Handoff` unbounded (#774) |
| Diagnostics | `runtime_posture`, `tool_inventory_report` | works, shapes undocumented |
| Config / profiles | `agents.json`, `default_channel`, action rules | **bug on ≤0.1.24, fixed in 0.1.25**: channel required even in `warn` (P02, #864) |
| Provider failures | 402/413 handling, retry, throttle proxy | rough: opaque `ProviderError` |
| Cortensor Portal | preset included, **not exercised** | not tested — no access |

Full table and reproduction commands: `apps/issue-radar/docs/BUILDING_BLOCKS_TESTED.md`.

---

## Findings (ten probes, re-verified on 0.1.22 / 0.1.24 / 0.1.25)

Six confirmed-bug verdicts on 0.1.22 and 0.1.24 (six distinct defects); **four still
reproduce on 0.1.25**, because two were fixed upstream between 0.1.24 and 0.1.25 — and
the suite now records which release each verdict came from
(`apps/issue-radar/evidence/probes/versions/`).

**Still reproducible on 0.1.25**

1. **An imperfect optional `task_update` throws away a correct tool call (P10, #719).**
   The model volunteers `task_update` (`operation: start` with no resolved `objective`,
   or a `user_quote` that does not match the latest message); the runtime validates it
   before the tool, answers “I could not safely update the task conditions…” and
   discards the tool call. Measured with three variants of one scripted turn: omitted →
   tool ran, valid → tool ran, invalid → dropped. That is the user-visible defect.
2. **`forced_tools` also shortlists the toolset (P08).** Seven registered tools become
   one in the request, so the model cannot look anything up after the forced call.
3. **`output_type`'s schema is never described to the model (P09, #853).**
4. **Two different `@tool` functions may share one name and silently shadow each other
   (P04, #918).**

**Fixed in 0.1.25 (kept in the record, with the failing verdicts on 0.1.22/0.1.24)**

- A missing `default_channel` refused the turn even in `warn` mode (P02, #874) — fixed
  by [PR #864](https://github.com/openminion/openminion/pull/864).
- A rejected turn bound that session id to `channel=''` for good (P03) — cured by the
  same change, since the turn no longer fails before the session is bound.

**Rough edges, not defects**

- The `task_update` contract is stated three ways: the entry instruction asks for it,
  `@tool`'s `extra="forbid"` args model excludes it, and a tool that *declares* it is
  refused before any model call (*“The selected tool uses the reserved entry argument
  task_update”*). We measured a real turn whose call carried a valid `task_update`: the
  runtime repairs the payload and the tool runs, so the cost is diagnoseability rather
  than a lost call (P07).
- Six model calls for a trivial one-tool turn; the tool schemas counted twice in the
  prompt; opaque `ProviderError` for 402/413; a 1,600-character memory capsule that
  truncates silently.

## Demo and Reproducibility

```bash
python3.11 -m venv .venv && .venv/bin/pip install -e .
make demo            # no API key: free OpenAI-compatible endpoint + throttle proxy
.venv/bin/pytest -q  # 23 offline tests, no model, no network (pass on 0.1.22, 0.1.24, 0.1.25)
PYTHONPATH=src:probes .venv/bin/python probes/run_probes.py   # 10 probes, ~10 s
```

The bundled `examples/snapshot.json` holds 12 real issues and 8 merged PRs
captured on 2026-12-02, so the demo runs offline and deterministically. Any
OpenAI-compatible provider (Cortensor Portal, OpenAI, Groq, Ollama) can replace
the free endpoint by editing `config/agents.json`.

The 1 min 32 s recording is one unedited `./scripts/demo.sh --limit 1` run on the
free tier (model waits compressed on screen and labelled), the report it wrote,
and the probe suite. The 413 in the middle is the free tier's 16,000-character cap
hitting the post-turn self-check after the decision was already stored; the report
says so.

---

## Submission checklist (from the hackathon page)

- [x] Public source repository and README with setup and run instructions — this
      repository plus https://github.com/hhddyhiid/issue-radar
- [x] Short explanation of the OpenMinion SDK workflow — above and
      `README.md` § "How the OpenMinion SDK is used"
- [x] One working example and a 1–5 minute demo video — `examples/`, `demo/`
- [x] Building Blocks Tested note — `docs/BUILDING_BLOCKS_TESTED.md`
- [x] What We Learned note with actionable product feedback —
      `docs/WHAT_WE_LEARNED.md`
- [x] Threat model / security boundary — `docs/SECURITY.md`

---

## Notes and limitations

- **Cortensor Portal / Gemma4 were not available to this builder.** The preset is
  included and explicitly marked untested; no claim of Portal testing is made.
- The free tier caps a prompt at 16,000 characters, so the demo triages one issue
  per turn; `--limit 8 --batch-size 5` works unchanged on a larger-context
  provider.
- Post-turn self-checks can hit that cap after decisions are stored; the report
  states it instead of hiding it.
- `Handoff` is evaluated but not wired: upstream #774 makes the delegated run
  unbounded.
