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

## Public discovery tools (no auth required)

- `list_categories` — list all 20 business categories
- `list_templates` — filter 180 ready-made templates by `category` and `style`

## Authenticated per-site tools (`Authorization: Bearer sm_mcp_...`)

Tokens default to the `copywriter` preset (`["draft:read", "draft:write"]`) with a 30-day expiry (max 90 days) and full audit logging. Role presets: `reviewer`, `copywriter`, `media`, `builder`, `crm` (owner-only, 7-day TTL).

- `get_template_schema` (`draft:read`) — return pages, section types, theme, and starter JSON for any `templateId` (60/hr)
- `preview_site` (`draft:read`) — validate custom section JSON against Zod schemas and return rendered preview HTML (30/hr, 20/min per IP)
- `get_site_state` (`draft:read`) — read site settings, pages, and sections
- `update_site_content` (`draft:write`) — Zod-validated single draft section update and Tactile Artifact mode toggle (never publishes live)
- `update_site_branding` (`draft:write`) — match a client's exact hex palette, `fontHeading`/`fontBody`, border radius, closest `templateId`, site-owned `logoObjectKey`, and Tactile Artifact mode (blocks raw CSS/HTML injection)
- `bulk_update_sections` (`draft:write`) — atomically validate and update up to 20 draft sections on one page in a single call
- `upload_media` (`media:write`) — upload JPG/PNG/WebP images (max 5 MB, SVG blocked, 20 uploads/hr) via `dataBase64` or public `https://` `sourceUrl`
- `list_enquiries` (`leads:read`) — up to 20 recent form submissions (email/phone masked and messages truncated by default unless `includePii: true`)
- `publish_site` (`publish`) — **owner approval only:** agents can never publish live directly; queues a pending request for the site owner (requires `confirm: true`)
- `rollback_version` (`publish`) — **owner approval only:** queues a rollback request for the site owner

## Companion files

- [`server.json`](./server.json) — Official MCP Registry manifest (`com.sitemakerr/mcp`)
- [`glama.json`](./glama.json) — Glama ownership manifest
- [`SKILL.md`](./SKILL.md) — Agent skill instructions

## Health check

```bash
curl -s https://sitemakerr.com/mcp
```
