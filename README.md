<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

Use a skill from Firmory in a chat, or turn a method that worked into a skill. Connect Firmory in each client you use, such as Codex, ChatGPT or Claude Code.

- **Use a skill.** Describe a task or paste a Firmory link. You can run skills you have access to without installing each one separately.
- **Save a skill.** Say “@firmory save this” to capture the steps, tools, files and memory. Check the workspace and who can see new skills before saving. The workspace default can be public.
- **Check access.** Free public skills are open source. Use private team skills through Firmory with the right team selected. For a paid skill, sign in with the account that already unlocked it. A link alone doesn’t grant access.
- **Check the version.** A skill added to your workspace can be pinned to an earlier version. Review available updates before switching. Downloaded copies of open-source skills stay at the version you downloaded.

English · [繁體中文](README.zh-TW.md)

[Website](https://firmory.ai/) · [Installation guide](docs/installation.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**Version 1.2.1** · [MCP endpoint](https://firmory.ai/mcp). This package is distributed from Firmory’s own marketplace.

## Get Firmory

[Download for Codex](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.1/firmory-1.2.1-codex.zip) · [Open Firmory in Codex or ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ae80f414a488191a582e24283b42d9b) · [Download for Claude Code](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.1/firmory-1.2.1-claude-code.zip) · [Illustrated installation guide](https://firmory.ai/download#plugins)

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

Firmory returns content your account and team permissions allow. You can follow up about a skill, a file or a version in the same Codex or Claude Code conversation.

For how the agent saves, uses and shares skills, including files from your team's Resources, see the [Firmory skills guide](plugins/firmory/skills/firmory/references/production-library.md).

## Data and access

Your client sends the arguments for each tool call to Firmory, such as a search term, a file ID or the content you ask to save. Access depends on your account and workspace permissions. After a save, check the result for the destination and visibility. If the save includes an undo option, you can ask Firmory to undo it.

Running a skill can record usage for your team. On supported local clients, you can explicitly enable automatic sync for linked files in a specific workspace and project. Never paste credentials into a chat or issue. See the [plugin description](plugins/firmory/README.md), [privacy policy](https://firmory.ai/privacy) and [terms](https://firmory.ai/terms).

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
