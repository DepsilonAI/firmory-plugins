<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

**Save and share AI skills with your team.**

Connect Codex or Claude Code to your Firmory skill library. Save the method you refined in conversation, keep its steps, files, and lessons together, and reuse it in the next task. For ChatGPT or Claude, follow the [platform setup guides](https://firmory.ai/integrations/).

English · [繁體中文](README.zh-TW.md)

[Website](https://firmory.ai/) · [Installation guide](docs/installation.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**Version 1.1.5** · [MCP endpoint](https://firmory.ai/mcp). This package is distributed from Firmory’s own marketplace.

## ZIP downloads

[Codex ZIP](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.1.5/firmory-1.1.5-codex.zip) · [Open Firmory in Codex](https://chatgpt.com/plugins/plugin_asdk_app_6ae80f414a488191a582e24283b42d9b) · [Claude Code ZIP](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.1.5/firmory-1.1.5-claude-code.zip) · [Illustrated installation guide](https://firmory.ai/user-guide/)

Drag the Codex ZIP into **Customize → Plugins** without extracting it, or use the GitHub install commands below for Codex CLI. Extract the Claude Code ZIP and follow its README.

## Codex

```sh
codex plugin marketplace add DepsilonAI/firmory-plugins
codex plugin add firmory@firmory-plugins
codex -c 'mcp_servers.firmory_cloud.url="https://firmory.ai/mcp"' mcp login firmory_cloud --scopes user:org:read --oauth-client-registration cimd
```

Complete sign-in in the browser, then ask "Show me the projects and files available in my workspace". Firmory verifies the team while answering; no separate setup question is required. To install from the app, see the [installation guide](docs/installation.md).

## Claude Code

```sh
claude plugin marketplace add DepsilonAI/firmory-plugins
claude plugin install firmory@firmory-plugins
```

Start a new session. Use `/mcp` to authenticate the Firmory cloud connection, then ask "Show me the projects and files available in my workspace". Access requires a Firmory account with team access. No local Firmory CLI is needed.

## Save and reuse your first skill

1. Finish a useful task in your AI conversation, including the adjustments that made the result work.
2. In that same conversation, ask: **Use Firmory to save the steps we just followed as a reusable skill.** Review the workspace, visibility, steps, and supporting material. Check the returned skill link and revision.
3. Start a new conversation with Firmory connected. Ask: **Use the “[skill name]” skill from Firmory to [task].** Replace the placeholders and supply a new input. Confirm the skill and version that were read.
4. For private team sharing, use a paid plan and choose recipients and supporting material. Edits create revisions; publish an update when it should replace the shared release. Pulled skills and pinned versions have their own update controls.

A skill follows its workspace visibility; an initial release in a public workspace may already be public. For GitHub skills, importing Markdown, reusing a reviewed catalog entry, and syncing repository files are separate workflows. Keep the original licence and credits when importing a file yourself.

## Data and access

The host sends the arguments needed for each tool call to Firmory, such as a search term or file and version identifiers. Firmory controls which tools and records the account can access. The lookup workflow does not submit changes to answer questions. Never paste credentials into a chat or issue. See the [plugin description](plugins/firmory/README.md), [privacy policy](https://firmory.ai/privacy), and [terms](https://firmory.ai/terms).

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
  skills/                             Firmory and sync workflows; internal connection reference
  assets/                             Shared brand assets
```

Both catalogs point to the same plugin folder. The backend and customer workspace data are not part of this repository.

## Support and maintenance

Use [GitHub issues](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose) for package or documentation problems. See [SECURITY.md](SECURITY.md) for private vulnerability reports, [CONTRIBUTING.md](CONTRIBUTING.md) for changes, and the [maintainer guide](docs/maintaining.md) for validation and release requirements.

## License

The plugin code and documentation are licensed under the [MIT License](LICENSE). This license does not grant trademark rights in the Firmory name or logos, or access to Firmory’s hosted services.
