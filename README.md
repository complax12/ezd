# Discord Management Bot

A modern, full-featured Discord management bot built with Discord.js v14.

## Features

- 🔨 **Moderation Commands** - Ban, kick, timeout, warn, clear messages
- 🛡️ **AutoMod System** - Anti-spam, anti-invite, anti-link, caps/markdown protection
- 📝 **Logging System** - Comprehensive logging for all server events
- ⚙️ **Settings Panel** - Interactive configuration through Discord
- 💾 **Database** - SQLite (sql.js) for persistent storage
- 📨 **Mass DM System** - Send DMs via multiple tokens

## Setup

1. Clone/download the bot
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env` and fill in:
   - `TOKEN` - Your bot token
   - `CLIENT_ID` - Your bot's client ID
   - `GUILD_ID` - Your server ID (for guild commands)
4. Deploy slash commands:
   ```bash
   npm run deploy
   ```
5. Start the bot:
   ```bash
   npm start
   ```

## Commands

### Moderation (24 commands total)
| Command | Description |
|---------|-------------|
| `/ban` | Ban a user from the server |
| `/unban` | Unban a user |
| `/kick` | Kick a user from the server |
| `/timeout` | Timeout a user |
| `/untimeout` | Remove timeout from a user |
| `/warn` | Warn a user |
| `/modlogs` | View user's moderation history |
| `/clear` | Clear messages in a channel |
| `/slowmode` | Set channel slowmode |
| `/lock` | Lock a channel |
| `/unlock` | Unlock a channel |

### Settings & Configuration
| Command | Description |
|---------|-------------|
| `/settings` | Open interactive settings panel |
| `/setlogs` | Configure log channel |
| `/setrole` | Set moderator/admin roles |
| `/automod` | Configure AutoMod settings |

### Utility
| Command | Description |
|---------|-------------|
| `/userinfo` | Get information about a user |
| `/serverinfo` | Get server information |
| `/avatar` | Get a user's avatar |
| `/roleinfo` | Get information about a role |
| `/botinfo` | Get bot statistics |
| `/help` | Show all commands |

### DM System (Owner Only)
| Command | Description |
|---------|-------------|
| `/dm` | Send mass DMs via tokens to a user |
| `/dm-perm` | Grant/revoke DM permission to a user |
| `/token-check` | Check validity of tokens |

## DM System Setup

1. Add Discord tokens to `data/tokens.txt` (one per line)
2. Server owner uses `/dm-perm @user` to grant permission
3. Authorized user can use `/dm @target message:Hello`
4. Use `/token-check` to verify which tokens are valid

## AutoMod Features

- **Anti-Spam** - Detect and punish spam messages
- **Anti-Invite** - Block Discord invite links
- **Anti-Link** - Block external links
- **Anti-Caps** - Prevent excessive caps
- **Anti-Markdown** - Block markdown abuse
- **Anti-Mention** - Limit mass mentions

Configure via `/automod` or `/settings` panel.

## Project Structure

```
management/
├── src/
│   ├── commands/
│   │   ├── moderation/    # Ban, kick, timeout, etc.
│   │   ├── settings/      # Settings, automod, setrole
│   │   └── utility/       # Info commands, DM system
│   ├── events/            # Discord event handlers
│   ├── database/          # SQLite database
│   └── utils/             # Helpers, embeds
├── data/
│   ├── database.sqlite    # Persistent storage
│   └── tokens.txt         # DM tokens
└── .env                   # Configuration
```

## License

MIT
