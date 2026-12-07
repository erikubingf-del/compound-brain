# LLM Architecture Digest: 2026-12-07

schema_version: "1.0"
required_sections: [top_finds, patterns, upgrade_opportunities, auto_apply_queue, recommended_actions, needs_approval]

**Run scope:** December 7 weekly research run. Sources: official Claude Code changelog (w30–w36), 4-lane WebSearch (GitHub trending, awesome-claude-code community, memory architecture research, official docs). Prior digests read: 2026-08-03, 2026-08-04 (15 findings each). Items already reported are not repeated here.

---

## Top Finds

| # | Name | Description | URL | Classification | Confidence | Outcome |
|---|------|-------------|-----|----------------|-----------|---------|
| 1 | /skill-doctor — Skill Usage Auditor | Shows context cost and usage frequency for every installed skill, so you can decide which to turn off. Every skill adds to context on every turn whether Claude uses it or not. Run `/skill-doctor` in interactive mode for the full report in Plugin Manager Stats tab, or `-p` for text output. | https://code.claude.com/docs/en/skills.md#find-unused-skills | ADOPT — [VERIFIED: official docs w36] | high | pending |
| 2 | Cross-Session Messaging | Sessions on the same machine can discover each other via `ListAgents` and exchange text with `SendMessage`. Claude can message another session on its own when a change in one session affects another. Available macOS/Linux, v2.1.224+. | https://code.claude.com/docs/en/cross-session-messaging.md | ADOPT — [VERIFIED: official docs w32] | high | pending |
| 3 | promptCacheTtl Setting | Set `promptCacheTtl: "1h"` in settings to keep a one-hour prompt cache on the main conversation when using an API key or cloud provider. `subagentPromptCacheTtl` controls subagents and other non-main-conversation requests. Directly controls cache economics for scheduled/cron sessions. | https://code.claude.com/docs/en/prompt-caching#choose-the-ttl-yourself | ADOPT — [VERIFIED: official docs w35] | high | pending |
| 4 | Subagent Resume via SendMessage | A subagent stopped at `maxTurns` now returns its output marked as partial, with a hint that the parent can continue it via `SendMessage`. Previously it appeared as complete when it was not — a silent truncation risk for autonomous routines. | https://code.claude.com/docs/en/sub-agents#resume-subagents | ADOPT — [VERIFIED: official docs w35] | high | pending |
| 5 | Restricted Mode (--restricted) | Starts Claude Code without command-running built-in tools (Bash, etc.). Designed for eval harnesses on shared machines. Also removes WebFetch, confines file tools to working dirs, and blocks `bypassPermissions` mode. Add tools back selectively with `--tools`. | https://code.claude.com/docs/en/cli-reference.md#cli-flags | WATCH — [VERIFIED: official docs w35] | high | pending |
| 6 | Subagent Per-Session Cap Removed | The 200-subagent-per-session cap is gone as of w32 (v2.1.220+). Concurrency and depth limits still apply. Prior digest (2026-08-04 #7) noted the cap as a runaway-loop safeguard; that safeguard is now only the concurrency/depth mechanism. | https://code.claude.com/docs/en/sub-agents.md#concurrent-subagent-limit | WATCH — [VERIFIED: official docs w32] | high | pending |
| 7 | Auto Mode Default (Pro/Max/Team) | Auto mode became the default permission mode for new sessions on Pro/Max/Team as of August 14. Auto-mode classifier calls no longer count toward usage limits. Prior to this, users had to opt in; now they opt out. | https://code.claude.com/docs/en/permission-modes.md | WATCH — [VERIFIED: official docs w32] | high | pending |
| 8 | /cost Prompt Cache Statistics | `/cost` now adds a `Prompt cache (main)` line: share of input tokens from cache, miss count, whether warm, and likely cause for the last miss. Status-line scripts get a matching `prompt_cache` object. Useful for diagnosing cache misses in long scheduled sessions. | https://code.claude.com/docs/en/costs#prompt-cache-statistics | WATCH — [VERIFIED: official docs w36] | medium | pending |
| 9 | PreModelSwitch / PostModelSwitch Hooks | Two new hook events: `PreModelSwitch` can block a model switch; `PostModelSwitch` can inject context after a switch. Useful for ensuring the right model is active in autonomous sessions that could otherwise be switched mid-run. | https://code.claude.com/docs/en/hooks#premodelswitch | WATCH — [VERIFIED: official docs w36] | high | pending |
| 10 | Self-Hosted Environments | Run Claude Code cloud sessions on your own infrastructure (public beta, Team/Enterprise). `claude self-hosted-runner` registers your machines as runners. Sessions launched from claude.ai/apps/CLI pick your environment and run inside your network. | https://code.claude.com/docs/en/self-hosted-environments-quickstart.md | WATCH — [VERIFIED: official docs w32] | high | pending |
| 11 | /resume in Desktop App | Type `/resume` in the Desktop app to pick up any CLI session by title, folder, or branch — full conversation and context intact. Bridges the CLI-to-Desktop workflow gap for sessions started in a terminal. | https://code.claude.com/docs/en/desktop.md#coming-from-the-cli | WATCH — [VERIFIED: official docs w35] | medium | pending |
| 12 | /usage Loops Breakdown | `/usage` now shows a Loops section: run count, total tokens, tokens per run, and last-run time for `/loop` and scheduled tasks consuming the most tokens. First native visibility into scheduled routine cost. | https://code.claude.com/docs/en/costs#plan-usage-breakdown | ADOPT — [VERIFIED: official docs w35] | high | pending |
| 13 | Ultraplan Removed from Claude Code | The `/ultraplan` command and `ultraplan` keyword were removed in w32. Official replacement: use plan mode or Claude Code on the web. Any skills or prompts that referenced `ultraplan` or the keyword silently become no-ops. | https://code.claude.com/docs/en/whats-new/2026-w32 | NOTE — [VERIFIED: official docs w32] | high | pending |
| 14 | Memory Tax — RAG Often Beats Dedicated Memory | A 2026 paper (arXiv 2610.34073) finds that many dedicated agent memory systems underperform naive RAG over raw history. Frames net memory value as (reorganization benefit) − (evidence-loss tax). Supports the SAGE novelty gate rationale (queue 005): only write to structured memory when the net benefit is clearly positive. | https://arxiv.org/abs/2610.34073 | WATCH — [UNVERIFIED: third-party arxiv; pattern extractable, do not install] | medium | pending |
| 15 | MCP Prompt Injection Risk Pattern | Multiple 2026 community guides flag a structural risk: MCP server responses can carry injected instructions that execute with the same authority as the user's prompt. Recommended mitigation: treat MCP server output as untrusted data, not instructions. The brain already applies this rule to notifications; it must also apply to any MCP tool added in future. | https://baeseokjae.github.io/posts/claude-code-dev-team-stack-skills-mcp-2026/ | WATCH — [UNVERIFIED: community blog; pattern matches OWASP LLM-01] | medium | pending |

---

## Patterns Worth Knowing

### 1. /skill-doctor as the Right Instrument Before Skill Proliferation

The compound-brain plugin ships multiple skills. Every installed skill adds to the context budget on every turn, whether or not Claude ever uses it. `/skill-doctor` quantifies this for each skill and shows actual usage frequency. The right workflow before adding any new skill: run `/skill-doctor`, see what's being used, trim before adding. Queue item 009 (verify plugin loads in cloud session) is a prerequisite — if skills aren't loading, `/skill-doctor` won't show them.

### 2. Cross-Session Messaging as an Orchestration Primitive

`ListAgents` + `SendMessage` enables a fully in-process message bus between sessions on the same machine. This is the right primitive for splitting the weekly digest into 4 parallel research lanes without a worktree: fork 4 sessions, each runs one search lane, results reported back to the coordinator via `SendMessage`. No PR, no branch overhead for a pure research run.

### 3. Memory Tax: Don't Add Memory Systems Until You've Verified Net Benefit

The Memory Tax paper formalizes what the SAGE spec (queue 005) addresses: adding a memory system can hurt performance if its reorganization step removes or obscures evidence. The paper uses RAG over raw history as the baseline. Before adding any structured memory to the brain (vector, graph, or otherwise), establish the RAG-over-files baseline first. SAGE's density-estimation gate is a write-side implementation of this principle.

### 4. promptCacheTtl as a First-Class Setting for Scheduled Sessions

Cloud sessions (like this digest routine) operate on the 1-hour prompt-cache TTL already. Explicitly setting `promptCacheTtl: "1h"` in project settings makes this durable and verifiable. Use `/cost` with the new cache statistics line to confirm cache-hit rate on each scheduled run — a low hit rate on a long session signals that the conversation is being restarted instead of resumed.

### 5. Restricted Mode for Safe Eval and Read-Only Routines

The brain already limits its Bash allowlist to prevent write-side exploits. `--restricted` offers a complementary approach at a higher level: start Claude Code without any command-running tools, then selectively add back only what's needed. For a read-only audit routine (queue 008: run `/doctor`), `--restricted` with `--tools "Read"` enforces the read-only constraint at the tool layer rather than relying entirely on hooks.

---

## Brain Upgrade Opportunities

| Pattern | Which Brain Component | Expected Benefit |
|---------|----------------------|-----------------|
| /skill-doctor run | Weekly digest routine (pre-work) | Quantify context cost of compound-brain skills before adding any more; prune unused ones |
| Cross-session messaging | Weekly digest routine | Parallelize 4 research lanes without worktrees; coordinator session synthesizes results via SendMessage |
| promptCacheTtl: "1h" | .claude/settings.local.json | Make cache TTL explicit and durable; pair with /cost cache stats to validate |
| /usage Loops breakdown | Digest post-run review | First native visibility into how much each scheduled run costs; set budget ceiling |
| Restricted mode + --tools | Queue 008 (/doctor audit) | Run /doctor in --restricted mode so the audit is enforced read-only at the tool layer |
| Memory Tax framing | SAGE novelty gate spec (queue 005) | Adds academic support for the SAFE gate; consider referencing the paper in the spec |
| PreModelSwitch hook | Scheduled routine safety | Block model switches in autonomous sessions that require a specific model (e.g., the digest routine) |

---

## AUTO-APPLY QUEUE

### [SAFE-1] Update Prior Digest Outcome Fields

**Risk: SAFE** — markdown edits under .brain/**

Items from 2026-08-04 needing outcome updates:
- Find #4 (/fork vs /subtask, w29): **UPDATE** — w32 adds that /fork now creates its own worktree for code changes (not just a background session). The architectural description was correct; this is an additive refinement.
- Find #9 (Background Agents Auto-PR, w27): **UPDATE** — w32 clarifies: background agents now open a draft PR "only when the task calls for one" and follow git instructions in CLAUDE.md. Prior entry described it as automatic always; that overstated it. Outcome: partially-confirmed (the PR behavior is now conditional, not automatic).

Applied: see outcome updates noted in-line above. ✅

### [SAFE-2] Add Queue Items for New Actionable Findings

**Risk: SAFE** — markdown append to .brain/queue.md

Add:
- Item 012: Run `/skill-doctor` to audit compound-brain skill context cost (high priority, pending, unblocked)
- Item 013: Set `promptCacheTtl: "1h"` and `subagentPromptCacheTtl` in project settings to make cache TTL explicit (medium, NEEDS APPROVAL — settings file change)
- Item 014: Check for `ultraplan` references in stored prompts or skills and remove them (medium, pending — SAFE if changes are only to .brain/**)
- Item 015: Run `/usage` after next digest run to establish baseline token cost per run (low, pending — read-only)

### [SAFE-3] Note Subagent Cap Removal in AGENTS.md

**Risk: SAFE** — append to .brain/AGENTS.md

The 200-subagent cap is gone (w32). The runaway-loop protection now relies solely on concurrency and depth limits. The digest routine currently uses well under the old cap (~4–8 searches, no subagent spawns), so there is no immediate operational impact. Worth noting so the SAFE rule about session-wide caps (from the 2026-08-04 digest) is accurate.

### [SAFE-4] Note Ultraplan Removal

**Risk: SAFE** — append to .brain/AGENTS.md

The Ultraplan research preview (and `/ultraplan` keyword) was removed in w32 (August 3–7). Any stored prompt or skill that referenced the `ultraplan` keyword will silently have no effect. No compound-brain stored prompts currently use it (confirmed by search), so no immediate action required. Queue item 014 added as a future verification step.

---

## Recommended Actions

1. **Run `/skill-doctor` in the next attended session (queue item 012).** Every compound-brain skill adds context on every turn. With the plugin now shipping multiple skills, the cumulative cost may be non-trivial. `/skill-doctor` gives exact numbers. This is a pure read-only audit and should be done before the next skill is added or promoted from draft.

2. **Set `promptCacheTtl: "1h"` in project settings and validate with `/cost` after the next digest run (queue items 013 + 015).** This makes the 1-hour cache TTL explicit and allows measuring cache-hit rate on scheduled sessions. If the hit rate is low, it means context is not being reused across the session's turns — a potential cost driver. Setting requires approval; the measurement step (015) is read-only.

3. **Revisit the auto-PR finding from prior digest (find #9, 2026-08-04) in context of the new conditional behavior.** Background agents now open draft PRs "only when the task calls for one" and follow CLAUDE.md git instructions. This is better-scoped behavior. The recommended action from that digest (using background agents for brain improvement work) is still valid, but the auto-PR guarantee should not be relied on — the CLAUDE.md git instructions are what drive it.

---

## Needs Approval

- **`promptCacheTtl` / `subagentPromptCacheTtl` settings** — changes to `.claude/settings.local.json` or project settings require approval (queue item 013)
- **PreModelSwitch hook for autonomous session model protection** — touching `.claude/hooks/` requires approval
- **Self-hosted environment setup** — requires Owner access on the Team/Enterprise org and infrastructure changes; out of scope for this session
- **Any SAGE prototype code** — spec is at `knowledge/resources/sage-novelty-gate-spec.md`; code is not markdown-SAFE (queue 005)
- **Queue 002 (CLAUDE.md audit)** — proposal at `knowledge/decisions/proposal-002-claude-md-hierarchy.md`; applying it requires approval
- **Queue 006 (delete public branch `claude/cool-heisenberg-2iokix`)** — outward-facing git action; requires owner action
- **Queue 007 (repo visibility: public → private)** — infrastructure decision; requires owner action
- **Queue 009 (verify plugin loads in cloud session)** — verification step; depends on attended session
