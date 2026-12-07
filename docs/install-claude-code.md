# Firmory for Claude Code

Turn what worked in a chat into a skill. Keep it for your team, or open-source it for everyone. Nothing to install — just @firmory.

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

5. In the browser, sign in to Firmory, select your team and allow access. Ask "Show me the skills shared with me". Firmory verifies the team while answering; no separate setup question is needed.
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

This ZIP connects to https://firmory.ai/mcp using browser sign-in. It saves skills and files only when you ask, runs your team's skills and open-source skills, and reads what your team permits. [Privacy](https://firmory.ai/privacy) · [Terms](https://firmory.ai/terms).

## Sync reminders

Local installers include a file-edit hook. Enable and trust the hook when your client asks; Python 3 must be available. At task completion, Firmory offers Sync now, Remind me next time, or Sync settings using available host choices. "Edit locally first" skips the sync question and upload. Settings support asking after changes, explicitly authorized automatic sync of linked files, or manual sync only, scoped to the current user/team/project/local workspace. Local clients can remember the mode when requested; web clients without persistent preferences keep it in the current conversation. Automatic mode handles future observed edits, not background syncing, and never silently overwrites conflicts. Hooks cannot watch arbitrary shell commands or external editors; web plugins cannot watch local files.
