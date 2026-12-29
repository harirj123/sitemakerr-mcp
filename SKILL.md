---
name: sitemakerr-mcp
description: Build, preview, upload images to, and publish small-business websites across 180 industry templates using the SiteMakerr MCP server (https://sitemakerr.com/mcp).
---

# SiteMakerr MCP — Agent-First Website Builder

Connect any MCP-compatible agent (Claude Code, Cursor, Codex, Antigravity) to `https://sitemakerr.com/mcp`.

## Public tools (no auth required)

1. `list_categories` — returns all 20 industries.
2. `list_templates` — filter the 180 designs by `category` and `style`.
3. `get_template_schema` — fetch exact pages, section types, theme, and starter JSON for any `templateId`.
4. `preview_site` — pass filled section JSON + optional `tactileArtifact: true` + optional public `https://` image URLs to validate against Zod and receive rendered preview HTML plus a `/signup?template=...` claim link.

## Authenticated per-site tools (`Authorization: Bearer sm_mcp_...`)

Mint a revocable, scoped token in SiteMakerr under `/api/admin/mcp/tokens`:

- `get_site_state` (`draft:read`)
- `update_site_content` (`draft:write`) — Zod-validated draft updates & Tactile Artifact toggle
- `upload_media` (`media:write`) — upload JPG/PNG/WebP images (max 5 MB, SVG blocked) via `dataBase64` or public `https://` `sourceUrl` into the site's R2 library
- `list_enquiries` (`leads:read`)
- `publish_site` (`publish`) — requires explicit `confirm: true`; snapshots previous version automatically
- `rollback_version` (`publish`) — restore any prior published version snapshot
