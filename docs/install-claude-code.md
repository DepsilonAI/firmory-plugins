# Firmory for Claude Code

Connect Firmory in Claude Code to use skills you have access to and save methods that worked in a chat.

[Illustrated installation guide](https://firmory.ai/download#claude-code) · [Releases](https://github.com/DepsilonAI/firmory-plugins/releases)

1. Install Claude Code with plugin support and sign in to your account.
2. Extract this ZIP. Keep the entire firmory-claude-code folder, including its hidden catalog files.
3. Open a terminal in the extracted firmory-claude-code folder. Run these commands one at a time.

```sh
claude plugin marketplace add .
claude plugin install firmory@firmory-plugins
```

4. Connect Firmory in your client's MCP settings. If needed, run this in the terminal.

```sh
claude mcp login plugin:firmory:firmory_cloud
```

5. In the browser, sign in to Firmory and allow access. Ask "Show me the skills shared with me". An account connection can open shared links and public skills without selecting a team. Choose a team when working in its workspace.
6. Ask a first question.

- @firmory save this as a skill (at the end of a chat that went well)
- Find a skill for writing release notes and use it
- Show me the skills shared with me
- Show me the projects and files available in my workspace

## Install the production plugin from GitHub instead

These commands install the production plugin from GitHub. To keep this ZIP's environment, use the ZIP instructions above.

```sh
claude plugin marketplace add DepsilonAI/firmory-plugins
claude plugin install firmory@firmory-plugins
```

This ZIP connects to https://firmory.ai/mcp using browser sign-in. [Privacy](https://firmory.ai/privacy) · [Terms](https://firmory.ai/terms).

## Use and save skills

- **Use a skill.** Describe the task or paste a Firmory link. Free public skills are open source. Private team skills require team access. For a paid skill, use the account that already unlocked it.
- **Check the version.** A skill in your workspace can be pinned to an earlier version. Review available updates before switching. Downloaded copies stay at the version you downloaded.
- **Save a skill.** Before asking “@firmory save this”, check the destination workspace and who can see new skills. The default can be public. Review the files and memory you want to include, then check the save result.

## Sync reminders

Local installers include an optional file-edit hook that needs Python 3. If you enable it, your client can offer **Sync now**, **Remind me next time** or **Sync settings** after a task. Say “Edit locally first” to skip the prompt and keep the work local.

Automatic sync requires your approval for a specific account, team, project and local workspace. It covers future edits the agent observes on linked files. Conflicts require a decision. Choose manual sync if you only want to sync on request.

Local clients can remember your preference on request. In a web client without persistent preferences, it lasts for the current conversation. The hook can’t watch arbitrary shell commands or external editors. Web plugins can’t watch local files.
