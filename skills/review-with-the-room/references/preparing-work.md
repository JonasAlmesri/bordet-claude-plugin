# Preparing work for a review

Reviewers see the content you send, the focus, and what the room has decided. They do not see the repository, linked pages or this conversation.

## A code change

- Send the diff against the branch it will merge into, for example `git diff main...HEAD`. Leave out lock files, generated files and vendored code.
- Start the content with a few lines: what the change is for, what it must not break, and what you tested. Reviewers otherwise question what is intended.
- If a changed function only makes sense next to unchanged code, use more context lines (`git diff -U15 main...HEAD`).
- Over 60,000 characters, the diff is trimmed by whole files. Split it by concern instead and give each part its own title.
- Useful focus: "Can another customer's data be read through this?", "What happens when two of these run at once?", "Is the migration safe to run on a live table?"

Before sending, search the diff for keys, passwords, tokens, connection strings, customer names and email addresses. Replace them with a placeholder that says what was there.

## A plan

- Include the goal, the steps with dates, who does what, what it costs, and how you will know it worked.
- Name the assumptions. A reviewer finds more in "we assume 5% of visitors sign up" than in a plan that hides it.
- Useful focus: "Which step fails first?", "What would you cut?"

## A spec

- Include the problem, the behaviour in normal and unusual cases, the limits, and what is left out on purpose.
- Useful focus: "Where could two developers read this differently?"

## A document or message

- Send the text as it will be sent, and say who will read it and what they should do after reading.
- Useful focus: "Which claim would this reader doubt?", "What promise are we making here?"
- For contracts, medical or financial texts, say in your report that a professional must check them.

## Reading the verdict

| Verdict | What it means | What to do |
|---|---|---|
| `ship` | Nothing blocks it | Tell the user; mention any `should_fix` |
| `ship_with_fixes` | Fine after the named fixes | Fix them. A second review is optional |
| `dont_ship` | At least one blocker, or a conflict with a confirmed decision | Fix it or settle the conflict, then offer a second review |

A finding with `disagree` was disputed by another reviewer. Give both views. Findings that several reviewers made on their own deserve attention first, but still check them.
