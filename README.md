# Spillmark MCP

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [Spillmark](https://spillmark.com), done-for-you Amazon PPC management for supplement and food brands.

Spillmark's MCP server at `https://spillmark.com/mcp` is read-only today. Free Amazon and Meta ads calculators, a storefront and listing audit, and supplement listing copy checks need no key. An optional `sm_...` brand key reads that brand's own profit, lift and recommendations. No MCP tool changes ads, budgets, orders or settings.

- **Server URL:** `https://spillmark.com/mcp` (Streamable HTTP)
- **Agents page:** https://spillmark.com/agents
- **MCP guide:** https://spillmark.com/uses/amazon-ads-mcp
- **Amazon Ads MCP Checker:** https://spillmark.com/tools/amazon-ads-mcp-checker
- **Privacy:** https://spillmark.com/privacy
- **Terms:** https://spillmark.com/terms
- **Contact:** hello@spillmark.com
- **Repository:** https://github.com/burmanharry/spillmark-mcp
- **Registry name:** `com.spillmark/spillmark`
- **License:** MIT (this listing repo)

This repository is the public listing package: registry and directory manifests, install snippets, an agent skill and assets. It is not the Spillmark product source.

## Public tools (no key)

`list_calculators`, `run_calculator`, `how_lift_is_calculated`, `run_brand_audit`, `audit_listing_copy`, `summarize_review_themes`, `draft_customer_reply`, `repurpose_video_content`.

## Connect (public tools, no key)

### Cursor (`.cursor/mcp.json` or `.mcp.json`)

```json
{
  "mcpServers": {
    "spillmark": {
      "url": "https://spillmark.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http spillmark https://spillmark.com/mcp
```

### Claude / ChatGPT

Add a custom connector / MCP server with URL `https://spillmark.com/mcp`.

### Gemini CLI

This repo includes `gemini-extension.json` and `GEMINI.md`. The extension connects to `https://spillmark.com/mcp`.

## Brand tools (optional key)

Create a key in Spillmark Settings -> Agent access, then send `Authorization: Bearer sm_...`. The key reads that brand's own profit, lift and recommendations. Public tools work without a key.

## Pricing

Done-for-you Amazon PPC management is $999/month per Amazon seller account, month to month. There is no free trial, and every engagement starts with a free PPC audit. The MCP server and free calculators cost nothing.

## Data handling

Public tools do not read any brand data. Brand tools return results for the one brand the key belongs to. See https://spillmark.com/privacy.

## Listing files

| File | Consumer |
| --- | --- |
| `server.json` | Official MCP Registry |
| `glama.json` | Glama |
| `smithery.yaml` | Smithery (retired) |
| `plugin.json` | Agent Plugins / Cursor Directory |
| `.cursor-plugin/plugin.json` | Cursor Directory and Cursor Marketplace |
| `.claude-plugin/plugin.json` | Claude Code plugin |
| `mcp.json`, `.mcp.json` | MCP clients |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `skills/spillmark/SKILL.md` | Agent skill crawlers (skills.sh, Claude Code, Cursor) |

## Categories / tags

Marketing, advertising, Amazon Ads, Amazon PPC, seller profit, referral and FBA fees, ACoS, TACoS, geo-holdout, incrementality, calculators, supplements, e-commerce.
