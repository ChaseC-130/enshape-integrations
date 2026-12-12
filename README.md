# Enshape MCP · Find and log restaurant meals

[Connect an assistant](https://enshapeapp.com/integrations) · [Claude connector](https://claude.ai/directory/enshape) · [Browse restaurant guides](https://enshapeapp.com/restaurants) · [Open Enshape](https://enshapeapp.com/)

Enshape is a private calorie and macro tracker for iOS, Android and the web. Connect a compatible assistant to search restaurant menus, compare orders with your remaining targets and log your choice. A free account includes 45 assistant tool attempts per UTC day. Your assistant provider may have separate plan requirements.

**Remote Streamable HTTP endpoint** — `https://enshapeapp.com/mcp`

With a compatible assistant, you can log up to eight confirmed foods for one meal and see your remaining daily targets in the same attempt.

## Try a lunch search

Paste this into a connected assistant such as Claude or ChatGPT.

> Find a Chick-fil-A lunch under 600 calories with at least 28 g of protein. Compare a grilled chicken sandwich with 8 nuggets and small waffle fries. Show each item and the totals. Leave out drinks and sauces. Wait for me to choose before logging anything.

The [Chick-fil-A guide](https://enshapeapp.com/restaurants/chick-fil-a/under-600-calories) shows why the comparison helps. The sandwich has **390 kcal and 28 g protein**. The nuggets and fries together have **570 kcal and 31 g protein**. The extra 180 kcal buys 3 g more protein. Portions and menus vary.

If you ate the sandwich, follow up with this.

> Log one grilled chicken sandwich for lunch today using the matching menu entry. If the serving or nutrition differs, ask me first. Show me what you saved.

For another lunch, compare [CAVA’s Greek Goddess Steak Salad](https://enshapeapp.com/restaurants/cava/under-600-calories) (470 kcal, 34 g protein) with a [Chipotle barbacoa bowl](https://enshapeapp.com/restaurants/chipotle-mexican-grill/under-600-calories) with brown rice, black beans, tomato salsa and romaine (540 kcal, 36 g protein). The bowl is an Enshape combination of ingredients. Check the current restaurant menu for changes.

## Connect your account

In [Muse](https://enshapeapp.com/integrations#muse), open Connectors. If Enshape is listed, select **Connect**, sign in to Enshape, review the account and permissions, then approve and return to Muse.

Follow the [setup guide](https://enshapeapp.com/integrations) for ChatGPT, Claude and other clients. Approve only the permissions you want to share. Each person signs in to their own Enshape account through OAuth. Never paste a session token into chat. [Review or revoke access](https://enshapeapp.com/assistant-connections) at any time.

For Codex CLI, run the following commands.

```sh
codex mcp add enshape --url https://enshapeapp.com/mcp
codex mcp login enshape
```

For Claude Code, run the following command and use `/mcp` in Claude Code to authenticate.

```sh
claude mcp add --transport http --scope user enshape https://enshapeapp.com/mcp
```

## Log several foods together

For a meal with known portions and nutrition, send the first food in `log_meal` and up to seven more in `additionalItems`. Set `includeDailySummary` to `true` to get the updated daily totals without a second call. The same option is available on `get_meals`, `log_food_reference` and `delete_meal`.

## Tools and permissions

The hosted service supports initialization and tool discovery before sign-in. Tool calls require authorization. Available tools depend on the permissions you grant. Refresh your client's tool list after changing permissions.

- Search meals with `find_foods`, `get_usual_meals`, `recent_foods` and `get_nearby_meal_suggestions`. Request a missing restaurant with `request_restaurant`.
- Review your diary with `get_meals`, `get_daily_summary`, `get_nutrition_targets` and `get_nutrition_trends`. Missing entries can make totals incomplete.
- Confirm changes before using `log_food_reference`, `log_meal`, `delete_meal` or `update_nutrition_targets`. Prefer a catalog reference when available. Approve any estimates explicitly.
- Check remaining usage with `get_account_status`. Setup, tool discovery and status checks do not use the free tool allowance. Searches, reads, saves, extra pages and retries count separately across all assistants. Premium offers higher usage. [Current limits and account details](https://enshapeapp.com/integrations).

This repository contains public connection metadata for Enshape’s proprietary hosted service. [Official registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.enshapeapp%2Fenshape/versions/latest) · [Support](https://enshapeapp.com/feedback) · [Privacy](https://enshapeapp.com/privacy-policy) · [Terms](https://enshapeapp.com/terms-and-conditions)

The service requires scoped OAuth with S256 PKCE and exact registered callbacks. Tokens are resource-bound; access expires after one hour and rotating refresh credentials have a 30-day absolute expiry. Only credential hashes persist. Refresh replay, connection revocation and account-session revocation invalidate access.
