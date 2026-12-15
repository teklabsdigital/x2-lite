---
name: x2-lite-plan-standard
description: "The x2-lite plan standard: what a worker's plan must do, in order of importance. Load it before writing or reviewing a plan."
user-invocable: false
---

# The plan standard

What a worker's plan must do. The worker writes every plan to it (the worker skill). The
coordinator reviews against it, then has the plan read blind against it by the `blind-plan-reviewer`
agent, which sees only this file and the plan (the coordinator skill). This is the one
copy. Change it here and both sides change.

Each item says what success looks like. The items are in order of importance.

"Plain English" throughout means no jargon, not a lowered register: short sentences, everyday words,
and every term a newcomer would not know either explained or replaced.

## 1. The problem comes first

**Success looks like:** someone who has never seen the project reads the first screen of the plan and
can say, in their own words:
- what is wrong today;
- who it hurts, and how;
- what will be different when the plan is done;
- in a sentence or two, how the plan gets there.

The opening describes a problem someone has, not work to be done. "Customers who forget their
password wait a day for a reset email, and many give up" is a problem. "Add a reset token table"
is work.

The goals are numbered, and each one is an outcome someone could check, not a task. Read together,
the goals answer the problem, so meeting all of them means the problem is gone.

Every later section opens the same way: a short plain-English overview of what it does and why,
before its technical detail. A reader who skips every technical part still follows the plan.

## 2. Security and privacy

**Success looks like:** for every new or changed thing that touches data (a table, route, screen,
export, log, fixture or error message), the plan answers each question below in one or two sentences.
A reviewer never has to guess.

- **Tenants stay apart.** The plan says how each new read and write is limited to one tenant,
  and names the test that proves it cannot return another tenant's rows.
- **Only the right people can do it.** It names who may see or do each new thing, and where that is
  enforced on the server. The screen hiding a button does not count.
- **Every endpoint is secured at the controller.** For each new or changed route, the plan lists
  the authorisation it carries (the role or permission) and how the tenant is resolved. Nothing is
  open by default, and nothing relies on a later layer alone to refuse. Each route has tests proving:
  - a caller without the permission is refused;
  - a caller from another tenant is refused;
  - the request is checked for shape and size, and accepts only the fields it expects.
- **Sensitive data goes only where it is meant to.** It lists where sensitive data will flow. Sensitive
  data never reaches logs, test fixtures, error text or chat. Exports and reports carry it only under
  a named rule. Test data is synthetic. The project names what counts as sensitive.
- **Nothing withheld in one place is shown in another.** Where one surface hides a value, the plan
  says what every other surface showing the same record does with it.
- **Outside input is checked.** Anything from a user, a file, an import or another system is checked
  for shape and size before it is trusted, and the plan says where.
- **Secrets stay secret.** No keys, passwords or connection strings in code, files or output.

Where an answer is "not affected", the plan says so and why, in one line.

## 3. Every claim carries its evidence

**Success looks like:** every statement about how things are today comes with its proof beside it.
That proof is a file and line, a count and how it was taken, a test name, or command output. A reader
could check any claim in under a minute.

Strong words are earned. "Never", "always", "complete", "safe", "proven", "nothing else uses it" and
"X already does Y" each point to the search, test or reading that makes them true. Anything not yet
checked is labelled as an assumption, with how and when it will be checked.

## 4. No errors

**Success looks like:** every number, name, count and cross-reference agrees everywhere it appears.
Sums are shown with their working and add up. A section a step points to exists and says what the
step says it does. Units are stated, such as characters or bytes, and hours or days.

## 5. Validation and test coverage

**Success looks like:** a reader can see how every change will be proven, and would trust that proof.

- **Goals and tests are linked.** A table or list maps each goal to its steps and tests. Every goal
  has at least one test, and every step serves a goal.
- **The edges are tested, not only the happy path.** For each change the plan names tests for:
  - the normal case;
  - failure and refusal;
  - each limit, exactly at it and one past it;
  - empty and missing input.
- **Services are tested at their seams.** Services break where they meet: service to repository,
  service to service, server to client, and system to an outside system. The plan's tests for a
  service drive it through those joins, with real collaborators where it can, rather than isolating
  it with mocks. A unit test is used where the logic is intricate on its own, not as the main proof.
- **Client behaviour is proven through the client services.** The UI is a thin layer over the client
  services, so the services carry the behaviour. The plan exercises them end to end against the real
  server. That is the main check that the client behaves, apart from CI.
  The UI's own tests cover only what the UI adds.
- **Each test can fail.** For each key test, the plan says what it would catch: "this fails if the
  bound is off by one". A test built from the same assumptions as the code it checks is named as such
  and backed by one that is not.
- **Tests come first.** Tests for new behaviour are written before the code, and seen to fail first.
- **What already works stays working.** The plan names the existing behaviour its change could break,
  and the existing or new tests that guard it.
- **Done is checked for real.** It names one check on the real path after the build: which screen or
  run, who does it, and what they should see. Only then is the work done.

## 6. Choices are complete

**Success looks like:** where the plan chooses between options, it:
- lists them;
- says why no other option exists;
- gives the reason for its pick;
- says what the choice costs.

Two cases that behave differently are named separately. Before adding a new capability, the plan
shows that a missing step in the existing path would not do.

## 7. Nothing is built that no goal needs

**Success looks like:** every new file, type, setting, option or layer traces to a numbered goal. The
plan names the existing code it reuses. Where it creates something new, it says what it tried to reuse
and why that did not fit. Nothing is added "for later" or "in case".

## 8. Sound architecture

**Success looks like:** the plan names where each piece of work goes, and every placement follows
these principles.

- **Reuse first.** Extend what exists before adding anything new. A near-duplicate of something that
  exists is a defect.
- **Follow the existing pattern.** Do a new thing the way the codebase already does similar things.
  A new pattern needs a reason the old one cannot serve.
- **Layers keep their jobs.** Controllers route and return, and call one service. Services hold the
  business logic. Repositories hold data access. The UI draws what the client services give it. No
  layer skips another or does another's job.
- **Dependencies are injected.** A class receives what it needs through its constructor, as
  interfaces, and never creates its own collaborators or reaches for them statically. Every service
  can then be built in a test with real or substitute parts, and wired once at the composition root.
- **Interfaces are small and reusable.** Each describes one capability in the caller's terms, not
  one implementation's shape. It is small enough to implement twice, and general enough that a
  second feature could use it unchanged.
- **Outside things sit behind providers.** A database, AI model, file store, clock or external system
  is reached through an injected interface. This allows it to be swapped or faked at the seam, and
  keeps the logic free of it.
- **One source of truth.** Each fact is stored or computed in one place. Everything else reads it
  from there.
- **Depend on contracts.** Parts depend on interfaces and shared types, not on each other's
  internals. Dependencies point toward the core, never out of it.
- **Small, single-purpose pieces.** Each class, service or component does one job. Reusable
  components take everything they need as inputs and know nothing of the feature using them.
- **The platform stays general.** Business meaning belongs to the thing that owns it, such as the
  billing module. Shared surfaces only carry and draw that meaning.
- **Simple over clever.** No abstraction until a second real use needs it.

Every new dependency and every boundary crossed is named, with why it is right.

## 9. Build order and risk

**Success looks like:** the plan's order puts the least certain or most dangerous part first, so a
wrong assumption surfaces early and cheaply. Each step leaves the system working. Anything hard to
undo (a migration, a deletion, a data change, a rollout) has:
- a proof that it is right, before it runs;
- a way back if it is wrong;
- a named person who approves it.

Stop points are marked, and the plan says what would make the worker stop and report.

## 10. A newcomer could start from it

**Success looks like:** a capable engineer new to the project could begin work from the plan alone
without asking a question that changes the design. It covers:
- what happens when things fail;
- the data that already exists and how the change treats it;
- sizes and limits;
- what else runs at the same time;
- who is affected;
- anything deliberately left out, and why.
