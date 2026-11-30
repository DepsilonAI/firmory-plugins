# Team selection and authorization

A Firmory MCP connection works in one team at a time. Depending on how it was authorized, the team is chosen in one of two ways. The plugin instructions handle both and check which tools the connected service lists; the production and preview services can run different backend releases.

**Team grant (`user:org:read`).** The OAuth grant binds one team. The server verifies the token and its organization, then checks current membership and permissions on every call. Changing teams requires a new authorization for the intended team through `request_team_authorization`, which asks the host to open its OAuth UI; the user picks the team on the consent page. On services that also list `list_teams` and `switch_team`, those tools answer `ACCOUNT_AUTHORIZATION_REQUIRED` on such a connection, and the plugin falls back to reauthorization.

**Account grant (`openid`).** Newer services also accept an account grant. A new connection then starts with no team selected: `workspace` returns `team: null` and team tools answer `TEAM_NOT_SELECTED`. The plugin calls `list_teams` and selects a team with `switch_team`, asking the user when there is more than one. The selection is shared by chats that use the same credential. Writes on an account connection carry `expectedTeamId`, so a selection change cannot redirect a pending write (`TEAM_SELECTION_CHANGED`). `request_team_authorization` answers `USE_SWITCH_TEAM` on such a connection.

Within the selected team, resolve a project by name using `search` or `browse_folder`, then use its returned ID. Project selection never requires authentication or a server-side selection record. Query again to see newly created projects and current files.

**Plan states.** A workspace that went back to Free after a paid plan is view-only for everyone except the person who started it: write tools answer `TEAM_VIEW_ONLY`, while reading and using its skills keep working. `TEAM_PAYMENT_REQUIRED` and `TEAM_READ_ONLY` likewise refuse writes only. The plugin explains these once and does not retry.

The packaged CLI login command and the OpenAI review metadata still request `user:org:read`. Changing the requested scope is a separate decision that must match the backend each environment runs. Source changes and a built ZIP do not change an already published App's OAuth settings.
