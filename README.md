# RONAN OVERLOAD MD BOT

Python Telegram bot branded for Ronan Overload. WhatsApp channel: https://whatsapp.com/channel/0029VauGb3Y8PgsFSRCWpN1G

## Included commands

- `/start`, `/help`, `/ping`, `/uptime`, `/info`, `/owner`, `/calc`
- Group admin commands: `/delete` (reply), `/ban` (reply), `/unban <telegram_user_id>`, `/mute` (reply), `/unmute` (reply), `/promote` (reply), `/demote` (reply)

The original ZIP is a WhatsApp/Node.js project, not a Telegram project. This is a clean Telegram rewrite of the general bot utilities and group moderation. WhatsApp session data, dependencies, and view-once-media extraction are intentionally not included.

## Run locally

1. Install Python 3.10+.
2. Create a virtual environment and install dependencies:
   `python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`
3. Copy `.env.example` to `.env`, add the newly rotated BotFather token and (optionally) your Telegram numeric user ID.
4. Load the env file before starting:
   `set -a; source .env; set +a; python bot.py`

Never commit `.env` or paste bot tokens into chat. The phone number is shown as contact information; Telegram permissions use Telegram numeric user IDs, not phone numbers. Add the bot to a group and grant the required admin permissions before using moderation commands.

In BotFather, set the display name to **RONAN OVERLOAD MD BOT** and set a suitable available username ending in `bot`.
