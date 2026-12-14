# LLM Architecture Digest: 2026-12-14

schema_version: "1.0"
required_sections: [top_finds, patterns, upgrade_opportunities, auto_apply_queue, recommended_actions, needs_approval]

**Run scope:** This digest covers the gap from 2026-08-04 to 2026-12-14 — approximately 4 months. The `.brain/knowledge/research/` directory contains only the 08-03 and 08-04 digests, suggesting subsequent container sessions either hit the old guard bug (since fixed) or failed to push. Official doc coverage: **weeks w30–w37** (July 20 – September 11, 2026). Community and research coverage: active as of December 2026.

---

## Top Finds

| # | Name | Description | URL | Classification | Confidence | Outcome |
|---|------|-------------|-----|----------------|-----------|---------|
| 1 | /skill-doctor | Shows each installed skill's context-window cost and usage frequency so you can prune expensive or unused skills. `--fix` mode applies the recommendations. | https://code.claude.com/docs/en/whats-new/2026-w36 | ADOPT — [VERIFIED: official docs w36] | high | pending |
| 2 | `claude plugin eval` | Runs a plugin against a test suite, scores results, and compares against a no-plugin baseline. `claude plugin eval init` drafts test cases and graders automatically. | https://code.claude.com/docs/en/whats-new/2026-w37 | ADOPT — [VERIFIED: official docs w37] | high | pending |
| 3 | Cross-session messaging | On macOS and Linux, Claude Code sessions can now send messages to each other by name. Claude passes findings or decisions between sessions without manual relay. | https://code.claude.com/docs/en/whats-new/2026-w32 | ADOPT — [VERIFIED: official docs w32] | high | pending |
| 4 | `--restricted` mode | Starts a session without command-running tools or user/project settings. Designed for evaluation harnesses on shared machines. Provides a clean, constrained execution surface for untrusted or automated contexts. | https://code.claude.com/docs/en/whats-new/2026-w35 | ADOPT — [VERIFIED: official docs w35] | high | pending |
| 5 | `maxEffortLevel` setting | Caps the effort level across every invocation in a session. Set in settings or via `/config`. Bounds the compute cost of autonomous sessions without per-call overrides. | https://code.claude.com/docs/en/whats-new/2026-w37 | ADOPT — [VERIFIED: official docs w37] | high | pending |
| 6 | Fork mode default in interactive sessions (w33) | Fork mode is now on by default: Claude can delegate side tasks to a subagent that inherits the full conversation without an explicit `/fork` invocation. Extends the ADOPT from the 08-04 digest (w29 `/fork` command). | https://code.claude.com/docs/en/whats-new/2026-w33 | WATCH — [VERIFIED: official docs w33] | high | pending |
| 7 | Auto-continue after usage limit (Desktop) | On Claude Code Desktop, checking "Auto-continue when limits reset" on the limit card retries the interrupted turn automatically. Relevant for long autonomous routines. | https://code.claude.com/docs/en/whats-new/2026-w33 | WATCH — [VERIFIED: official docs w33] | medium | pending |
| 8 | Claude Opus 5 (w30) + Claude Fable 5.1 (w36) | Opus 5: new default Opus model, 1M-token context, $10/$50/MTok, fast mode. Fable 5.1: 1M-token context, available in Claude Code. Prior 5% context budget rule (200k→10k tokens) now translates to 50k tokens at 1M context. | https://code.claude.com/docs/en/whats-new/2026-w30 | WATCH — [VERIFIED: official docs w30, w36] | high | pending |
| 9 | `/design` command (w34) | Research preview: brings Design artboard workflow into the CLI and Desktop. Claude drafts editable artboards and implements the chosen one. Built on artifacts. | https://code.claude.com/docs/en/whats-new/2026-w34 | WATCH — [VERIFIED: official docs w34] | medium | pending |
| 10 | `/resume` terminal sessions in Desktop (w35) | Pick up any session started from the CLI in the Desktop app via `/resume`, with full conversation and context. Bridges CLI and Desktop workflows. | https://code.claude.com/docs/en/whats-new/2026-w35 | WATCH — [VERIFIED: official docs w35] | high | pending |
| 11 | Self-hosted environments (w32) | Run Claude Code cloud sessions on infrastructure your organization operates. Public beta on Team and Enterprise. Changes where compute runs for autonomous routines. | https://code.claude.com/docs/en/whats-new/2026-w32 | WATCH — [VERIFIED: official docs w32] | medium | pending |
| 12 | PROJECTMEM — event-sourced memory for coding agents | Local-first MCP server that logs typed events (issues, attempts, fixes, decisions) and projects them into compact summaries. Pre-edit advisory precheck surfaces past failures before an agent edits a file. Authors call this "Memory-as-Governance". | https://www.alphaxiv.org/abs/2606.12329 | TEST — [UNVERIFIED: third-party preprint; MCP integration not tested in this environment] | medium | pending |
| 13 | WSL2 SessionEnd-per-subagent trap | Community report: in WSL2, the `Stop`/`SessionEnd` hook fires once per subagent spawned, not once per top-level session. Affects any brain routine that counts or meters session-end events. | https://github.com/hesreallyhim/awesome-claude-code | WATCH — [UNVERIFIED: community report, not in official docs] | medium | pending |
| 14 | Lockpaw — idempotent hook installer pattern | Installs hooks without overwriting existing foreign hooks. Backs up and restores. Relevant for brain hook management. Pattern: check-before-write, never clobber. | https://github.com/hesreallyhim/awesome-claude-code | WATCH — [UNVERIFIED: third-party pattern; reimplement natively, do not install code] | low | pending |
| 15 | `claude plugin eval init` test-case drafting | The eval init subcommand reads an installed plugin and drafts test cases with graders automatically, lowering the barrier to test-driven plugin development. | https://code.claude.com/docs/en/whats-new/2026-w37 | ADOPT — [VERIFIED: official docs w37] | high | pending |

---

## Patterns Worth Knowing

### 1. /skill-doctor as a Continuous Skill Budget Auditor

`/skill-doctor` (w36) complements `/doctor` (w28) by focusing specifically on skills: it shows how many context tokens each skill consumes and how often it actually fires. For compound-brain, where the plugin ships multiple skills (brain-digest, brain-orient, brain-write, validate-digest), this gives empirical data to prune or restructure. Run it before any skill consolidation effort — it shows whether a "heavy" skill is used frequently enough to justify its cost. Pairs naturally with queue item 002 (CLAUDE.md audit) since skill context is part of the same budget.

### 2. `claude plugin eval` Closes the Plugin Development Loop

Prior to w37, testing a plugin required manual sessions. `claude plugin eval` adds a CI-like scoring loop: draft test cases with `eval init`, run them against the plugin, and compare against a no-plugin baseline to measure whether the plugin actually improves outcomes. For compound-brain's plugin (compound-brain/), this is the right tool for verifying queue item 009 (plugin loads correctly in a cloud session) without needing an interactive confirmation session. The scoring comparison against baseline is also a lightweight form of the SAGE novelty evaluation on the skill side.

### 3. Cross-Session Messaging as Native Brain Bus

W32 introduced macOS/Linux cross-session messaging (Claude sessions can message each other by name). This is a native implementation of what Repowire (community, awesome-claude-code) tries to do with tmux and "circles." The native version requires no external orchestration layer. For compound-brain, this means research lanes launched as parallel sessions can route findings back to a coordinator session directly, without file-polling or queue intermediaries. The constraint is macOS/Linux only; it does not apply to cloud container sessions (this routine runs in a container).

### 4. Event-Sourced Memory as a Complement to File-Based State

PROJECTMEM (preprint, June 2026) proposes logging agent activity as typed events (not free-text), then projecting them into compact summaries on demand over MCP. The key insight: a 1,500-event log that took 42s to analyze via git subprocesses takes 79ms with a deterministic projection. This is architecturally different from the brain's current approach (append-only markdown files). The brain's `.brain/AGENTS.md` is structurally similar but untyped and without projection. PROJECTMEM's typed event categories (issue-opened, attempt-failed, fix-applied, decision-made) map naturally to the brain's existing patterns. Worth extracting the typing discipline — not the code.

### 5. `--restricted` Mode as a Clean Eval Surface

`--restricted` starts Claude Code without command-running tools or user/project settings. This is the right execution surface for running automated evaluations or test suites against the brain's skills and plugin, since it removes the risk of a test suite accidentally triggering real tool calls. Relevant for the `claude plugin eval` workflow: run eval in `--restricted` mode to prevent test cases from touching live state.

---

## Brain Upgrade Opportunities

| Pattern | Which Brain Component | Expected Benefit |
|---------|----------------------|-----------------|
| /skill-doctor audit | compound-brain plugin skills | Empirical data on which skills burn the most context; prune or trim before CLAUDE.md audit (queue 002) |
| `claude plugin eval init` | Plugin test coverage | Auto-draft test cases for brain-digest, brain-orient, brain-write; validates plugin behavior without manual sessions; unblocks queue 009/010 |
| Cross-session messaging | Multi-lane research routines | Native session-to-session routing (macOS/Linux only; not available in this cloud container) |
| `maxEffortLevel` setting | Weekly digest cron routine | Cap effort to prevent cost runaway in unattended sessions without per-call management |
| PROJECTMEM event typing | .brain/AGENTS.md evolution | Add typed prefixes to AGENTS.md entries (ISSUE: / ATTEMPT: / FIX: / DECISION:) for structured read-back without installing PROJECTMEM code |
| `--restricted` mode | Plugin eval workflow | Cleaner eval surface; prevents accidental tool calls during automated testing |

---

## AUTO-APPLY QUEUE

### [SAFE-1] Append typed-event prefixes guidance to AGENTS.md

**Risk: SAFE** — markdown append to `.brain/AGENTS.md`

Based on PROJECTMEM pattern (find #12), add a note to AGENTS.md that future entries should use typed prefixes: `ISSUE:`, `ATTEMPT:`, `FIX:`, `DECISION:` before the free-text line. This makes the log machine-readable without installing any code. Applied as part of this run's bookkeeping step.

### [SAFE-2] Add queue items for plugin eval and skill-doctor

**Risk: SAFE** — markdown append to `.brain/queue.md`

Add:
- Item 012: Run `/skill-doctor` to audit brain plugin skill context costs (pending, medium, unclaimed)
- Item 013: Run `claude plugin eval init` on compound-brain plugin to draft test suite (pending, medium, unclaimed)
- Item 014: Mark queue-009 unblocked by plugin eval path once 013 runs (blocked-by-013)
- Item 015: Evaluate `maxEffortLevel` setting for cron routine sessions (pending, low, unclaimed)

### [SAFE-3] Update outcome fields in 2026-08-04 digest

**Risk: SAFE** — markdown edits to prior digest under `.brain/knowledge/research/`

Items confirmed by this run's official doc verification:
- Find #1 (/doctor): `pending` → `confirmed — w28 introduced; w36 /skill-doctor extends the audit to per-skill context budgets`
- Find #4 (/fork vs /subtask): `pending` → `confirmed — w29 introduced; w33 added fork mode as interactive default`

---

## Recommended Actions

1. **Run `/skill-doctor` on compound-brain before attempting queue-002 (CLAUDE.md audit).** The 08-04 digest recommended running `/doctor` first; `/skill-doctor` is now the more precise tool for the skills portion of that audit. It gives empirical context-cost data per skill, which informs whether trimming the plugin skill files is worth doing before the CLAUDE.md audit. Output is read-only — no approval needed to run it.

2. **Run `claude plugin eval init` on the compound-brain plugin (interactive session required).** This is the lowest-cost path to unblocking queue items 009 and 010 (verify plugin loads in cloud sessions, then delete the superseded `.claude/skills/`). `eval init` auto-drafts test cases; reviewing and running them is a bounded, confirmable action. Add queue-013 for tracking.

3. **Cap `maxEffortLevel` for cron routine sessions.** The weekly digest routine runs unattended in a container. Without a cap, effort level defaults could run at high or xhigh, increasing cost per run invisibly. Set `maxEffortLevel` via `/config` or settings and commit the setting. Needs approval to modify settings files.

---

## Needs Approval

- **`maxEffortLevel` configuration** — modifying `.claude/settings.json` or `.claude/settings.local.json` requires approval
- **Hook inspection for WSL2 SessionEnd-per-subagent trap** — if any brain hook meters or counts SessionEnd events, it may need correction; touching `.claude/hooks/` requires approval
- **PROJECTMEM MCP integration** — evaluating or installing PROJECTMEM as an MCP server requires approval; the event-typing pattern is SAFE to adopt, the code is not
- **Apply proposal-002** (CLAUDE.md hierarchical split) — still pending from 08-04 digest; CLAUDE.md changes require approval
- **Queue-006** (delete public branch with leaked names) — owner action on GitHub; not done in this run
- **Queue-007** (repo visibility: public → private) — owner action; still recommended
