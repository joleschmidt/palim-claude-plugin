# Palim

Palim hands your working state to the next AI session. You open a new chat and it starts
where the last one stopped: what you were doing, what was decided, what is still open. You
do not ask the old chat for a summary and you do not paste one into the new chat.

It works across tools. A thread you leave in Claude Code can be picked up on claude.ai, in
Cursor or in ChatGPT, because the state lives in your Palim account and not in one client.

## What the plugin adds

| Part | What it does | Where it runs |
|---|---|---|
| Palim connector | The Palim tools: resume the last thread, search earlier work, write a handoff, keep durable facts | Claude Code, claude.ai, Cowork |
| `handoff` skill | Tells Claude when to resume, when to search and what a good handoff contains | Claude Code, claude.ai, Cowork |
| `status` skill | Checks the connector and says what is missing | Claude Code, claude.ai, Cowork |

## Set it up

You need a Palim account. Create one at [api.usepalim.com/setup](https://api.usepalim.com/setup).

Then sign in to the connector. In Claude Code, open `/mcp`, select `palim` and sign in. On
claude.ai and in Cowork, connect it on the plugin's Connectors tab. Sign-in happens in your
browser.

If you already connected Palim to Claude Code by hand, the plugin's connector points to the
same server, `https://api.usepalim.com/mcp`.

## Use it

Start a session and work. Claude calls `palim_resume` first and continues the last thread
when it fits your first message.

- "Where were we with the billing migration?" searches your earlier sessions.
- "Save where we are" writes a handoff with the goal, the state, decisions and open items.
- `/palim:status` shows whether the connector works, and what to fix if not.

Your sessions, decisions and open items are in the dashboard at
[api.usepalim.com/dashboard](https://api.usepalim.com/dashboard), where you can read, edit
and delete them.

## What the plugin sends

The plugin contains only Markdown, JSON and an icon. It runs no code on your machine.

Claude calls the Palim tools at `https://api.usepalim.com/mcp` with your sign-in, and the plugin
talks to no other host. What is sent is what Claude puts into a tool call, for example
the text of a handoff.

Stored conversation content is encrypted with AES-256-GCM. Details are in the
[security notes](https://www.usepalim.com/en/docs/security/) and the
[privacy policy](https://www.usepalim.com/en/privacy/).

## Help

Start with `/palim:status`. More in the [documentation](https://www.usepalim.com/en/docs/) and
under [troubleshooting](https://www.usepalim.com/en/docs/troubleshooting/), or write to
hello@usepalim.com. Do not send passwords or private chat content.

## License

MIT. See [LICENSE](LICENSE).
