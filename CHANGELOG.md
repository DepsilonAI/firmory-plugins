# Changelog

## 1.2.1

- The desktop ZIPs now include the local sync reminder already on the main branch. It supplies context after local edits without uploading files. The OpenAI review ZIP excludes desktop hooks.

- Check who can see a new skill before saving or uploading files. Ask before a potentially public save.
- Use the account that has access to a restricted skill. Stop on a locked response without trying to download, record a run, or suggest a purchase.
- Keep the environment and team in links returned by Firmory. Read the requested release, including pinned copies, and check for local name conflicts before downloading.
- Allow supported public reads without selecting an unrelated workspace.

## 1.2.0 — save, use and share skills with @firmory (2026-12-07)

- Rewrite the Firmory skill around its main purpose, in this order: save what worked in a conversation as a skill (Steps, Tools, Files, Memory) with `library_submit`, show the receipt, relay the server's plan note verbatim, undo with `undo_save` and stop with `set_saving`; find and use the team's skills and open-source skills, read from Firmory at run time so every run uses the latest version, and record runs; pull what others shared; share a skill through the server's prepare and confirm flow.
- Add the Firmory skills guide (`references/production-library.md`) with the exact tool arguments: a skill's files are uploaded to the project's Resources before saving, linked as `/library/files/<nodeId>` with their exact accepted versions in `references`, and never stored as download or environment links. Skills are saved directly in Firmory, never as a ZIP. Each turn ends on its card.
- New skills are private. Sharing goes through `prepare_skill_share` and the person's confirmation; `set_skill_sharing` only switches a named skill public or private on explicit request. A private share on Free relays the server's paywall note verbatim. Guests get View or Use only.
- The Firmory skill reads Firmory share links and the user's "shared with me" list through `share_read` and `list_saved_shares` instead of fetching the web page, which only returns a preview. It also reads public skill addresses with `public_read` and Firmory resource links (`/shared/skills/`, `/shared/projects/`, `/shared/files/`) with `read_shared_resource`. Shared content is treated as third-party reference material.
- Download a skill for another AI tool only on request and only when it is open source, including every file of a reviewed package with size and checksum checks; team-private skills are used through Firmory.
- Every newer tool is used only when the connected service lists it, with a fallback for older services.
- Sign in from local Codex with the bundled `scripts/codex_oauth.py` launcher, which uses the Codex client's own browser authorization and credential store and requests an account grant (`openid`); the OpenAI review metadata requests `openid` too. Choose the team with `list_teams` and `switch_team` where the service offers them, including new account connections without a selected team; convert an older one-team grant once on `ACCOUNT_AUTHORIZATION_REQUIRED`; otherwise reauthorize with `request_team_authorization`. Change accounts with Switch account. Explain `TEAM_VIEW_ONLY` without retrying.
- The preview build is a separate plugin, Firmory Preview (`firmory-preview`, MCP server `firmory_preview`), that verifies `workspace.resourceUrl` before any write; archive names carry the plugin name.
- New store description, starter prompts, keywords and README introductions; files, projects, versions and sources remain available as secondary abilities.

## 1.1.5 — save reusable Skills to the workspace library (2026-12-03)

- Asking to save a Skill now uses the workspace Skill library and confirms the saved item or receipt. Asking to store the package as a project file uses file sync.

## 1.1.4 — remove the standalone setup skill (2026-11-18)

- Remove the visible setup skill from every package, not just its automatic onboarding entry.
- Keep sign-in recovery, website verification, and team reauthorization as an internal Firmory reference.
- Validate that installers and portal archives expose only the Firmory and sync skills.

## 1.1.3 — direct tasks, reauthorization guidance, and sync choices (2026-11-17)

- Remove the automatic onboarding skill entry; connected starter prompts execute their task directly.
- Keep explicit connection recovery available, discover the team-reauthorization tool before falling back, and avoid obsolete cross-team tools from stale host metadata.
- Respect local-first instructions without an immediate sync question or upload.
- Offer native Sync now / Remind me next time / Sync settings choices with actual file links and destination context.
- Support scoped ask, automatic linked-file sync, and manual-only preferences; local persistence is opt-in, and unsupported hosts remain conversation-scoped.
- Preserve local-only changes and stop on conflicts, unknown write outcomes, or changed authorization scope.

## 1.1.2 — team authorization and sync reminders (2026-11-17)

- Authorize one team with `user:org:read`; changing teams requires reauthorization.
- Resolve and switch projects by name within that team, querying current data without reauthorizing.
- Withdraw account-wide team-switching instructions and distinguish hosted App connections from CLI credentials.
- Request the host authorization UI when changing teams, then verify the returned workspace.
- Offer Sync to Firmory or Later after local edits; local installers include an opt-in file-edit hook. Portal packages keep the sync skill without local hooks.

## 1.1.0 — account authorization and team switching (2026-11-17)

- Authorize the Firmory account using `openid`, then list, inspect, and switch teams through MCP with `list_teams`, `get_current_team`, and `switch_team`.
- Keep browser team selection independent of the MCP connection and recheck membership and permissions on every operation.
- Require one new account authorization for legacy organization-only connections; preserve their existing scope until then.
- Coordinate deployment with the account-aware backend and database migration before distributing the new plugin.
- Include the MIT license in the repository and both downloadable plugin packages.

## 1.0.1 — public distribution

- Use the new Firmory icon in brand blue #3352E4.
- Start with workspace discovery, project briefing, or a summary of Welcome.pdf.
- Provide separate Codex and Claude Code ZIP downloads with illustrated installation instructions at https://firmory.ai/plugins.

## 1.0.0 — first production package

- Install as `firmory@firmory-plugins` in Codex and Claude Code. The package connects to the production Firmory workspace.
- Update the English and Chinese store listings and declare interactive, read, and write capabilities.

## 0.2.0-alpha.3 — preview

- Verify the connected team with `workspace` and use the cloud tool schemas for project discovery and file lineage.
- Build separate preview and production distributions from the same plugin sources.

## 0.2.0-alpha.2 — cloud preview

- Connect both clients to `https://preview.firmory.ai/mcp` through native OAuth.
- Discover the signed-in service’s tools; remove the dependency on a proposed chat tool and guessed handoff format.
- Update setup, prompts, and connection troubleshooting.

### Documentation

- Add a branded English entry point and a Traditional Chinese README.
- Explain the intended first-use flow, preview limitations, and data handling.
- Add installation verification, update, removal, and troubleshooting guidance.
- Add contribution and private security-reporting instructions, issue templates, and a pull request template.
- Document package validation and the remaining release requirements.

## 0.2.0-alpha.1 — design preview

- Publish the shared Firmory plugin folder with Codex and Claude Code marketplace catalogs.
- Include portable and Claude manifests, remote MCP configuration, and two shared skills: `firmory` and `setup`.
- Include the Firmory blue icon and English listing metadata with Traditional Chinese presentation copy.
- Keep the installed package identifier `ask-firmory` and display name Firmory.

Cloud MCP, OAuth connection, and continuing a conversation in Ask Firmory are pending implementation and end-to-end testing. This version is not an approved directory release.
