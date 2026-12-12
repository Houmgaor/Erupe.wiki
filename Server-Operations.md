# Server Operations

## Quest & Scenario Files

The data directory (configured via `BinPath` in config.json) holds game data files the server sends to clients. New installs use `game-data/`; an install that still has a populated `bin/` keeps using it. With the default `BinPath` of `bin`, Erupe picks `game-data/` when `bin/quests` is empty or missing.

```
game-data/
├── quests/              # Quest files (.bin or .json)
├── scenarios/           # Scenario files (.bin or .json)
├── events/              # Organized quest archives (not read by server)
├── content/             # Content files, see Database Setup
├── rengoku_data.bin     # Hunting Road config (.bin or .json)
└── save_override.bin    # Optional: forces savedata values on character creation
```

### JSON Format Support

All three file types support a human-readable `.json` alternative. The server always tries `.bin` first and falls back to `.json` automatically — existing binary files work unchanged.

**Quest** (`game-data/quests/<name>.json`): covers all binary sections — quest text (UTF-8, converted to CP932 on the wire (see [Localization](Localization#the-encoding-constraint))), objectives, monster spawns, reward tables, supply box, stages, map sections, gathering points, and more. Convert an existing `.bin` to JSON with the `questconv` tool (`questconv export --bin-path game-data --out export/`); `docs/quest-file-format.md` has the format reference.

**Scenario** (`game-data/scenarios/<name>.json`): supports sub-header chunks with UTF-8 strings (flags 0x01/0x02), inline episode listings (flag 0x08), and opaque base64 blobs for JKR-compressed chunks (flags 0x10/0x20). See `docs/scenario-format.md` in the Erupe repository for the full format reference.

**Hunting Road** (`game-data/rengoku_data.json`): define multi-road and solo-road floors, spawn tables, and monster IDs in plain JSON. The server assembles the binary at startup and serves it as `ECD(JKR3(raw))`, the form the client expects.

### Quest File Naming

Files in `quests/` follow this pattern:

```
[questID][time][season].bin   (or .json)
```

- **questID**: 5-digit hex ID (e.g., `23045`)
- **time**: `d` = day, `n` = night
- **season**: `0` = warm, `1` = cold, `2` = breeding

Example: `23045d1.bin` is quest 23045, daytime, cold season.

If `SeasonOverride` is enabled in the config, the server converts quest filenames to match the current in-game season automatically.

### Scenario File Naming

Files in `scenarios/` follow this pattern:

```
[CategoryID]_0_0_0_S[MainID]_T[Flags]_C[ChapterID].bin   (or .json)
```

Missing scenario files will crash the client — make sure all referenced scenarios have corresponding files.

### Quest Caching

Decrypted quest data is cached in memory. The cache expires after `QuestCacheExpiry` seconds (default: 300). Encrypted quest files are auto-decrypted on load.

### Quest Backporting

If `ClientMode` is set to Z1 or earlier, quest data is automatically backported for compatibility with older clients.

## Hunting Tournament

The hunting tournament system (`公式狩猟大会`) hosts periodic competitive events where players submit timed hunts and fishing runs. The tournament lobby, cup listings, leaderboards, registration, and run submission are all server-driven.

### Lifecycle phases

Each tournament row has four Unix timestamps that drive the phase shown to the client:

| Phase | State byte | Description |
|-------|:---:|-------------|
| Before start | 0 | No active tournament shown |
| Registration open | 1 | Players can register (`EntryTournament`) |
| Hunting active | 2 | Players can enter and submit runs |
| Ranking / reward | 3 | Results visible; rewards claimable |

### Database tables

| Table | Purpose |
|-------|---------|
| `tournaments` | One row per tournament instance (schedule) |
| `tournament_cups` | Competition categories (speed hunt, fishing, etc.) linked to a tournament |
| `tournament_sub_events` | Specific hunt/fish targets, shared across tournaments (no tournament ID); cups reference them by `cup_group` |
| `tournament_entries` | Player registrations |
| `tournament_results` | Submitted run records (submission order = rank proxy) |

### Seed data

`TournamentDefaults.sql` seeds cup and sub-event data from live tournament #150 (Brachydios time-attack + fishing cups). A demo tournament starting immediately is also inserted so the lobby is populated on a fresh install.

### Scheduling a tournament

Update the demo row or insert a new one:

```sql
-- Update the existing demo tournament
UPDATE tournaments SET
    name        = '第151回公式狩猟大会',
    start_time  = EXTRACT(epoch FROM '2026-04-01 14:00:00+09'::timestamptz)::double precision::bigint,
    entry_end   = EXTRACT(epoch FROM '2026-04-04 14:00:00+09'::timestamptz)::double precision::bigint,
    ranking_end = EXTRACT(epoch FROM '2026-04-13 14:00:00+09'::timestamptz)::double precision::bigint,
    reward_end  = EXTRACT(epoch FROM '2026-04-20 14:00:00+09'::timestamptz)::double precision::bigint
WHERE name = 'Tournament #150';
```

To add new cup types or hunt targets, insert sub-events into `tournament_sub_events` (shared by every tournament) and cups into `tournament_cups`, which carry the `tournament_id` and reference their targets by `cup_group`.

### Known limitation

The `Unk2` field in `MsgMhfEnterTournamentQuest` is stored as `event_id` in `tournament_results`. Its exact semantics are unconfirmed — if leaderboards appear empty in-game, this is the likely cause. See [#184](https://github.com/Mezeporta/Erupe/issues/184).

## Save Data

### Character Saves

Character data is stored in the `characters` table across ~17 bytea columns: `savedata`, `decomyset`, `hunternavi`, `otomoairou`, `partner`, `platebox`, `platedata`, `platemyset`, `rengokudata`, `savemercenary`, `minidata`, `gacha_items`, `house_info`, `login_boost`, `skin_hist`, `scenariodata`, `savefavoritequest`.

Save data offsets vary by game version (the server reads different offsets depending on `ClientMode`).

### Save Backups

Configured in `config.json`:

```json
"SaveDumps": {
  "Enabled": true,
  "RawEnabled": false,
  "OutputDir": "save-backups"
}
```

When enabled, every save operation writes a copy to `save-backups/<characterID>/`, under a **fixed file name per column**, so each write replaces the previous one. It is a debugging aid for reading what the client just sent, not a history and not something Erupe reads back. For a history you can restore, see [Savedata snapshots](#savedata-snapshots).

### Savedata snapshots

A second, operator-facing history, separate from the `SaveDumps` copies above.

```json
"SavedataBackups": {
  "Enabled": true,
  "Interval": "3h",
  "MaxPerChar": 20,
  "MaxAgeDays": 30
}
```

Erupe keeps timestamped snapshots in the `savedata_snapshots` table: the compressed save and its checksum, the character columns the save writes, and the house columns. A restore therefore puts the character back whole, not just the `savedata` blob.

- **When.** After a save that changed the data, and only once the newest snapshot is at least `Interval` old. The interval is **real time**, never the game-world clock: the Worldclock jumps with events and server time changes, so "30 worldclock minutes" would be a few minutes one day and several hours the next. Saves that change nothing never produce a snapshot.
- **Retention.** Keep the newest `MaxPerChar` and drop anything older than `MaxAgeDays`. Pruning runs with each insert, no background job. **The newest snapshot is always kept**, even when it is past the age limit, so a character who has not logged in for months still has one copy to fall back on. Set a limit to `0` to disable it.
- **Restoring.** `erupe-cli snapshots restore 42 7 --yes` (or the API). The character must be logged out: a connected client holds its own copy of the save and would overwrite the restore on its next periodic save. The state being replaced is captured as a new snapshot **first**, so a mistaken restore is undone by restoring that capture; if it cannot be captured, nothing is written.
- **Downloading.** `erupe-cli snapshots get 42 7 -o 42-7.bin` writes the blob exactly as stored (nullcomp-compressed, in the running `ClientMode`), so it can be compared with the live row.

Do not restore by writing a `.bin` into `characters.savedata` with `psql`: it must be nullcomp-compressed and its `savedata_hash` recomputed, and a mismatch makes the next login trip the corruption check. Use the API.

The three fixed recovery slots in `savedata_backups` are a different mechanism: they exist so a save failing its checksum can heal itself on login, without an operator.

### Save Corruption

If `DeleteOnSaveCorruption` is enabled, characters with corrupt save data are flagged as deleted. When disabled (default), the character remains in the database but may be unplayable.

### Transferring a Character to Another Server

A save can be moved between Erupe instances as a JSON file. Two modes exist: **self-service** (players do it themselves, recommended when both servers allow it) and **operator** (the admin issues the token by hand).

Both require the destination server to run the **same `ClientMode`**: the save blobs are binary and their layout depends on the game version.

#### Self-service

On the destination server, in `config.json`:

```json
"SavedataExport": {
  "Enabled": true,
  "TokenTTL": 3600,
  "MaxExportsPerHr": 6,
  "MaxTokensPerHr": 6
}
```

`Enabled` is **off by default**: while false, `/characters/{id}/export` and `/characters/{id}/import-token` answer 404. The other limits are per account per hour (0 = unlimited) and exist because a save download is far more than a normal launcher call.

The player then:

```bash
# 1. On the source server: download the save (manifest + full character row)
TOKEN=$(curl -s -X POST http://source:8080/v2/login \
  -H 'Content-Type: application/json' -d '{"username":"joueur","password":"…"}' | jq -r .user.token)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://source:8080/v2/characters/42/export -o char42.json

# 2. On the destination server: issue a one-time import token for a character
#    they already created there (same account)
TOKEN2=$(curl -s -X POST http://dest:8080/v2/login \
  -H 'Content-Type: application/json' -d '{"username":"joueur","password":"…"}' | jq -r .user.token)
IMPORT=$(curl -s -X POST http://dest:8080/v2/characters/7/import-token \
  -H "Authorization: Bearer $TOKEN2" | jq -r .import_token)

# 3. Import
jq --arg t "$IMPORT" '. + {import_token: $t}' char42.json \
  | curl -s -X POST http://dest:8080/v2/characters/7/import \
      -H "Authorization: Bearer $TOKEN2" \
      -H 'Content-Type: application/json' -d @-
```

The export is refused (409/429) when the character is unfinished, when its stored checksum does not match, or when an import token is already pending for it. The import rejects (400) a save that does not match its exported `savedata_hash`, so a corrupt download cannot overwrite a good character.

#### Operator mode

Without `SavedataExport.Enabled`, an operator does the same with `cmd/saveutil`:

```bash
./saveutil export --config config.json --char-id 42 --output char42.json
./saveutil grant-import --config config.json --char-id 42 --ttl 24h   # on the destination
./saveutil revoke-import --config config.json --char-id 42            # cancel a pending token
```

The same token still goes through `POST /v2/characters/{id}/import`.

#### After importing

No special step is needed if the export came from a server running the hash check. If you imported a save whose hash did not match (or set `DisableSaveIntegrityCheck` on the source), either set `"DisableSaveIntegrityCheck": true` on the destination or, preferably, `UPDATE characters SET savedata_hash = NULL WHERE id = <id>;` — the next save recomputes it.

#### What is not transferred

Only the character. The account, guild membership, quest/achievement history and other cross-character state stay on the source server.

## API Server

The optional REST API (default port 8080) provides launcher integration and account management.

### Public Endpoints

Launchers, including [mhf-outpost](Client-Distribution), use the `/v2` tree. Authenticated calls take `Authorization: Bearer <token>`, where the token comes from `POST /v2/login` (or `POST /login`); there is no JWT, the token is a row in `sign_sessions`.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/launcher` | Launcher splash page (banners, messages, links) |
| POST | `/v2/login` | Authenticate (username/password → token, character list, courses, patch server) |
| POST | `/v2/register` | Create account |
| GET | `/v2/version` | Server version and `ClientMode` |
| GET | `/v2/health` | Liveness, pings the database |
| GET | `/v2/server/status` | MezFes schedule, featured weapon, active events |
| GET | `/v2/server/info` | `clientMode` and patch `manifestId` |
| POST | `/v2/characters` | Create a character (token) |
| POST | `/v2/characters/{id}/delete`, DELETE `/v2/characters/{id}` | Delete a character (token) |
| GET | `/v2/characters/{id}/export` | Download the save, see [Transferring a Character](Server-Operations#transferring-a-character-to-another-server) |
| POST | `/v2/characters/{id}/import-token` | Issue an import token for this character |
| POST | `/v2/characters/{id}/import` | Import a save with that token |

The legacy paths (`/launcher`, `/login`, `/register`, `/character/create`, `/character/delete`, `/character/export`) still work. Also served: `GET /` (landing page, `API.LandingPage`), `GET /dashboard` and `GET /api/dashboard/stats` (read-only server statistics), `GET /health`, `GET /version`, and the screenshot BBS (`/api/ss/bbs/*`). With `API.PatchTree.Enabled`, `/mhf_file.php` and `/mhfdat/*` serve the client patch tree, see [Client Distribution](Client-Distribution#hosting-the-patch-tree).

### Operator Endpoints (`/v2/admin`)

Everything an operator used to do with `psql`, behind the API. Sign in
normally (`POST /v2/login`) with an account whose `users.op` flag is set and
use the returned token; non-operators get `403`. Every change is logged with
the operator's user ID.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/admin/users?q=&limit=` | Search accounts (rights, op, ban state) |
| GET | `/v2/admin/users/{id}` | Account detail with characters |
| PATCH | `/v2/admin/users/{id}` | `{"op": bool}` and/or `{"rights": n}`; you cannot remove your own op flag |
| POST | `/v2/admin/users/{id}/password` | `{"password": "…"}` reset |
| POST | `/v2/admin/users/{id}/ban` | Optional `{"expires": "<RFC 3339>"}`; permanent otherwise |
| DELETE | `/v2/admin/users/{id}/ban` | Unban |
| GET / POST | `/v2/admin/notices` | Login notices shown after the static `LoginNotices`; `{"body", "expires"?}`; no restart needed |
| DELETE | `/v2/admin/notices/{id}` | Remove a notice |
| GET / POST | `/v2/admin/distributions` | Gift-box distributions; `POST` takes the header fields plus `items: [{itemType, itemId, quantity}]` |
| GET / DELETE | `/v2/admin/distributions/{id}` | Detail with items / delete |
| GET | `/v2/admin/events` | Rows of the `events` table |
| PUT | `/v2/admin/events/{festa\|diva\|vs\|mezfes}` | Start or restart a cycle at `{"startTime"}` (default now) |
| DELETE | `/v2/admin/events/{type}` | Stop (remove the rows) |
| GET | `/v2/admin/players` | Players currently connected, with their stage and channel |
| GET | `/v2/admin/raviente` | Raviente siege state (HP, multiplier, signed-up players) |
| PUT / POST | `/v2/admin/raviente/start` | Start a siege; `?channel=<port>` or `{"channel": n, "force": bool}`, default channel has the most players |
| DELETE / POST | `/v2/admin/raviente/stop` | Stop a siege; `force` is needed while players are signed up |
| POST | `/v2/admin/content/reload` | Synchronise the [content files](Database-Setup#content-files) (`game-data/content/`) into the database without a restart |
| GET / PATCH | `/v2/admin/config` | Read `config.json` with every option's description, value, default and restart state; change options (`{"set": {"GameplayOptions.MaximumRP": 60000}, "unset": ["Host"]}`), written on restart |

Full request/response shapes: `docs/openapi.yaml` in the repository (generated from the `/v2` routes; check `server/api/` for endpoints added since).

### Config Editor (`/admin`)

Open `http://<server>:<API.Port>/admin` and sign in with an operator account
to edit `config.json` in the browser (9.7.0 and later):

- Every option is listed by section with its description, default and allowed
  range. Risky options (database, ports, debug switches) carry a warning;
  secrets (database password, Discord token) are never shown, only replaced.
- Values are checked before saving, and the whole file must still load. The
  previous file is kept as `config.json.bak`; keys you did not touch keep
  their order and spelling.
- Changes apply when Erupe restarts, except `LoginNotices`: it is marked *no
  restart* and takes effect on the next sign-in, which is how an operator posts
  an announcement without restarting. Options saved but not yet loaded are
  marked *restart needed*.
- Keys Erupe does not recognise, such as a misspelt option or one placed in
  the wrong section, are listed at the top of the page. Erupe also logs them at
  startup. Such a key is ignored, so the option it was meant for keeps its
  default.
- Only a JSON config file can be edited; a YAML or TOML one is shown read-only.

**First operator.** Nothing can grant the first `op` flag but the database:

```sql
UPDATE users SET op = true WHERE username = 'your-account';
```

After that, further operators are promoted with `PATCH /v2/admin/users/{id}`.

Example — announce a maintenance and restart Diva Defense tonight at midnight JST:

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/v2/login \
  -H 'Content-Type: application/json' -d '{"username":"admin","password":"…"}' | jq -r .user.token)

curl -s -X POST http://localhost:8080/v2/admin/notices -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"body":"~C05Maintenance tonight 02:00–03:00 CEST","expires":"2026-09-20T03:00:00+02:00"}'

curl -s -X PUT http://localhost:8080/v2/admin/events/diva -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"startTime":"2026-09-19T15:00:00Z"}'
```

### Screenshot Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/ss/bbs/upload.php` | Upload screenshot (JPEG, requires token) |
| GET | `/api/ss/bbs/{id}` | Retrieve screenshot |

Screenshot config:
```json
"Screenshots": {
  "Enabled": true,
  "OutputDir": "screenshots",
  "UploadQuality": 100
}
```

## Discord Integration

### Setup

1. Create a bot on the [Discord Developer Portal](https://discord.com/developers/applications) with the `applications.commands` scope
2. Configure in `config.json`:

```json
"Discord": {
  "Enabled": true,
  "BotToken": "YOUR_BOT_TOKEN",
  "RelayChannel": {
    "Enabled": true,
    "MaxMessageLength": 183,
    "RelayChannelID": "CHANNEL_ID"
  }
}
```

### Slash Commands

Registered automatically when the bot starts:

| Command | Description |
|---------|-------------|
| `/link <token>` | Link Discord account to Erupe account (token from `!discord` in-game) |
| `/password <password>` | Change password (requires linked account) |

### Chat Relay

When `RelayChannel` is enabled:
- **Game → Discord**: World chat and stage chat are relayed to the configured Discord channel
- **Discord → Game**: Messages from the Discord channel appear in-game with a `[D]` prefix

Messages are normalized: Discord mentions become `@username`, emoji become `:emoji_name:`, and non-ASCII characters are stripped. Long messages are split into 61-character chunks to fit the in-game chat.

## Docker

### Services

| Service | Port | Purpose |
|---------|------|---------|
| `db` | 5432 | PostgreSQL 18 (Erupe creates the schema with its embedded migrations on first start) |
| `pgadmin` | 5050 | Database admin UI (`user@pgadmin.com` / `password`) |
| `server` | 53312 sign, 53310 entrance, 8080 API, 54001–54008 channels | Erupe |

The channel ports published by the compose file are 54001–54008, matching the six default `Entrance.Entries` worlds. If you add a channel to `config.json`, add its port to the `server.ports` list too, or Docker will not forward it.

### Workflow

```bash
cd docker/
cp ../config.example.json config.json
#   then edit it: "Database.Host": "db" and "Database.Password": "password" (as in compose),
#   and "Host" to the address players use
docker compose up db pgadmin       # 1. Start DB and pgAdmin
# Place quest/scenario files in game-data/ (mounted at /app/game-data)
docker compose up server           # 2. Start Erupe; migrations and seeds apply automatically
```

`config.json` must exist in `docker/` before the first start: the compose file mounts `./config.json` into the container, and the setup wizard cannot run there. The `server` service waits for the database healthcheck, so a first run is safe. The image tag is `main`, which does not move on its own — update explicitly with `docker compose pull && docker compose up -d`.

### Data Persistence

- Database: `docker/db-data/`
- Save data: `docker/savedata/`
- Full wipe: `docker compose down` then delete these directories

### Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| `server` exits with `connection refused` | `Database.Host` still says `localhost`; inside compose it must be `db` |
| Players connect but no channel appears | A channel port is not published by Docker, or does not match `Entrance.Entries` |
| No file logging | Expected: the container logs to stdout. Use `docker compose logs -f server`, or configure a logging driver |

The compose file pulls `ghcr.io/mezeporta/erupe:main`. To run a local build, uncomment the `build:` block in `docker-compose.yml` and run `docker compose build` after updating.

## Firewall Configuration

Players need three kinds of port open, **plus the API port** if launchers or the game's screenshot upload reach it:

| Port | Server | Needed by |
|------|--------|-----------|
| `Sign.Port` (53312) | Sign | Every client |
| `Entrance.Port` (53310) | Entrance | Every client |
| Each channel `Port` in `Entrance.Entries` (54001–54008 by default) | Channel | Every client |
| `API.Port` (8080) | API | mhf-outpost, registration, screenshots |

The channel ports are whichever ones your `Entrance.Entries` worlds declare — there is no separate "channel range" setting. The examples below assume the default 54001–54008.

### Linux (ufw)

```bash
sudo ufw allow 53312/tcp        # Sign server
sudo ufw allow 53310/tcp        # Entrance server
sudo ufw allow 54001:54008/tcp  # Channel servers
sudo ufw allow 8080/tcp         # API (launchers, screenshots)
```

### Linux (iptables)

```bash
sudo iptables -A INPUT -p tcp --dport 53312 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 53310 -j ACCEPT
sudo iptables -A INPUT -m multiport --dports 54001:54008 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```

### Windows PowerShell

```powershell
New-NetFirewallRule -DisplayName "Erupe Sign" -Direction Inbound -Protocol TCP -LocalPort 53312 -Action Allow
New-NetFirewallRule -DisplayName "Erupe Entrance" -Direction Inbound -Protocol TCP -LocalPort 53310 -Action Allow
New-NetFirewallRule -DisplayName "Erupe Channels" -Direction Inbound -Protocol TCP -LocalPort 54001-54008 -Action Allow
New-NetFirewallRule -DisplayName "Erupe API" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow
```

## Monitoring

Quick one-liners to check server health:

```bash
# Check if all servers are listening
ss -tlnp | grep -E '(53312|53310|54001)'

# Players online, straight from the API (no operator token needed for /health)
curl -s http://localhost:8080/health
curl -s http://localhost:8080/v2/server/status

# Operators: who is connected right now
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8080/v2/admin/players | jq

# Watch established connections on the channel ports (refreshes every second)
watch -n 1 'ss -tn state established | grep -E "54[0-9]{3}" | wc -l'
```

Erupe logs to stdout only: collect it with your process manager (journald, Docker's logging driver, a redirected file behind `logrotate`) and ship that. The mhf-outpost launcher uses `GET /health` as a liveness probe.
