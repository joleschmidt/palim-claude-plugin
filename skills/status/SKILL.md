---
name: status
description: Check whether Palim is working in this client. Use when the user asks if Palim is connected or working, or why nothing was resumed or saved.
---

# Palim status

Call `palim_resume` with no arguments.

- A thread or "nothing recent" came back: the connector works. Report the thread's title and
  age only, not its content.
- The tool is missing or asks for a sign-in: the connector is not signed in. In Claude
  Code the user opens `/mcp`, selects `palim` and signs in. On claude.ai and in Cowork they
  connect it on the plugin's **Connectors** tab.

If the user expected the last thread to be loaded automatically at the start of a session, explain
that this plugin loads it when Claude calls `palim_resume`, and offer to do that now.
