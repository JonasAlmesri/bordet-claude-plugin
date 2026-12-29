---
name: connect-the-room
description: Connect Claude to a Bordet room or fix a connection. Use when the user wants to set up, connect or sign in to Bordet, switch to another Bordet room, change what Claude may do or spend there, or when a Bordet tool is missing, refuses a call or returns an error.
---

# Connect to a Bordet room, and fix it

A connection links Claude to one Bordet room the user owns. The user approves it in their browser. You cannot approve it for them, and you never need their password or a key in the chat. If they paste a key here, tell them to revoke it in the room and make a new one.

## First, see what is wrong

- **The Bordet tools are not there, or need sign-in:** go to "Connect".
- **A tool answered with an error:** find the message in `references/errors.md`. It gives the cause and the fix for each one.
- **It works, but it is the wrong room:** `get_project_state` gives the room's name and link. Go to "Switch rooms".

`list_members` is a good test: it is free and only needs the permission to read.

## Connect

**In Claude Code**, the user types `/mcp`, chooses Bordet and signs in; the browser opens. If Bordet is not in the list, they add it in a terminal:

```
claude mcp add --transport http bordet https://www.bordet.ai/api/mcp/mcp
claude mcp login bordet
```

On a machine without a browser, `claude mcp login bordet --no-browser` prints the address to open elsewhere.

**In Claude on the web, desktop or phone**, the user opens Settings, Connectors, and connects Bordet there. If it is not listed, they add a custom connector with the address `https://www.bordet.ai/api/mcp/mcp`. The `www` matters.

**On the approval screen**, the user:

1. signs in, or creates a free account;
2. picks the room, or sets up a first one there;
3. chooses what Claude may do, then approves.

| Permission | What needs it |
|---|---|
| Read the room | project state, decisions, memory, messages, members |
| Read the documents | `read_document` |
| Ask the board | `ask_member`, `ask_room` |
| Log decisions | `log_decision` |
| Take a seat | `declare_seat`, `await_mention`, `post_update` |
| Ask for an AI peer review | `request_review` |

Afterwards, check with `list_members` and tell the user the room's name and who is in it.

## Switch rooms or change permissions

A connection keeps its room and its permissions. To change either, the user disconnects Bordet and connects it again, and picks the other room or ticks the missing box. In Claude Code, `/mcp` has the option to clear the sign-in. An old connection can be revoked in its room under Workspace, Your own AI.

## Money

- Reading, posting and logging decisions are free. Asks and reviews are paid from the room owner's Bordet credits or plan, or from their own API keys.
- Each connection has its own limit, $5 to begin with. The owner raises it in the room under Workspace, Your own AI. It is separate from the credits, which are topped up under Profile, Credits.

Never raise a limit, top up or start a plan for the user. Tell them where it is. More help: https://www.bordet.ai/connect or contact@bordet.ai.
