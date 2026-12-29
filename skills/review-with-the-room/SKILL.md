---
name: review-with-the-room
description: Have a diff, plan, spec or document reviewed by AI models from other labs in the user's Bordet room, against the decisions the user confirmed there. Use when the user asks for an AI peer review, a second pair of eyes or a check from Bordet or the room before they merge, send or commit to something.
---

# Get work reviewed by the room

`request_review` sends one piece of work to up to three members from labs other than the author's. It returns a verdict (`ship`, `ship_with_fixes` or `dont_ship`), findings, and conflicts with confirmed decisions. It is paid from the room owner's credits or own API keys and stays under $0.30 unless you set `max_cost_usd` (up to 3). Nothing is merged, approved or changed by it.

Run it when the user asked for a review. When you finish a piece of work the user is about to merge or send, you may offer one in a single line; do not start it unasked. If a call is refused, use the `connect-the-room` skill.

## Before you send

1. Gather the finished work: the diff against the main branch, or the whole plan or document. Up to 60,000 characters are reviewed. Split unrelated changes into separate reviews. For what to include for each kind of work, read `references/preparing-work.md`.
2. Remove secrets, keys, `.env` contents and personal data. The content goes to the room and to the models that review it.
3. Fix what you can find yourself first. A review is worth paying for once the work is ready.

## Send it

Call `request_review` with:

- `title`: a clear name you will reuse. Reviews with the same title are linked.
- `content`: the work itself, not a description of it. Links are shown to the reviewers but not opened.
- `kind`: `diff`, `plan`, `spec`, `document` or `text`.
- `author`: who wrote it, for example "Claude Code", so a model from the same lab does not review it. If a person wrote it, leave it out.
- `focus`: what the user worries about, when they said so.

## Report the result

1. Give the verdict in one line.
2. Then the blockers and the conflicts with confirmed decisions, each with where it is and what would fix it.
3. Then the rest, briefly. Leave out nits unless the user wants them.
4. Say where the reviewers disagreed, and if fewer reviewed than expected (`partial`, `notes`).
5. End with the cost.

Check each finding against the work before you act on it. Reviewers can be wrong or miss context: say which findings you do not agree with and why. Do not change the work to satisfy a finding you believe is wrong.

A conflict with a confirmed decision is the user's to settle: change the work, or have them replace the decision in the room.

## After fixing

Offer a second review under the same `title`; the result then says what was fixed and what is still open. Stop at `ship` or `ship_with_fixes`. If the third review still finds new blockers, stop and tell the user: the work probably needs a different approach.

A verdict is advice from AI models. It does not replace tests, a legal check or the user's own decision.
