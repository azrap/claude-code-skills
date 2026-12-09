---
name: pr-summary
description: Generate a brief, structured PR summary in markdown format when user asks to summarize changes or create PR documentation
---

# PR Summary Generator

Generate a brief, structured PR summary in markdown format.

## Usage

Use this format when opening a PR, writing its description, or summarizing an existing PR:

1. Resolve the requested PR and read its current title, body, base, head, and status.
   Use its actual diff, including for merged PRs; do not substitute the current branch.
2. Check whether the PR is stacked. It is stacked when its base branch is not the
   repository's default branch, or when another PR uses its head branch as its base.
   `gh pr list --state all --head <base branch> --json number,url,state` finds the PR
   below it. `gh pr list --state all --base <head branch> --json number,url,state`
   finds the PRs above it. Repeat in both directions until no more PRs are found.
3. Inspect changed files and recorded checks. Find the project purpose and Linear
   project link in the request or existing project records when applicable. Read
   `.context/critical-choices.md` in the PR worktree when it exists.
4. Analyze the key changes
5. Use the requested PR. Only when none was specified, check the current branch:
   `gh pr view --json number,url,body 2>/dev/null`.
   - If a PR exists: write the body to a temp file (via HEREDOC or Write tool)
     and run `gh pr edit --body-file <path>` for that PR to replace its description.
     A connected GitHub tool may do the same body-only update if the CLI is unavailable.
     Read the saved body back and validate it against the checklist below.
     Show the user the new body and the PR URL after.
   - If no PR exists: push the branch if needed (`git push -u origin HEAD`),
     then run `gh pr create --title "..." --body-file <path>` targeting main. For a
     stacked PR, target the head branch of the PR below it (`--base <branch>`).
     Ask the user for a title first if it isn't obvious from the commits.
6. Do not write `PR_SUMMARY.md` or any other local file as the output — the
   GitHub PR description is the only artifact.

## Format

- Use [Matriarch backend PR #10](https://github.com/MatriarchHealth/matriarch-backend/pull/10)
  as the canonical structure and level of detail.
- Start `## Summary` with one short paragraph: the larger project goal, the verified
  Linear link when applicable, and the main rule or outcome.
- Write the rest of the Summary as short bullets under `###` headings, never as more
  paragraphs:
  - Use headings that say what the reader learns, such as `What this PR adds`,
    `Not in this PR`, or `How values change`. Never start a paragraph with a bold
    lead-in such as `**Client repos.**`; make it a heading.
  - One fact per bullet, in one or two short sentences. Use sub-bullets for the parts
    of one thing, such as a field's type, format, and default.
  - Put the decision first. Put its reason in its own `Why:` bullet.
  - For HTTP endpoints, name the method, full path, caller, and result.
  - Put deferred or inactive work in `### Not in this PR`. Omit it when there is none.
- For a stacked PR, add `### Stack` directly after the opening Summary paragraph:
  one numbered line per PR in the stack, bottom first, with its link and state, and
  mark this PR. End with the merge and undo order, so the PRs can be reverted together.
  Keep an existing Stack section when GitHub later moves the base to the default
  branch. When the stack changes, update the Stack section of the other PRs in the
  stack too, and nothing else in them. Omit the section for a PR that is not stacked.
- When the PR changes the database schema, add `### Database changes` directly before
  `### Changed file tree`. A schema change is a new, changed, or removed collection,
  table, or field, or a new writer of one. Show it as a nested tree: collection,
  document, subcollection, fields.
  - Give each field its type. Mark each changed part `NEW`, `CHANGED`, or `REMOVED`, with
    a short plain note. For a changed part, say what it was and what it is now. On a
    changed record, mark the other fields this PR writes `same`.
  - For a field with fixed values, list each value the code saves and what it means.
  - Take the fields from the code that saves them, and check them against the schema docs.
  - End with one line: fields renamed or removed, and whether existing records need a
    migration.
  - Never use a real ID, email, or value. Omit the section when the schema does not change.
- Add `### Changed file tree` with changed production and documentation paths only.
  Do not include test files or package marker files.
- Add `### Review order` with three groups of significant files. Use a GitHub task
  checkbox with exactly one file and one concise sentence per bullet, so the reviewer
  can save their progress. Omit the Must review group when no such file changed.
  - **Read first**: the most important files, usually 3 to 6, in the order to read them.
    Start with what goes in and out: the key model files, then the routes or other entry
    points. Then the file that makes the main decisions, then the files it calls, in the
    order it calls them. Put CI rule exceptions last. For a long file, name the functions
    to read. Always include:
    - key model files: what callers send and get back, and what we save
    - any file with a change that is hard to change later (list below)
  - Above the Read first bullets, when it has more than 3 files, add one `Short on time?`
    line: the 2 or 3 files where a mistake does the most harm, worst first, and what
    that harm is. This line is by risk; the bullets are by reading order.
  - **Must review: rules and docs we decide from**: every changed file that steers later
    work, for people or agents. A wrong line there is repeated in every later PR.
    - Always include: skills, `CLAUDE.md`, `AGENTS.md`, and other agent rules; plans,
      PRDs, and specs; architecture, ownership, and code convention docs; database
      schema docs; and runbooks. Include any other `.md` file that we make decisions from.
    - For each file, say each rule, decision, or fact that changed: what it was, what it
      is now, and what later work it steers. One change per sub-bullet when there are
      several. Mark a decision the reviewer already made as `(already decided)`, only
      when the choices log or the doc records it.
    - Put the file with the widest effect first.
    - A file with only wording, link, or format changes, or a generated file, goes in
      `### Docs` instead. Read its diff to be sure.
  - **Then skim**: the other significant production files, in execution order, then
    shared dependencies.
- In the Read first group, add `Hard to change later:` and a short reason to each file
  with one of these. Say what breaks or who must act if we change it after release:
  - What other apps rely on: paths, request and response fields, error codes.
  - Saved data: collections, field names and types, fixed values, record IDs, and who
    writes them.
  - Names that live outside our code: labels we put on a provider's records, price
    lookup names, event names, secret names, and log names that alerts use.
  - Access: who can call it, whose data they see, and what can block a member.
  - Money: where the price comes from, discounts, refunds, and protection against
    double charges.
  - Actions we cannot undo: deletes, data migrations, payments, and sent messages.
  - Duplicates and order: what happens when a request or event arrives twice, late, or
    at the same time as another.
  - Patterns others will copy: a shared helper, a new folder layout, or an exception to
    a CI rule.
  - Outside commitments: a new provider or dependency, a pinned API version, or member
    data sent to or kept by another company.
  - Work left for people: a step staff must do by hand, or a setting that never expires.
- When `.context/critical-choices.md` has logged choices, add two sections before
  `### Docs`, critical first. Put every logged choice in exactly one of them and add
  none. Each is one GitHub task checkbox in plain words: what was decided, why, and
  what it costs if wrong, so the reviewer can check off each one.
  - `### Critical Choices`: a wrong pick can lose a real event or member data, break
    live code, or is hard to change after merge. Every path that refuses or locks out
    a member (fail closed) goes here too. Usually 0 to 2.
  - `### Other Routine Choices`: every other logged choice, such as names, code
    placement, values copied from the plan, and log details.
  - Use the file's own split when it has one, such as a "Routine notes" list. Else
    sort each choice by the test above.
  - Omit a section with no choices. Omit both when the file does not exist or is empty.
- Put the other documentation changes in their own `### Docs` section. Do not repeat a
  file from the Must review group. Omit the section when no file is left.
- End with `## Test plan`. Describe covered behavior and recorded results without
  listing individual test files. When independent verification was performed, preserve
  or add the evidence block below inside the test plan. If verification was requested
  but no results are available, state what remains unverified. Omit it otherwise.

```markdown
## Summary

[One paragraph: larger project goal, verified Linear project link when applicable, and
the main rule or outcome.]

### What this PR adds

- [One part this PR adds, such as an endpoint's method, path, caller, and result.]
  - [A detail of that part.]

### Not in this PR

- [Deferred or inactive work.]

### Stack

1. [link to the bottom PR] — [open, merged, or closed]
2. [link to this PR] — [state] ← this PR
3. [link to the PR above] — [state]

These PRs merge from the bottom up. To undo one, first revert each PR above it, top first.

### Database changes

[Made-up example. Replace it with this PR's changes.]

```text
order_events                             NEW collection
└── {eventId}                            one record per payment event
    ├── state: string                    "done" = everything finished, the order matches the payment
    │                                    "unmatched" = no order with that ID, a person must check
    ├── eventType: string                e.g. "order.paid"
    ├── createdAt: timestamp             first save
    └── expireAt: timestamp              first save + 30 days, then deleted automatically

customers
└── {customerId}                         no change (we only check that it exists)
    └── orders
        └── {orderId}                    CHANGED: was saved only by the shop, now by the backend too
            ├── paidAt: timestamp|null   NEW: when the payment finished
            ├── total: number            CHANGED: was dollars, now cents
            └── status: string           same
```

No field is renamed or removed. Existing orders need a migration: `total` changes to cents.

### Changed file tree

```text
.
├── [production path]
└── [documentation path]
```

### Review order

**Read first**

Short on time? Read `[riskiest file]`, then `[next riskiest file]`. Mistakes there can
[the harm].

- [ ] `[key model file]` — [What callers send and get back, or what we save.] Hard to
  change later: [who relies on it.]
- [ ] `[routes or entry point file]` — [Who can call it and what it starts.]
- [ ] `[main decision file]` — [What it decides.] Hard to change later: [what, and why.]
- [ ] `[next important file]` — [What it does next.]

**Must review: rules and docs we decide from**

- [ ] `[skill, CLAUDE.md, plan, or other key doc]` — [The rule or decision that changed.]
  Was: [old rule, or "no rule"]. Now: [new rule]. Steers: [what later work follows it.]

**Then skim**

- [ ] `[other production file]` — [What it does.]
- [ ] `[shared dependency]` — [What shared behavior it provides.]

### [Important behavior, if it needs explanation]

- [Short explanation of the behavior, risk, or boundary.]

### Critical Choices

- [ ] [What was decided] — [why] — [what it costs if wrong]

### Other Routine Choices

- [ ] [What was decided] — [why] — [what it costs if wrong]

### Docs

Updates `[documentation path]` to match the implemented behavior and remaining work.

## Test plan

- [x] [Recorded command or check] — [result]
- [x] [Important behavior covered, without listing test files]

**Independent verification on `[tested commit]`**

[Who verified it, when, and on which real app or test environment. Include relevant
backend revision, ruleset, or test cost only when they clarify what was verified.]

| Check | Observed |
| --- | --- |
| [Behavior or failure exercised] | [What the verifier actually saw or independently read.] |
```

Keep one sentence per production file or behavior, plus the `Hard to change later:` note
and the Must review details. Leave out internal argument names,
before/after implementation narration, test-file lists, package marker files, and stats.

## Guidelines

- **Write for a human with no project context**: Apply plain English to every
  section, including file descriptions and tests. Say who does what and what
  happens. Replace technical shorthand or explain it where needed.
- For example, write "repeated reports do not create duplicates; keep any provider
  confirmation already received" rather than "idempotent webhook-first persistence."
- Put production files in review order and explain behavior in execution order.
  Separate work in this PR from later work.
- Use Bug Fixes only for application bugs that existed before this PR. Omit the
  section otherwise.
- Omit self-review fixes entirely. Do not describe fixes made while implementing
  or reviewing this PR's new code.
- **Be concise**: Focus on WHAT changed, and WHY it changed, not HOW (code details)
- **No internal names**: Don't name constants, env vars, or internal function args in the summary — describe behavior, not implementation. Database field names are the exception: show them in Database changes
- **Highlight key files**: Only mention files with significant changes
- **Show the changed structure**: Include a production-and-docs file tree before
  the review-order bullets; omit tests and package marker files
- **Group related changes**: Use subsections for organization
- **Include test coverage**: Summarize covered behavior and recorded results, but
  do not list individual test files
- **Explain feature flow**: Use short behavior subsections when the flow needs context
- **No stats section**: Do not include line counts, file counts, or diff stats
- Never merge the PR.

## Final validation checklist

- [ ] Summary starts with the larger goal and verified Linear project link when applicable.
- [ ] Summary states what this diff adds, not just what the project will do.
- [ ] After the opening paragraph, the Summary is short bullets under `###` headings:
      no other paragraphs, no bold lead-ins, and deferred work in `Not in this PR`.
- [ ] A stacked PR has a Stack section that links every PR in the stack, bottom first,
      marks this PR, and gives the merge and undo order. Other PRs have no Stack section.
- [ ] Each added or changed HTTP endpoint has its method and full path stated.
- [ ] Caller permissions, saved data, and inactive or deferred work match the code.
- [ ] A PR that changes the database schema has a Database changes tree that matches the
      code that saves the fields. Other PRs have no Database changes section.
- [ ] A changed-file tree shows production and documentation paths only; test and
      package marker files are omitted.
- [ ] Review order has a Read first group and a Then skim group, with a task checkbox,
      exactly one file, and one concise sentence per bullet.
- [ ] Every changed skill, agent rule, plan, spec, convention, schema doc, and runbook is
      in the Must review group, with what each rule was, what it is now, and what it
      steers. Only wording, link, format, and generated changes are left in Docs. Checked
      against the full list of changed files that are not code.
- [ ] Read first goes models, entry points, main decisions, then the files they call. With
      more than 3 files, a `Short on time?` line names the riskiest 2 or 3 and the harm.
- [ ] Read first includes the key model files and every file with a change that is hard
      to change later. Each of those says what is hard to change and why, checked
      against the diff and the full list of types in Format.
- [ ] Every logged choice from `.context/critical-choices.md` is in exactly one of
      Critical Choices or Other Routine Choices, as a task checkbox with its reason
      and its cost if wrong. Critical Choices holds only choices that pass its test.
      Each section is absent when it has no choices.
- [ ] Other documentation changes have their own section, with no file listed twice.
- [ ] Every file description explains behavior, not just a list of mechanisms.
- [ ] Read the entire summary as an unfamiliar reviewer: actors, fields, outcomes,
      and necessary technical terms are clear, and flow steps are in order.
- [ ] Bug Fixes is absent unless this PR fixes a pre-existing application bug.
- [ ] Self-review fixes are omitted entirely, with no exceptions or asides.
- [ ] Tests reported as passed have recorded results; planned or unrun tests are
      not described as passed. Preserve useful existing limitations and status.
- [ ] Independent verification names the tested commit and separates observed results
      from expectations. Preserve useful existing evidence and redact private data.
- [ ] Read back the saved GitHub body and confirm the same structure and facts.

## Example Prompts

- "Create a PR summary"
- "Summarize this PR"
- "Write a brief PR description"
- "Generate PR summary markdown"

## Output

Always write the summary directly into the GitHub PR description via `gh pr edit`
or `gh pr create` (see Usage) — never a local markdown file. Confirm before
pushing the branch or creating a PR if neither exists yet.
