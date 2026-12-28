# LLM Architecture Digest: 2026-12-28

schema_version: "1.0"
required_sections: [top_finds, patterns, upgrade_opportunities, auto_apply_queue, recommended_actions, needs_approval]

**Run scope:** one week after the 2026-12-21 digest. Official lane covers changelog v2.1.354–v2.1.358 (Dec 21–24) and the Anthropic engineering/research index (newest post Nov 25). The whats-new index still stops at week 37, so changelog is the only official source for later weeks. Lanes 1–3 returned no dated December results (newest dated trending coverage: Oct 2026), so no "trending this week" claim is made. Prior-digest findings (memory layers, skill-doctor, plugin eval, cross-session messaging, subagent cap, auto mode, ultraplan removal, governance toolkit, Magpie) are not repeated.

---

## Top Finds

| # | Name | Description | URL | Classification | Confidence | Outcome |
|---|------|-------------|-----|----------------|-----------|---------|
| 1 | `/doctor prompt-audit` | Audits CLAUDE.md, AGENTS.md, rules, skills, commands, subagents and output styles for instructions written for older models, dead file/command references and contradictions; report only, nothing changes until you ask. Needs v2.1.283+. Refines queue 008 (`/doctor`) and feeds queue 002. Changelog v2.1.354 also lists a check of saved memories for style rules that hurt output. | https://code.claude.com/docs/en/memory | ADOPT — [VERIFIED: https://code.claude.com/docs/en/memory; changelog v2.1.354] | high | pending |
| 2 | MEMORY.md load-limit warning | Auto-memory loads only the first 200 lines or 25KB of `MEMORY.md`; v2.1.354 adds a startup warning and a `/status` line when exceeded. Brain's `.brain/MEMORY.md` is 13 lines / 436 B, well under. | https://code.claude.com/docs/en/memory | ADOPT (as hygiene rule: keep index files small, move detail to topic files) — [VERIFIED: docs memory page; changelog v2.1.354] | high | pending |
| 3 | Loop engineering — fetched | Post (2026-06-30) names four loops: turn, goal (`/goal`), time (`/loop`, `/schedule`), proactive (routines). Verifier pattern: verification skills in SKILL.md, quantitative checks, evaluator inside `/goal`, fresh-context second reviewer. Resolves the prior [UNVERIFIED] on 12-21 find #2 (page now read). | https://www.claude.com/blog/getting-started-with-loops | ADOPT — vocabulary + verifier rule only; [VERIFIED: page fetched this run] | high | pending |
| 4 | `/goal` limit raised to 8,000 chars | Completion conditions can now be much longer (was 4,000). Allows embedding a full acceptance checklist. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: changelog v2.1.354] | medium | pending |
| 5 | Opus 5.6 / Sonnet 5.6 defaults | 1M context defaults; breaking: Sonnet 5.6 errors if `CLAUDE_CODE_EXTRA_BODY` sets thinking `disabled`/`between_tools`; enterprise needs admin enablement; set `ANTHROPIC_DEFAULT_*_MODEL` to pin older. Check any env config that sets extra-body thinking. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: changelog v2.1.354] | high | pending |
| 6 | Hook semantics changes | `SubagentStop` structured-output change reverted (use `PreToolUse` on `StructuredOutput`); `mcp_tool` hooks retry on server restart (may run twice, `onFailure: "block"` to block); managed `PostToolUse` hooks can't turn a failed call into success. Hooks are NEEDS APPROVAL territory. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: changelog v2.1.354] | high | pending |
| 7 | `sandbox.filesystem.ask` | Lists paths sandboxed commands can't open until allowed at a prompt. Settings change if ever used. | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: changelog v2.1.354] | medium | pending |
| 8 | Subagent behavior tweaks | Subagents less likely to hunt a workaround after a declined tool call; resumed subagents told files may have changed. Reinforces "a refusal is a stop, not a puzzle". | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: changelog v2.1.354] | medium | pending |
| 9 | agentmemory (third-party memory server) | MCP/hook/REST persistent memory for coding agents; BM25 + vectors + graph fused by rank; audit trail and git snapshots. Search found no write-admission gate; commenters asked about staleness, conflicts, secrets; benchmark claims are self-reported. Supports queue 005's premise (gate before store). | https://github.com/rohitg00/agentmemory | WATCH — pattern only, no install; claims [UNVERIFIED] | low | pending |
| 10 | Anthropic research index (Oct–Nov) | Newer posts: source-control redesign (Oct 13), safety-evals (Nov 13), API-to-Rust (Nov 25). No agent-architecture content beyond the memory post already adopted. | https://www.anthropic.com/research/redesigning-source-control | SKIP — no structural novelty for the brain | medium | pending |

---

## Patterns Worth Knowing

### 1. Audit instructions for model drift, not only for size
`/doctor prompt-audit` targets instructions written for older models and references to things that no longer exist. After a model default change (Opus/Sonnet 5.6 this week) stale guidance, not length, is the likelier source of regressions. The brain's CLAUDE.md, skills and routine prompt should be audited after each default-model change.

### 2. Always-loaded indexes have hard budgets
The 200-line / 25KB `MEMORY.md` cap (now surfaced as a warning) is the same lesson as the memory-layers note: the injected layer must stay small and point to topic files. Keep `.brain/MEMORY.md` an index.

### 3. Name the loop's four parts
Trigger, stop condition, verifier, primitive. The weekly routine is a proactive loop: trigger = schedule, stop = digest pushed, verifier = `validate-digest` plus a clean working tree, primitive = routine. Writing this down makes gaps visible (the verifier currently checks format, not truth).

### 4. A decline is a stop signal
v2.1.354 trains subagents not to route around declined tool calls. The brain's own rule is the same: a denied or blocked action is reported, not retried another way.

---

## Brain Upgrade Opportunities

| Pattern | Which Brain Component | Expected Benefit |
|---------|----------------------|-----------------|
| `/doctor prompt-audit` | queue 002, 008; routine prompt | Replaces a hand audit with a report; reduces 002 to reviewing proposed edits. Human-run (interactive). |
| Index size budget | `.brain/MEMORY.md`, `_index.md` | Prevents silent truncation of the always-loaded layer. |
| Loop four-part spec | `routines/weekly-digest-prompt.md` | Makes stop condition and verifier explicit. Prompt edit is under `.brain/**` so SAFE, but see Needs Approval note on self-editing. |
| Write-admission gate | queue 005 | Third-party memory servers store everything captured; a novelty/confidence gate is the differentiator. Keep prototype spec-only. |

---

## AUTO-APPLY QUEUE

### [SAFE-1] Record loop-engineering and prompt-audit notes as a resource
**Risk: SAFE** — markdown create under `.brain/knowledge/resources/`. [VERIFIED: https://www.claude.com/blog/getting-started-with-loops; https://code.claude.com/docs/en/memory]
1. Create `.brain/knowledge/resources/loop-engineering-and-prompt-audit.md` with the four loop types, verifier pattern, the routine's four-part spec, and the prompt-audit/index-budget rules.
2. Index it in `.brain/knowledge/_index.md`.
Status: applied this run.

### [SAFE-2] Bookkeeping
**Risk: SAFE** — append to `.brain/AGENTS.md`; update `.brain/queue.md` (note on 008, add 015); update outcome of 2026-12-21 find #1 to confirmed (resource note exists and is indexed).
Status: applied this run.

---

## Recommended Actions

1. In an interactive session, run `/doctor prompt-audit` (v2.1.283+) and bring the report back to queue 002 — this supersedes a hand audit.
2. Check any env/settings that set `CLAUDE_CODE_EXTRA_BODY` thinking to `disabled` or `between_tools` before moving to Sonnet 5.6 (read-only check).
3. Keep queue 005 at spec stage; add a note that no surveyed memory server documents an admission gate.

---

## Needs Approval

- **Applying edits proposed by `/doctor prompt-audit`** — CLAUDE.md, skills and rules content.
- **Any hook change for the v2.1.354 hook semantics** — touches hooks.
- **`sandbox.filesystem.ask` or env/model-pinning changes** — settings.
- **Editing the routine prompt to add the four-part loop spec** — the routine prompt defines this run's own SAFE boundary; owner should review rather than let an unattended run rewrite it.
- **Queue 006/007/009–014 owner actions** — unchanged and still open.
