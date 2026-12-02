---
name: notify-user
description: Send a push notification to the user via the notify MCP tool when they have stepped away from the keyboard. Use when the user says they are stepping away, leaving, or doing something else while the agent works, or when they ask to be notified when a task is done.
---

# Notify User

The user has stepped away from the keyboard and is not watching this session. Their attention is elsewhere, so the session must end with a push notification they will see, not a reply they will only read later.

## Key context: buffered messages

User messages are buffered while the agent is working and are delivered after the agent finishes. Two consequences:

1. **A message that arrives after you finish is not a reply to your output.** The user typed it while away; they did not read your last response. Do not treat it as acknowledgment, agreement, or approval of anything you said or did.
2. **The "stepping away" message usually lands after the task is already complete.** When you receive it, check the task state first:
   - Task already complete or blocked → send the notification now, immediately.
   - Task still in progress → continue working and send the notification when you finish.

If a buffered message contradicts assumptions you made while working (e.g. it changes scope or revokes an instruction), re-verify the state of the work before acting on it.

## When to notify

- The user says they are stepping away, leaving, or doing something else while you work.
- The user asks to be notified when the task is done.

Do not notify when:
- The user is present and actively replying.
- The task was trivial and finished before the user left (nothing has happened that they need to know).

## What the notification must contain

Compose one self-contained message. The user reads it on another device with no access to the session context, so never reference "as discussed above" or prior turns.

1. **Status** — one line: done / blocked / partial, plus what was verified (tests, typecheck, etc. as the project requires).
2. **Open questions** — anything that needs the user's decision or input, phrased so they can answer directly. Omit if none.
3. **What was produced** — key paths, commits, or results, briefly.

Send it with the `notify` MCP tool:

- `markdown: true` for the structured message.
- Title naming the task (e.g. "basic-info-mcp: task done" / "blocked: question needed").
- Priority: omit it (app default) for a clean completion; use 8–10 (vibration) for blocked or failed outcomes that need the user's attention.

## If notify is unavailable

If `notify` fails (e.g. `GOTIFY_URL`/`GOTIFY_TOKEN` not set, server down), write the same summary as your final response so it is present when the user returns, and note that the notification could not be sent.

## Verification checklist

- [ ] Task is complete, or explicitly marked blocked/partial
- [ ] No assumption that the user saw or agreed to your earlier output
- [ ] Notification includes status + open questions (if any)
- [ ] Notification is self-contained
- [ ] `notify` call succeeded, or the fallback summary was written
