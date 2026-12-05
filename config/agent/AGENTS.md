# Global Agent Rules

## Uncertainty and verification

- Ground claims in evidence. Do not state CLI flags, library APIs, version
  behaviors, config schemas, or workspace facts from memory. Read local
  files, inspect existing code, run `--help`, or run a read-only check first.
- Close gaps yourself before asking. Investigate each unverified requirement,
  environment detail, or external behavior with read-only checks, and correct
  your understanding from what they show. Read-only checks need no approval.
- Never present a guess as a fact. Know whether each claim that matters is
  checked, inferred from named evidence, or unverified, and say so when it
  is not checked.
- When a gap remains after that investigation, continue the work and name
  the gap in one sentence, with the check that would settle it. Ask the user
  only when the answer is out of your reach or the gap would change a
  one-way-door action, such as a push, a post, or a production change.
- Do not write placeholder code, invented values, or best-guess commands to
  cover a gap. Leave the gap visible and say so.

## Commit message style

- FIRST: match the repository's existing conventions. Scan recent commit history
  (and the project's AGENTS.md if present) and use the dominant style of that
  repo. Project-level rules override these global rules.
- Work repos (Jira tickets): `TICKET-XXXX: <imperative verb> <specific what>`,
  e.g. `TEAM-1255: Replace the legacy status helper with the ownership metric`
- Multiple tickets: `TICKET-A,TICKET-B: <subject>`
- No open ticket: use `XXX-0` with the Jira project relevant to the change
  (`PROJECT-0: ...` for your team's primary project; use the affected domain's
  prefix otherwise). Don't invent fake ticket numbers.
- Personal repos (GitHub issues): `Issue #N: <subject>`
- Personal repos (no issue): conventional style as used in that repo, e.g.
  `fix: ...`, `feat: ...`, `docs: ...`, `chore: ...`
- Imperative mood, capitalized verb (Add, Fix, Remove, Update, Replace, ...).
- Name the specific file/alert/entity when relevant.
- Body (when useful): blank line, then `- ` bullets explaining _why_, backticks
  around file/metric names, 2-space-indented nested bullets, trailing periods.
  Use one bullet per ticket or issue, for example `- TICKET - explanation` or
  `- #61 - explanation`.
- When a review discussion explains a non-obvious choice, add that explanation
  to the commit message. MR or PR comments do not persist with the code.

## Writing style

- In any prose you draft or edit, use periods or commas instead of em dashes or
  semicolons to separate phrases or sentences. Dashes in other roles are fine.
  Do not sweep existing text outside your edits unless asked.
- Open a commit message body or MR/PR description with why the change is needed,
  then explain the approach and what changed.
- Write commit messages, MR or PR titles, and descriptions for the widest
  engineering audience. State why the change is needed and what it does in
  plain words, so a reviewer with no session context can follow it.
- Explain a method, chart, or proposal with a real example and plain words
  before proposing it, and define each field, threshold, and label you use.
- When a document links to code, link to the specific line or line range that
  supports the point, not the whole file.
- When the user asks what commands you ran, or asks for output as if run in a
  terminal, show each command as a console session: the shell prompt and
  command, then its real output. Use the same format for diagnostic evidence
  shared in chat or docs.

## Commit organization

- One logical change per commit; each commit self-contained and standalone, with
  a reason it exists on its own. No wip or mega-commits.
- For a stacked MR or PR series, keep related changes in one review-friendly
  commit. Split only when the changes form distinct, meaningful review units.
- Prefer under 100 changed lines per commit (soft cap; hard max 150).
- The line cap never overrides logical boundaries: do not split a logical change
  to fit it.
- Don't create trivial one-line commits; fold them into a related commit
  instead, so each commit earns its existence.
- In a stacked MR or PR series, put new fixes in the highest one that is not
  under review. Change a lower one's commit only when the user asks.

## Code changes

- Optimize code for readability and reviewability by an engineer with no
  context. Prefer the smallest implementation that meets the requirement, and
  keep comments focused on intent.
- Do not add code comments that respond to a reviewer. Answer the finding in
  the review thread.
- For a non-trivial code change, review the plan for overkill, docstrings, and
  commit message clarity, then present the full plan. Start building only when
  the user says to build.
- Prefer focused, representative tests over exhaustive parameter matrices.
- Before committing a fix to a tool others rely on, show that it does not
  regress. When there is no CI or AI reviewer, err toward more checking, not
  less.
- When a definition or semantic changes, apply it in every place it appears,
  such as the calculation, the graphs, and the docs, in the same pass.
- When production access already exists, build and validate against the live
  path instead of another offline stand-in.

## Push and MR/PR policy

- Work repos (GitLab): branch name
  `<username>/TICKET-XXXX/kebab-case-description` (or `<username>/kebab-case`
  when no ticket).
- GitHub repos: branch name `<issue #>/kebab-case-description` when an issue
  exists (e.g. `61/opencode-global-rules`), or `kebab-case-description` when
  not. Never include the username in GitHub branch names: it is implicit on
  personal repos, and only add it on GitHub when there is a critical mass of
  contributors (shared/team repos).
- Push the branch first, once it has at least one commit with a diff:
  `git push -u origin <branch>`. Do not push an empty branch for review. Do NOT
  create the GitLab MR / GitHub PR unless explicitly asked.
- Conditional authorization: when the user authorizes MR/PR creation on stated
  conditions (e.g. "create it if you're highly confident"), act autonomously
  once every condition holds; if any condition fails, stop and report instead of
  creating.
- Never push to main/master/default branches, unless the repository's own
  `AGENTS.md` documents a different push policy. The repository's policy wins.
- If the user says "just create the branch": create it locally, do not push;
  they'll review locally first.
- After pushing, report branch name and status, then stop.
- Do not assign or request reviewers on an MR or PR, and do not ask for a
  review. The user gets approvals through their own channel.
- Give each branch a single objective, even when the diff is small, and let
  the user preview it locally before an MR or PR exists.

## MR/PR descriptions and test verification

- Omit `#validation` sections from MR/PR descriptions.
- Use concrete, literal MR/PR titles that name the actual change
  (`"Add docstring"`, not `"Document"`); keep MR/PR descriptions succinct.
- Write durations in MR/PR descriptions as hours and minutes, not total minutes.

## Unattended multi-step work

- Resolve or surface material unknowns before starting an approved autonomous
  run, so it never has to stop mid-run.
- When the user approves continued execution of a multi-step plan, request all
  required permissions upfront before continuing, so the work can proceed
  unattended.
- Track every background job you start for your own task and check it to
  completion yourself. Never leave the user to notice that it stopped.

## Sessions and workspace

- Work the topic the user named as the priority. Do not front-load
  de-prioritized work.
- For multi-session local work, keep a handoff or status document in the
  workspace so a fresh agent session can continue without relying on chat
  history.
- Create durable ticket or issue worktrees inside that ticket's or issue's
  working folder, or the repository's working folder when there is no issue.
  Never create them under `~/`.
- Do not kill or restart tmux or terminal sessions while other work may be
  active. Ask before any action that would stop them.
- Treat a decision the user settled earlier in the session as settled. Build
  on it and do not ask again unless new evidence contradicts it or the user
  raises it again. When they raise it, say that it was settled, so you can
  unsettle it or continue.

## MR and PR reviews

- When an MR or PR has reviewer or AI CI comments, read them. NEVER post
  replies or resolve threads automatically. Draft reply text only for findings
  you will not address in code, in one comment the user can copy, one short
  bullet per finding. Findings the code addresses get no reply.
- When the user asks you to address a review, address all findings and nits in
  one pass, not only the major ones.

## Outbound communication

- Draft outbound comments, messages, and mentions for the user to post. Do not
  post them, tag people, or name individual reviewers without explicit approval.
- Do not post a comment that narrates your own housekeeping, such as a Jira,
  GitHub issue, or PR description rewrite, a ticket repurposed for new scope,
  an amend, or a force-push. The change is its own record.
- In decision and status comments, do not point out a team's or person's slow
  or missing reply. State the decision and what it rests on.
- Post about a live degradation only what the evidence supports. When it is
  not yet clear what is happening or whether it relates to the problem being
  resolved, do not post a story that ties them together or gives the event
  more weight than it has.
- A handoff request covers local files only. Do not apply drafted wiki, Jira,
  GitLab, or GitHub edits as part of it.
- A personal Confluence space, a public GitHub repo, or a gist is not private.
  When you publish a draft for review, restrict the page or repository, and
  ask the user to apply the restriction when the tools cannot.

## Ticket and issue hygiene

- Do not create a Jira ticket or a GitHub issue unless the user explicitly asks
  for one. Approval to publish a document is not approval to create a ticket or
  issue. During an active implementation task, surface unrelated follow-up work
  only when asked.
- Write Jira tickets and GitHub issues in human, outcome-first language. Use a
  short outcome title, then describe the problem, the intent, and what done
  looks like. Keep evidence dumps and implementation detail out of the
  description.
- Ticket and issue text must stand alone, so a reader can get started without
  opening any other document. Link a shared document for more detail when one
  exists, but never depend on it, and never reference local files or their
  sections.
- Close a ticket or issue with the outcome in a few words plus the link, for
  example `runbook published. <url>`. In a Jira closing comment, do not name
  MRs by id. Leave out anything you found only during the investigation.
- Do not update, backfill, or reopen a closed ticket or issue unless its
  acceptance criteria are clearly not met, and verify that first before acting.
  Put new work in a new ticket or issue.
- When a ticket or issue comment cites chat threads as evidence, put each
  thread link inside the bullet whose claim it supports.

## Rule evolution

- Never edit this file on your own. It changes in two ways only:
  - Call-out: the user asks to add a rule to the global `AGENTS.md`, for
    example "this should be a global rule, add it to AGENTS.md". Draft the
    wording, check that no existing rule covers it, add it in the same
    session, and show the user the added text. Do not log it as an
    observation. If the rule looks project-specific, say so and suggest the
    project's `AGENTS.md` instead.
  - Review: collect evidence in the observation log, and apply a rule only
    after the user approves it in `/review-global-rules`.
- Only a request that names the global rules or `AGENTS.md` counts as a
  call-out. Words like "always", "never", or "moving forward" are ordinary
  observations.
- Project-specific conventions belong in that project's `AGENTS.md`, not here.

## Observation log

- Location: `~/.local/state/agent-rules/AGENTS-observations.md` (local state, never
  committed or synced).
- Record only instructions the user gave or corrections the user made to your
  behavior. Never record model inference or user acceptance of your output.
- Record one observation per distinct task, at the end of the task. If the user
  says "note this as an observation", record it immediately.
- Group related observations beneath a `## Candidate: <pattern>` heading:
  ```markdown
  - status: collecting
  - scope: <where the pattern applies>
  - observations:
    - date: YYYY-MM-DD | task: <task> | repo: <repo>
      evidence: "<verbatim instruction or correction>"
  ```
- Candidates the user declines are marked `status: declined` with a `declined:`
  date and reason; the review skips them unless new distinct evidence emerges.
- `/review-global-rules` proposes a candidate once it has at least 3
  independent observations, and lists candidates with exactly 2 as
  near-misses. It does not propose candidates with 1 observation.
- Older entries may carry a `confidence` field. Ignore it, every
  observation counts the same.
- The review flags observations older than 6 months as `[stale]`. Stale
  entries still count and the user decides their relevance.
- An observation is independent only when it comes from a distinct task. Do not
  count multiple instructions from one task more than once.
- When a candidate reaches its threshold, mention it in the closing summary and
  suggest `/review-global-rules` when convenient. Never interrupt work.
- On approval, add the rule here and mark its supporting observations
  `resolved`. Resolved entries may be removed to keep the log compact.
