# Imagnica for Cursor

Write XML-lite act scripts and render them into narrated 2D animated films with the hosted Imagnica MCP server, directly from Cursor.

- Website: https://imagnica.com
- Documentation: https://imagnica.com/docs/mcp
- MCP endpoint: `https://mcp.imagnica.com/mcp` (streamable HTTP)
- Official MCP Registry: `com.imagnica/mcp`

## What's included

| Component | Description |
| --- | --- |
| MCP server `imagnica` | Film pipeline tools: script spec and validation, project creation, quoting, rendering, status, act/frame inspection, edits, usage and project listing |
| Skill `imagnica` | Rules for authoring valid XML-lite acts: narration/prose pairing, pauses, sound cues, on-screen text limits, act timing |
| Agent `film-director` | Specialist that drafts a film, validates it, renders and iterates on frames |
| Rule `imagnica-scripts` | Guardrails applied when working with act script files |

## Setup

Install the plugin, then connect the MCP server when prompted - sign-in happens in your browser via OAuth 2.1 (dynamic client registration, PKCE). You can also create an API key at https://imagnica.com/settings and send it as a Bearer token.

Write tools require a phone-verified account. Renders use the same credits and per-second pricing as the Imagnica web app.

## Tools

- `get_script_spec`, `validate_script` - learn and validate the script format (free).
- `create_project`, `submit_script`, `get_quote` - set up the film and price it (free).
- `render_film` - render narration, artwork and the final cut (charges credits).
- `get_status`, `get_act`, `get_act_frame` - follow progress and inspect acts frame by frame (free).
- `request_edit`, `replace_act_script` - fix a rendered act and re-render it (charges credits).
- `get_usage`, `list_projects` - balance, pricing profile and recent projects.

Generation and edits take 2-5 minutes per film. Credits are charged per finished second, with the same rates and educator pricing as the web app.

## License

MIT
