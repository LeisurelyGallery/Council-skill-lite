# dev-council

A low-cost quality gate skill for Claude Code. It is modelled on the LLM Council idea (several
thinking styles that disagree with each other), but built to cut rework on software changes
instead of running eleven subagents.

- **Plan gate** (before coding): restated goal, testable acceptance criteria, assumptions to
  confirm, a pre-mortem of likely rework causes, applicable standards, test plan and scope.
  Verdict: GO, GO WITH CHANGES or CLARIFY FIRST.
- **Ship gate** (after coding): runs the project's own lint, type and test checks first, then
  reviews the diff through five lenses (Skeptic, Standards, Operator, Tester, Newcomer). Every
  finding needs a `path:line`, a concrete failure scenario and a fix. Verdict: SHIP, FIX THEN
  SHIP or REWORK, plus a "prevent recurrence" rule when a pattern keeps coming back.

## Cost

| Mode | Subagents | When |
|---|---|---|
| Quick (default) | 0 | Normal changes |
| Deep | 2, on a smaller model | Auth, secrets, migrations, schema or connector changes, public APIs |

## Install

Personal (all projects):

```
~/.claude/skills/dev-council/SKILL.md
~/.claude/skills/dev-council/references/checklists.md
```

Project (shared with the team through git):

```
<repo>/.claude/skills/dev-council/SKILL.md
<repo>/.claude/skills/dev-council/references/checklists.md
```

The `SKILL.md` format is the open Agent Skills format, so the same folder also works with other
agents that support it.

## Use

```
/dev-council plan <issue, idea or plan>
/dev-council ship
/dev-council ship deep
```

It also triggers on phrases such as "is this ready to merge" or "pressure-test this design".

## Files

- `SKILL.md`: the workflow, the five lenses and the report formats.
- `references/checklists.md`: standards checklists (security, APIs, CDC and streaming,
  databases and migrations, Kubernetes, frontend, LLM and agent code, observability, tests).
  Claude reads only the sections that match the change.
