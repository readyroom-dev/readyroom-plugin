# Ready Room plugin for Claude Code

Adds [Ready Room](https://readyroom.dev) to Claude Code, giving your agent a visual Decision Inbox and live workflow maps for recurring `SKILL.md` and multi-step engineering workflows:

- **The Ready Room connector**, at `https://mcp.readyroom.dev/mcp`. Your agent uses it to read and propose Ready Logic (RL) in blueprints, work jobs, escalate questions, hand work along mapped routes, and report runs. It connects once to your personal account and works the same with an editing agent or a job agent.
- **The `ready-logic` skill (Ready Standard 9)**: teaches agents to convert existing `SKILL.md` files into blueprints, edit workflows, surface exceptions in your Decision Inbox, and coordinate jobs.

## Install

In Claude Code:

```
/plugin marketplace add readyroom-dev/readyroom-plugin
/plugin install readyroom@readyroom
```

This plugin stores no local credentials. The first time a Ready Room tool is used, Ready Room opens in your browser: sign in if you aren't already, check that the page names the app you expect, and choose **Approve**. If Claude Code lists the server as needing sign-in, run `/mcp`, choose **readyroom**, and sign in from there.

When editing approval is pending, match the session code in the Agent Status card or Ready Room Notifications and approve that session. See [Getting started](https://readyroom.dev/docs/getting-started).

## Convert a skill

Give your agent the skill folder or its source link and name the destination workspace. For example, try this request:

> Convert my PR release and database migration check skill into a private Ready Room blueprint. Read its SKILL.md and referenced guides. Preserve its approval gates and rollback exceptions. If a matching blueprint already exists, update it in place. Show me what you verified without running a job.

## Claude on the web or the desktop app

You don't need this plugin there. Add a custom connector with the same address, `https://mcp.readyroom.dev/mcp`, then sign in and approve.

To validate a local Ready Room workflow package (`.ready` files) on your computer, run `npx @readyroom/ready validate .` (see [`@readyroom/ready`](https://www.npmjs.com/package/@readyroom/ready)).

Version 3.0.12. This repository is generated from Ready Room; changes made here are overwritten.
