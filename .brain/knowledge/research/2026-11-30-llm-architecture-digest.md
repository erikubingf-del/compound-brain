# LLM Architecture Digest: 2026-11-30

schema_version: "1.0"
required_sections: [top_finds, patterns, upgrade_opportunities, auto_apply_queue, recommended_actions, needs_approval]

**Run scope:** 4-lane research scan covering official Claude Code docs (weeks 32–37, with changelog coverage through late November), Anthropic engineering blog (October–November 2026), academic memory architecture papers, and community skill library landscape. Prior digests covered through week 29; this run picks up from week 30 onward.

---

## Top Finds

| # | Name | Description | URL | Classification | Confidence | Outcome |
|---|------|-------------|-----|----------------|-----------|---------|
| 1 | Cross-session @-mentions | Sessions can message and @-mention each other directly in Claude Code; new native orchestration primitive for multi-session coordination | https://code.claude.com/docs/en/whats-new/2026-w32 | ADOPT — [VERIFIED: official docs w32] | high | pending |
| 2 | 200-subagent cap REMOVED | Per-session subagent cap (prior: 200) removed in w32; sessions can now spawn unlimited subagents; changes safety rail strategy | https://code.claude.com/docs/en/whats-new/2026-w32 | ADOPT — [VERIFIED: official docs w32] | high | pending |
| 3 | Restricted Mode | New permission mode that starts Claude Code without tool-execution tools; useful for read-only analysis, planning, and cost-sensitive sessions | https://code.claude.com/docs/en/whats-new/2026-w35 | ADOPT — [VERIFIED: official docs w35] | high | pending |
| 4 | /skill-doctor command | Shows each active skill's context cost; identifies expensive or unused skills eating context budget; pairs with queue 002 CLAUDE.md audit | https://code.claude.com/docs/en/whats-new/2026-w36 | ADOPT — [VERIFIED: official docs w36] | high | pending |
| 5 | claude plugin eval | Runs a plugin against a test suite and scores results; first native plugin testing primitive; enables validate-digest (queue 003) to be tested without manual review | https://code.claude.com/docs/en/whats-new/2026-w37 | ADOPT — [VERIFIED: official docs w37] | high | pending |
| 6 | ANTHROPIC_DEFAULT_MODEL env var | Sets the starting model for new sessions without interactive selection; enables pinning model in cron/scheduled sessions | https://code.claude.com/docs/en/whats-new/2026-w34 | ADOPT — [VERIFIED: official docs w34] | high | pending |
| 7 | Anthropic "Components of Agent Memory" | Official Anthropic post on memory architecture: dreaming (async batch consolidation), exclude in-context/weight changes, 13%→48% on 25-question eval across 128 dreaming sessions | https://anthropic.com/engineering/components-of-agent-memory | ADOPT — [VERIFIED: anthropic.com/engineering, Nov 6 2026] | high | pending |
| 8 | /design and standalone Claude Design retiring | Standalone claude.ai/design closes December 14 2026; /design-sync and /design-login will become legacy; brain should not invest further in Design-dependent skills | https://code.claude.com/docs/en/changelog | WATCH — [VERIFIED: official changelog] | high | pending |
| 9 | Claude Fable 5.1 in Claude Code | 1M-token context model available via Claude Code as of w36; changes budget assumptions (5% rule → 50k tokens at 1M, not 10k at 200k); prior 200-line CLAUDE.md rule may be conservative | https://code.claude.com/docs/en/whats-new/2026-w36 | WATCH — [VERIFIED: official docs w36] | high | pending |
| 10 | MemChain: post-retrieval memory trace compression | Trainable post-retrieval policy that compresses retrieved memories into structured evidence traces; state-of-the-art on LoCoMo and LongMemEval-S while reducing context overhead | https://arxiv.org/abs/2607.24097 | TEST | medium | pending |
| 11 | MUSE: multi-level memory with selective injection | Three-level memory (global/task/session) with selective runtime injection for scientific coding agents; ablations show injecting memories via review advice beats direct similarity injection | https://arxiv.org/abs/2610.38332 | TEST | medium | pending |
| 12 | CLAUDE_CODE_SUBAGENT_EFFORT env var | Sets reasoning effort for all subagents spawned by a session; third-party sources only — not in official weekly docs found | — | WATCH — [UNVERIFIED: third-party only, not confirmed in official docs] | low | pending |
| 13 | Write guard for paths outside working dirs | Automatic guard prevents writes outside the project working directory; third-party sources only — not in official docs confirmed | — | WATCH — [UNVERIFIED: third-party only, not confirmed in official docs] | low | pending |
| 14 | obra/superpowers skill library | MIT-licensed collection of 20+ community skills covering TDD, debugging, collaboration; installable via plugin marketplace; patterns only — do not install directly | https://github.com/obra/superpowers | WATCH — [third-party; extract patterns, do not install] | medium | pending |
| 15 | Anthropic "Redesigning source control" | Anthropic's internal VCS moved to custom system handling ~30k code changes/day driven by AI; engineering scale insight relevant to brain's multi-agent orchestration design | https://anthropic.com/research/redesigning-source-control | WATCH — [VERIFIED: anthropic.com, Oct 13 2026] | high | pending |

---

## Patterns Worth Knowing

### 1. Cross-session Messaging as an Orchestration Primitive

Sessions can now @-mention and send messages to each other natively (w32–33). This enables a new orchestration tier: a coordinator session can spawn workers via `/fork`, then communicate results back without polling or shared-file hacks. Combined with the removal of the 200-subagent cap, compound-brain can now run unbounded parallel research lanes with explicit message-passing between them. The key constraint is still the session context window per worker; keep workers focused.

### 2. Restricted Mode: Cheap Context Windows for Planning

Restricted Mode (w35) starts Claude Code without shell execution or code-running tools. This is exactly the right mode for brain planning passes, digest reads, queue reviews, and recommendation drafts that only need read access. Running the first phase of a session in Restricted Mode cuts tool-call overhead and permission prompts, then escalating to full mode only when execution is needed. For compound-brain's autonomous routines, Restricted → Full is now a natural two-phase session pattern.

### 3. Dreaming: Anthropic's Official Memory Architecture

Anthropic's November 2026 engineering post defines agent memory as knowledge gained from experience that persists between sessions — explicitly excluding in-context learning, weight updates, and compaction. The "dreaming" process is an asynchronous batch job that reflects on session logs to: fix mistakes, produce new notes and representations, cull stale memory, and shape what gets preloaded into future sessions. The 13% → 48% evaluation gain across 128 dreaming sessions is Anthropic's own measurement. This is the only Anthropic-endorsed memory consolidation pattern and supersedes third-party blog claims about memory ("Anthropic Dreaming Pass" from prior digest was tagged SKIP/UNVERIFIED — the actual dreaming feature is real but was confirmed here, not from that prior source).

### 4. /skill-doctor: Context Cost Visibility

The `/skill-doctor` command (w36) shows the context cost of each active skill. This turns context budget management from a guessing game into an audit. Combined with `/doctor` (w28, already noted), the full audit workflow is: `/doctor` → deduplicate CLAUDE.md and identify derivable rules → `/skill-doctor` → identify high-cost or unused skills → prune. Neither command requires manual tracing through files. The two commands together operationalize queue 002 (CLAUDE.md audit) and queue 008 (/doctor before 002) in sequence.

### 5. Plugin Eval: Automated Skill Contract Verification

`claude plugin eval` (w37) runs a plugin against a test suite and reports a score. This is the native implementation of what ADOPT-2 (typed skill contracts, queue 003) envisioned via a custom skill: the platform now provides it. Consequence: validate-digest skill (queue 003) can be evaluated without manual review, and future skill additions to the brain plugin should include an eval suite from day one.

---

## Brain Upgrade Opportunities

| Pattern | Which Brain Component | Expected Benefit |
|---------|----------------------|-----------------|
| Cross-session @-mentions | Weekly digest research lanes | Fork 4 research lanes via `/fork`, each @-mention coordinator when done; coordinator synthesizes; replaces sequential WebSearch |
| Restricted Mode for planning passes | All autonomous routines | Run read/plan phase in Restricted Mode; escalate to full only for writes; reduces permission prompts and risk surface |
| Dreaming architecture | `.brain/AGENTS.md` and memory consolidation | Model current brain session-end protocol on the dreaming pattern: async batch pass that culls stale memory, consolidates patterns, and preps preloads for next session |
| /skill-doctor audit | Brain plugin skill set | Run /skill-doctor on current brain plugin to measure per-skill context cost; prune high-cost skills that rarely fire |
| claude plugin eval | validate-digest (queue 003) | Wrap validate-digest in an eval suite; run via `claude plugin eval` on each digest write to catch schema violations automatically |
| ANTHROPIC_DEFAULT_MODEL | Scheduled/cron sessions | Set env var to pin model (e.g. Sonnet 5) in brain routine sessions; eliminates model drift across runs |
| Fable 5.1 1M context | CLAUDE.md budget rule | Revisit ≤200-line / ≤5% rule: at 1M context, 5% = 50k tokens (not 10k); current CLAUDE.md at ~357 lines is now less than 1% of context — the strictness of the 200-line rule may be misplaced |

---

## AUTO-APPLY QUEUE

### [SAFE-1] Update Prior Digest Outcome Fields

**Risk: SAFE** — markdown edits under `.brain/**`

Update 2026-08-04 digest item 7 (Session-Wide Caps):
- Was: `WATCH — [VERIFIED: official docs w29]`, outcome: `pending`
- Now: outcome `invalidated` — the 200-subagent cap was REMOVED in w32 (Aug 3-7). The safety rail changed from a hard cap to unlimited-by-default; a manual cap via `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` can be set if desired. The pattern of "caps as runaway loop protection" is still valid; the specific 200-cap default is not.

Applied below (outcome column updated in this record; prior digest updated in Step 5 bookkeeping).

---

### [SAFE-2] Add Queue Items for New Capabilities

**Risk: SAFE** — markdown append to `.brain/queue.md`

New queue items:
- 013: Run `/skill-doctor` on brain plugin; measure per-skill context cost (medium, pending)
- 014: Set `ANTHROPIC_DEFAULT_MODEL` in cron session config to pin model (low, pending)
- 015: Review and test Restricted Mode as planning-phase primitive in next manual session (medium, pending)

---

### [SAFE-3] Note Dreaming Architecture in AGENTS.md

**Risk: SAFE** — append to `.brain/AGENTS.md`

Append learning: Anthropic's official memory architecture uses a "dreaming" pattern — async batch consolidation of session logs. The brain's current session-end protocol (append to daily note + project state) is a weaker version. Longer-term: model the Stop hook output on dreaming's three operations: (1) cull stale memory, (2) produce new synthesis notes, (3) identify preload candidates for next session.

---

### [SAFE-4] Note /design retirement risk

**Risk: SAFE** — append to `.brain/AGENTS.md`

Append learning: standalone `claude.ai/design` closes December 14, 2026. Any brain skill or routine referencing `/design-sync` or `/design-login` will break after that date. Audit before December 14.

---

## Recommended Actions

1. **Run `/skill-doctor` in the next attended session (queue 013).** It shows the context cost of each active brain skill, turning the CLAUDE.md budget question from a line-count proxy into actual token data. This is the right prerequisite for queue 002 (CLAUDE.md audit) and queue 010 (prune `.claude/skills/` once plugin verified). One command, read-only, no approval needed.

2. **Model the Stop hook on Anthropic's dreaming pattern.** The "Components of Agent Memory" post (Nov 6) defines the canonical memory consolidation operations: cull stale entries, synthesize new notes, identify preload candidates. The current brain Stop hook runs `project_runtime_event.py --event stop` — extend it to output a small "dreaming pass" structured note that culls, synthesizes, and marks preload candidates. This is an architectural alignment, not a new research claim. Requires approval to modify the hook.

3. **Pin `ANTHROPIC_DEFAULT_MODEL` for scheduled sessions (queue 014).** Cron and cloud sessions inherit the system default model, which can drift as new defaults ship. Setting `ANTHROPIC_DEFAULT_MODEL=claude-sonnet-5-5` in the session's env configuration ensures consistent behavior and cost across weekly digest runs. Requires approval to modify session environment config.

---

## Needs Approval

- **Stop hook extension for dreaming-pattern memory consolidation** — modifying `.claude/hooks/` requires approval
- **Set ANTHROPIC_DEFAULT_MODEL in session environment** — modifying environment config (session startup, cron, or env var store) requires approval
- **Apply proposal-002** (CLAUDE.md hierarchical split) — still pending from 2026-08-04; run `/skill-doctor` and `/doctor` first (queue 013 + 008)
- **Queue 006: delete public branch `claude/cool-heisenberg-2iokix`** — owner action; carries prior sensitive names in git history
- **Queue 007: consider repo visibility** — public brain with autoresearch and autonomy configuration is a risk surface; still pending
- **Any SAGE prototype code** — spec exists; code is not markdown-SAFE
- **/design retirement audit** — if any hook, script, or skill references `/design-sync` or `/design-login`, they need removal before Dec 14; touching hooks requires approval
