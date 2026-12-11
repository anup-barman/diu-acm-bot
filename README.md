# DIU ACM Contest Reminder Bot

A Telegram bot that watches Codeforces and AtCoder for upcoming contests and posts a reminder to your channel or group 24 hours before each contest starts. Sent contests are saved in `notified_contests.json` so the same contest is only posted once.

## Example Message

```text
#contest_reminder #codeforces

Codeforces Round 1132 (Div. 2)
📅 Date: Friday, 6 November, 2026
⏰ Start Time: 8:35 PM
⏳ Duration: 02 hours 15 minutes
🔗 Contest Link: https://codeforces.com/contests/2284

⚠️ Important Notice:

Any kind of cheating or plagiarism will result in a permanent ban from DIU ACM.

Best of luck to all participants.
Happy coding 🖤
```

## Setup

Requires Python 3.10+.

```bash
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and fill in your bot token and target chat:

1. **Bot token:** Message [@BotFather](https://t.me/BotFather) on Telegram, run `/newbot`, and paste the token into `TELEGRAM_BOT_TOKEN`.
2. **Chat or channel ID (`TELEGRAM_CHAT_ID`):**
   - **Public channel:** Use `@your_channel_name` and add the bot as an admin with permission to post messages.
   - **Private channel, group, or DM:** Add the bot (and send any message, or click Start for a DM), then run `python main.py --get-chat-id` to print the ID.
   - You can list multiple targets separated by commas.

See [`.env.example`](.env.example) for optional settings like `TIMEZONE`, `CHECK_INTERVAL_MINUTES`, and `REMINDER_HOURS_BEFORE`.

## Usage

Run the bot continuously (handles Telegram commands + periodic checks):

```bash
python main.py
```

Useful CLI flags:

- `python main.py --upcoming` — print all upcoming Codeforces and AtCoder contests
- `python main.py --dry-run` — preview any reminders due within 24 hours without sending them
- `python main.py --test` — send a sample reminder for the next contest
- `python main.py --check` — run one check and exit (used by cron / GitHub Actions)
- `python main.py --get-chat-id` — show chat IDs from recent bot updates

Telegram commands (when running `python main.py`):

- `/upcoming` — list upcoming contests
- `/check` — check for contests starting within 24 hours now
- `/test` — preview the notice template in the current chat
- `/status` — show current settings and tracked contest count
- `/help` — show available commands

## Hosting

**GitHub Actions (free, no server needed)**
Good if you only need scheduled channel reminders without interactive bot commands.
1. Add `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` under **Settings → Secrets and variables → Actions**.
2. Under **Settings → Actions → General → Workflow permissions**, enable **Read and write permissions** so the workflow can save `notified_contests.json`.
3. [`.github/workflows/reminder.yml`](.github/workflows/reminder.yml) runs every 30 minutes automatically.

**Docker**
```bash
cp .env.example .env   # fill in your values
docker compose up -d
```

**VPS / Railway**
`Procfile` and `Dockerfile` are included if you want to run `python main.py` 24/7 with interactive commands.

## Project Layout

```text
.
├── main.py                  # CLI entry point and bot runner
├── src/
│   ├── bot.py               # Telegram command handlers
│   ├── config.py            # Environment config loader
│   ├── formatter.py         # Notice message formatting
│   ├── models.py            # Contest data model
│   ├── scheduler.py         # Periodic check and sending logic
│   ├── storage.py           # Persistent notified-contest store
│   └── platforms/           # Codeforces API & AtCoder scraper
├── tests/
│   └── test_bot.py
├── notified_contests.json   # Tracks sent reminders
└── .github/workflows/       # Scheduled check and CI test workflows
```

## Tests

```bash
python -m unittest discover tests -v
```
