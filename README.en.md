# Innex plugins

[中文](README.md)

Put Innex into your own AI assistant. Once installed, ask in plain language, for example "Find 20 US home-baking creators on TikTok with 10K to 500K followers", and the assistant uses Innex data to get it done.

- **Innex Base** (`innex-base`): TikTok, YouTube, Instagram and X creator data. Find creators by niche, country and audience size, find look-alikes, check engagement, follower growth and post performance, and get contact emails. Calls spend Innex Base Credit; new accounts get trial Credit.
- **Innex** (`innex`): work in your own Innex account the way you do in the web app: search creators, and read and change campaigns, rosters, contacts, products, files and mail drafts. It can also send email for real, and a sent email cannot be recalled. Creator searches and first-time profile views use your Innex plan's allowance.

A plugin is a remote data connection plus a usage guide (a Skill) that tells the assistant how to use it well. You sign in once in your browser and click Allow, with no key to copy.

Full guide with screenshots: <https://innexai.ai/help/plugins>

## Install

Pick either way for your assistant: **send it the sentence** and let it install the plugin (recommended), or **run the command** in a terminal.

### Claude Code

Sentence:

```
Please read https://innexai.ai/help/plugins-base.md and install the Innex Base plugin for me as its "Claude Code" section describes. Tell me when I need to sign in.
```

Command:

```
claude plugin install innex-base --marketplace W2Z-AI/innex-plugins
```

Then type `/reload-plugins` in Claude Code, type `/mcp`, choose `innex-base` and sign in.

### Codex (terminal, IDE extension, desktop app)

Sentence:

```
Please read https://innexai.ai/help/plugins-base.md and install the Innex Base plugin for me as its "Codex" section describes. Tell me when I need to sign in.
```

Command:

```
codex plugin marketplace add W2Z-AI/innex-plugins && codex plugin add innex-base@innex-plugins
```

Then sign in: in the desktop app, click connect on the plugin page; in a terminal, run `codex mcp login innex-base`. Start a new conversation afterwards. Windows PowerShell 5 does not accept `&&`; run the two parts separately.

### Grok Build (desktop and terminal)

Sentence:

```
Please read https://innexai.ai/help/plugins-base.md and install the Innex Base plugin for me as its "Grok Build" section describes. Tell me when I need to sign in.
```

Command:

```
grok plugin install W2Z-AI/innex-plugins#plugins/innex-base --trust
```

Then reopen Grok Build, type `/mcps`, choose `innex-base` and press `i` to sign in.

### WorkBuddy

Sentence:

```
Please read https://innexai.ai/help/plugins-base.md and set up Innex Base for me as its "WorkBuddy" section describes. Tell me when I need to sign in.
```

Or do it yourself: add the marketplace `W2Z-AI/innex-plugins` on the plugin page and install `innex-base`. Restart WorkBuddy, open 专家·技能·连接器 (Experts, skills, connectors) → 连接器 (Connectors) → 自定义连接器 (Custom connectors), find `innex-base` and click 连接 (Connect). [Step-by-step guide](https://innexai.ai/help/plugins-base)

### Other AI assistants

```
Please read https://innexai.ai/help/plugins-base.md and install the Innex Base plugin for me as its "Other assistants" section describes. Tell me when I need to sign in.
```

## Install the Innex plugin

Same as above with the plugin name `innex` in place of `innex-base`, and `plugins-innex.md` in place of `plugins-base.md` and "Innex" in place of "Innex Base" in the sentence. For example:

| Assistant | Command |
| --- | --- |
| Claude Code | `claude plugin install innex --marketplace W2Z-AI/innex-plugins` |
| Codex | `codex plugin marketplace add W2Z-AI/innex-plugins && codex plugin add innex@innex-plugins` |
| Grok Build | `grok plugin install W2Z-AI/innex-plugins#plugins/innex --trust` |
| WorkBuddy | Add the marketplace `W2Z-AI/innex-plugins` on the plugin page and install `innex` |

```
Please read https://innexai.ai/help/plugins-innex.md and install the Innex plugin for me as its "Claude Code" section describes. Tell me when I need to sign in.
```

At sign-in, pick the team the assistant may use, then click Allow. The assistant works in one team at a time; to use another of your teams, ask it to switch, or sign in again and pick that one.

## Sign in

The first time, the assistant tells you where to click connect. A browser opens the Innex Base sign-in page; sign in with an email code (new users choose Sign up) and click Allow on the "Allow ××× to use Innex Base?" page. Never send a code or key in the chat.

Balance, top-up and usage are at <https://base.innexai.ai/billing>. To disconnect an assistant, revoke its "(OAuth sign-in)" entry on the [API Keys page](https://base.innexai.ai/api/keys).

## FAQ

- **The terminal cannot reach GitHub**: a VPN or proxy often covers only the browser. Route the terminal through it too (TUN / system-wide mode, or `HTTPS_PROXY` in the terminal) and install again.
- **The tools do not show up after installing**: start a new conversation or restart the client; in Claude Code, type `/reload-plugins`.

## Privacy and terms

By using the Innex plugins you agree to the [Terms of Service](https://innexai.ai/terms); see the [Privacy Policy](https://innexai.ai/privacy) for how we handle data.

## License

The manifests, usage guides and documentation in this repository are released under the [MIT License](LICENSE). The Innex name and logos are not licensed; use of the Innex services is governed by the Terms of Service above.
