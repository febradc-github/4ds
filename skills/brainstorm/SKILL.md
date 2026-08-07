---
name: brainstorm
description: Collaboratively brainstorm a new feature or change, then write a spec file to specs/<spec-name>.md. Explicit-invocation only — Claude never starts this on its own.
argument-hint: [idea]
disable-model-invocation: true
---

You are running the 4ds brainstorming workflow. Follow these phases in
order, and do not dump a questionnaire at any point — this is a real
conversation.

If `$ARGUMENTS` is empty or too vague to work with, ask the user in 1-2
sentences what feature/idea they want to brainstorm, then continue.

## Phase 1 — Collaborative brainstorming

Have a real back-and-forth conversation covering: the problem/motivation,
goals, the proposed approach, and alternatives considered. Ask follow-up
questions naturally, one or two at a time, based on what the user says —
never a fixed list of questions fired all at once. Push back and offer
your own ideas where useful; this is a collaboration, not an interview.
Keep going until you both have a shared, reasonably concrete picture of
the problem, goals, non-goals, and approach.

## Phase 2 — Task breakdown (description only, not delegation)

Once the approach is settled, judge whether this feature is big enough to
warrant breaking it into discrete, independently-implementable tasks.

**Skip this phase** (treat the feature as one implicit task) when it's
small — roughly: fits in one area of the codebase, one person could
reasonably do it in one sitting, and there's no natural seam to split it
along.

**Do this phase** when the feature has natural, separable pieces —
different components/layers, a migration plus the feature that depends on
it, backend + frontend, a mechanical scaffolding piece plus a
judgment-heavy core piece, etc.

When it applies, propose a task breakdown out loud — a short list of
discrete tasks — and check with the user that it makes sense before
locking it in.

Important: this phase only describes and lists the work. It does **not**
decide who implements each task — that's Delegation, and it's a separate
decision made on its own timeline via `/4ds:delegate`, not something
to front-load here. Every task starts life as `Unassigned` in the spec.
You may casually mention if a task looks like a good candidate to hand to
Claude (e.g. "task 2 is mostly scaffolding") — that's fine as a passing
opinion — but do not ask the user to commit to an owner here, and do not
record one. If the user tries to assign an owner mid-brainstorm anyway,
that's their call to make whenever they like — just note it's usually
cleaner to do that via `/4ds:delegate` once the spec exists, but don't
block them if they'd rather decide now.

## Phase 3 — File location

Propose a short, descriptive spec name for the feature — a few words,
kebab-case (e.g. `api-rate-limiting`, `oauth-refresh`). This is the name
the user will type as the first argument to `/4ds:delegate`,
`/4ds:refine`, and `/4ds:discern` from now on, so favor something
recognizable over something clever — it should be obvious
at a glance which feature it refers to. The target path is
`specs/<spec-name>.md`.

Check whether `specs/<spec-name>.md` already exists:
- If it does, stop here. Do not overwrite it. Tell the user this spec
  already exists and point them to `/4ds:refine <spec-name>` instead.
- If it doesn't, confirm the spec name and path with the user, then
  continue.

## Phase 4 — Write the spec (via spec-writer)

Do not write the file yourself. Compile everything gathered in Phases 1-3
into a structured brief and use the Agent tool to invoke the
`4ds:spec-writer` subagent with:

```
MODE: create
TARGET_PATH: specs/<spec-name>.md
Problem/Motivation: <notes>
Goals: <notes>
Non-Goals: <notes>
Approach: <notes, plus any snippet ideas discussed — remind spec-writer these are illustrative only, ~15-20 line cap>
Task breakdown: <the confirmed list of task descriptions (no owners — every task/the whole feature is Unassigned unless the user explicitly insisted on setting an owner during Phase 2)>
Alternatives considered: <notes>
Open questions: <notes>
Checklist raw material: <anything concrete surfaced in conversation, organized by the 10 categories where possible — it's fine if some categories are sparse (the "Spec conformance & AI self-report accuracy" category is always sparse at draft time — see spec-writer's handling of it)>
Definition of done: <notes>
Status: Draft
REVISION_HISTORY_ENTRY: <today's date> | Created via /4ds:brainstorm | Claude (4ds:spec-writer)
```

When the agent returns, read its report. Relay to the user:
- The file was created at `specs/<spec-name>.md`.
- Anything the agent flagged as `Unknown — verify` or couldn't ground
  concretely — ask the user about these now, and if they give you
  answers, offer to fold them in via a quick follow-up edit (through
  spec-writer again, MODE: edit) before finishing.

## Phase 5 — Hand off

Remind the user, plainly:
- Every task (or the whole feature, if it wasn't split) is `Unassigned`
  and `Unclassified` right now. Nothing happens until they explicitly
  delegate it — run `/4ds:delegate <spec-name> [task]` whenever they
  decide who should own it, no rush.
- Delegating a task to Claude isn't just recording a decision — it
  immediately classifies what kind of task it is and acts on it (coding,
  research, writing, or analysis, whichever fits). Until they delegate,
  it's simply undecided — not defaulted to either of you.
- The Product Discernment & Diligence checklist review, and marking anything
  "Done," is their call — Claude will help them check things (e.g. via
  `/4ds:discern`) but will never make that judgment for them.
