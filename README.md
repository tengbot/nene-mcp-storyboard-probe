# nene-mcp-storyboard-probe

Minimal Ruby CLI probe verifying availability of NENE Video remote MCP motion storyboard, 60fps code motion, and video composition pages.

- **Flagship Studio**: [Claude Motion — 60fps Code Motion Graphics Maker, No Login, No Sub](https://nene.video/claude-motion)
- **Primary Tool Page**: [NENE Video MCP storyboard endpoint probe](https://nene.video/claude-mcp-video-generator)
- **Remote MCP Setup Guide**: [Can Claude make videos? Remote MCP setup guide](https://nene.video/can-claude-make-videos)
- **Cursor Setup**: https://nene.video/cursor-video-mcp
- **Remote MCP Endpoint**: https://mcp.nene.video/mcp (`nene-video-mcp` v1.3.0, zero auth, read-only)
- **RubyGems Package**: [nene_mcp_storyboard_probe](https://rubygems.org/gems/nene_mcp_storyboard_probe)

## Quick Usage

```bash
gem install nene_mcp_storyboard_probe
ruby -rnene_mcp_storyboard_probe -e 'p NeneMcpStoryboardProbe.ping'
```

## One-Click Remote MCP Config

Add the public zero-auth Streamable HTTP server (`https://mcp.nene.video/mcp`) to Claude Desktop, Claude Code, or Cursor with no API key required:

```json
{
  "mcpServers": {
    "nene-video": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.nene.video/mcp"]
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http nene-video https://mcp.nene.video/mcp
```

## Pricing Summary (Free Preview · No Subscription Required)

- **Free browser preview & MCP keyframe preview**: `$0`, no login, no card (`3/hr` per IP via `generate_free_preview_image`), plus `0`-credit local Quick Edit.
- **One-time non-expiring credit packs** (Guest Checkout): `$9.90` Starter (`150 cr`), `$49.90` Creator (`1,000 cr`), `$99.00` Pro Pack (`2,020 cr`); optional `$19.90/mo` Pro (`380 cr/mo`).
- **Protection**: 100% auto-refund on failed runs and Stripe email restore on `/account`.
