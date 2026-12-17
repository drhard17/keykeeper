# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Non-Obvious Project Patterns

- **Actions array gap**: The `actions` array in [`bot.js`](bot.js:96) has 9 slots but only indices 0-7 are assigned; index 8 is an empty function, causing a 1/9 chance of no response when a button is pressed.
- **Hardcoded API key**: The cat/dog API key is hardcoded in [`bot.js`](bot.js:126) (line 126). Consider moving to environment variables.
- **OpenAI model mismatch**: The OpenAI model is specified as `"gpt-5"` ([`bot.js`](bot.js:87)) which may be incorrect; likely intended `"gpt-3.5-turbo"` or `"gpt-4"`.
- **Encoding and regex fragility**: The anekdot parser uses `iconv-lite` to decode Windows-1251 and a regex to extract text ([`bot.js`](bot.js:106–113)). This may break if the site structure changes.
- **File concurrency**: `sendAnimalPic` writes to `animal.jpg` in the project root ([`bot.js`](bot.js:62–70)). Concurrent requests could overwrite the file.
- **Russian UI**: The bot interface is in Russian (buttons, messages). Keep Russian strings when modifying.
- **Random action selection**: The `betAction` function uses `Math.random() * 9` ([`bot.js`](bot.js:28)). The distribution is uniform across 9 possibilities, including the empty slot.

## Commands

- `npm start` – runs the bot via `node bot.js`
- `npm test` – placeholder that errors; no tests exist
- Docker: `docker build -t keykeeper .` (copies `.env` and uses `npm ci`)

## Environment Variables

Required (see [`.env.example`](.env.example)):
- `BOT_TOKEN` – Telegram bot token
- `OPENAI_API_KEY` – OpenAI API key

## Code Style

No linting or formatting config; style is ad‑hoc. Uses CommonJS (`require`), `const` variables, async/await, and try‑catch error handling. Semicolons are inconsistent.