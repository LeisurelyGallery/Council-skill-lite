---
name: dev-council
description: Low-cost quality gate for software work, modelled on the LLM Council but built to cut rework. Runs a "plan gate" before coding (are the requirements, edge cases, acceptance criteria and test plan clear?) and a "ship gate" after coding (do the real checks pass, does the diff meet production standards, what will break?). Five review lenses in one pass by default, two cheap reviewer subagents only for risky changes. Use when the user says "dev council", "council this plan/change", "plan gate", "ship gate", "pressure-test this design", "sanity-check before I build", "is this ready to merge/ship", "does this meet industry standard", or complains about rework, recurring bugs or sub-standard deliveries. Also use before starting a multi-file feature or before opening a PR when the user wants it checked. Not for one-line fixes, factual questions, or a full bug hunt across the branch (use /code-review for that).
argument-hint: "[plan|ship] [deep] [what to review]"
---

# Dev Council

Most rework does not come from typos. It comes from three places: building the
wrong thing (fuzzy requirements, unstated assumptions), missing the unhappy path
(edge cases, partial failure, bad input), and skipping production concerns
(observability, retries, config, migrations, tests that assert nothing). This
skill puts two cheap checkpoints where those problems are cheapest to fix:

- **Plan gate**: before code is written. Catches "wrong thing" and "missed case"
  problems while they cost a sentence to fix instead of a rewrite.
- **Ship gate**: after code is written, before it is reported done or a PR is
  opened. Catches what the plan gate could not see, backed by real tool output.

It borrows the council idea (several thinking styles that disagree with each
other) but drops what makes the original expensive: no five separate advisors,
no peer-review round, no chairman agent. One reviewer applies five lenses in a
single structured pass. That is roughly one extra response instead of eleven
subagents.

## Choosing the gate and the depth

Read the argument first: `plan` or `ship` picks the gate, `deep` forces deep mode.
With no argument, infer it: if there is no code change yet (an issue, an idea, a
plan), run the plan gate; if there is a diff, run the ship gate.

**Quick mode (default)**: you do the review yourself, in this conversation, with
no subagents. Use it for anything within the normal micro-task size (about 5
files / 200 changed lines).

**Deep mode**: only when the user asks for it, or the change touches something
where a miss is expensive: authentication or authorisation, secrets, data
deletion or migration, CDC/connector or schema changes that affect downstream
consumers, money, or a public API contract. Say in one line why you went deep.
Deep mode adds exactly two reviewer subagents (see below), never more.

## The five lenses

Every review, at either gate, looks through all five. They are meant to pull
against each other, which is what surfaces blind spots.

1. **Skeptic**: what breaks? Empty, null, duplicate, huge or malformed input;
   concurrency and ordering; partial failure halfway through; time zones and
   clock skew; retries that double-apply; the dependency that is down.
2. **Standards**: does it meet the bar a senior reviewer at a well-run company
   would hold? The project's own rules first (CLAUDE.md, AGENTS.md, lint and
   type config, existing patterns in neighbouring code), then the domain
   checklist in `references/checklists.md`.
3. **Operator**: what happens in production? Can it be deployed and rolled back
   safely, is it idempotent, are failures visible in logs and metrics, are
   timeouts and resource limits set, is config externalised, does a migration
   lock or rewrite a large table?
4. **Tester**: would the tests catch a regression? Is the failure path tested,
   not just the happy path? Do the assertions check behaviour, or only that
   nothing raised? Is there a test for the bug being fixed?
5. **Newcomer**: could someone new to the codebase understand and safely change
   this? Unclear names, hidden coupling, duplicated logic, clever code where
   plain code would do, missing docs for a non-obvious decision.

Open `references/checklists.md` and read only the sections that match what the
change touches (for example "Data pipelines" and "Containers" for a Kafka
Connect deployment change). Do not read the whole file.

## Plan gate

Input: the task, issue, plan or idea. Before reviewing, skim the relevant code
just enough to ground the review: the files the change will touch and one or two
neighbours that show the existing pattern. Do not explore the whole repository.

Then produce:

```
## Plan gate: <short title>

**Goal (restated):** <one sentence, in terms of observable behaviour>

**Acceptance criteria** (each must be checkable by a test or a command):
- [ ] ...

**Assumptions to confirm**: only ones that change the design if wrong.

**Pre-mortem**: "it shipped and caused rework because..."
- <lens>: <most likely failure> → <what the plan should do about it>
(3-6 items, highest risk first; skip lenses with nothing real to say)

**Standards that apply**: the 3-5 checklist items that matter here, not all of them.

**Test plan**: which tests to add or change, including at least one failure path.

**Scope**: files expected to change. If it exceeds the project's task-size rule,
propose the split.

**Verdict:** GO | GO WITH CHANGES | CLARIFY FIRST
```

Use CLARIFY FIRST when a wrong guess would mean rework. Then ask at most three
questions, each with your recommended answer, so the user can reply in a word.
Guessing silently on an ambiguous requirement is the single biggest source of
rework, so it is worth the pause.

When the user approves, the acceptance criteria become the definition of done
for the ship gate. Keep them in the conversation (or in the issue/PR if the user
wants) so the ship gate can check against them.

## Ship gate

Input: the change. Get it with `git diff` against the base branch (or the staged
and unstaged changes if nothing is committed yet). Review the diff, and open the
surrounding code only around lines you need to understand. Reading whole files
you do not need is where review cost goes.

### Step 1: evidence before opinion

Run the project's own checks on what changed. Find them in the CI workflow,
`pyproject.toml`, `package.json`, `Makefile` or similar; do not invent commands.
Typically: the linter, the type checker, and the tests nearest the changed code
(the whole suite only if it is fast). If the frontend changed, its lint and
build. If a check cannot run locally, say so rather than skipping it silently.

A failing check is automatically a blocker. This step catches more real defects
per token than any amount of reading.

### Step 2: review through the five lenses

Every finding must have:
- a location: `path:line`
- a concrete failure scenario: specific input or state → wrong result
- a fix: one or two sentences, or a short code snippet

If you cannot write the failure scenario, it is a hunch, not a finding. Drop it.
This rule is what keeps the review short and the signal high.

Severity:
- **Blocker**: will cause wrong data, a crash, a security hole, data loss, or a
  failed deploy; or a check from step 1 fails; or an acceptance criterion is not met.
- **Should fix**: real issue that will cost later (missing failure-path test,
  no timeout, swallowed error, unlogged failure), but will not break on day one.
- **Nit**: style or naming. At most three, and only if they are not covered by
  the linter.

### Step 3: report

```
## Ship gate: <short title>

**Checks run:** <command> → pass/fail (one line each)
**Acceptance criteria:** <n>/<m> met (list any not met)

### Blockers
1. `path:line` [lens] <problem>. Fails when <scenario>. Fix: <fix>.

### Should fix
...

### Nits
...

**Prevent recurrence:** <if a finding is a pattern that has happened before or is
likely to recur, the one rule to add to CLAUDE.md/AGENTS.md or a lint rule that
would catch it automatically; otherwise omit>

**Verdict:** SHIP | FIX THEN SHIP | REWORK
```

Empty sections are fine and good news. Say "No blockers" rather than padding.
Use REWORK only when the approach itself is wrong (not when there are many
small fixes); explain what approach would work instead.

Do not edit code during the review. Offer to fix the blockers and should-fixes
afterwards; the user decides. The "prevent recurrence" line is the part that
stops the same rework from coming back, so include it whenever it applies, but
do not edit CLAUDE.md or AGENTS.md without the user's go-ahead.

## Deep mode

Spawn two reviewer subagents in parallel, on a smaller model (Sonnet or Haiku)
to keep the cost down. Give each only what it needs: the plan or the diff, the
acceptance criteria, the list of changed files, and the relevant checklist
sections pasted in. Tell them to read only the changed files and their direct
callers.

- **Reviewer A, "breaks"**: Skeptic + Tester lenses.
- **Reviewer B, "production"**: Standards + Operator + Newcomer lenses.

Each returns findings in the format above (location, failure scenario, fix,
severity), at most eight findings, no preamble. You then:

1. Verify each finding against the code yourself; drop any you cannot confirm.
2. Merge duplicates, and note where the two reviewers disagree, because a
   disagreement usually marks a genuine trade-off the user should decide.
3. Produce the normal report. Mention in one line that two reviewers ran.

That is two subagents and one synthesis, against the original council's eleven.

## Keeping it cheap

- Default to quick mode. Most changes do not need subagents.
- Review the diff, not the repository.
- Prefer running a check to reasoning about whether it would pass.
- Cap the output: findings with no failure scenario are dropped, nits are capped
  at three, the pre-mortem at six items.
- Do not re-review unchanged code on a second ship-gate run: review only what
  changed since the last run, and confirm earlier blockers are fixed.
