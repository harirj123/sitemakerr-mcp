# SiteMakerr MCP

**The agent-first website builder.** Connect Claude Code, Cursor, Codex, or any MCP-compatible client to SiteMakerr's Streamable HTTP MCP server at `https://sitemakerr.com/mcp`.

## Quick start

Add this to your MCP client config (no token required for browsing templates and previewing HTML):

```json
{
  "mcpServers": {
    "sitemakerr": {
      "url": "https://sitemakerr.com/mcp"
    }
  }
}
```

For authenticated site edits, R2 image uploads (`upload_media`), enquiries, and publishing, mint a revocable per-site token under `/api/admin/mcp/tokens` and pass it as a Bearer header:

```json
{
  "mcpServers": {
    "sitemakerr": {
      "url": "https://sitemakerr.com/mcp",
      "headers": {
        "Authorization": "Bearer sm_mcp_YOUR_PER_SITE_TOKEN"
      }
    }
  }
}
```

## Public tools (no auth required)

- `list_categories` — list all 20 business categories
- `list_templates` — filter 180 ready-made templates by `category` and `style`
- `get_template_schema` — return pages, section types, theme, and starter JSON for any `templateId`
- `preview_site` — validate custom section JSON against Zod schemas and return rendered preview HTML + a `/signup?template=...` claim link

## Authenticated per-site tools

- `get_site_state` (`draft:read`) — read site settings, pages, and sections
- `update_site_content` (`draft:write`) — Zod-validated draft section updates and Tactile Artifact mode toggle
- `upload_media` (`media:write`) — upload JPG/PNG/WebP images (max 5 MB, SVG blocked) via `dataBase64` or public `https://` `sourceUrl`
- `list_enquiries` (`leads:read`) — list recent form submissions
- `publish_site` (`publish`) — publish live with version snapshot (requires `confirm: true`)
- `rollback_version` (`publish`) — restore a prior published version snapshot

## Companion files

- [`server.json`](./server.json) — Official MCP Registry manifest (`com.sitemakerr/mcp`)
- [`glama.json`](./glama.json) — Glama ownership manifest
- [`SKILL.md`](./SKILL.md) — Agent skill instructions

## Health check

```bash
curl -s https://sitemakerr.com/mcp
```
