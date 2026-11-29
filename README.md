# CASE UP

Telegram Mini App for a free CS2-inspired digital collection game.

## Stack
- Cloudflare Workers — API and Telegram webhook
- Cloudflare D1 — player profiles, inventory, XP, daily rewards and missions
- Telegram Web Apps — authenticated Mini App client
- `index.html` — frontend

## Local development

1. Install Node.js and Wrangler: `npm install --save-dev wrangler`.
2. Install dependencies if needed: `npm install`.
3. Configure the D1 binding in `wrangler.toml`.
4. Add the Telegram bot token as a Worker secret: `npx wrangler secret put BOT_TOKEN`.
5. Start locally with `npx wrangler dev`.

Deploy with `npx wrangler deploy`.

## Important
- Never commit `BOT_TOKEN`, API keys, or other secrets.
- The Telegram Mini App must be opened from the configured bot so the backend can validate Telegram `initData`.
- Game points and collection items are virtual and have no cash value.
- The Worker serves the frontend from the repository's `main/index.html` raw URL. Keep that file in sync when changing the UI.
