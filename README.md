# morigraph skills

Agent skills that do a real job using [morigraph](https://morigraph.com/), one MCP connection that gives any AI assistant shared memory, files and tools. They work in Claude Code, Codex, Cursor and any host that reads `SKILL.md`.

Install all of them:

```
npx skills add JovenSoh/morigraph-skills
```

| Skill | What it does | Account |
|---|---|---|
| [diagram-from-description](skills/diagram-from-description/SKILL.md) | Flowcharts, sequence and architecture diagrams from plain language | Not needed (guest mode, 10 calls a day) |
| [shared-team-memory](skills/shared-team-memory/SKILL.md) | One memory shared by Cursor, Claude Code, Codex and your team | Free account |
| [deck-from-outline](skills/deck-from-outline/SKILL.md) | A real .pptx deck from an outline, and edits to it | Free account |
| [product-photo-cleanup](skills/product-photo-cleanup/SKILL.md) | Background removal, white background, crop and resize | Free account |
| [short-video-captions](skills/short-video-captions/SKILL.md) | 9:16 video from clips with burned-in captions and audio | Free account |

Each skill connects morigraph (`https://morigraph.com/mcp`) if it is not connected yet, then walks the assistant through the task. Setup per app: https://morigraph.com/connect/?ref=skills

Free editing tools cost nothing. Generation tools that cost credits are named in the skill, and the assistant asks before using them.

MIT licensed.
