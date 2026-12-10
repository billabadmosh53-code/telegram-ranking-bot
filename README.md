# Advanced Telegram Group Bot

Feature-rich Telegram group bot built with `pyTelegramBotAPI`, SQLite and Pillow.

## Included features

- Group message leaderboard and personal stats
- Persistent warnings (3 warnings trigger a ban)
- Admin promotion presets and demotion
- Ban, unban, kick, mute, unmute, pin, unpin and purge
- AFK status with automatic return handling and mention/reply notices
- Welcome messages with configurable text
- Keyword filters
- Basic flood protection toggle
- `/ship` matchmaking with a 24-hour lock
- `/mmf` meme sticker generator and `/kang` sticker saver
- HTTP health endpoint for hosting platforms

## 1. Create a Telegram bot

1. Open [@BotFather](https://t.me/BotFather) and create a bot with `/newbot`.
2. Copy its token.
3. If you previously pasted a real token into a public repository/chat, revoke it in BotFather and use a fresh token.
4. Add the bot to your group and promote it to administrator. Enable the rights it needs: delete messages, restrict members, invite users, pin messages, manage video chats (only if needed), and promote users (only if you want to use `/promote`).

For reliable group activity tracking, disable privacy mode with `/setprivacy` in BotFather, or make the bot an admin. Telegram privacy settings determine which group messages bots receive.

## 2. Run locally

Requires Python 3.11+.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
export BOT_TOKEN="YOUR_NEW_TOKEN"
python bot.py
```

On Windows PowerShell:

```powershell
$env:BOT_TOKEN="YOUR_NEW_TOKEN"
python bot.py
```

The SQLite database is created at `bot_data.sqlite3` by default.

## 3. Deploy to Render

1. Push these project files to a new GitHub repository.
2. In Render, choose **New + → Blueprint** and connect that repository.
3. Render reads `render.yaml`. Enter your fresh token for the `BOT_TOKEN` environment variable when prompted.
4. Deploy. The health endpoint responds at `/`.
5. The included persistent disk stores the SQLite database at `/var/data/bot_data.sqlite3`.

The Blueprint uses Render's Starter web-service plan because persistent disks are a paid feature. If you use a different hosting plan, ensure your database path is on persistent storage or data can be lost on restart/redeploy.

## Commands

### General
- `/start`, `/help`
- `/ranking`, `/top`
- `/mystats`, `/stats`
- `/afk [reason]`, `/back`
- `/ship`

### Admin moderation
- `/promote` — reply to a member or provide their numeric ID; choose a preset
- `/demote` — reply or provide ID
- `/ban`, `/kick`, `/mute`, `/unmute`, `/warn`, `/unwarn` — reply or provide ID
- `/unban USER_ID`
- `/pin` — reply to a message
- `/unpin`
- `/purge` — reply to the first message to delete (up to 100 messages)

### Group configuration
- `/welcome on|off`
- `/setwelcome Welcome {name} to {chat}!`
- `/filter keyword response text`
- `/stopfilter keyword`
- `/filters`
- `/antispam on|off`

### Media
- `/mmf TEXT` — reply to a photo or static sticker
- `/kang` — reply to a sticker

## Important notes

- Admin commands require the command sender to be a group administrator.
- The bot itself must have the relevant Telegram admin permissions. It cannot grant rights its own owner does not have.
- `/promote` requires the bot to have `can_promote_members`.
- `/purge` is intentionally capped at 100 messages.
- Flood protection is intentionally simple and should be tuned for your group's traffic. It applies a mute until an admin manually unmutes the member.
- SQLite is suitable for a small/medium bot. For very high traffic, move to PostgreSQL.
- Never commit your bot token or database file to GitHub.


## Neon PostgreSQL (Render)

This build uses Neon PostgreSQL whenever `DATABASE_URL` is present; otherwise it falls back to local SQLite for development. Create a separate Neon project for each bot and set that project's pooled or direct connection string as the Render service's `DATABASE_URL` (keep it private). Also set `OWNER_ID=8359672175`, `GROQ_API_KEY`, and `GROQ_MODEL` in that service. PostgreSQL tables are created automatically on startup. The old SQLite database is not imported automatically; this release starts with an empty Neon database unless you separately migrate a verified SQLite backup.

Owner commands: `/addrank @username 500`, `/setrank @username 500`, `/removerank @username 100`, `/addcoins @username 500`, `/setcoins @username 1000`. The username must already be known to the bot (Telegram Bot API cannot resolve an arbitrary unseen username to a numeric user ID). Rank adjustment changes the overall count; weekly/daily leaderboards remain based on actual message events.

Groq quiz generation tries the configured model and fallback models. It is not literally unlimited: Groq rate limits, quotas, model availability and network outages can temporarily prevent new questions. Asked questions are stored per chat/category in the database.

Telegram Bot API cannot enumerate all group members or resolve arbitrary unseen usernames. Ship selection therefore uses members the bot has previously observed. Ban/mute/promote/demote can target replies, numeric IDs, Telegram text mentions, or usernames already known to the bot.
