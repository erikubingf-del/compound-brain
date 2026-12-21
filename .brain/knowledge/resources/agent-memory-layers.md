# Agent memory layers and the review pass

Source: https://www.anthropic.com/research/components-of-agent-memory (Anthropic, 2026-11-06). Pattern note only; no native Claude Code feature is implied.

## Layers
1. Transcripts: searchable log of what happened.
2. Memory notes: rules, verified facts, warnings the agent writes while working.
3. Representations: structured forms built from notes (wikis of linked pages).
4. Injected context: small set loaded into every session. Keep it short; long always-loaded files reduce adherence.

Brain mapping: transcripts = `knowledge/daily/` and session logs; notes = `memory/` and `knowledge/projects/`; representations = `knowledge/resources/`, `qmp/`; injected = `MEMORY.md` index and CLAUDE.md.

## Rules to apply when writing memory
- Store what cannot be re-derived from the repo or environment.
- Mark confidence (confirmed vs unverified) and quote sources verbatim.
- Prefer one file per entity over a shared table that many writers overwrite.
- Do not over-log; save what future runs will need, not every failure.

## Manual review-pass checklist ("dreaming", run by a human or attended session)
- [ ] Compare recent notes against daily logs; correct any that disagree.
- [ ] Merge duplicate notes; repoint broken links; add missing index entries.
- [ ] Promote at most a few durable notes into the injected layer; demote stale ones.
- [ ] Record what changed in the daily note.
Automating this is a cron/script change and needs approval.
