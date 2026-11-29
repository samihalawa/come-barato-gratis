# Come Barato & Gratis

**Website & MCP:** `https://come.cheap` (`https://come.cheap/mcp`)  
**Authentication:** OAuth 2.1 (`auth.megawebs.com`) or personal `cbg_` Bearer token from `https://come.cheap/account`

Encuentra restaurantes baratos con precios publicados y prepara menús diarios o semanales con una lista de la compra consolidada. Los planes usan el perfil y los menús anteriores de la cuenta que haya iniciado sesión, priorizan variedad y productos económicos, y enlazan los precios actuales que se hayan podido verificar en tiendas cercanas. Los informes son breves, llevan fotos reales cuando están disponibles y se pueden guardar como PDF A4.

Los precios de compra son opcionales: si se piden, el agente verifica los productos y precios actuales. Si una ficha de tienda falla, puede investigar un sustituto permitido y verificable; si no puede completar los datos solicitados, no publica un informe incompleto. Los menús sin precios pedidos pueden incluir alimentos básicos permitidos sin mostrar importes. Para restaurantes, la carta o web oficial del local es la fuente principal; un informe estricto solo incluye platos y precios que estén substanciados por esa fuente.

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

## Available Tools (14)
- `comebarato_setup` — Set up or inspect the signed-in user’s preferences
- `comebarato_get_profile` — Load saved dietary exclusions, anchors, budget, language & Madrid local time
- `comebarato_get_meal_plan_context` — Load meal history and nearby grocery context before planning
- `comebarato_publish_meal_plan` — Verify available item-price sources and publish a private meal plan and shopping-list PDF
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


## Installing and using it from another account

- For ChatGPT or Claude, connect the hosted remote MCP endpoint `https://come.cheap/mcp` using the account’s sign-in flow. Each person signs in to their own account, which keeps their preferences, plan history, and private reports separate.
- The plugin ZIP is a developer package for submitting or updating a listing in the OpenAI Plugins dashboard. It is not a direct consumer installation file for a personal ChatGPT account. After a listing is approved and published, users can find and add it through the directory. To use it before then, add the remote MCP connector in the client when that client supports custom MCP connections.
- The Codex/Claude Code marketplace package can be installed from its marketplace source. Its ZIP copy includes package instructions, while reports and meal data continue to use the hosted service.
- Grocery prices are optional unless requested. When requested, verify each product and package from a current retailer source; use verified permitted substitutes for failed sources or do not publish an incomplete priced report. Never add missing-price placeholders or infer product, package or total facts.
- Restaurant reports use the venue's current menu/site as primary evidence for prices and dishes. Do not publish strict guides with unsubstantiated menu facts.
- Reports and PDFs are described as saved or ready only when the tool response and account read-back support that status.
