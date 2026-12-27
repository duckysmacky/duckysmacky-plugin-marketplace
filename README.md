# Plugin marketplace

This repository contains marketplace manifests for Claude and Codex, which provide my custom agent plugins (skills, connectors, custom agents, etc.). The plugins can be installed via Claude and Codex plugin systems, as well as Antigravity, `skills` CLI, and can be uploaded to chat apps as well.

## Available plugins

| Plugin name | Version | Description | Repository |
| --- | --- | --- | --- |
| Context manager | [![version](https://badgen.net/github/tag/duckysmacky/context-manager-skill?label=version&color=blue)](https://github.com/duckysmacky/context-manager-skill/releases/latest) | Preserve engineering context across long-running tasks, sessions, and coding agents. | [duckysmacky/context-manager-skill](https://github.com/duckysmacky/context-manager-skill) |
| Guitar setup | [![version](https://badgen.net/github/tag/duckysmacky/guitar-setup-skill?label=version&color=blue)](https://github.com/duckysmacky/guitar-setup-skill/releases/latest) | Configure guitar and amplifier settings to play a certain song | [duckysmacky/guitar-setup-skill](https://github.com/duckysmacky/guitar-setup-skill) |
| Loom | [![version](https://badgen.net/github/tag/duckysmacky/loom?label=version&color=blue)](https://github.com/duckysmacky/loom/releases/latest) | Drive your self-hosted Loom graph (projects, studies, ideas) with agents | [duckysmacky/loom](https://github.com/duckysmacky/loom) |
| Lid guard | [![version](https://badgen.net/github/tag/duckysmacky/lid-guard-plugin?label=version&color=blue)](https://github.com/duckysmacky/lid-guard-plugin/releases/latest) | Keeps a Linux laptop awake with the lid closed while an AI coding agent works | [duckysmacky/lid-guard-plugin](https://github.com/duckysmacky/lid-guard-plugin) |
| German mode | [![version](https://badgen.net/github/tag/duckysmacky/german-mode-skill?label=version&color=blue)](https://github.com/duckysmacky/german-mode-skill/releases/latest) | Practice German in every conversation, with translations into your own language(s), vocabulary summaries, and corrections | [duckysmacky/german-mode-skill](https://github.com/duckysmacky/german-mode-skill) |
| Development skills | [![version](https://badgen.net/github/tag/duckysmacky/development-skills?label=version&color=blue)](https://github.com/duckysmacky/development-skills/releases/latest) | Practical agent skills for common day-to-day development workflows | [duckysmacky/development-skills](https://github.com/duckysmacky/development-skills) |
| Orchestration skills | [![version](https://badgen.net/github/tag/duckysmacky/orchestration-skills?label=version&color=blue)](https://github.com/duckysmacky/orchestration-skills/releases/latest) | Diverse and flexible skills for agent orchestration and organisation | [duckysmacky/orchestration-skills](https://github.com/duckysmacky/orchestration-skills) |

## How to install

To upload a single skill to a chat app, download its ZIP from the latest release of [Guitar setup](https://github.com/duckysmacky/guitar-setup-skill/releases/latest) or [German mode](https://github.com/duckysmacky/german-mode-skill/releases/latest).

### Claude

#### Claude Code

1. Add the plugin marketplace

```sh
claude plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
```

2. Choose a plugin from the table and install it by replacing `<plugin>` with its name

```sh
claude plugin install <plugin>@duckysmacky
```

#### Claude app (desktop and web)

To install as a plugin:

1. Open **Customize** in the left sidebar and go to the **Plugins** tab. If the sidebar shows **Plugins** instead, select it.
2. Click **Add**, then select **Add marketplace**.
3. Choose **Add from a repository** and enter `duckysmacky/duckysmacky-plugin-marketplace`.
4. Back in the **Plugins** tab, open **Discover**, select a plugin from the **Duckysmacky** marketplace, and click **Add**.

Plugins added this way are saved to your account, so their skills also work in the mobile app.

To upload the skill on its own:

1. Turn on **Code execution and file creation** in **Settings > Capabilities**.
2. Open **Customize**, then **Skills**.
3. Select **Add**, then **Upload skill** (or **Upload plugin** if that is the only option), and choose the ZIP.

### ChatGPT and Codex

#### Codex

1. Add the plugin marketplace

```sh
codex plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
```

2. Choose a plugin from the table and install it by replacing `<plugin>` with its name

```sh
codex plugin add <plugin>@duckysmacky
```

#### ChatGPT app

To install as a plugin:

1. Add the marketplace using the terminal command in the Codex section above.
2. Restart the ChatGPT desktop app.
3. Select **ChatGPT**, choose **Work**, and open **Plugins**.
4. Select the **Duckysmacky** marketplace, choose a plugin, and install it.
5. Start a new chat to use the plugin.

To upload the skill on its own:

1. Select **Plugins** in the sidebar and open the **Skills** tab.
2. Select **Add**, then **Upload from your computer**.

Uploading skills is limited to eligible Business, Enterprise, Healthcare and Edu workspaces. On other plans, install the plugin instead.

### Gemini and Antigravity

#### Antigravity

Antigravity does not support third-party marketplaces, so install a plugin straight from its **repository**:

```sh
agy plugin install https://github.com/duckysmacky/<plugin-repository>
```

Loom's plugin lives in a subfolder, so it needs the full path. This installs its skill only; see the [Loom plugin README](https://github.com/duckysmacky/loom/tree/master/agent-plugin#antigravity) for the MCP server:

```sh
agy plugin install https://github.com/duckysmacky/loom/tree/master/agent-plugin
```

#### Gemini app (desktop and app)

Uploading works on the web and in the Mac app, with a personal Google account (18+).

1. On [gemini.google.com](https://gemini.google.com), open **Customize** (under **More** if hidden), then **Skills**.
2. Click **Create**, then **Upload**, and select the ZIP.
3. Review and click **Create**. Type `/` in a chat to use the skill.

### Other agents

For agents supported by the [skills CLI](https://github.com/vercel-labs/skills), install the skills from each plugin's **repository**:

```sh
npx skills add duckysmacky/<plugin-repository>
bunx skills add duckysmacky/<plugin-repository>
```

Choose the skills and target agents when prompted. This installs skills only; plugin integrations such as custom MCP servers require separate configuration.

