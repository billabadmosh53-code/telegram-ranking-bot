# Neon + Render setup

1. Create one Neon project for this bot (keep the other bot in its own Neon project).
2. In Neon, copy the PostgreSQL connection string. Do not put it in GitHub or share it in chat.
3. In the matching Render service, open Environment and add `DATABASE_URL` with that connection string.
4. Set `OWNER_ID` to `8359672175`. Set `GROQ_API_KEY` and `GROQ_MODEL` (for example `llama-3.1-8b-instant`).
5. Deploy. On startup, the bot creates its tables in Neon. Verify the Render logs show the bot started without a database exception.
6. Repeat with the *other* Neon project's connection string in the other Render service. Never use the same `DATABASE_URL` for both bots.

## Important

- No old SQLite database was included in the source ZIP, and no old coin balances can be migrated from these ZIPs. The Neon database starts empty.
- Free Render instances can sleep/restart; Neon keeps the database records, but it does not keep the bot process awake.
- Groq cannot be literally unlimited. Model fallbacks help when a model is unavailable, but Groq quotas/rate limits still apply.
- Telegram cannot enumerate all group members or resolve arbitrary unseen usernames. Ship and username-targeted moderation use members already observed by the bot; use a reply, numeric ID, or Telegram mention for reliable targeting.
- `/addrank`, `/setrank`, `/removerank` change the overall message-count value in `stats`; weekly/daily leaderboards are based on recorded message events and are not retroactively rewritten.
