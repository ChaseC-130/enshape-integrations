# Enshape MCP · Track restaurant meals and home cooking

[Connect an assistant](https://enshapeapp.com/integrations) · [Muse setup](https://enshapeapp.com/integrations#muse) · [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6abca99f1e60819180b8c18d9e991193) · [Claude connector](https://claude.ai/directory/enshape) · [Browse restaurant guides](https://enshapeapp.com/restaurants) · [Open Enshape](https://enshapeapp.com/)

Enshape is a private calorie and macro tracker for iOS, Android and the web. **Enshape MCP 2.2.0** offers **25 tools** for searching menus, managing recipes and saved foods, and editing your diary. The restaurant catalog covers **51,000+ verified meals** and **200,000+ US restaurant locations**. Menus and availability vary by location.

Free accounts include **60 assistant tool attempts per UTC day** across all connected assistants. One question can use several attempts. Your assistant provider may have separate plan requirements.

**Remote Streamable HTTP endpoint** — `https://enshapeapp.com/mcp`

With a compatible assistant, you can log up to eight confirmed foods for one meal and see your remaining daily targets in the same attempt.

## Start with a food label

> Help me log breakfast from a nutrition label. Ask for the values you need, show the totals and wait for me to confirm.

Give the serving size, servings eaten, calories, protein, carbs, fat and fiber per serving. Check the portion and date before confirming. Open your diary to see the result. If the optional summary fails, the receipt still confirms your save.

| Assistant | Where to start | What to check |
| --- | --- | --- |
| [Muse](https://enshapeapp.com/integrations#muse) | Settings → Connectors | Look for Enshape and review requested access. |
| [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6abca99f1e60819180b8c18d9e991193) | Open the plugin and connect | Start a new chat with Enshape selected. |
| [Claude](https://claude.ai/directory/enshape) | Connect through the directory | Enable the connector and check the tools available to your account. |
| [Google Connected Apps](https://enshapeapp.com/integrations#gemini) | Where eligible | The Google interface covers daily summaries, trends and confirmed single-food logging only. |

Tools depend on provider availability and permissions. Access expires after 30 days. Reconnect in your assistant when needed. When you reach a daily cap, stop until the stated reset time. A blocked call makes no change.

## Find a local menu

Ask for “Five Guys Belfast” or “Pret UK” when portions differ. In Tokyo or Osaka, try “スタバ 抹茶” or “Starbucks Japan matcha”. Menu items show Japanese and English names together. Check the size and milk before logging. Nearby results may include individual items alongside reviewed combinations.

For a custom lunch, ask a compatible assistant to total verified items from one regional menu. The menu preview supports up to eight distinct items with quantities. Missing nutrients stay unknown. Previewing never saves a meal.

## Find a nearby meal

> Find a lunch near me with at least 30 g of protein and under 650 calories.

If your assistant shares an approximate location, Enshape uses it only for that search. Distances are estimates. If the assistant does not share usable coordinates, ask for a restaurant menu by name. A missing location does not use a diary attempt.

**For MCP clients** — With permission, send an approximate latitude and longitude in `params._meta["enshapeapp.com/userLocation"]` on the requested nearby call only. Omit both coordinates from the tool arguments. Clients already using `openai/userLocation` should send that key alone. See the [location sharing guide](https://enshapeapp.com/integrations#location-context). If you receive `MCP_LOCATION_REQUIRED`, offer a restaurant search by name with `get_restaurant_menu` or `find_foods`.

## Try a lunch search

Paste this into a connected assistant such as Claude or ChatGPT.

> Find a Chick-fil-A lunch under 600 calories with at least 28 g of protein. Compare a grilled chicken sandwich with 8 nuggets and small waffle fries. Show each item and the totals. Leave out drinks and sauces. Wait for me to choose before logging anything.

The [Chick-fil-A guide](https://enshapeapp.com/restaurants/chick-fil-a/under-600-calories) shows why the comparison helps. The sandwich has **390 kcal and 28 g protein**. The nuggets and fries together have **570 kcal and 31 g protein**. The extra 180 kcal buys 3 g more protein. Portions and menus vary.

If you ate the sandwich, follow up with this.

> Log one grilled chicken sandwich for lunch today using the matching menu entry. If the serving or nutrition differs, ask me first. Show me what you saved.

For another lunch, compare [CAVA’s Greek Goddess Steak Salad](https://enshapeapp.com/restaurants/cava/under-600-calories) (470 kcal, 34 g protein) with a [Chipotle barbacoa bowl](https://enshapeapp.com/restaurants/chipotle-mexican-grill/under-600-calories) with brown rice, black beans, tomato salsa and romaine (540 kcal, 36 g protein). The bowl is an Enshape combination of ingredients. Check the current restaurant menu for changes.

## Try a recipe you cook often

> Find my saved chili recipe. I made six servings this time instead of four. Show me how the nutrition per serving would change. Wait for my approval before updating the recipe or logging a serving for dinner.

If you logged a meal on the wrong day, you can move it without retyping the ingredients. If you ate the same lunch twice, ask for a copy instead.

## Connect your account

In [Muse](https://enshapeapp.com/integrations#muse), open Connectors. If Enshape is listed, select **Connect**, sign in to Enshape, review the account and permissions, then approve and return to Muse.

Follow the [setup guide](https://enshapeapp.com/integrations) for ChatGPT, Claude and other clients. Approve only the permissions you want to share. Each person signs in to their own Enshape account through OAuth. Never paste a session token into chat. [Review or revoke access](https://enshapeapp.com/assistant-connections) at any time.

[Download the Enshape Codex connector](https://github.com/ChaseC-130/enshape-integrations/releases/download/v2.2.0/enshape-2.2.0.zip). It requests all five permissions for a full connection. Existing connections keep their original permissions until you reconnect.

If the same assistant asks to connect again within two minutes, Enshape flags the recent connection. Check your account status in a new chat. If a meal save was interrupted, check your diary before repeating it.

For Codex CLI, run the following commands to request all five permissions. Leave out permissions you do not want to grant.

```sh
codex mcp add enshape --url https://enshapeapp.com/mcp
codex mcp login enshape --scopes meals:read,meals:write,meals:delete,feedback:write,targets:write
```

For Claude Code, run the following command and use `/mcp` in Claude Code to authenticate.

```sh
claude mcp add --transport http --scope user enshape https://enshapeapp.com/mcp
```

## Log several foods together

For a meal with known portions and nutrition, send the first food in `log_meal` and up to seven more in `additionalItems`. Set `includeDailySummary` to `true` to get the updated daily totals without a second call. The same option is available on `get_meals`, `log_food_reference`, `update_meal` and `delete_meal`.

## Tools and permissions

The hosted service supports initialization and tool discovery before sign-in. Tool calls require authorization. Available tools depend on the permissions you grant. Refresh your client's tool list after changing permissions.

| Task | Tools |
| --- | --- |
| Search menus, nearby orders and barcodes | `find_foods`, `get_restaurant_menu`, `get_nearby_meal_suggestions`, `lookup_barcode`, `request_restaurant` |
| Review diary entries and frequent meals | `get_meals`, `recent_foods`, `get_usual_meals` |
| Create, edit or delete recipes | `get_recipes`, `save_recipe`, `delete_recipe` |
| Manage the My Foods library | `get_saved_foods`, `save_food`, `delete_food` |
| Log, edit, copy, move or delete entries | `log_meal`, `log_food_reference`, `update_meal`, `copy_meals`, `delete_meal` |
| Check daily totals, trends and habits | `get_daily_summary`, `get_nutrition_trends`, `get_habit_stats` |
| Review and change targets, rolling carryover and sugar display | `get_nutrition_targets`, `update_nutrition_targets` |
| Check usage and remaining limits | `get_account_status` |

Use `log_food_reference` to log a serving directly from a saved recipe, food or menu result. Confirm changes and approve any estimates explicitly. Target changes require separate write permission. A missing diary entry can make a daily total incomplete.

Setup, tool discovery and account status checks do not use the free allowance. Searches, reads, saves, extra pages and retries count separately. [Check current limits](https://enshapeapp.com/assistant-limits). The connector cannot start a payment.

This repository contains public connection metadata for Enshape’s proprietary hosted service. [Official registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.enshapeapp%2Fenshape/versions/latest) · [Support](https://enshapeapp.com/feedback) · [Privacy](https://enshapeapp.com/privacy-policy) · [Terms](https://enshapeapp.com/terms-and-conditions)

The service requires scoped OAuth with S256 PKCE and exact registered callbacks. Tokens are resource-bound; access expires after one hour and rotating refresh credentials have a 30-day absolute expiry. Only credential hashes persist. Refresh replay, connection revocation and account-session revocation invalidate access.
