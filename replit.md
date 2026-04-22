# Axon X Discord Bot

## Overview
A feature-rich multi-purpose Discord bot (also known as CodeX/Olympus) built with discord.py. It includes moderation, antinuke/security, automod, music, fun commands, interactive games, and more.

## Project Structure
- `CodeX.py` — Main entry point. Initializes the bot, loads all cogs/extensions, and runs the Flask keep-alive web server on port 5000.
- `cogs/` — Bot functionality organized as discord.py Cogs:
  - `antinuke/` — Security features (anti-ban, anti-bot, anti-webhook, etc.)
  - `automod/` — Automated moderation (anti-spam, anti-link, anti-caps, etc.)
  - `commands/` — General user commands (help, fun, utility, giveaway, etc.)
  - `events/` — Event handlers (guild join, errors, etc.)
  - `moderation/` — Standard moderation tools (kick, ban, mute, etc.)
  - `axon/` — Additional bot commands
- `core/` — Custom bot class and base classes (`axon.py`, `Context.py`, `Cog.py`)
- `utils/` — Helper utilities (`Tools.py`, `config.py`)
- `db/` — SQLite database files for persistent storage (prefix, antinuke, automod, etc.)
- `games/` — Interactive game logic (Chess, Tic-Tac-Toe, Wordle, Blackjack)
- `data/` — Static assets (images, card assets, fonts)
- `lang/` — Language files (en)
- `config.yml` — Bot configuration (AI model, prefixes, presence, triggers)

## Tech Stack
- **Language**: Python 3.12
- **Discord Library**: discord.py (auto-sharded)
- **Database**: aiosqlite (SQLite)
- **Web Server**: Flask (keep-alive server on port 5000)
- **Music**: Wavelink
- **Package Manager**: pip

## Running the Bot
```bash
python CodeX.py
```

## Environment Variables / Secrets
- `TOKEN` — Discord bot token (required). Set in Replit Secrets.

## Workflow
- **Start application**: `python CodeX.py` — runs the bot and the Flask keep-alive web server on port 5000.
