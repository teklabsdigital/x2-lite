# x2-lite

A set of skills for Claude Code that runs a team of coding agents through sprints.

In The Matrix, Neo has kung fu loaded straight into his head. x2-lite does the same for Claude with team management, so one session can run a team of agents as their project manager. You install it as a Claude Code plugin, or copy four skill folders and one agent file into your repository; there is no build step or service.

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

- `/x2-lite:coordinator` (`/coordinator` when copied in) loads the [coordinator role](skills/coordinator/SKILL.md): writes sprint scope, reviews plans and reports, checks evidence, writes no code.
- `/x2-lite:worker` (`/worker` when copied in) loads the [worker role](skills/worker/SKILL.md): builds one sprint's scope and reports back with evidence.
- [The plan standard](skills/x2-lite-plan-standard/SKILL.md): ten things a plan must do, in order of importance.
- [The blind plan reviewer](agents/blind-plan-reviewer.md): an agent that reads only the plan and the standard, so it has none of the context that hides a plan's gaps.
- [The record formats](skills/x2-lite-records/SKILL.md): the loop's rules and the templates for the objective, the decision log, the sprint report and the handback.

The plan standard and the record formats are skills the roles load themselves; they do not appear in the `/` menu.

## How a sprint runs

1. The project starts from one written objective. The first sprint takes its scope from it; each later sprint takes its scope from the previous handback.
2. The coordinator starts a worker as a subagent, or you start a fresh session with the worker skill, pointed at that scope. It works only to what the files say.
3. For a complex change, the worker writes a plan to the standard. The coordinator reviews it, then has the blind reviewer read it, and the build starts only when you sign off.
4. The worker builds. Every done claim comes with the command and its result. Blockers come early, and the worker may put a decision to you directly.
5. The worker's report comes back to the coordinator directly, or you paste it in. The coordinator files it, runs the checks itself, and rules on each decision the worker made. Decisions that outlast the sprint go into the decision log.
6. The coordinator writes the handback: a verdict (accepted, accepted with conditions, or rework) and the next sprint's numbered scope. Rework comes before any new scope.

A sprint folder holding only `report.md` is waiting on the coordinator. One holding `report.md` and `handback.md` is closed.

## Getting started

1. In Claude Code, install the plugin:

   ```text
   /plugin marketplace add teklabsdigital/x2-lite
   /plugin install x2-lite@x2-lite
   ```

   Prefer to copy the files into your repository instead? See [Manual installation](#manual-installation) below. Use one or the other, never both.
2. Restart the session (or start a new one) so the plugin loads, then run `/x2-lite:coordinator`.
3. The coordinator offers to create `OBJECTIVE.md` and `DECISIONS.md` from the templates. Tell it what the project is for, what success looks like, and the guardrails every sprint keeps.
4. Start build work with `/x2-lite:worker`, or let the coordinator start workers itself.

The model choice is yours. The method assumes a stronger model coordinating and the tier beneath it for workers and reviewers. The coordinator passes the tier beneath its own to every subagent it starts; if it cannot tell its own model, it says so and starts no subagent until you name the tier.

## x2-lite and x2-method

[x2-method](https://github.com/teklabsdigital/x2-method) is the fuller method: this process layer plus a kernel, which is starter code and a catalogue of claims, rules that each name how they are enforced. x2-lite is the process layer without the kernel. The skills still point at that claims catalogue on GitHub for cross-cutting requirements such as security, testing and data.

## Manual installation

To have Claude do it, open Claude Code at the root of your own repository and paste this prompt:

```text
Install x2-lite from https://github.com/teklabsdigital/x2-lite into this repository by following the Manual installation steps in its README. Do not overwrite existing files, and do not commit.
```

By hand:

1. Clone x2-lite somewhere outside your project. The commands below put it beside your project, in `../x2-lite`.
2. The block copies the four skill folders and the agent file only if none of the five is already there; otherwise it copies nothing and prints what it found, which you remove or rename first (see [Upgrading from a copied-in version](#upgrading-from-a-copied-in-version)). The last line checks that the five paths exist.
3. Copy all four skill folders: the roles and the reviewer find the plan standard and the record formats by name, and a missing one is skipped without warning.
4. Open Claude Code in your repository and run `/coordinator`.

Run these from the root of your repository, in a POSIX shell such as bash, zsh or Git Bash:

```sh
git clone https://github.com/teklabsdigital/x2-lite.git ../x2-lite
found=$(ls -d .claude/skills/coordinator .claude/skills/worker .claude/skills/x2-lite-plan-standard .claude/skills/x2-lite-records .claude/agents/blind-plan-reviewer.md 2>/dev/null)
[ -z "$found" ] && mkdir -p .claude/skills .claude/agents && cp -R ../x2-lite/skills/coordinator ../x2-lite/skills/worker ../x2-lite/skills/x2-lite-plan-standard ../x2-lite/skills/x2-lite-records .claude/skills/ && cp ../x2-lite/agents/blind-plan-reviewer.md .claude/agents/
[ -z "$found" ] || echo "Already here, nothing copied: $found"
ls .claude/skills/coordinator/SKILL.md .claude/skills/worker/SKILL.md .claude/skills/x2-lite-plan-standard/SKILL.md .claude/skills/x2-lite-records/SKILL.md .claude/agents/blind-plan-reviewer.md
```

On Windows, run these in Git Bash. PowerShell's `Copy-Item -Recurse` replaces files without asking.

The files are licensed under CC BY 4.0, so keep the credit if you share your adapted copy.

## Upgrading from a copied-in version

Keep `docs/project-management/OBJECTIVE.md`, `DECISIONS.md` and `sprints/`: they are your project's records.
Delete `docs/project-management/COORDINATOR.md`, `WORKER.md`, `PLAN-STANDARD.md`, `README.md` and `templates/`; `.claude/commands/coordinator.md`, `.claude/commands/worker.md` and `.claude/agents/blind-plan-reviewer.md`; and any `.claude/skills/coordinator`, `.claude/skills/worker`, `.claude/skills/x2-lite-plan-standard` and `.claude/skills/x2-lite-records`.
Then install the plugin, or copy the new files in; never both, since a copied-in skill takes the reviewer's bare name ahead of the plugin's.

## Licence

Everything here is licensed under CC BY 4.0. See [LICENSE](LICENSE).
