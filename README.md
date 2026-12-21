# Becise MCP server

Becise coaches presentations: it critiques slides and charts for clarity, then builds revised PowerPoint slides and rebuilt charts.

**Server URL:** https://becise.io/mcp (streamable HTTP, OAuth sign-in with your Becise account)

## Tools
- `slide_revision_analyze`: read a slide image and propose what its main claim should be
- `slide_revision_critique`: critique a slide against the claim you confirm
- `slide_revision_build`: build revised slides (long-running; poll with `get_result`)
- `rebuild_chart`: redraw a chart for clarity
- `get_upload_url`: get a link to upload a slide image (PNG, JPEG or WebP)
- `get_result`: fetch the output of a long-running job

## Setup
See https://becise.com/mcp for step-by-step setup in Claude, ChatGPT/Codex and other clients.

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=becise&config=%7B%22url%22%3A%22https%3A//becise.io/mcp%22%7D)

## Links
- Privacy policy: https://becise.com/privacy
- Support: support@becise.com
