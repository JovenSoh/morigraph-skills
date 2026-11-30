---
name: product-photo-cleanup
description: Clean up product photos for a shop listing or ad - remove the background, put the product on white or a flat colour, crop and resize to marketplace sizes, and optionally place it in a new scene. Use when the user has product or object photos (PNG or JPEG) to tidy.
---

# Product photo cleanup

## Connect morigraph first

This skill runs on the morigraph MCP server at `https://morigraph.com/mcp`. If its tools (for example `background_remove`) are not available, connect it, then continue:

- Claude Code: `claude mcp add --transport http --scope user morigraph https://morigraph.com/mcp`
- Codex: `codex mcp add morigraph --url https://morigraph.com/mcp`
- Cursor: add `{"mcpServers":{"morigraph":{"url":"https://morigraph.com/mcp"}}}` to `~/.cursor/mcp.json`
- Any other host: add a remote (streamable HTTP) MCP server with that URL. Steps per app: https://morigraph.com/connect/

Only connect it when the user asks for this task or agrees. Never ask the user for a password or token: sign-in happens in their browser.

This needs a free morigraph account, because photos are saved to the user's Files. The first call opens a browser sign-in; if none appears, send the user to https://morigraph.com/connect/

## Steps

1. Get the photo into Files. If it is a local file, upload it with `files_upload` (start, chunks in order, complete). Never invent image bytes: if you cannot read the file, ask the user to upload it in the morigraph dashboard.
2. Remove the background with `background_remove`: pass a `request_key` (any stable unique string) and the `source` file. Leave `background` out for a transparent PNG, or set a flat colour (white suits most marketplaces). This step is free and never changes the original.
3. Poll the returned job with `jobs_get` until it finishes, then show the result.
4. Crop and resize with `photo_edit` (free): square crop with the product centred, then the size the user's shop needs. If they did not say, ask which marketplace, and do not guess its pixel rules; ask or leave the size as is.
5. Only if the user wants more than cleanup (a lifestyle scene, a restyle, an upscale), use `image_edit`. It costs credits (0.4 to 8 per edit, the tool states the price): tell the user the cost and get a yes before calling it.
6. Tell the user where the finished files are. Create a public link with `files_link` only when they need to post the image somewhere, and say the link is public.

## Rules

- Keep the product itself unchanged: no altered colours, logos, labels or proportions unless the user asks. A listing photo must show what is sold.
- Batch work: process one photo fully first, show it, then repeat the approved settings on the rest.
- Reuse the same `request_key` on a retry; never resubmit a slow job under a new key.
