# Postory plugin for Hermes Agent

Run your social media from [Hermes Agent](https://hermes-agent.nousresearch.com). This plugin connects Hermes to [Postory](https://postory.io)'s hosted [MCP server](https://postory.io/features/mcp): write posts, make images and short videos, keep a content calendar and publish to X, Instagram, TikTok, LinkedIn, YouTube, Facebook Pages, Threads, Bluesky, Pinterest, Mastodon, Telegram and Discord.

Made by Postory. Postory is a paid service: a 7-day free trial, cancel any time (a card is needed), then from $19.99 a month.

## What you can ask

- "List my Postory channels."
- "Draft a post about our autumn sale and schedule it for tomorrow at 10:00."
- "Which of my posts did best in the last 30 days? Write three more like it."
- "Every Friday at 15:00, report my week: views, engagement and followers." (a Hermes scheduled task)

## Install

You need a [Postory account](https://postory.io) with a trial or a plan, and your social channels connected in Postory.

From the Hermes plugin catalog, once the entry is merged:

```bash
hermes plugins install postory
hermes plugins enable postory
```

Straight from GitHub:

```bash
hermes plugins install postory-io/postory-hermes-plugin --no-enable
hermes plugins enable postory
```

Then sign in:

```bash
hermes mcp login postory
```

Your browser opens Postory's sign-in and consent page, where you choose what the app may do. Start a new Hermes session afterwards.

## Before you install

- The package is configuration only: `plugin.json` and `mcp.json`. It ships no code, installs no dependencies, runs no shell commands and reads no files.
- Every tool call goes to `https://postory.io/mcp` and acts on your own Postory account and the social channels you connected there. The server decides the tool list at run time, so the pinned commit does not cover it.
- Posts and replies go out when you ask for them, and when a task you scheduled in Hermes asks for them. To approve each immediate publish and reply batch yourself, turn on "Manually approve publishing in Postory" under Settings → AI agents. Scheduled posts wait in your Postory calendar, where you can cancel them.
- To have Hermes ask before every call, set `trust: untrusted` for the `postory` server in your Hermes config. Unattended runs then refuse the calls.
- AI images, AI videos and some other actions spend your plan's credits.
- To upload a file of yours, the server gives a short-lived upload link to Postory's storage (Cloudflare R2), and the file goes there.
- Hermes stores the OAuth tokens. You can disconnect the app at any time under Settings → AI agents in Postory.
- The package sends no telemetry.

## Support

[support@postory.io](mailto:support@postory.io) · [Privacy policy](https://postory.io/privacy-policy) · [Terms](https://postory.io/terms)
