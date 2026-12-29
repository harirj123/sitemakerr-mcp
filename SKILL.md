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
- `update_site_content` (`draft:write`) — Zod-validated single draft section update & Tactile Artifact toggle (never auto-publishes)
- `update_site_branding` (`draft:write`) — apply matched hex palette (`primary`, `secondary`, `background`, `text`, optional `surface`/`surfaceMuted`/`muted`/`border`), `fontHeading`/`fontBody`, `radius`, closest `templateId`, site-owned `logoObjectKey`, and `tactileArtifact`
- `bulk_update_sections` (`draft:write`) — atomically validate & update up to 20 draft sections on one page (zero writes if any section fails Zod)
- `upload_media` (`media:write`) — upload JPG/PNG/WebP images (max 5 MB, SVG blocked, 20/hr) via `dataBase64` or public `https://` `sourceUrl` into the site's R2 library
- `list_enquiries` (`leads:read`) — up to 20 recent enquiries (masked by default unless `includePii: true`)
- `publish_site` (`publish`) — agents can NEVER publish live directly; queues a pending publish request for owner approval (requires `confirm: true`)
- `rollback_version` (`publish`) — queues a rollback request for owner approval

## Signature Workflow: URL / Screenshot → Closest SiteMakerr Template

When a client shares an existing website URL, Figma export, or screenshot and asks you to match its look on SiteMakerr:

1. **Inspect visually yourself** (with your own vision/browsing): identify the business category, visual style, exact hex colors, heading/body fonts, border radius, section order, and key copy.
2. **Pick the closest structured design:** call `list_templates` filtered by `category` and `style`.
3. **Fetch exact section shapes:** call `get_template_schema` with the chosen `templateId`.
4. **Apply assets, branding, and content safely:**
   - Upload logo and generated/approved images with `upload_media` (JPG/PNG/WebP only, max 5 MB).
   - Call `update_site_branding` with the matched `templateId`, exact hex `theme`, `fontHeading`/`fontBody`, `radius`, `logoObjectKey`, and optional `tactileArtifact: true`.
   - Call `bulk_update_sections` to fill all sections on the page atomically.
5. **Preview & hand off to the human owner:** call `preview_site` to verify rendered HTML, then call `publish_site` with `confirm: true` to queue the change for owner approval inside **Settings → AI Agents (MCP)**.
