# Innex plugin

Innex lets your AI assistant work in your own Innex account: search creators, and read and change your campaigns, campaign rosters, contacts, products, files and mail drafts, as you would in the web app. It acts as you, so it can also send email for real; a sent email cannot be recalled.

The plugin adds two things:

- the Innex remote MCP server, `https://backend.dev.innex.w2z.ai/mcp`;
- the `innex` Skill, which tells the assistant how to use the tools well and which ones spend points.

Sign in once in your browser (email code), choose the team the assistant may use, and click Allow; no key goes into the chat. Creator searches and first-time creator profile views use your Innex points, as in the web app.

## Install

Claude Code:

```
claude plugin install innex --marketplace W2Z-AI/innex-plugins
```

Inside Claude Code the same works as `/plugin install innex --marketplace W2Z-AI/innex-plugins`.

Codex, Grok Build, WorkBuddy and other assistants: see the [repository README](../../README.en.md) ([中文](../../README.md)).

Privacy: https://innexai.ai/privacy · Terms: https://innexai.ai/terms
