# Firmory

Save and share AI skills with your team.

Use Firmory in Codex or Claude Code to save and reuse skills with their steps, files, and lessons. Ask your question directly. If sign-in is needed, authorize your team in the browser and continue the task. A separate setup question is not required. Ask to change teams when you need a different team's authorization; project changes within the authorized team do not require sign-in.

The plugin connects to its configured `firmory_cloud` service over HTTPS. The host sends tool arguments such as search terms, file identifiers, and versions to Firmory. The service returns records available to the signed-in team. The lookup workflow uses read operations. Follow-up questions stay in the current client conversation.

[Product](https://firmory.ai/) · [Support](https://firmory.ai/#faq) · [Privacy](https://firmory.ai/privacy) · [Terms](https://firmory.ai/terms)

## Save and reuse your first skill

1. Finish a useful task in your AI conversation, including the adjustments that made the result work.
2. In that same conversation, ask: **Use Firmory to save the steps we just followed as a reusable skill.** Review the workspace, visibility, steps, and supporting material. Check the returned skill link and revision.
3. Start a new conversation with Firmory connected. Ask: **Use the “[skill name]” skill from Firmory to [task].** Replace the placeholders and supply a new input. Confirm the skill and version that were read.
4. For private team sharing, use a paid plan and choose recipients and supporting material. Edits create revisions; publish an update when it should replace the shared release. Pulled skills and pinned versions have their own update controls.

A skill follows its workspace visibility; an initial release in a public workspace may already be public. For GitHub skills, importing Markdown, reusing a reviewed catalog entry, and syncing repository files are separate workflows. Keep the original licence and credits when importing a file yourself.

## License

The plugin code and documentation are licensed under the [MIT License](LICENSE). This license does not grant trademark rights in the Firmory name or logos, or access to Firmory’s hosted services.
