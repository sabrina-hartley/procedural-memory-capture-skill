---
title: Use Markdown Links For Cross Directory Traversal
summary: Use relative Markdown links for cross-directory notes to prevent Obsidian ghost pages.
status: active
read_when: Linking between sibling skill folders or across nested directories.
---
# Use Markdown Links For Cross Directory Traversal

For links across directories, use relative Markdown links instead of `[[skills/...]]` wiki-links.

Why: in many vault layouts, `[[skills/...]]` can resolve as a new nested path (for example `skills/skills/...`) and create empty ghost notes.

Use this rule:
- Same folder or local node graph: wiki-link is fine, e.g. `[[resolve person to email]]`.
- Cross-directory traversal: use Markdown path link, e.g. `[send a message](../../slack/procedural%20memory/send%20a%20message.md)`.

Semantic examples:
- From `skills/slack-lookup/procedural memory/resolve arbitrary slack term.md` to Slack action nodes:
  - `[send a message](../../slack/procedural%20memory/send%20a%20message.md)`
  - `[send a block kit message (json blocks)](../../slack/procedural%20memory/send%20a%20block%20kit%20message%20%28json%20blocks%29.md)`
- From `skills/slack/SKILL.md` to lookup router:
  - `[SKILL](../slack-lookup/SKILL.md)`
