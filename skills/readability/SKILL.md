---
name: readability
description: Use when writing or editing prose in Markdown files, code comments, docstrings, or GitHub issues, pull requests, and discussions, including comments.
---

# Readability

Put each new or changed sentence on its own source line so a wording change stays local in the diff.
Prose has no line length limit.
Let the editor wrap long sentences on screen.

If an edited sentence shares a line with other sentences, add only the breaks needed to isolate it.
Leave the rest of the paragraph as written, even if it mixes styles.

## Preserve structure

Use a single newline between sentences and a blank line between paragraphs.
GitHub shows those single newlines as visible breaks in issues, pull requests, and discussions.
Keep intentional hard breaks, table rows, and code examples intact.

Match the surrounding indentation, list markers, and comment syntax.
Indent continuation lines under the list item's text and repeat blockquote or comment prefixes as needed.
Preserve docstring structure and keep directives attached to the code they govern.

Next.js generates and rewrites some blocks in agent files.
If a formatter changes one, restore it.
Keep everything between these marker pairs byte-for-byte as found, markers included:

- `<!-- BEGIN:nextjs-agent-rules -->` to `<!-- END:nextjs-agent-rules -->`
- `<!-- BEGIN:nextjs-agent-upgrade -->` to `<!-- END:nextjs-agent-upgrade -->`

## Format Markdown

When Oxfmt is available, preview the result with `oxfmt --stdin-filepath "$file" < "$file"` for a file or pipe a GitHub draft into `oxfmt --stdin-filepath draft.md`.
The default `proseWrap: "preserve"` keeps the breaks you write, including any accidental mid-sentence wraps.
If Oxfmt is unavailable, match the surrounding Markdown by hand.

Review the diff and keep only formatting relevant to the edited sentences.
If a formatter splits or joins sentences, keep the sentence breaks and report the conflict without changing project settings.
