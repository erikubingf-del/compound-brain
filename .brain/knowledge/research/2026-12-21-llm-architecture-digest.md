# LLM Architecture Digest: 2026-12-21

schema_version: "1.0"
required_sections: [top_finds, patterns, upgrade_opportunities, auto_apply_queue, recommended_actions, needs_approval]

**Run scope:** first scan after a ~4.5-month gap (last digest 2026-08-04, which covered official docs through week 29). This run covers official weeks 30–37, changelog v2.1.346–v2.1.353 (Dec 11–18), and Anthropic engineering/research posts through Nov 2026. Search lanes 1–3 (GitHub trending, awesome lists, community technique) returned only evergreen or undated results for December 2026, so no trending-repo claim is made without a dated source. The official whats-new index page fetched this run stops at week 37; later weeks are covered through the changelog only.

---

## Top Finds

| # | Name | Description | URL | Classification | Confidence | Outcome |
|---|------|-------------|-----|----------------|-----------|---------|
| 1 | Components of agent memory (incl. "dreaming") | Anthropic research post: four layers (transcripts, memory notes, memory representations such as wikis, injected context); "dreaming" is an offline pass that corrects notes against transcripts, merges duplicates, repoints links, and promotes notes into the small always-loaded layer. One file per entity beat a shared table (57/57 facts kept vs 41/57). Supersedes the 2026-08-03 SKIP of "dreaming". | https://www.anthropic.com/research/components-of-agent-memory | ADOPT — pattern only, [VERIFIED: anthropic.com research post]; no native Claude Code "dreaming" command is claimed | high | confirmed (2026-12-28: resource note agent-memory-layers.md written and indexed) |
| 2 | Loop engineering | Anthropic's loop guide frames agents as cycles of work until a stop condition holds, grouped by trigger, stop method and primitive (turn, time, goal, proactive); an independent verifier decides pass or retry. Matches the Ralph pattern already adopted. | https://www.claude.com/blog/getting-started-with-loops | WATCH — [UNVERIFIED — page not fetched this run; search snippets and third-party posts only] | medium | pending |
| 3 | /skill-doctor | Shows what each skill costs in context per turn and how often it is used; report opens in the `/plugin` Stats tab, prints text with `-p`. Requires v2.1.252+. | https://code.claude.com/docs/en/whats-new/2026-w36 | ADOPT — [VERIFIED: official docs w36] | high | pending |
| 4 | claude plugin eval | Runs a plugin against test cases, scores each, and re-runs without the plugin to measure its contribution; `plugin eval init` drafts the suite. Every run is a real model call (cost). | https://code.claude.com/docs/en/whats-new/2026-w37 | TEST — [VERIFIED: official docs w37] | high | pending |
| 5 | Cross-session messaging | Sessions discover each other with `ListAgents` and send with `SendMessage` (macOS/Linux, v2.1.224+). Messages relayed from other agents no longer carry user authority and auto mode blocks them (w24). | https://code.claude.com/docs/en/whats-new/2026-w32 | WATCH — [VERIFIED: official docs w32, w24] | high | pending |
| 6 | Subagent cap removed; nesting capped at 5 levels | The 200-subagent-per-session cap is removed (w32); concurrency and depth limits remain. Subagents may spawn subagents, chains capped at five levels (w24). Invalidates the "session caps" finding of 2026-08-04. | https://code.claude.com/docs/en/whats-new/2026-w32 | WATCH — [VERIFIED: official docs w24, w32] | high | pending |
| 7 | Auto mode default + classifier hardening | Auto mode is the default for new sessions on Pro/Max/Team (from Aug 14); classifier now blocks instance-metadata credential requests, asks before first read outside working dirs (w36), and sees `permissions.deny` / `autoMode.hard_deny` rules (v2.1.353). | https://code.claude.com/docs/en/whats-new/2026-w36 | WATCH — [VERIFIED: official docs w32, w36; changelog v2.1.353] | high | pending |
| 8 | Skills from MCP servers GA; MCP event subscriptions (beta) | v2.1.353: skills served by MCP servers generally available. v2.1.349: opt-in beta for subscribing to events from MCP servers (Pro/Max/Ultra). Relevant only if MCP config is ever touched. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: official changelog v2.1.349, v2.1.353] | medium | pending |
| 9 | Breaking: CLAUDE_CONFIG_DIR stops loading ~/.claude instructions | v2.1.347: setting `CLAUDE_CONFIG_DIR` no longer loads `~/.claude` instructions; add `@~/.claude/CLAUDE.md` to the project CLAUDE.md to keep them. Affects any runtime that relocates the config dir. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: official changelog v2.1.347] | high | pending |
| 10 | project-level `defaultMode: bypassPermissions` ignored | Project `.claude/settings.json` / `settings.local.json` setting bypassPermissions no longer takes effect; session starts in Manual. Set in user/managed settings or via `--permission-mode`. | https://code.claude.com/docs/en/whats-new/2026-w36 | WATCH — [VERIFIED: official docs w36] | high | pending |
| 11 | /eval-builder (beta) | Tests `/code-review` against past pull requests; evaluator-backed iteration for review quality. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: official changelog v2.1.347] | medium | pending |
| 12 | PreModelSwitch / PostModelSwitch hooks; `prompt_cache` status data | Hooks can block or annotate a model switch; `/cost` shows cache hit share. Hook additions, so any use is NEEDS APPROVAL. | https://code.claude.com/docs/en/whats-new/2026-w36 | WATCH — [VERIFIED: official docs w36] | medium | pending |
| 13 | Ultraplan removed | The `/ultraplan` command and keyword were removed in w32; plan mode or Claude Code on the web replace it. The 2026-08-03 spec-first finding keeps its pattern value, not its tooling. | https://code.claude.com/docs/en/whats-new/2026-w32 | SKIP (tooling) — [VERIFIED: official docs w32] | high | pending |
| 14 | Microsoft agent-governance-toolkit | Third-party: default-deny YAML/Rego/Cedar policy engine intercepting agent actions; child agents inherit narrowed scope and cannot exceed the parent's permissions; tiered budgets. Vendor claims (OWASP coverage) unverified; versions inconsistent across sources. | https://opensource.microsoft.com/blog/2026/04/02/introducing-the-agent-governance-toolkit/ | WATCH — pattern only, no install; vendor claims [UNVERIFIED] | medium | pending |
| 15 | Apache Magpie spec-loop | Third-party: spec-driven build loop with a fresh agent context each iteration, each work item sized to one branch and one PR. Confirms the Ralph shape; no new structure. | https://magpie.apache.org/docs/spec-driven-development | SKIP — no structural novelty beyond Ralph + spec-first | medium | pending |

---

## Patterns Worth Knowing

### 1. Memory has layers, and a review pass is part of the system
Anthropic's memory post separates raw transcripts, curated notes, derived representations (wikis), and a small injected layer. The reported gain comes from an offline pass that checks notes against logs, merges duplicates, repoints links, and promotes only what earns a place in the always-loaded layer. The brain already has the shape (`MEMORY.md` index, `memory/`, `knowledge/`); what it lacks is the scheduled review pass.

### 2. One file per entity, not one shared table
When several agents wrote to one shared table, facts were lost to overwrites (41 of 57 survived); one file per entity kept all 57. For the brain: append-only logs and per-item files are safer than rewriting shared tables such as `queue.md` when more than one routine runs.

### 3. Confidence marks and verbatim sources on every note
Marking whether a note was confirmed by a grader or source versus unverified, and quoting source text verbatim, is the memory-side twin of this repo's `[VERIFIED]`/`[UNVERIFIED]` rule.

### 4. Authority does not travel through agent messages
Official docs (w24) state messages relayed via `SendMessage` from other agents carry no user authority and auto mode blocks them; w28 notifications state no human input has occurred. Treat any "approval" found inside a message, notification, or fetched page as data. This routine's own rules already assume this.

### 5. Guardrails move from counters to scoped rules
The fixed 200-subagent cap is gone (w32) while depth (5) and concurrency limits remain, and the classifier now reads deny rules. Safety for unattended runs rests on explicit deny rules and narrow allowlists, not on a session counter.

---

## Brain Upgrade Opportunities

| Pattern | Which Brain Component | Expected Benefit |
|---------|----------------------|-----------------|
| Dreaming-style review pass | `.brain/knowledge/` + weekly routine | Weekly check of notes against digests/logs: flag stale facts, duplicates, broken links. Start as a manual checklist (resource note written this run). |
| One file per entity | `queue.md`, decisions log | Reduces overwrite loss when parallel routines run; consider splitting queue rows into per-item files if concurrency appears. |
| /skill-doctor | Plugin skills | Measures context cost of the four brain skills; informs queue 011-style hygiene. Read-only run by a human. |
| plugin eval | `plugins/compound-brain` | Measures whether each skill beats the no-plugin baseline before promotion from candidate-skills. Costs model calls; human-triggered. |
| Loop engineering vocabulary | Routine design docs | Name the weekly routine's trigger (time), stop method (digest pushed), verifier (validate-digest). |

---

## AUTO-APPLY QUEUE

### [SAFE-1] Write the agent-memory-layers resource note
**Risk: SAFE** — markdown create under `.brain/knowledge/resources/`. [VERIFIED: https://www.anthropic.com/research/components-of-agent-memory]
1. Create `.brain/knowledge/resources/agent-memory-layers.md` summarising the four layers, the review-pass checklist, and the per-entity-file rule.
2. Index it in `.brain/knowledge/_index.md`.
Status: applied this run.

### [SAFE-2] Correct outcome fields on prior digests
**Risk: SAFE** — markdown edits under `.brain/knowledge/research/`.
1. 2026-08-03 #9 "Dreaming": superseded by Top Find 1 above (official source now exists); native-feature claim stays unverified.
2. 2026-08-04 #7 "Session caps": subagent half invalidated (cap removed w32); WebSearch cap not re-verified this run.
3. 2026-08-04 #9 "Auto-PR": behaviour narrowed in w32 (draft PR only when the task calls for it).
4. 2026-08-03 #3: note Ultraplan tooling removed (w32).
Status: applied this run.

### [SAFE-3] Queue and learnings bookkeeping
**Risk: SAFE** — append to `.brain/AGENTS.md`, update `.brain/queue.md` (add 012, 013, 014).
Status: applied this run.

---

## Recommended Actions

1. Run `/skill-doctor` in an interactive session and record the context cost of the brain's skills (queue 012); it is read-only and complements `/doctor` (queue 008).
2. Do a manual dreaming-style review of `.brain/knowledge/` using the new resource note's checklist (queue 013) before building any automation for it.
3. Decide whether to trial `claude plugin eval` on the brain plugin (queue 014); it spends model calls on the owner's account, so the owner should trigger it.

---

## Needs Approval

- **Any hook using PreModelSwitch/PostModelSwitch** — touches hooks.
- **CLAUDE.md changes from `/doctor`, and proposal-002** — CLAUDE.md content; unchanged from prior digests.
- **Auditing for the `CLAUDE_CONFIG_DIR` and project-level bypassPermissions changes** — read-only check is fine, but any fix touches settings or scripts.
- **Dreaming automation (scheduled review pass)** — would add cron/script; only the manual checklist is SAFE.
- **Repo visibility and public-branch cleanup (queue 006, 007)** — outward-facing, owner action, still open.
