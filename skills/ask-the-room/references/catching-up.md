# Catching up, handovers and finding old things

All of this is reading, which is free.

## A full catch-up

1. `get_project_state`: the objective, status, constraints, focus and open questions. Bordet updates it as the room works, so it can be a little behind the last messages.
2. `get_decisions` with `limit: 50`. Each has a reason, who logged it, whether a person confirmed it, and which earlier decision it replaces. A replaced decision no longer holds.
3. `get_recent_messages` with `limit: 30`. To go further back, pass the `oldest` value of the answer as `before`.
4. `read_document` without a name when a message mentions a report or a plan, then read the one that matters. A long one comes in parts: pass `next_from` as `from`.

When the sources differ, a confirmed decision counts for more than the state, and the state for more than a passing message. A newer message can show that something has changed since: then say so, with the date, and do not choose silently.

## What to write

For someone returning after a break:

- one sentence on where the project stands;
- what changed since they were last there, newest first;
- what is waiting for them: unconfirmed decisions, open questions, anything addressed to them;
- the single most useful next step.

For a handover to somebody new: the goal, the confirmed decisions that still hold with their reasons, what is being worked on, what is open, and where the documents are. Leave out how the project got there unless it explains a decision.

For a weekly summary: what was decided, what was finished, what is stuck and what is next. Use dates. If nothing happened, say that.

## Finding something old

`search_memory` searches saved facts by meaning. Use a plain phrase ("why we dropped the free tier"), not keywords. Its results carry a relevance score: a low one is a neighbour, not an answer. If it finds nothing useful:

1. try other words for the same thing;
2. look in `get_decisions` with a higher `limit`;
3. page back through `get_recent_messages`;
4. say that you did not find it, and where you looked. Do not fill the gap from general knowledge.
