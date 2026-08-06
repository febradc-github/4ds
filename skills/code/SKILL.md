---
name: code
description: Internal coding-dispatch process for a task already delegated to Claude and classified as Coding-type. Not user-invocable — read and followed by 4ds:delegate, never run directly by the user.
disable-model-invocation: true
user-invocable: false
---

# 4ds Code (internal process, not a user command)

`4ds:delegate` reads and follows this file when a task has just been (or
already was) assigned to Claude and classified as Coding-type. By the
time you're reading this, the spec, the task, and the Owner check are
already resolved by `delegate` — don't re-resolve them, and don't invoke
this process for anything delegate hasn't already confirmed is Claude's
and coding-shaped.

## Step 1 — Resolve ambiguity before dispatch

The coder agent is one-shot and can't ask follow-up questions, so resolve
anything unclear about scope now, in conversation, before invoking it:
- If the task's description is vague, or its relationship to other tasks
  (e.g. an unfinished prerequisite task) is unclear, ask the user.
- Explicitly confirm the scope with the user before dispatching: state
  plainly what you're about to have Claude implement, and get a go-ahead.

## Step 2 — Invoke the coder agent

Use the Agent tool to invoke the `4ds:coder` subagent. It runs with
`isolation: worktree` (set in its own frontmatter), meaning it works in a
freshly created git worktree on its own branch — never directly in the
user's current working directory. This is deliberate: it means a coder
run never collides with the user's own uncommitted edits, with another
concurrent delegation, or with a teammate's work on the same repo, since
everyone keeps their own working tree.

```
Spec: specs/<spec-name>.md
Task: <the exact task text/row>
Clarifications gathered: <anything resolved in Step 1, or "none needed">
Instruction: implement ONLY this task.
```

## Step 3 — Update the spec from the report

Read the coder's report, along with the worktree path and branch name the
Agent tool returns (these come back automatically whenever changes were
made under `isolation: worktree`). Determine an outcome:
- `completed` with no blockers → new Status: `Completed — pending review`
- `partially completed` or `blocked` → new Status: `Blocked`

Use the Agent tool to invoke `4ds:spec-writer` with `MODE: cell-update` to
set that task's Status to the value above, and append one Revision History
row summarizing the outcome (files changed, blockers if any, and the
worktree branch name so it's traceable later even after this conversation
ends).

Never set Status to `Done` from this flow — that judgment belongs to the
user (typically after they've looked at the diff, possibly via
`4ds:discern`, and confirmed via `4ds:refine`).

## Step 4 — Report to the user

Relay the coder's report in full (files changed, tests, deviations,
blockers, unrelated issues noticed but not fixed) and mention the spec's
Task Status was updated. Be explicit that the change lives on its own
branch in its own worktree, not in the user's current working directory —
give them the branch name and worktree path, and a plain way to look at
it, e.g. `git diff <base>...<branch>` from their normal working directory,
or `cd <worktree-path>` to poke around directly. Point out they (or a
teammate) will need to merge it into their own branch when they're
satisfied with it — this process never merges on its own.

Suggest `/4ds:discern <spec-name> <branch>` as a natural next step if they
want a Discernment-supporting pass over the change before deciding it's
done. This suggestion belongs in whatever skill invoked this process
(usually `delegate`), as part of its own hand-off to the user.
