# x2-lite

A set of skills for Claude Code that runs a team of coding agents through sprints.

In The Matrix, Neo has kung fu loaded straight into his head. x2-lite does the same for Claude with team management, so one session can run a team of agents as their project manager. You install the skills by copying them into your repository; there is no package, build step or service.

## The problem, then the answer

Once you run more than one coding agent, you become the project manager. You brief each agent, carry messages between them, check every claim of "done", remember what was decided, and keep the loop turning by hand.

x2-lite gives you one coordinator that manages the team of agents and the agentic loop (brief, build, check, repeat) for you. It writes each sprint's scope and the workers' instructions, has every plan reviewed, checks the evidence itself and keeps the record. You make the decisions that are yours, and it brings them to you one at a time, in plain English, each with a recommendation. It can start the workers and reviewers itself as subagents, take a sprint from brief to a reviewed plan, and open the build on your word. Or you can run each worker in its own session and paste the prompts it writes.

## Problems it solves

| Problem | What answers it |
|---|---|
| Agents drift from the goal | One written objective, and a fixed, numbered scope for each sprint |
| "Done" without proof | Every done claim carries evidence, and the coordinator checks it before the work is accepted |
| Plans that sound right and are not | Every plan is reviewed against a written standard, then read blind by a second agent that sees only the plan and the standard, before anything is built |
| Decisions lost between sessions | A decision log that only the coordinator writes |
| Nobody knows the state of the work | Sprint records you can read from the files alone, with no other tracker |

## What is in the box

- [`/coordinator`](.claude/commands/coordinator.md), the coordinator skill, loads the [coordinator role](docs/project-management/COORDINATOR.md): writes sprint scope, reviews plans and reports, checks evidence, writes no code.
- [`/worker`](.claude/commands/worker.md), the worker skill, loads the [worker role](docs/project-management/WORKER.md): builds one sprint's scope and reports back with evidence.
- [The plan standard](docs/project-management/PLAN-STANDARD.md): ten things a plan must do, in order of importance.
- [The blind plan reviewer](.claude/agents/blind-plan-reviewer.md): an agent that reads only the plan and the standard, so it has none of the context that hides a plan's gaps.
- [The sprint report template](docs/project-management/templates/sprint-report.md) and [the handback template](docs/project-management/templates/handback.md): what the worker reports and what the coordinator answers.
- Starter templates for [the objective](docs/project-management/templates/OBJECTIVE.md) and [the decision log](docs/project-management/templates/DECISIONS.md).
- [The loop and its rules](docs/project-management/README.md): how the files fit together.

## How a sprint runs

1. The project starts from one written objective. The first sprint takes its scope from it; each later sprint takes its scope from the previous handback.
2. The coordinator starts a worker as a subagent, or you start a fresh session with `/worker`, pointed at that scope. It works only to what the files say.
3. For a complex change, the worker writes a plan to the standard. The coordinator reviews it, then has the blind reviewer read it, and the build starts only when you sign off.
4. The worker builds. Every done claim comes with the command and its result. Blockers come early, and the worker may put a decision to you directly.
5. The worker's report comes back to the coordinator directly, or you paste it in. The coordinator files it, runs the checks itself, and rules on each decision the worker made. Decisions that outlast the sprint go into the decision log.
6. The coordinator writes the handback: a verdict (accepted, accepted with conditions, or rework) and the next sprint's numbered scope. Rework comes before any new scope.

A sprint folder holding only `report.md` is waiting on the coordinator. One holding `report.md` and `handback.md` is closed.

## Getting started

1. Open Claude Code at the root of your own repository and paste this prompt:

   ```text
   Install x2-lite from https://github.com/teklabsdigital/x2-lite into this repository by following the Manual installation steps in its README. Do not overwrite existing files, and do not commit.
   ```

   Prefer to do it by hand? See [Manual installation](#manual-installation) below.
2. Restart the session (or start a new one) so the new skills load, then run `/coordinator`.
3. The coordinator offers to create `OBJECTIVE.md` and `DECISIONS.md` from the templates. Tell it what the project is for, what success looks like, and the guardrails every sprint keeps.
4. Start build work with `/worker`, or let the coordinator start workers itself.

The model choice is yours. The method assumes a stronger model coordinating and the tier beneath it for workers and reviewers; the reviewer agent names `opus` in its file, so change it there if you choose otherwise.

## x2-lite and x2-method

[x2-method](https://github.com/teklabsdigital/x2-method) is the fuller method: this process layer plus a kernel, which is starter code and a catalogue of claims, rules that each name how they are enforced. x2-lite is the process layer without the kernel. The role files still point at that claims catalogue on GitHub for cross-cutting requirements such as security, testing and data.

## Manual installation

1. Clone x2-lite somewhere outside your project. The commands below put it beside your project, in `../x2-lite`.
2. Copy the three `.claude` files and the `docs/project-management/` folder into your repository root, at the same paths. Do not copy x2-lite's own README.md, LICENSE or CLAUDE.md. `cp -n` never replaces a file you already have.
3. Check that the four files listed by `ls` now exist. `ls` reports an error for any that is missing.
4. Open Claude Code in your repository and run `/coordinator`.

Run these from the root of your repository, in a POSIX shell such as bash, zsh or Git Bash:

```sh
git clone https://github.com/teklabsdigital/x2-lite.git ../x2-lite
mkdir -p .claude/commands .claude/agents docs
cp -n ../x2-lite/.claude/commands/coordinator.md ../x2-lite/.claude/commands/worker.md .claude/commands/
cp -n ../x2-lite/.claude/agents/blind-plan-reviewer.md .claude/agents/
cp -Rn ../x2-lite/docs/project-management docs/
ls .claude/commands/coordinator.md .claude/commands/worker.md .claude/agents/blind-plan-reviewer.md docs/project-management/COORDINATOR.md
```

In Windows PowerShell, you can do the same with `Copy-Item` or File Explorer.

The files are licensed under CC BY 4.0, so keep the credit if you share your adapted copy.

## Licence

Everything here is licensed under CC BY 4.0. See [LICENSE](LICENSE).
