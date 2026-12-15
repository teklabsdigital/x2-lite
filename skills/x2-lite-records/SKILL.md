---
name: x2-lite-records
description: "The x2-lite record formats: sprint states, naming, verdicts, the loop's rules, review and plan-revision files, the attacker table, and templates for the objective, decision log, sprint report and handback. Load it before writing any of them."
user-invocable: false
---

# x2-lite records

The formats of the project's records in `docs/project-management/`, and the loop's rules the roles consult while writing them.

## The loop

- Each sprint runs in a fresh worker session, started with the worker skill and one pointer: the "Next sprint" section of the previous handback. Scope travels through filed handbacks, never through pasted chat.
- Rework comes before any new scope. Each sprint's first briefed task commits the previous sprint's coordination record.

## Sprint states

| Files present | State |
|---|---|
| `report.md` only | Waiting on coordinator review |
| `report.md` + `handback.md` | Sprint closed. Next scope is in the handback |

## Naming

- Sprint folders are sequential with a short slug: `S01-login-page`, `S02-...`
- One report and one handback per sprint. If a sprint has parallel workstreams, suffix both files the same way: `report-parser.md` pairs with `handback-parser.md`.

## Verdicts

- **accepted**: scope met, proceed to the next sprint as instructed.
- **accepted-with-conditions**: proceed, but complete the listed conditions first.
- **rework**: scope not met. Fix the listed items, then update the report in place and note what changed. The coordinator reviews again.

## Rules

- Do not restate the objective or prior decisions in reports. Link them.

## Review files

The coordinator files a blind review as `review-NN-blind-<report>.md`: the agent's output verbatim, then its ruling on each finding. Inside the planning loop, the round is filed as `plan-review-NN.md` instead: section A the coordinator's findings with a cites-checked table, section B the blind findings with the tree check and a verdict on each, section C the instruction to the worker.

## Plan revisions

Rev N+1 is `plan-01-<name>-revN+1.md`, written by editing a copy of rev N: the structure, the goals and every section the review did not touch are carried verbatim, and the only changes are the ones the review asked for, each mapped to its section in a "what changed" table at the end of the plan. A revision is never regenerated from memory. Rev N stays in the folder as the record. The coordinator checks this with a line diff between the two revisions: the unchanged, removed and added counts, and then the removed lines read one by one, each matched to the review item that asked for the change or to the line that now carries its substance. A removed line that matches neither is a lost decision and a finding. Churn beyond the review's items is a finding in itself, and a revision that replaces more than it keeps is sent back as a delta. At every round the brief's section 0 rulings, the goals and the departures table are traced into the new revision as well; the plan cites the ruling row it acts on, so the trace is a grep and a read, not a judgement.

## The attacker table

For every attacker profile × goal, the agent marks each cell BLOCKED (cite the check), RESIDUAL (cite where the plan names it) or NEW (give the attack and the smallest fix).

- **Attacker profiles:** copied credential, stolen device, known password, tenant admin, shared address, network edge, deactivated user.
- **Goals:** read data, keep access after an ending, deny service, sign out or lock out, evade the logs, rebind.
- **Seams it also probes:** races, the release changeover, clocks, caches across restart, and every limit's "who can reach it, with how many credentials".

## Templates

### `docs/project-management/OBJECTIVE.md`

```markdown
# Objective

_One or two sentences: what the project is for and who it serves._

## What success looks like

_Numbered outcomes, each one someone could check._

## Guardrails

_Numbered rules every sprint keeps._

## Out of scope

_What the project will not do._
```

### `docs/project-management/DECISIONS.md`

```markdown
# Decisions

Only the coordinator writes here. A row is superseded by a new row that cites it, never edited away.

| Id | Date | Decision | Reason | Source |
|---|---|---|---|---|
```

### `docs/project-management/sprints/<sprint-id>/report.md`

```markdown
# Sprint report: _sprint-id_

- **Goal**: _one line, as set in the previous handback or OBJECTIVE.md_
- **Status**: complete | partial | blocked
- **Branch / commits**: _branch name and commit range_

## Blockers

_Anything stopping progress, and what is needed from whom to clear it. "None" if none._

## What shipped

_Bullet list. Each item says what changed and where (file paths)._

## Evidence

_Commands run and their results. Test runs with pass/fail counts, build output, screenshots for UI. Every item under "What shipped" must be covered here._

## Decisions made

_Decisions taken during the sprint that the coordinator should ratify or veto. "None" if none._

## Deviations from plan

_Anything done differently from the handback instructions, and why. "None" if none._

## Open questions

_Questions for the coordinator. Number them (Q1, Q2, ...) so the handback can answer by number._
```

### `docs/project-management/sprints/<sprint-id>/handback.md`

```markdown
# Handback: _sprint-id_

- **Verdict**: accepted | accepted-with-conditions | rework
- **Reviewed**: _date_

## Review notes

_What was checked and what it showed. Reference the report's sections directly. Call out anything that drifts from OBJECTIVE.md or the guardrails._

## Answers

_Answers to the report's open questions, by number (Q1, Q2, ...)._

## Conditions

_Only for accepted-with-conditions or rework. Numbered, explicit, each independently verifiable. These land before any new scope._

## Next sprint: _next-sprint-id_

- **Goal**: _one line_
- **Scope**: _numbered and explicit. What is in._
- **Out of scope**: _what must not be touched this sprint._
- **Watch out for**: _guardrails specific to this scope: invariants to keep green, contracts that must move together, patterns to follow._
```
