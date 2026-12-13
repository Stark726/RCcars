# Mattel Watch

A small bot that watches the [Mattel Creations Canada](https://creations.mattel.com/en-ca) store and posts to a Telegram channel when something new is listed, a launch is coming up, or a sold-out product comes back in stock.

It only reads the public store and sends messages. It never logs in, adds to a cart or buys anything.

## What it alerts on

| Alert | When it is sent |
|---|---|
| 🚗 / 🆕 New product | A product appears in the store that was not there before. |
| Launch watch | A product page shows a future launch date and time. |
| ⏰ Launching in 10 min | Ten minutes before a watched launch. |
| 🟢 Available now | A watched or newly listed product becomes buyable. Sent as a reply to its first alert. |
| 🔄 Back in stock | A known product goes from sold out to available. |
| ✅ Daily check | Once a day: products listed, new in the last 24 hours, upcoming launches. |
| ⚠️ Can't read the store | Three catalogue checks in a row failed. A second message follows when it recovers. |

Product alerts carry an **Open product** button and **Add 2 to cart** buttons (Shopify cart links that open the reader's own cart).

Notes on behaviour:

- **First scan is silent.** Everything already listed is saved as the baseline and not announced.
- **Restocks** are detected from the catalogue data alone, within one scan (about 3 minutes). A product that flaps in and out of stock is announced once per 6 hours. More than five restocks in one scan are sent as a single list.
- **Page checks can be blocked.** Mattel often answers the browser check with HTTP 429 or a verification page. The bot does not try to get around this. A blocked check only changes the wording of an alert to "open it to confirm"; it does not stop the alert.

## How it runs

The bot runs on GitHub Actions (`.github/workflows/watch.yml`):

1. Each run monitors for about 10 minutes in two 5-minute rounds, then starts the next run itself. A 10-minute timer restarts the chain if it ever breaks.
2. A run is extended (up to 8 rounds) while a watched launch is within 15 minutes, so no launch falls between runs.
3. After every round the state file `state/state.sqlite3` is committed back to the repository. That is why the history is full of `Update watch state [skip ci]` commits.

Inside a round:

- Every 3 minutes it reads the whole catalogue (`products.json`) and compares it with the saved state.
- Every 5 minutes it opens one older product page in a headless browser to look for a launch timer.
- Near a launch it checks that product every 10 seconds.

## Setup

1. **Create a Telegram bot** with [@BotFather](https://t.me/BotFather) and add it to your channel as an admin.
2. **Find the channel ID.** Put the token in a local `.env` file, post any message in the channel, then run:

   ```
   python -m mattel_watch telegram-chats --config deploy/github-config.json
   ```

3. **Add two repository secrets** under Settings → Secrets and variables → Actions:

   | Secret | Value |
   |---|---|
   | `TELEGRAM_BOT_TOKEN` | The token from BotFather |
   | `TELEGRAM_CHAT_ID` | The numeric channel ID (starts with `-100`) or a public `@channelname` |

4. **Start the workflow once** from the Actions tab (`watch` → Run workflow). It keeps itself going after that.

The workflow needs `contents: write` (to save state) and `actions: write` (to start the next run); both are already set in `watch.yml`.

## Configuration

Settings live in `deploy/github-config.json`.

| Setting | Default here | Meaning |
|---|---|---|
| `store_url` | `https://creations.mattel.com/en-ca` | Only the Canadian store is supported. |
| `collections` | `{"all": "all"}` | The whole store. Use `{"rlc": "hot-wheels-red-line-club", "premium": "hot-wheels-premium"}` for Hot Wheels RLC and Premium only. |
| `interval_seconds` | `180` | Time between catalogue scans (minimum 60). |
| `state_path` | `state/state.sqlite3` | Where the state database is kept. |
| `max_pages` | `40` | Catalogue pages to read, 250 products each. |
| `launch_watches` | `[]` | Manual launch watches: `{"handle": ..., "launch_at": ...}`. |
| `launch_poll_seconds` | `10` | Check interval near a launch. |
| `launch_window_seconds` | `300` | How long before and after a launch the fast checks run. |
| `discovery_poll_seconds` | `300` | Time between background page checks. |
| `baseline_recheck_seconds` | `21600` | How long a successful page check stays valid. |
| `summary_hour_utc` | `13` | Earliest hour (UTC) for the daily summary. |
| `health_failures_before_alert` | `3` | Failed scans in a row before the warning is sent. |
| `summary_in_scan` | `false` | `false` because the workflow sends the summary in its own step. |

Changing `collections` is applied by the workflow's `rescope` step: products already listed in the new scope are added silently, without an alert flood.

## Commands

```
python -m mattel_watch <command> [--config FILE] [options]
```

`--config` defaults to `config.json`; on this repository pass `--config deploy/github-config.json`.

| Command | What it does |
|---|---|
| `demo` | Offline walk-through with made-up products. No network calls. |
| `scan` | One catalogue scan, then exit. |
| `run` | Scan in a loop until stopped. |
| `status` | Print the saved state. With `--product-url`, one product. |
| `doctor` | Read-only check that the store can be read. With `--product-url`, checks that page in the browser; add `--headed` to watch it. |
| `watch` | Add a manual launch watch: `--product-url URL --launch-at 2026-10-20T09:00:00-07:00`. |
| `discover` | Check one saved product's page now and register its launch if one is shown. |
| `rescope` | Switch to the collections in the config without alerting what is already listed. |
| `daily-summary` | Send the daily summary if it is due. |
| `telegram-chats` | List chats the bot has seen, to find the channel ID. |
| `telegram-test` | Send a test message. |

`--console` prints alerts instead of sending them to Telegram.

## Running it on your own PC

Python 3.11 or newer. Alerts need only the standard library; the page checks need Playwright.

```
pip install -r requirements-checkout.txt
python -m playwright install chromium
python -m mattel_watch demo
```

To try a real scan without touching the bot's state or the channel, copy `deploy/github-config.json` to `config.json`, change `state_path` to something like `data/state.sqlite3`, and run:

```
python -m mattel_watch scan --console
```

Do not run against `state/state.sqlite3` while the workflow is active: both would write the same file and the next state commit would conflict.

Secrets for local use go in `.env` (never committed):

```
TELEGRAM_BOT_TOKEN=123456:your-token
TELEGRAM_CHAT_ID=-1001234567890
```

## Project layout

| Path | Purpose |
|---|---|
| `mattel_watch/cli.py` | Command line and the main loop. |
| `mattel_watch/engine.py` | Decides what to alert on: new products, launches, restocks, health, summary. |
| `mattel_watch/catalog.py` | Reads the store's public Shopify JSON. |
| `mattel_watch/launch_inspector.py` | Headless-browser page check for launch timers. |
| `mattel_watch/state.py` | SQLite state: products, alerts sent, launch watches, page checks. |
| `mattel_watch/telegram.py` | Message text and Telegram delivery. |
| `mattel_watch/discovery.py` | Order in which never-checked pages are checked. |
| `deploy/save_state.sh`, `deploy/state_changed.py` | Commit the state file when something worth saving changed. |
| `deploy/launch_soon.py` | Tells the workflow to keep a run going near a launch. |
| `state/state.sqlite3` | The bot's saved state. Written by the workflow; do not edit by hand. |

## Limits

- Canada store only.
- Alerts only. Buying is always done by the reader.
- A restock that sells out between two scans (under about 3 minutes) can be missed.
- GitHub can delay or skip scheduled runs. The self-chaining runs cover most of this, but a short gap is possible.
