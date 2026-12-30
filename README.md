# horse bot

A Discord bot for the **horse** community, built with Python and `discord.py`. It provides counting games, XP/levels with level roles, a collaborative server tree, an economy with gambling games, bug reports, server/moderation utilities, verification hooks, and automatic GitHub commit announcements.

The bot is designed for a single Discord community and contains several server-specific channel, role, and user IDs. See [IMPORTANT NOTICE](#important-notice).

## Features

- **Counting game** — Registered channels run a counting game with one daily warning per user, restart rules, and anti-double-counting checks.
- **Levels and XP** — Members earn XP by chatting, level up, compete on leaderboards, and can receive automatic level roles.
- **Community tree** — One persistent tree per server with a Water button, contributor rankings, profiles, a global forest leaderboard, backgrounds, and XP notification preferences.
- **Economy and games** — Cash/bank balances, work, robbery, crime, transfers, audit logging, and games including blackjack, roulette, higher/lower, chicken fight, Russian roulette, slot machine, and dice rolls.
- **GitHub commit announcements** — `/horse-updates` posts new commits from [`VinnyPixYT/HorseBotPY`](https://github.com/VinnyPixYT/HorseBotPY) to configured channels.
- **Reports and moderation** — Bug report cases resolved through DMs, message lookup/purging, a blacklisted-phrase filter with optional timeouts, and admin utilities.
- **Server utilities** — `/server-info`, `/dev-info`, verification role handling on join, suggestion forwarding, and message-based voice/reply helpers.

## Commands

All commands are slash commands unless noted otherwise.

### General

| Command | Description |
| --- | --- |
| `/hello` | Friendly greeting. |
| `/report` | Opens a modal to submit a bug report. Creates a numbered case, DMs it to the configured reviewers, and stores it in `reports.json`. |
| `/server-info` | Shows host OS, hostname, session user, `discord.py` version, server/bot uptime, CPU temperature (Linux), and RAM usage. |
| `/dev-info` | Admin-only diagnostics: ping, script path, last-modified time, JSON file count, and line count of `bot.py`. |

### Moderation and admin

| Command | Description |
| --- | --- |
| `/purge amount:1-1000` | Deletes messages in the current channel. Restricted to configured staff roles; one hardcoded user is blocked. |
| `/purge-all` | Deletes all messages in the current channel. Restricted to configured staff roles. |
| `/msg_sender message_id:<id>` | Searches accessible channels for a message ID and reports the author, content, channel, and message ID. Restricted to configured staff roles. |
| `/admin-blacklist action:<add\|remove\|set-timeout\|list> [phrase] [duration]` | Manages server blacklisted phrases. Matching messages are deleted, with optional timeout presets (disabled, 60s, 5m, 10m, 1h, 1d, 1w). Requires the bot admin role. |
| `/horse-updates ...` | Manages GitHub commit announcements. Requires owner, server administrator, or the bot admin role. See [GitHub update announcements](#github-update-announcements). |

### Counting — `/activity-counting`

Requires the configured elevated role.

| Action | Description |
| --- | --- |
| `register` | Registers the current channel for counting. |
| `unregister` | Unregisters the current channel (blocked while a game is active). |
| `start` | Starts a game from 0; the first correct number is 1. |
| `stop` | Stops the active game in the channel. |
| `set-count number:<n>` | Sets the current count while a game is active. |

Gameplay rules:

- Messages must contain only digits to count.
- Count twice in a row and the game restarts.
- A wrong number uses the member's one daily warning; a second mistake that day restarts the game. Warnings replenish at midnight EST (UTC-4), with the bot mentioning affected users in registered channels.
- Numeric messages that also contain embeds, attachments, stickers, or components restart the game.

### Levels — `/activity-levels`

| Action | Description |
| --- | --- |
| `rank [user]` | Shows level, XP, server rank, and progress for yourself or a member. |
| `leaderboard` | Top 10 members by total XP. |
| `blacklist-add role_name:<name>` / `blacklist-remove role_name:<name>` | Prevents members with a role from earning XP. Requires the `AmariMod` role. |
| `rlevel-add level:<n> role_name:<name>` / `rlevel-remove role_name:<name>` | Maps a role to a level; members automatically receive it when they reach that level. Requires the `AmariMod` role. |
| `set user:<member> xp:<n>` | Sets a member's total XP and recalculates their level and rank. Requires the bot admin role or owner. |
| `reset-levels`, `pause-global`, `resume-global` | Reset all server levels in this server, or pause/resume global XP gain. Owner-only. |

XP behavior:

- Eligible messages award `2 + min(2, word_count // 10)` XP, with a 4-second per-user cooldown.
- XP needed for level `0` is `50`; otherwise `int(50 * 1.45 ** level)`.
- Members with blacklisted roles do not gain XP. Role blacklists and level-role mappings are stored in SQLite (`db/mainDB.sqlite`).

### Community tree — `/activity-tree`

| Action | Description |
| --- | --- |
| `register` / `unregister` | Registers or unregisters the current channel as a tree channel. Administrator only. |
| `plant name:<name>` | Plants the server's tree after confirmation. Administrator only; one tree per server. Names must be 1–36 characters using letters, numbers, spaces, hyphens, and apostrophes. |
| `tree` | Posts a persistent tree embed with a **💧 Water** button. Each watering increases the tree size and water count and records the contributor. |
| `leaderboard [page]` | Contributor ranking by watering count (10 per page, pages 1–10). |
| `forest [page]` | Cross-server ranking of tallest trees (10 per page, pages 1–10). |
| `profile [target]` | Shows a member's tree level/XP and watering contribution and rank. |
| `background` | Opens the background selector for the server tree. Administrator only. |
| `config` | Toggles whether the member is notified about tree XP. |

### Economy — `/activity-economy`

Money is stored per server as **cash** and **bank** balances. Defaults are currency `$`, starting balance `0`, and no maximum balance.

| Action | Description |
| --- | --- |
| `money [target]` | Shows cash, bank, total, and leaderboard rank. |
| `leaderboard [page] [sort_by:cash\|bank\|total]` | Paginated balance leaderboard (10 per page). |
| `deposit amount:<n\|all>` | Moves cash into the bank. |
| `withdraw amount:<n\|all>` | Moves bank into cash. |
| `give-money target:<member> amount:<n>` | Transfers cash to another member. |
| `work` | Random job payout from 25 to 500 in cash. |
| `rob target:<member>` | 45% chance to steal a random amount of the target's cash. |
| `crime` | Random crime reward on success; on failure, lose 10–30% of current cash as a fine. |

> `collect-income` is listed as an action choice but is not currently implemented in `bot.py`.

### Economy administration — `/activity-economy-admin`

Requires the configured bot admin role.

| Action | Description |
| --- | --- |
| `set-currency symbol:<symbol\|default>` | Sets the server currency symbol. |
| `set-start-balance amount:<n>` | Sets the starting cash balance for new balances. |
| `money-audit-log channel_id:<id\|disable>` | Sets or disables the channel where money transactions are logged. |
| `maximum-balance amount:<n> balance_type:<cash\|bank>` | Sets a maximum balance (0 disables). |
| `add-money` / `remove-money` | Adds or removes money for a member. |
| `add-money-role` / `remove-money-role` | Adds or removes money for all non-bot members with a role ID. |
| `economy-stats` | Shows totals and current economy settings. |
| `clean-leaderboard [target]` | Removes a member's data, or all data for members no longer in the server. |
| `reset-money [target]` | Resets one member's balance (defaults to yourself). |
| `reset-economy` | Resets everyone's balance after an emoji confirmation. |

> Additional choices (`role-income`, `set-cooldown`, `set-fine-amount`, `set-payout`, `set-fail-rate`, `set-fine-type`, `chat-money-amount`, `chat-money-channels`) are registered but do not currently have handlers in `bot.py`.

### Games — `/activity-games`

Bet-based games deduct/add cash directly. Default minimum bet is 100 for each game, maximum is unlimited, blackjack uses 3 decks, and game settings are shared globally in `game_settings.json`.

| Action | Description |
| --- | --- |
| `blackjack amount:<n\|all>` | Deals one hand against the dealer using the configured deck count. |
| `roulette amount:<n\|all> space:<space>` | Spins 0–36. Payouts: single number 35x, dozens (1-12, 13-24, 25-36) 2x, odd/even and red/black 1x. |
| `roulette-info` | Lists roulette spaces, colors, and payouts. |
| `higher-lower amount:<n\|all> guess:<higher\|lower\|same>` | Draws two cards; correct guesses win 1x the bet. |
| `chicken-fight amount:<n\|all>` | Win chance starts at 50%, increases by 1% per consecutive win, caps at 70%, and resets on a loss. |
| `russian-roulette target:<member> amount:<n\|all>` | 50/50 transfer of the bet between players; the loser is timed out for 5 minutes when possible. |
| `roll options:<max\|comma-separated options>` | Rolls a number from 1 to max or picks one of the listed options. |
| `slot-machine amount:<n\|all>` | 3×3 slot grid; three matching symbols in the middle row pay the configured multiplier. |

Admin actions (configured bot admin role):

| Action | Description |
| --- | --- |
| `set-bet-limit game:<game> limit_type:<min\|max> amount:<n>` | Sets the min/max bet for `blackjack`, `roulette`, `higher-or-lower`, `chicken-fight`, `russian-roulette`, or `slot-machine`. |
| `set-blackjack-decks decks:<1-10>` | Sets the blackjack deck count. |
| `set-game-cooldown usages:<n> amount:<duration>` | Stores cooldown settings using formats such as `30s`, `5m`, `1h`. |
| `slot-machine-symbol symbol:<symbol> [multiplier:<x>]` | Adds a symbol; use `symbol:remove all` to restore defaults. |
| `chicken-fight-winrate limit_type:<start\|max> percentage:<0-100%>` | Sets the chicken fight win-rate range. |

### GitHub update announcements — `/horse-updates`

Requires owner, server administrator, or the configured bot admin role.

| Action | Description |
| --- | --- |
| `set-channel channel:<#channel>` | Adds a channel and enables announcements. |
| `remove-channel channel:<#channel>` | Removes a channel; disables updates when no channels remain. |
| `list` | Shows channels, status, interval, last check/poll, and remembered commit count. |
| `check-now` | Runs a check immediately for this server. |
| `set-interval minutes:<5-1440>` | Sets the per-server polling interval (clamped to 5–1440 minutes). |
| `enable` / `disable` | Enables or disables announcements. |

Behavior:

- The bot polls GitHub's commits API for `VinnyPixYT/HorseBotPY`, comparing commit timestamps against the server's `last_check` and skipping already-posted commit SHAs.
- On first configuration the newest commit is used as the baseline, so old commits are not dumped into the channel.
- Posting the same commit to multiple channels is counted once; the last 200 posted SHAs are remembered per server.
- The background loop checks every 60 seconds and only contacts GitHub for servers whose interval has elapsed.
- Commit embeds show the title, body, author, timestamp, link, short SHA, and repository name.
- Settings and history are persisted in `github_updates.json`.

Set `GITHUB_TOKEN` to raise GitHub API rate limits (optional).

## Message-based and server-specific behavior

These handlers rely on hardcoded IDs for the production server:

- **Bug report resolution** — Configured reviewers can reply in DMs to a case notification with `!resolve <message>` to mark the case resolved and DM the submitter.
- **Suggestions** — Messages in the configured suggestion channel are forwarded to the owner's DMs with reaction controls; replying to the owner's DM prompt with a reason sends the decision back to the original channel.
- **`reply <messageID> <message>`** — Posts an embed as a reply to a message in the same channel.
- **Voice helpers over DM** — Authorized staff can send `join`, `au-mute`, `au-talk`, or `disconnect` to control the bot's voice connection.
- **Verification on join** — New members receive the unverified role (and lose the verified role on rejoin), a welcome message, and a verification prompt using `VERIFY_URL`.
- **Status messages** — Startup and shutdown messages are sent to the configured status channel; startup can include optional extra text from `startup_msg.txt`.
- **Presence** — The bot displays `Playing in the server | vinnypix.ca`.

## Setup

### Requirements

- Python 3.8+
- Discord bot application with the **Message Content** and **Server Members** privileged intents enabled in the Developer Portal.
- Permissions appropriate for the commands you use (slash commands, message management, role management, reactions, and voice).

### Install and configure

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   Dependencies: `discord.py==2.3.2`, `python-dotenv==1.0.0`, `requests==2.31.0`.

2. Create a `.env` file in the bot's working directory:

   ```env
   DISCORD_TOKEN=your_discord_bot_token
   # Optional: raises GitHub API rate limits for /horse-updates
   GITHUB_TOKEN=your_github_token
   # Optional: overrides the default verification URL
   VERIFY_URL=https://verify.vinnypix.ca
   ```

3. Run the bot from the directory where data should be stored:

   ```bash
   python bot.py
   ```

On startup the bot creates `db/` and `db/mainDB.sqlite` if needed, loads JSON data files, restores persistent tree views, syncs slash commands, and starts the counting-warning and GitHub polling loops.

## Data and persistence

All paths are relative to the bot's working directory. JSON data files, the SQLite database, `.env`, and logs are ignored by git where applicable.

| File | Purpose |
| --- | --- |
| `db/mainDB.sqlite` | SQLite database with `bListRoles` (XP role blacklist) and `levelRoles` (level-to-role mappings). |
| `counting_channels.json` | Registered counting channels. |
| `counting_games.json` | Active/current counting game state per channel. |
| `counting_warnings.json` | Daily counting warning usage per guild/member. |
| `user_levels.json` | Member XP, level, and rank data. |
| `tree_channels.json` | Registered tree channels. |
| `tree_data.json` | Server trees, contributors, sizes, views, and backgrounds. |
| `economy_settings.json` | Per-server economy settings including currency, limits, audit channel, and defaults. |
| `economy_balances.json` | Per-server member cash and bank balances. |
| `game_settings.json` | Global game betting limits, decks, cooldowns, slot symbols, and chicken-fight rates. |
| `reports.json` | Bug report cases and DM message-to-case mappings. |
| `admin_blacklist.json` | Per-server blacklisted phrases and timeout presets. |
| `github_updates.json` | Per-server GitHub update channels, intervals, check timestamps, and posted SHAs. |
| `startup_msg.txt` | Optional extra text appended to the startup status message. |
| `bot_errors.log` | Error tracebacks appended by the bot's exception handlers. |

Errors are logged to `bot_errors.log` and reported to the owner by DM (falling back to the status channel).

## Deployment notes

- Run the bot as a long-lived process from a writable working directory, for example a systemd service whose `WorkingDirectory` is the bot directory and which executes `python -u bot.py`.
- Data files are relative to the working directory; moving the bot requires moving its JSON files, `db/`, and `.env` together.
- The bot syncs its slash command tree on startup (`on_ready`) and re-registers persistent tree views from `tree_data.json`.
- Channel, role, and user IDs used for status messages, verification, suggestions, administration, and other server-specific checks are currently hardcoded in `bot.py`; update them for a different server.

## IMPORTANT NOTICE

> This bot is designed to function in only one server. You may only **locally** change the code to work in a designated server of your choice.

## License

MIT
