# horse bot

A Discord bot with economy, counting games, levels, and tree planting features.

## Features

- **Counting Game** - Count numbers in channels
- **Level/XP System** - Earn XP by chatting
- **Tree Planting** - Plant and water virtual trees
- **Economy** - Work, rob, gamble, and manage money

## Commands

- `/ping` - Test bot responsiveness
- `/hello` - Get a greeting
- `/activity-counting` - Manage counting games
- `/activity-levels` - Manage levels and XP
- `/activity-tree` - Manage tree activities
- `/activity-economy` - Manage economy
- `/horse-updates` - Manage automatic GitHub commit announcements (admin only)

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Create a `.env` file with your Discord bot token:
   ```
   DISCORD_TOKEN=your_token_here
   ```

3. Run the bot:
   ```
   python bot.py
   ```

## GitHub update announcements

`/horse-updates` (administrators only) posts new commits from
https://github.com/VinnyPixYT/HorseBotPY into one or more channels.

- `/horse-updates set-channel #channel` - add a channel
- `/horse-updates remove-channel #channel` - remove a channel
- `/horse-updates list` - show current settings
- `/horse-updates check-now` - check immediately
- `/horse-updates set-interval minutes:10` - polling interval (5-1440 minutes)
- `/horse-updates enable` / `disable`

Posted commit IDs and the last seen commit are stored in `github_updates.json`, so
restarting the bot does not post the same commit twice. On first setup the newest commit
is used as the starting point, so old commits are not dumped into the channel.

Set `GITHUB_TOKEN` in `.env` to raise the GitHub API rate limit (optional).

## IMPORTANT NOTICE

> This bot is designed to function in only one server. You may only **locally** change the code to work in a designated server of your choice.

## License

MIT
