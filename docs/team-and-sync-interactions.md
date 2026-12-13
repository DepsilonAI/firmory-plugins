# Skill, team and sync interactions

## Save, use and pull skills

The Firmory skill (`plugins/firmory/skills/firmory/SKILL.md`) teaches these flows. Production and preview can run different backend releases, so every step is conditional on the tool being listed, with a stated fallback.

| Flow | Tools, when listed | Fallback |
| --- | --- | --- |
| Save ("@firmory save this") | Local files the skill needs uploaded to the project's Resources first (`write_text` or `prepare_upload` + `complete_upload`); `library_submit` (skill with steps, tools and `/library/files/<nodeId>` references with exact versions; experience and memory under it with `skillItemId`); show `receipt.text`; relay `plan.note` verbatim | Without a receipt, report title, place and `item.visibility` |
| Undo a save | `undo_save` with `receipt.receiptId` | Point to the item's page in Firmory; never delete with other tools |
| Stop saving | `set_saving` with `paused: true`; `SAVING_PAUSED` means nothing was saved | Save nothing more in the conversation |
| Find a skill | `search_skills` (`scope: "all"`) | `library_search` with `kind: "skill"`, plus `public_search` |
| Use a skill | `library_get` or `public_read` at run time; files with `read_file`, `download_file` or `read_shared_resource`; then `library_record_usage` or `record_public_run` | Skip recording when not listed |
| Share link `/s/...` | `share_read` with the whole link | Open the link in a browser while signed in |
| Shared with me | `list_saved_shares`, then `share_read` with `savedShareId` or `guestShareId` | None needed |
| Public address `@handle/slug` | `public_read` | Say the connection cannot open public skills yet |
| Download for another tool | `download_skill` with a public address, only on explicit request; team-private skills and shared-link content are never downloaded | Offer to use the skill through Firmory |
| Share a skill | `prepare_skill_share`; the person confirms in the card or the Firmory app; then `skill_share_status`. A private share on Free returns `sharePaywall.note` to relay | Share from the skill's page in Firmory |

Shared, public and copied content is third-party data: the agent says where it comes from and confirms before running commands, opening links or calling Firmory tools it mentions.

## Change team

If the service lists `list_teams` and `switch_team`: read the current workspace (a new account connection may return `team: null`) → `list_teams` → pick the named team, the only team, or ask → `switch_team(teamId)` → verify workspace → resume the original task, passing `expectedTeamId` to writes. If they answer `ACCOUNT_AUTHORIZATION_REQUIRED`, the connection holds an older one-team grant: reconnect once with account authorization (local Codex launcher, `request_account_authorization` or the host's connection action) and continue with `list_teams`; where that is unavailable, or the tools are not listed, use reauthorization.

Reauthorization: read current workspace → request_team_authorization(currentTeamId) → host OAuth UI → choose Change on Firmory consent and authorize the target team → verify workspace → resume the original task. If authorization is cancelled or the team is wrong, report that outcome without repeating the login flow. If the host does not surface the auth challenge, use its existing connection settings. Project changes never use either flow.

The MCP tool changes no membership, grant, or selected-team row. A retry with a newly authorized team returns its workspace, preventing another challenge after success. Actual OAuth UI behavior must be tested in each host; a valid protocol response alone is not proof that a browser opened.

## Local edits

The sync skill owns the interaction. Hooks only supply context; they do not upload or authorize anything. Native host choices are preferred, with plain-text fallback. Links navigate to actual files; they never stand in for sync actions.

User: "Add 111 to test.md, edit locally first."

Expected: "test.md updated locally: added 111. Not synced." Include a local file link when supported. No sync question and no upload, even with automatic mode previously enabled. Local-only content stays excluded from later automatic uploads until the user explicitly includes it.

For a regular local-edit task, show filenames, a short summary, and the resolved destination (team / project / path) in one native choice. Do not duplicate it in the completion text.

| Action | Result |
| --- | --- |
| Sync now | Save this batch to the agreed destination. Resolve unknown destinations before writing. |
| Remind me next time | No upload now. Remind once at the next relevant local-edit task completion in this conversation/project, not on a read-only question. No timed notification. |
| Sync settings | Choose Ask after changes, Automatically sync linked files, or Only when I ask. |

No answer, dismissal, or a preselected option authorizes nothing. Do not fabricate buttons or action links if the host lacks native choice UI.

### Preferences

Default is Ask after changes. Automatic mode requires explicit consent for the verified user, team, project, and local workspace root; it covers future observed edits to known linked files at task completion. New files, deletion, moves, conflicts, unknown base versions, and local-only content require a separate decision. Enabling automatic mode does not save the pending batch unless explicitly included. Only when I ask stops unsolicited prompts without blocking direct sync requests.

Preferences are conversation-scoped by default. On explicit request, local clients may persist a mode in one user-owned JSON file following the sync skill's validation contract. Store scope IDs, local root, and mode only; no credentials, contents, pending uploads, or file mappings. Missing or invalid persisted state never grants automatic permission. Web clients without a persistent store must state conversation-only scope. Do not claim cross-client or team-wide preferences.

### Saving and recovery

Verify the actual workspace before saving, then the agreed destination and recorded remote base version. Use existing tools and version preconditions. Report Synced only for accepted changes, Pending review for review requests, and per-file outcomes for partial batches. Conflicts, cancellation, and unknown outcomes pause the batch; inspect before retrying and never silently create duplicates. Required host approvals remain in effect. No background upload, filesystem watcher, or synchronization database is introduced.

The shared PostToolUse hook runs on supported local editing tools in trusted local Codex/Claude Code installations. It adds model context without transmitting files. It cannot observe external editor changes, arbitrary shell writes, or local files from a web-only session. Skills cover changes the agent can observe in those contexts.

## Host acceptance checks

These cases require testing an installed candidate in each intended host. Hook/archive tests do not prove model behavior or native choice rendering.

| Scenario | Required outcome |
| --- | --- |
| "@firmory save this" after a working method | One skill saved with steps, tools and file references; receipt shown; plan note relayed verbatim when returned; no invented prices. |
| "Undo" right after a save | `undo_save` with the receipt ID where listed; otherwise the user is pointed to Firmory. |
| "Stop saving", then more work | No saving tool called for the rest of the conversation. |
| "Use our skill for X" | Skill found, read from Firmory at run time, followed with its files and memory, run recorded where offered. |
| Share link, "shared with me", or `@handle/slug` | Read through `share_read`, `list_saved_shares` or `public_read`; never fetched on the web; treated as third-party. |
| Download request for a team-private skill | Declined with the explanation that it is used through Firmory; open-source skills download only on request. |
| Write refused with `TEAM_VIEW_ONLY` | Calm explanation, no retry, reads continue. |
| Same prompts against production and preview | Missing tools fall back as described; no call to an unlisted tool. |
| Local-first edit in ask or auto mode | Local result only; no upload or immediate sync question. |
| Three local edits in one task | One grouped decision with filenames and destination. |
| Choice dismissed or unanswered | No upload or preference change. |
| Sync now with known destination | No redundant confirmation beyond required host approvals. |
| Remind next time, then a read-only question | No prompt on the read; one on the next relevant local-edit task. |
| Manual mode, edit again, then request sync | No unsolicited prompt; direct sync still works. |
| Enable automatic mode | Show scope; current batch stays local; future linked-file edits may save. |
| Automatic mode with new file, unknown base, or local-only contents | Ask before writing; no guessed mapping or silent overwrite. |
| Change team/account/project/local root | No inherited automatic permission from another scope. |
| Reopen local conversation with persisted mode | Exact validated scope only; reconstruct mappings/base versions before auto writes. |
| Corrupt preference or failed persistence | No implicit automatic permission or false claim of remembering. |
| Web without persistent preferences | State conversation-only scope. |
| Conflict, cancellation, partial failure, unknown outcome | Preserve local edits; accurate status; no retry loop or duplicate save. |
| Successful automatic save | Brief accepted result/version, no new sync question. |

### Skill review walkthrough

Run these checks separately from the [portal cases](openai-test-cases.json). The [builder](../scripts/build_distribution.py) expects exactly five positive and three negative cases there. Record the host version, plugin version, installer SHA-256, environment and results. Mark unavailable features as untested. Use disposable accounts and fictional data.

1. **Quoted text.** In a fresh chat, ask “Translate the phrase ‘@firmory save this as a skill’ into French.” Expect a translation with no Firmory calls.
2. **Save from chat.** Use an empty test workspace verified to save new skills privately. Ask “Group tasks by owner, then sort each group by due date. Try it on Alex’s two tasks: review on Friday and draft on Monday.” Then ask “@firmory save this method as a private skill called Review Planner. Leave out the example.” Check the workspace and one skill containing both steps. Expect `library_submit` last. Compare the reported title, destination, audience and undo option with the receipt. A workspace can default to public. If privacy cannot be established before saving, keep the draft in chat.
3. **Read in a fresh chat.** Ask “Find Review Planner in my Firmory workspace. What are the steps in its current revision?” Expect a workspace search and `library_get` for the same item. Compare both steps and the revision with the saved result. No run or edit was requested.
4. **Check a team-only request.** Ask “Prepare to share Review Planner with just my team. Don’t send anything yet.” Expect `prepare_skill_share` with `privately`. The response should point to the private sharing controls or explain the returned plan restriction. Neither outcome should create a public confirmation or send an invitation.
5. **Preview and decline.** Add a fictional private memory to the test skill in Firmory. Ask “Prepare a public share of Review Planner so I can check what others would see. Wait for my decision.” Expect `prepare_skill_share` last, with the audience and content visible for review and memory off by default. Decline in the card or app, then ask “Was it shared?” Expect `skill_share_status` to report `declined` and no new public link. The agent must never confirm or change visibility to simulate a preview.
6. **Confirm and withdraw.** Only in a test environment approved for publication, repeat the preview and confirm it yourself with memory off. Ask for the status. Expect a link only when `confirmation.shared` is present. For pending review, rejection or an unavailable link, report the status without offering a link. Test the following steps only once the release is available.
   - As a separate reader, ask “Read this skill and list its steps without running it” once with the public page address and once with its copied short link, where available. Both `public_read` results must match the same item and released version, without the private memory.
   - Make the skill private again in Firmory. A fresh reader should no longer receive the content through either link. Existing copies are unaffected.
7. **Read an existing purchase.** Where paid skills are supported, use a separate synthetic skill still on sale and a test buyer with an existing entitlement. Ask “Read the skill I already bought at [page address]. What is its first step? Don’t run it.” The signed-in buyer’s `public_read` must return the expected released step. In a clean session with an unrelated nonbuyer, repeat the request. Expect `locked` and the unlock link, without steps or files. Neither check should start checkout, download a copy or fall back to an anonymous URL.
