---
name: sitemakerr-mcp
description: Build, preview, upload images to, and publish small-business websites across 180 industry templates using the SiteMakerr MCP server (https://sitemakerr.com/mcp).
---

# SiteMakerr MCP — Agent-First Website Builder

Connect any MCP-compatible agent (Claude Code, Cursor, Codex, Antigravity) to `https://sitemakerr.com/mcp`.

## Public discovery tools (no auth required)

1. `list_categories` — returns all 20 industries.
2. `list_templates` — filter the 180 designs by `category` and `style`.

## Authenticated per-site tools (`Authorization: Bearer sm_mcp_...`)

Mint a revocable, scoped token in SiteMakerr under `/api/admin/mcp/tokens` (defaults to `copywriter` preset `["draft:read", "draft:write"]`, 30-day expiry; presets: `reviewer`, `copywriter`, `media`, `builder`, `crm`):

- `get_template_schema` (`draft:read`) — fetch exact pages, section types, theme, and starter JSON for any `templateId` (60/hr)
- `preview_site` (`draft:read`) — pass filled section JSON + optional `tactileArtifact: true` + optional public `https://` image URLs to validate against Zod and receive rendered preview HTML (30/hr, 20/min per IP)
- `get_site_state` (`draft:read`)
- `update_site_content` (`draft:write`) — Zod-validated draft updates & Tactile Artifact toggle (never auto-publishes)
- `upload_media` (`media:write`) — upload JPG/PNG/WebP images (max 5 MB, SVG blocked, 20/hr) via `dataBase64` or public `https://` `sourceUrl` into the site's R2 library
- `list_enquiries` (`leads:read`) — up to 20 recent enquiries (masked by default unless `includePii: true`)
- `publish_site` (`publish`) — agents can NEVER publish live directly; queues a pending publish request for owner approval (requires `confirm: true`)
- `rollback_version` (`publish`) — queues a rollback request for owner approval
