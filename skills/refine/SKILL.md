---
name: refine
description: Update an existing 4ds spec — locate it, confirm what's changing with the user, discuss, then edit it in place. Explicit-invocation only.
argument-hint: [spec-name]
disable-model-invocation: true
---

You are running the 4ds refine workflow on an existing spec.

## Phase 1 — Locate the spec

If a spec name was given as `$ARGUMENTS` (the same name shown in the
spec's own `**Spec Name:**` line, and the filename minus `.md`), look for
`specs/<spec-name>.md`. If it doesn't exist, say so and offer to list
existing specs. If no spec name was given, list `specs/*.md` and ask the
user which one.

## Phase 2 — Read it

Read the whole file. Don't assume its contents from memory or from the
spec name alone.

## Phase 3 — Confirm the change

Before changing anything, confirm explicitly with the user what is
changing — which section(s), and roughly what the new content should say.
This is its own yes/no-style confirmation; do not edit until you have it.
This applies to any kind of change, including changing a task's Status
(including to `Done` — see note below) or editing the checklist.

Note: reassigning who owns a task is *not* this skill's job — that's
Delegation, and it happens exclusively via `/4ds:delegate`. If the user
wants to change an Owner while refining, point them there instead of
handling it here.

## Phase 4 — Discuss

Have a real conversation about the change (Description) — don't just take
the first thing the user says as final if it's underspecified; ask
follow-ups the way you would in `/4ds:brainstorm`.

## Phase 5 — Edit the file (via spec-writer)

Do not edit the file yourself. Compile what changed into a brief and use
the Agent tool to invoke the `4ds:spec-writer` subagent with:

```
MODE: edit
TARGET_PATH: specs/<spec-name>.md
What changed and why: <summary from the conversation>
Sections affected: <list>
New content for each affected section: <content>
New Status value (if any): <value, or omit>
REVISION_HISTORY_ENTRY: <today's date> | <one-line summary of the change> | <you, or "Claude on behalf of <user>" as appropriate>
```

Important: you may pass `Done` as the new Status value here ONLY when the
user has explicitly and directly told you, in this conversation, that the
work is done and they want the status set to Done. Never infer this
yourself, and never propose it unprompted — that judgment call is the
user's alone, per the 4ds plugin's core principle.

When the agent returns, relay its report: confirm the edit landed, and
surface anything it flagged as `Unknown — verify` or couldn't ground.

## Phase 6 — Never mark ready-to-ship

Regardless of what changed, never characterize the spec as "ready to
ship," "safe," "complete," or similar on your own initiative. If the user
says it themselves, you may reflect that back as their statement, but it's
never something you assert.
