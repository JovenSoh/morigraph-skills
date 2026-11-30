---
name: deck-from-outline
description: Turn an outline, notes or a document into a real PowerPoint (.pptx) deck with a theme, charts, tables and speaker notes, and edit an existing deck. Use when the user asks for slides, a deck, a pitch or a presentation as a file.
---

# Deck from an outline

## Connect morigraph first

This skill runs on the morigraph MCP server at `https://morigraph.com/mcp`. If its tools (for example `deck_edit`) are not available, connect it, then continue:

- Claude Code: `claude mcp add --transport http --scope user morigraph https://morigraph.com/mcp`
- Codex: `codex mcp add morigraph --url https://morigraph.com/mcp`
- Cursor: add `{"mcpServers":{"morigraph":{"url":"https://morigraph.com/mcp"}}}` to `~/.cursor/mcp.json`
- Any other host: add a remote (streamable HTTP) MCP server with that URL. Steps per app: https://morigraph.com/connect/

Only connect it when the user asks for this task or agrees. Never ask the user for a password or token: sign-in happens in their browser.

Deck building is free but needs a free morigraph account, because the .pptx is saved to the user's Files. The first call opens a browser sign-in; if none appears, send the user to https://morigraph.com/connect/

## Steps

1. Settle the outline before building. Each slide gets a title that states its point and at most a few short bullets. If the user gave raw notes, propose the outline in chat and get a yes; a rebuilt deck costs more time than a corrected outline.
2. Call `deck_edit` with a `request_key` (any stable unique string for this request), a `title`, and the `outline`. Add `subtitle` and `theme` if the user has a preference. Set `pdf` when they also want a PDF.
3. The call returns a job. Poll it with `jobs_get` until it finishes. Reuse the same `request_key` if you must retry; never submit the same deck under a new key because a reply was slow.
4. Show the slide preview image and tell the user the deck is in their Files. Create a public link with `files_link` only if they need to send it to someone outside the workspace, and say that the link is public.
5. For changes, call `deck_edit` again with `source` set to the saved deck and the edits. For anything beyond outline, theme and notes (charts, tables, placing saved images), call `deck_edit` with `help` and a keyword first to get the exact command, then pass it in `commands`.

## Rules

- Do not invent numbers for charts or tables. Use the user's data, or ask.
- Images in a deck must be files already saved in the user's Files (`assets`); do not reference images that do not exist.
- If the job fails, report the error text; do not say a deck was made.
