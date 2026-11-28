---
name: come-barato-gratis
description: Find cheap restaurants, menú del día, public meal deals, 2x1, and Too Good To Go leads near a city or neighborhood in Spain. Busca dónde comer barato, compara precios publicados y rutas a pie, y crea una guía web o PDF si te la piden.
---

# Come Barato & Gratis

For “¿Dónde comemos barato cerca de Sol por 25 € entre dos?” or other normal dining questions, call `comebarato_find_deals` once with `search_only: true`. Pass the location, party size, total budget in EUR, requested cuisine or offer, and language when given. The tool uses saved preferences automatically. If the user gives no area and has no saved area, ask for a city or neighborhood.

Return the strongest matches with the published price for the group, the source, and the walking link when available. Keep the original dish names. If the user asks for a menú del día, prioritize published set lunches and label generic restaurant suggestions as alternatives. Describe prices, discounts, dietary ingredients, and Too Good To Go pickup availability according to the evidence.

## When to use other tools

- Use `comebarato_search_places` and `comebarato_fetch_pages` for a comparison that needs several targeted searches or more source detail.
- For a requested shareable guide use `comebarato_find_deals` with `search_only: false` and set `generate_pdf` as requested. For a custom guide, verify venue details and optional dish photos with `comebarato_find_dish_images`, then use `comebarato_publish_guide`. Return the web link and PDF if generated.
- Use `comebarato_get_profile` to show saved preferences, `comebarato_save_profile` to update them when requested, and `comebarato_log_feedback` to record venue feedback.
