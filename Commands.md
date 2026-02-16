# In-Game Commands

Commands are typed in the in-game chat. The prefix is configurable in `config.json` (default: `!`). Each command can be enabled/disabled individually in the config.

Operators (users with the appropriate `rights` bitmask) can use disabled commands.

## General Commands

| Command | Description | Default |
|---------|-------------|---------|
| `!help` | Show enabled commands | Enabled |
| `!playtime` | Show account playtime | Enabled |
| `!timer` | Toggle quest timer display | Enabled |
| `!reload` | Reload all players in current Land (forces client refresh) | Enabled |
| `!psn <username>` | Link a PSN ID to your account | Enabled |
| `!discord` | Generate a token for Discord account linking (use with `/link` in Discord) | Enabled |
| `!course <name>` | Toggle a subscription course on/off | Enabled |

## Admin Commands

| Command | Description | Default |
|---------|-------------|---------|
| `!rights <integer>` | Set the rights bitmask on your account | Disabled |
| `!tele <x> <y>` | Teleport to coordinates | Disabled |
| `!kqf get` | Show current Key Quest Flag hex value (G10+ only) | Disabled |
| `!kqf set <hex>` | Set Key Quest Flags (16-char hex, requires Land switch to apply) | Disabled |
| `!ban <character_id> [duration]` | Ban a user, optionally with duration | Disabled |

### Ban Duration Format

Duration uses `<number><unit>`:

| Unit | Meaning |
|------|---------|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `mo` | Months |
| `y` | Years |

Example: `!ban 12345 30d` bans character 12345 for 30 days. Omitting the duration bans permanently.

## Raviente Commands

These control the Raviente large-scale raid. Some subcommands require the ZZ client.

| Command | Description |
|---------|-------------|
| `!ravi start` | Start Great Slaying event |
| `!ravi cm` | Check current damage multiplier |
| `!ravi ss` | Send sedation support (ZZ only) |
| `!ravi sr` | Send resurrection support (ZZ only) |
| `!ravi rs` | Request sedation support (ZZ only) |

## Special Chat

| Input | Effect |
|-------|--------|
| `@dice` | Roll a random number 1–100 |

## Configuration

Commands are defined in the `Commands` array in `config.json`:

```json
"Commands": [
  { "Name": "help", "Enabled": true, "Prefix": "help" },
  { "Name": "rights", "Enabled": false, "Prefix": "rights" },
  ...
]
```
