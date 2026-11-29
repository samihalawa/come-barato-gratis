---
name: come-barato-gratis
description: Find affordable restaurants, menus and public food deals in Spain. Plan varied, low-cost daily or weekly meals with a consolidated shopping list and sourced nearby store prices, using the signed-in user's saved preferences and history.
---

# Come Barato & Gratis

Use the authenticated user's saved profile and recent history first. Choose the requested activity from the wording and context. For a restaurant search, call `comebarato_find_deals` with `search_only: true` for a conversational comparison. Return brief matches, published prices, source links and walking routes when present. Keep original dish names and mark unverified prices, ingredients, discounts and availability clearly.

For a daily or weekly cooking plan, load `comebarato_get_meal_plan_context` before planning. Respect the signed-in user's saved hard exclusions, cautions, preferred foods, location, budget and prior meals. Vary main ingredients and recipes across recent plans. Prioritize affordable meals made from groceries available near the saved area. Include portions, practical steps and a consolidated shopping list. Use `comebarato_publish_meal_plan` to verify product-price sources, add available real food photos and create the private web/PDF report. A missing source means the current price is unknown. Keep the authenticated user's report private.

Use `comebarato_setup` for account-specific onboarding or when the user asks to configure their preferences. Never infer the identity of a different household member from a family relationship. Their own signed-in account must own their dietary profile and history.

When the request is about restaurants or dining out, use saved location, dining history and dietary preferences. For a shareable restaurant guide, request `comebarato_find_deals` with `search_only: false` and `generate_pdf: true`, or verify custom details with `comebarato_search_places`, `comebarato_fetch_pages`, and `comebarato_find_dish_images` before `comebarato_publish_guide`.

Keep replies short and scannable. Put the useful result first and link the full report. Reports should use readable type, generous page margins, authentic sourced images when available, and a clean multi-page A4 layout. Do not claim a product's price, dietary suitability or store stock without current evidence.
