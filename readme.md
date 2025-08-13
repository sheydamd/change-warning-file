# Telegram Bad Words Warning Bot

A Telegram bot that detects banned words in group chats, issues warnings to users, and automatically mutes them temporarily after multiple violations.
Built with Python and the python-telegram-bot library.


---
##  Features

1. Banned words detection from a text file (a.txt)

2. Warnings system stored in warnings.json

3. Automatic warning cleanup after a configurable period

4. Temporary mute for users after reaching the warning limit

5. Automatic unmute after the mute duration

6. Multi-group support (tracks warnings separately per group)

7. Fully asynchronous using asyncio

---
## How It Works

1. Loading banned words
Reads a.txt and stores banned words in lowercase for case-insensitive detection.


2. Tracking warnings

Warnings are stored in warnings.json.

Old warnings are automatically removed after the configured time window.
3. Issuing warnings

1st and 2nd offense → User receives a warning message.

3rd offense → User is muted for 5 minutes.



4. Unmuting users
After the mute duration, the bot automatically restores chat permissions.




---
## Installation
`bash`
by using pip install

python-telegram-bot

nest_asyncio


Install dependencies:

pip install python-telegram-bot nest_asyncio


---
### Configuration

1. Set your bot token
Replace the TOKEN value in bot.py with your own from BotFather.


2. Add banned words
Edit a.txt and add one banned word per line.


3. Adjust warning expiration time
In load_warnings(), change timedelta(seconds=10) to the desired time window (e.g., timedelta(hours=24)).


4. Adjust mute duration
In mute_user() and unmute_user_after_delay(), change the duration from 5 minutes to your preference.

---

▶️ Running the Bot
``bash``
python bot.py


