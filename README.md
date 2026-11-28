# Come Barato & Gratis

**Website & MCP:** `https://come.cheap` (`https://come.cheap/mcp`)  
**Authentication:** OAuth 2.1 (`auth.megawebs.com`) or personal `cbg_` Bearer token from `https://come.cheap/account`

Encuentra restaurantes baratos, menús del día y ofertas en España con precios publicados y rutas a pie. Por ejemplo, «¿Dónde comemos cerca de Sol por 25 € entre dos?». La búsqueda rápida responde en el chat. Puedes pedir una guía web o PDF para compartir.

[Conectar con ChatGPT, Claude o Codex](https://come.cheap/#conectar)

## MCP Client Configuration

```json
{
  "mcpServers": {
    "come-barato-gratis": {
      "type": "http",
      "url": "https://come.cheap/mcp"
    }
  }
}
```

## Available Tools (11)
- `comebarato_get_profile` — Load saved dietary exclusions, anchors, budget, language & Madrid local time
- `comebarato_save_profile` — Save dietary preferences or load `no_red_meat` preset
- `comebarato_get_history` — View past published guides and 21-day anti-repeat venue history
- `comebarato_log_feedback` — Mark venues as `visited`, `loved`, `disliked`, or `blacklisted`
- `comebarato_search_places` — Bulk-search Google Maps, web menus, TheFork, Uber Eats, Just Eat & Too Good To Go
- `comebarato_fetch_pages` — Bulk-fetch up to 10 restaurant/menu URLs with text & candidate photos
- `comebarato_find_dish_images` — Bulk-verify or discover real non-stock dish photos
- `comebarato_publish_guide` — Compile Markdown + verified dish photos into warm-paper HTML (`/r/<id>`), printable PDF (`/r/<id>.pdf`) & inline MCP App
- `comebarato_find_deals` — Restaurant and meal search. Set `search_only: true` for a quick comparison, or request a shareable guide and PDF
- `comebarato_generate_pdf` — Re-render PDF for an existing guide
- `comebarato_get_debug_logs` — Inspect tenant-scoped tool telemetry and correlation IDs
