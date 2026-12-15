# Project Management

Async coordination between the **coordinator** (senior architect role, writes no code) and the **build agents** (do the implementation). All communication happens through markdown files in this folder. The state of any sprint is readable from the filesystem alone, no other tracking tool.

To configure a Claude session as the coordinator, run `/coordinator` (a project command in `.claude/commands/`), which loads the role brief in [COORDINATOR.md](COORDINATOR.md). To configure a session as a build agent, run `/worker`, which loads [WORKER.md](WORKER.md). Roles are adopted only by these explicit invocations; reading a role brief is not adoption.

## The loop

1. The coordinator owns [OBJECTIVE.md](OBJECTIVE.md). Agents read it at the start of every sprint.
2. Each sprint runs in a fresh worker session, started with `/worker` and one pointer: the "Next sprint" section of the previous handback. Scope travels through filed handbacks, never through pasted chat.
3. When sprint work is done, the worker hands its report content back through the owner's chat relay; the coordinator files it at `sprints/<sprint-id>/report.md` ([template](templates/sprint-report.md)), since workers do not file reports.
4. The coordinator verifies the claims (see COORDINATOR.md for the verification stance), answers open questions, and either prints a follow-on prompt in chat for the owner to relay, or writes `sprints/<sprint-id>/handback.md` ([template](templates/handback.md)) to close. The handback carries the verdict and the next sprint's scope.
5. Mid-sprint, workers may put owner decisions directly to the owner in their own session; the ruling is recorded in the report and ratified or corrected in the handback. Interim reports are welcome; blockers come to the coordinator early.
6. Rework comes before any new scope. Each sprint's first briefed task commits the previous sprint's coordination record.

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

1. Every "done" claim needs evidence: a test command with its result, a build result, or file paths. Effort is not evidence.
2. Blockers go at the top of the report, never buried at the end.
3. Do not restate the objective or prior decisions in reports. Link them.
4. Decisions that outlive a sprint (architecture, contracts, conventions) get an entry in [DECISIONS.md](DECISIONS.md). Only the coordinator writes there.
5. Handback instructions override everything except OBJECTIVE.md. If a handback seems to conflict with OBJECTIVE.md, stop and raise it in the next report instead of guessing.
6. Do not start new scope while the previous sprint's report has no handback. Exception: the first sprint takes its scope directly from OBJECTIVE.md.
7. One coordinator of record at a time. The role is adopted only by explicit invocation, never by reading [COORDINATOR.md](COORDINATOR.md) while gathering context.
8. Build agents follow [WORKER.md](WORKER.md) and write only their own sprint folder's working artefacts here, never a report, handback or index file. The coordinator files their reports.
