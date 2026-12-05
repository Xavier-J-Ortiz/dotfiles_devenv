---
description: Review agent rule observations and AGENTS.md redundancies, and propose global rule updates.
agent: build
---

Review `~/.local/state/agent-rules/AGENTS-observations.md` against the global
rules at `~/.local/share/agent-rules/AGENTS.md`.

- If the observation log does not exist or has no entries, report that and
  stop.
- Parse candidates by their heading, scope, status, and observations. Treat
  observations from the same task as one observation.
- Never infer a pattern from an agent action or the user's passive acceptance.
  Evidence must be a user instruction or a user correction.
- Check whether an existing global rule already covers each unresolved
  candidate. Do not propose covered candidates. Offer to remove them and
  replace them with one `resolved` entry that names the covered rules.
- Check `AGENTS.md` for rules that repeat each other, within or across
  sections. For each redundancy, quote the overlapping bullets and give the
  exact merged or trimmed wording. Do not flag rules that overlap but carry
  distinct content.
- Report only items that need a decision: proposed rules, near-misses,
  covered candidates to remove, and `AGENTS.md` redundancies. Summarize
  everything else as counts.
- Propose a rule only for unresolved candidates with at least 3
  independent observations. Ignore any `confidence` label. Flag evidence
  older than 6 months as `[stale]`, but keep it in the count.
- List unresolved candidates with exactly 2 observations as near-misses.
  Do not suggest rules for candidates with 1 observation.
- For every candidate or near-miss, show the scope, dated evidence, and exact
  proposed rule wording. Explain why the candidate meets its threshold.
- Do not modify `AGENTS.md` or the observation log unless the user explicitly
  approves a specific proposed change. Apply only the approved change. For a
  new rule, mark its supporting observations `resolved`. Offer to remove
  resolved or irrelevant entries.
