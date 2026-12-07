<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

**Turn what worked in a chat into a skill. Keep it for your team, or open-source it for everyone. Nothing to install — just @firmory.**

- **Save it in one line** — @firmory save this. Steps, tools, files and memory stay together.
- **Install once, use every skill** — Connect Firmory one time. Every skill is ready in every agent.
- **Always the latest version** — When a skill gets better, everyone runs the new one.
- **For your team, or for everyone** — Keep it inside your team, or open-source it.

Firmory works in Codex, ChatGPT and Claude Code. Skills don't need to be installed into each agent one by one: connect Firmory once and every skill your team saved, and every open-source skill, is ready to use, always in its latest version, with its files and memory. Open a Firmory link someone sent you or see what is shared with you. Open-source skills can also be downloaded for other AI tools; your team's private skills are used through Firmory.

English · [繁體中文](README.zh-TW.md)

[Website](https://firmory.ai/) · [Installation guide](docs/installation.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**Version 1.2.0** · [MCP endpoint](https://firmory.ai/mcp). This package is distributed from Firmory’s own marketplace.

## Get Firmory

[Download for Codex](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.0/firmory-1.2.0-codex.zip) · [Open Firmory in Codex or ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ae80f414a488191a582e24283b42d9b) · [Download for Claude Code](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.0/firmory-1.2.0-claude-code.zip) · [Illustrated installation guide](https://firmory.ai/download#plugins)

Drag the Codex download (a ZIP file) into **Customize → Plugins** without extracting it, or use the GitHub install commands below for Codex CLI. Extract the Claude Code download and follow its README.

## Codex

```sh
codex plugin marketplace add DepsilonAI/firmory-plugins
codex plugin add firmory@firmory-plugins
codex -c 'mcp_servers.firmory_cloud.url="https://firmory.ai/mcp"' mcp login firmory_cloud --scopes user:org:read --oauth-client-registration cimd
```

Complete sign-in in the browser, then ask "Show me the skills shared with me". Firmory verifies the team while answering; no separate setup question is required. To install from the app, see the [installation guide](docs/installation.md).

## Claude Code

```sh
claude plugin marketplace add DepsilonAI/firmory-plugins
claude plugin install firmory@firmory-plugins
```

Start a new session. Use `/mcp` to authenticate the Firmory cloud connection, then ask "Show me the skills shared with me". Access requires a Firmory account with team access. No local Firmory CLI is needed.

## Start a conversation

- @firmory save this as a skill
- Find a skill for writing release notes and use it
- Show me the skills shared with me
- Show me the projects and files available in my workspace

Firmory returns what your team may see. You can follow up about a skill, a file or a version in the same Codex or Claude Code conversation.

For how the agent saves, uses and shares skills, including files from your team's Resources, see the [Firmory skills guide](plugins/firmory/skills/firmory/references/production-library.md).

## Data and access

The host sends the arguments needed for each tool call to Firmory, such as a search term, a skill or file identifier, or the content you ask to save. Firmory controls which tools and records the account can access. Firmory saves only when you ask, shows what it saved and who can see it, and lets you undo it. Running a skill records the run, so your team can see what gets reused. Never paste credentials into a chat or issue. See the [plugin description](plugins/firmory/README.md), [privacy policy](https://firmory.ai/privacy), and [terms](https://firmory.ai/terms).

## Repository layout

```text
.agents/plugins/marketplace.json       Codex catalog
.claude-plugin/marketplace.json        Claude Code catalog
plugins/firmory/
  plugin.json                         Portable manifest + OpenAI presentation
  mcp.json                            Portable remote MCP configuration
  .claude-plugin/plugin.json           Claude manifest
  .claude-plugin/icon.png              Claude directory icon
  .mcp.json                           Claude remote MCP configuration
  skills/                             Agent instructions: save, use and pull skills, files, sync; connection reference
  assets/                             Shared brand assets
```

Both catalogs point to the same plugin folder. The backend and customer workspace data are not part of this repository.

## Support and maintenance

Use [GitHub issues](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose) for package or documentation problems. See [SECURITY.md](SECURITY.md) for private vulnerability reports, [CONTRIBUTING.md](CONTRIBUTING.md) for changes, and the [maintainer guide](docs/maintaining.md) for validation and release requirements.

## License

The plugin code and documentation are licensed under the [MIT License](LICENSE). This license does not grant trademark rights in the Firmory name or logos, or access to Firmory’s hosted services.
