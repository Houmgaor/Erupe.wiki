# Player Commands Reference

This guide covers all chat commands available to players on Erupe servers.

## Using Commands

Type commands in the chat window. All commands start with `!` (your server may use a different prefix).

---

## General Commands

### !help

Display available commands.

**Usage:** `!help`

Shows a list of all enabled commands on your server.

### !reload

Reload all players in your current area.

**Usage:** `!reload`

Forces a refresh of all player data in your Land/Stage. Useful if you see visual glitches or invisible players.

### !course

Toggle subscription courses on your account.

**Usage:** `!course <course_name>`

Available courses (server-dependent):

| Course Name | Description |
|-------------|-------------|
| `hunterlife` | Hunter Life Course — various hunting QoL benefits |
| `extra` | Extra Course — additional features |
| `premium` | Premium Course — premium benefits |
| `assist` | Assist Course — helper features |
| `nboost` | N Boost — point multipliers |
| `netcafe` | NetCafe Course — boost time, bonus rewards |
| `hiden` | Hiden Course — hidden features and content |

Example:
```
!course hunterlife    → Toggles Hunter Life Course on/off
```

Available courses depend on server configuration. If a course is locked, you'll see a message saying so.

### !timer

Toggle the quest timer display.

**Usage:** `!timer`

Shows or hides the quest countdown timer during hunts. Your preference is saved to your account.

### !playtime

Show your total playtime.

**Usage:** `!playtime`

Displays how long you've played on your current character.

---

## Account Linking

### !psn

Link a PlayStation Network ID to your account.

**Usage:** `!psn <your_psn_id>`

Example: `!psn MyPSNUsername`

### !discord

Generate a Discord account linking token.

**Usage:** `!discord`

1. Type `!discord` in-game
2. Copy the token shown
3. Use `/link <token>` in your server's Discord bot

---

## Raviente Siege Commands

These commands are used during the Great Slaying (Raviente) siege event.

| Command | Description |
|---------|-------------|
| `!ravi start` | Start the Great Slaying event |
| `!ravi cm` | Check current damage multiplier |
| `!ravi sr` | Send resurrection support |
| `!ravi ss` | Send sedation support |
| `!ravi rs` | Request sedation support from others |

Commands only work while participating in a Raviente siege.

---

## Special Chat

| Input | Effect |
|-------|--------|
| `@dice` | Roll a random number 1-100, visible to all players in your area |

This is not a `!` command — just type `@dice` in regular chat.

---

## Admin Commands

These commands are disabled by default and require operator permissions (`rights` bitmask). Server administrators may enable some for staff use.

| Command | Description |
|---------|-------------|
| `!tele <x> <y>` | Teleport to coordinates |
| `!rights <value>` | Set account permission level |
| `!kqf get` | View current Key Quest Flag value |
| `!kqf set <hex>` | Set KQF to specific 16-char hex value (takes effect after switching Land) |
| `!ban <character_id> [duration]` | Ban a player (optionally with duration) |

### Ban Duration Format

| Unit | Meaning |
|------|---------|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `mo` | Months |
| `y` | Years |

Examples: `!ban ABC123 7d` (7-day ban), `!ban ABC123` (permanent).

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Command not recognized | Check spelling; try `!help` to see what's available |
| "Command is disabled" | The server operator has disabled this command |
| Command does nothing | Make sure you're in the correct chat channel; some commands only work in specific situations |
| Course says "locked" | That course is not available on this server — contact your server admin |

---

## For Server Operators

See [Commands](Commands) for configuration details and security classification.
