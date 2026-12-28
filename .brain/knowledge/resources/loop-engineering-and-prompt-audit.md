# Loop engineering and prompt audit

Sources: https://www.claude.com/blog/getting-started-with-loops (2026-06-30); https://code.claude.com/docs/en/memory; changelog v2.1.354. All [VERIFIED] against fetched pages, 2026-12-28.

## Loop types
| Loop | Trigger | Stop |
|---|---|---|
| Turn | user prompt | Claude judges done |
| Goal (`/goal`, 8,000-char condition) | manual | goal met or turn cap; an evaluator model re-checks each stop attempt |
| Time (`/loop`, `/schedule`) | interval | cancelled or work completes |
| Proactive (routine) | event/schedule | each task's goal met |

## Verifier rule
Prefer (1) a verification skill that encodes the manual check, (2) quantitative criteria, (3) a fresh-context second reviewer over self-assessment.

## Weekly digest routine as a loop
Trigger: schedule. Stop: digest committed and pushed, tree clean. Verifier: `validate-digest` (format only) plus the verify-against-official-docs rule (truth). Gap: nothing automatically checks that cited claims match the source.

## Prompt audit
`/doctor prompt-audit` (v2.1.283+) reports stale or contradictory instructions across CLAUDE.md, AGENTS.md, rules, skills, commands, subagents, output styles. Report-only. Run after any default-model change.

## Index budget
Auto-memory loads the first 200 lines / 25KB of `MEMORY.md`; v2.1.354 warns when exceeded. Keep index files short and link to topic files. Current `.brain/MEMORY.md`: 13 lines.
