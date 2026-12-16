# Innex Base plugin

Innex Base gives your AI assistant live creator data for TikTok, YouTube and Instagram. Ask in plain language, for example "find 20 US home-baking creators on TikTok with 10k to 500k followers", and the assistant searches creators, finds look-alikes, checks engagement, growth and recent posts, and returns a short list.

The plugin adds two things:

- the Innex Base remote MCP server, `https://hub.dev.innex.w2z.ai/mcp`;
- the `innex-base` Skill, which tells the assistant how to use the tools well and what each call costs.

Sign-in happens in your browser (email code, then Allow); no API key goes into the chat. Data calls use Innex Base Credit; a new account gets free trial Credit, and the balance and top-up are at https://base.innexai.ai/billing.

## Install

Claude Code:

```
claude plugin install innex-base --marketplace W2Z-AI/innex-plugins
```

Inside Claude Code the same works as `/plugin install innex-base --marketplace W2Z-AI/innex-plugins`.

Codex, Grok Build, WorkBuddy and other assistants: see the [repository README](../../README.en.md) ([中文](../../README.md)).

Privacy: https://innexai.ai/privacy · Terms: https://innexai.ai/terms
