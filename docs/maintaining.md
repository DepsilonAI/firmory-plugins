# Maintaining and releasing Firmory

## Package contract

The store name is Firmory, the stable plugin ID is `firmory`, and the marketplace ID is `firmory-plugins`. Both catalogs reference `plugins/firmory`. Keep the portable manifest and Claude manifest version, identity, description, and repository metadata aligned.

The portable `mcp.json` and Claude `.mcp.json` describe the same `firmory_cloud` HTTPS service using their respective transport formats. Shared skills and brand assets live inside the plugin folder. There is no install-time dependency installation.

The root README is for repository visitors. The plugin README is part of the installed package and must remain useful on its own.

## Validate a change

From the repository root, with Claude Code installed:

```sh
claude plugin validate --strict .
claude plugin validate --strict ./plugins/firmory
```

Inspect the JSON files for matching identity and versions, local catalog paths, existing asset paths, and the intended HTTPS endpoint. Confirm the square directory icon is present and the two skills have valid frontmatter. Do not add `onboardingSkill`: ordinary starter prompts should execute directly, connection recovery lives in the Firmory skill reference, not a standalone setup skill.

Then test installation from a disposable client profile: register the local repository as a marketplace, install `firmory@firmory-plugins`, and inspect the installed components. Confirm both clients load the two skills and the `firmory_cloud` configuration. Exercise update and removal when changing package versions or catalog behavior.

Exercise the main skill flows against both services before a release: save with "@firmory save this" (receipt, plan note, undo, stop saving), find and use a team skill and an open-source skill, read a share link, "shared with me" and a public address, and decline downloading a team-private skill. The production service can run an older backend that lacks some tools (for example `search_skills`, `public_read`, `download_skill`, `undo_save`, `prepare_skill_share` and `switch_team`); confirm the instructions fall back instead of calling them. The scenarios are listed in [skill, team and sync interactions](team-and-sync-interactions.md).

Record the client versions and exact commands in the pull request. The GitHub release workflow runs the Python tests. Run Claude CLI validation separately to check package structure.

## Public downloads

The GitHub release workflow publishes the two client ZIPs and their checksum file from the version on `main`. To reproduce those installers locally, run:

```sh
python3 scripts/build_distribution.py --env production --release-version 1.2.0 --public-only
```

The public GitHub Release contains the Codex ZIP, Claude Code ZIP, and their checksums. The OpenAI review archive is a separate portal submission and is not a public installer.

## Build and promote

`main` installs the production plugin at `https://firmory.ai/mcp`. Build preview archives with Python 3 from the repository root.

```sh
python3 scripts/build_distribution.py --env preview
```

Install the generated `firmory-preview-<version>-codex.zip` in Codex and select **Firmory Preview** in a new chat. The preview package uses the separate `firmory-preview` plugin ID, `firmory-preview-plugins` marketplace, and `firmory_preview` MCP server. Its workflows require `workspace.resourceUrl` to match the preview endpoint before writing. A missing or mismatched preview connection leaves the work local.

At submission time, choose a new stable version and run the production build. For example, to package version 1.0.0, run the following command.

```sh
python3 scripts/build_distribution.py --env production --release-version 1.0.0 --review-cases /path/to/verified-review-cases.json --demo-recording-url PUBLIC_VIDEO_URL
```

`dist/` contains two archives identified by version and environment. The OpenAI ZIP carries the portable manifest and OAuth declaration. The marketplace ZIP contains both catalogs, both client manifests, shared skills, and the plugin README. Production builds set every MCP configuration to `https://firmory.ai/mcp`. The builder checks packaged text for preview hosts.

Test the **extracted production marketplace** in clean Codex and Claude Code profiles. Confirm that the challenge advertises production OAuth metadata and that each authorized client can call `workspace({})`. Use the returned root to list visible projects. With review fixtures, check a report’s declared source version and a specification’s downstream graph. Verify the correct team and file versions against the fixture records.

After those checks pass, publish the extracted marketplace tree to a dedicated release branch or tag in this repository and point Anthropic at its `plugins/firmory` folder on that ref. Upload the matching production OpenAI ZIP. Record the source commit, published ref and artifact checksums. Confirm the package license, reviewer account, and publisher identity before submitting.

## References

- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [OpenAI submission](https://developers.openai.com/plugins/deploy/submission)
- [Claude marketplace creation](https://code.claude.com/docs/en/plugin-marketplaces)
- [Claude directory pre-submission checks](https://claude.com/docs/plugins/pre-submission-checklist)

The public Codex ZIP must contain one portable plugin at the archive root (`plugin.json`, `mcp.json`, `assets/`, and `skills/`), without marketplace catalogs or a `plugins/firmory` wrapper. Users drag this ZIP into Customize → Plugins. Claude Code retains its marketplace ZIP layout. Run `python3 -m unittest discover -s tests -v` before replacing release assets.

The private OpenAI review ZIP declares CIMD with account scope `openid`. The Codex ZIP and source marketplace use MCP OAuth discovery. The installed Skill can start account authorization with the local Codex client when a requested feature needs it. Test the package in Codex with a signed-out connection, then switch between two Teams using the same account grant. Public packages must not include reviewer materials. Keep the production skills, installation instructions, base listing, and starter prompts in English. Put translated subtitles and descriptions in `extensions.com.openai.publication.translations`.
