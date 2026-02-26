# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a Python Telegram bot ("NGL Crypto Analysis Bot") that provides real-time cryptocurrency market data analysis and AI-driven investment advice. There is also a prototype React/TypeScript frontend in `app/` that is not connected to any backend and has no build tooling.

### Services

| Service | How to run | Notes |
|---|---|---|
| **Python Telegram Bot** | `python bot.py` (from repo root) | Main entry: root `bot.py`. Requires valid `TELEGRAM_BOT_TOKEN` and `OPENAI_API_KEY` (currently hardcoded in `config.py` and `commands.py`). Runs `infinity_polling` — long-lived process. |
| **DexScreener API** | No separate service; called from bot | Free, no auth required. Used for token data. |

### Key caveats

- **No `requirements.txt`** exists in the repo. Python deps must be installed manually: `pip install pyTelegramBotAPI openai aiohttp requests python-dotenv`.
- **No linter, formatter, or test framework** is configured. There are no lint/test commands in `package.json` or elsewhere.
- **No `.env` file**; API keys are hardcoded in `config.py` and `commands.py`. The README references `.env.example` but it doesn't exist.
- **Two `bot.py` files**: root `bot.py` is the full-featured entry point; `src/bot.py` is a simpler version that imports from `config.py` for its token.
- The `your_bot_file.py` at root requires `TELEGRAM_BOT_TOKEN` env var (unlike other files which hardcode it).
- `test_ai.py` references `CLAUDE_API_KEY` from `config.py`, but that key is not defined there — it will error.
- The `app/` TypeScript frontend has no build config (no Vite, Next.js, etc.) — it's prototype code only.
- The `package.json` at root only has TypeScript type definitions and `openai-edge`; `npm install` installs these for the prototype frontend.
- The DexScreener search/hot-tokens endpoint may return 404 — this is an upstream API issue, not a setup problem.

### Running the bot

```bash
cd /workspace
python bot.py
```

The bot connects to Telegram API and starts polling. It will log initialization messages and then block on `infinity_polling`.
