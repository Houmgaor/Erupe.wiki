# Operator Tools

Erupe ships a handful of binaries behind `erupe-ce`. The release archives contain three of them (`erupe-ce`, `binsync`, `erupe-cli`); the others are built from source with `go build ./cmd/<name>/`.

| Tool | Ships in releases | Talks to | Use it for |
|------|:---:|---|---|
| `erupe-ce` | yes | — | The server itself |
| [`erupe-cli`](#erupe-cli) | yes | HTTP API | Operator commands from a terminal or script |
| [`binsync`](#binsync) | yes | HTTP + disk | Downloading quest/scenario/road data |
| [`saveutil`](#saveutil) | no | PostgreSQL | Save backups and transfers |
| [`patchtree`](#patchtree) | no | disk | Manifest for a self-hosted game-file tree |
| [`questconv`](#questconv) | no | disk | Curating the data `binsync` serves |

Developer-only binaries (`protbot`, `replay`, `positiontap`) are on [Developer Tooling](Developer-Tooling). For metrics and the live event stream, see [API Reference](API-Reference#live-updates-metrics-discord).

## `erupe-cli`

A thin client for the [HTTP API](API-Reference). It never touches PostgreSQL and never speaks the game protocol: everything goes through `/v2/*` with an operator token, so the server stays the single source of truth.

```bash
erupe-cli login --username admin            # prompts nothing: use $ERUPE_PASSWORD or --password
erupe-cli status                            # API health and version
erupe-cli players                           # who is connected, and where
erupe-cli ravi status                       # Raviente state per channel
erupe-cli ravi start [--channel 54001]      # omit --channel to pick the busiest
erupe-cli ravi stop [--channel 54001] [--force]

erupe-cli users --q rathalos                 # find an account
erupe-cli op 42 on                           # grant operator rights
erupe-cli rights 42 254                      # set the in-game rights mask
erupe-cli ban 42 [--expires 2027-01-01T00:00:00Z]
erupe-cli unban 42

erupe-cli notice add --body "Maintenance at 18:00"
erupe-cli distribution add --items 123:1,456:2
erupe-cli event start festa
erupe-cli content reload

erupe-cli kick 42 --reason "stuck in a wall"   # disconnect, not a ban
erupe-cli reload-stage hs_l0u1                  # fix an invisible player
erupe-cli course 7 --name NBoost                # or --off
erupe-cli keyquest 42 --kqf <32 hex>            # disabled unless SessionActions.AllowKeyQuest
erupe-cli teleport 42 --stage hs_l0u1           # disabled unless SessionActions.AllowTeleport
erupe-cli audit --limit 20
erupe-cli help
```

Global flags: `--server URL`, `--token TOKEN`, `--json` (machine-readable output). They may follow positional arguments (`erupe-cli op 42 on --server URL`). Settings are resolved in this order:

| Setting | Order of precedence |
|---------|---------------------|
| Token | `--token` → `ERUPE_API_TOKEN` → config file |
| Server | `--server` → `ERUPE_SERVER` → config file → `http://localhost:8080` |
| Password (login only) | `--password` → `ERUPE_PASSWORD` |

`login` saves the token to `$ERUPE_CLI_CONFIG`, else `erupe/cli.json` inside the OS user config directory (`$XDG_CONFIG_HOME`, or `~/.config` by default; `erupe-cli.json` in the working directory if that cannot be determined). The account must have `users.op = true`; see [the first operator](Server-Operations#config-editor-admin).

Typical use is a cron job or a shell alias on the server host: `erupe-cli players | grep -c .` to count players, or `erupe-cli ravi status` as a healthcheck before a siege.

### API keys: give scripts their own credential

A session token from `login` is a **game login**: it lives until it expires, cannot be restricted, and revoking it logs the account out. For a cron job, a dashboard or a Discord bot, issue an **API key** instead. It is a separate credential, limited to scopes, revocable on the spot, and recorded in the audit trail.

```bash
erupe-cli key create --name monitoring --scope read:players
# Created key 3 (monitoring) with scopes read:players.
# Token (shown once, store it now):
#   erupe_3f9a…
export ERUPE_API_TOKEN=erupe_3f9a…
erupe-cli players --json
erupe-cli key list            # id, name, prefix, scopes, last use
erupe-cli key revoke 3        # the next request with it gets 401
```

The token is shown **once**. The server keeps only its SHA-256 hash, so a lost token is replaced, not recovered.

| Scope | Grants |
|-------|--------|
| `read:players` | Read the player list and Raviente state. No admin rights needed: the right scope for monitoring. |
| `admin:events` | List, start and stop events |
| `admin:raviente` | Start and stop the Great Slaying |
| `admin:content` | Reload content files, edit shops and event-quest rotation |
| `admin:users` | Accounts, bans, notices, distributions, config, other API keys, the audit trail |

Two rules apply on top of scopes:

- **A key never grants more than its owner.** An `admin:` scope still requires `users.op` on the owner's account, so demoting an operator disables their keys without deleting them.
- **A key can only see and revoke itself.** Another operator's key id answers 404, not 403, so key ids cannot be enumerated.

### Session actions

The live-player commands mirror the in-game ones: `reload-stage` is `!reload` applied to a whole stage, `course` is `!course`, `keyquest` is `!kqf set`, `teleport` is `!tele`. `kick` has no in-game equivalent and is a plain **disconnect**: nothing is written to the database and the player reconnects at once. To keep someone out, use `erupe-cli ban`.

Two of them are off by default, like their in-game twins, because a wrong value desynchronises a save (`AllowKeyQuest`) or moves a player without a load screen (`AllowTeleport`). They also need the `admin:users` scope, so a monitoring key can call `kick` and `reload-stage` but never reach them. See [the admin API](API-Reference#session-actions).

### Mail and language

```bash
erupe-cli mail --all \
  --subject '{"en": "Maintenance", "jp": "メンテナンス"}' \
  --body '{"en": "Back in one hour.", "jp": "1時間後に再開します。"}'
erupe-cli mail --to 12,34 --subject "Server restart" --body "Tonight at 02:00."
erupe-cli mail --user 7 --subject "Welcome back" --body "Your save was restored."

erupe-cli lang 42 fr        # the same preference !lang writes
erupe-cli lang 42 --clear   # back to the server default
```

- `--to`, `--user` or `--all`: one only. Deleted characters never receive mail.
- A JSON language map is resolved **per recipient** at send time, from their account's language. A language you did not translate falls back to **English**, not Japanese, unless the player reads Japanese.
- The subject shows **15 bytes** in the mailbox, about seven Japanese characters. Longer is refused with an explanation rather than silently cut.
- At most 5,000 recipients per send; a larger broadcast is done in batches. If a send stops partway, the error says how many were sent.

See [Localization](Localization#sending-mail-in-a-players-language) for why the fallback is English and what the wire allows.

### Savedata snapshots

```bash
erupe-cli snapshots list 42                          # what the server kept for a character
erupe-cli snapshots get 42 7 -o 42-7.bin             # the compressed blob, as stored
erupe-cli snapshots restore 42 7 --yes               # put it back
```

- `restore` **refuses** without `--yes`: it overwrites a player's save. The character must be logged out (a connected client would overwrite the restore on its next save).
- The state being replaced is captured as a new snapshot before anything is written, so undoing a restore is one more restore. The command prints the snapshot to use.
- Restoring also brings back the house data and the character fields the save writes, not only `savedata`.
- `list` shows the HR/GR at snapshot time and whether a house row was captured; that is how you pick the right one.

See [Savedata snapshots](Server-Operations#savedata-snapshots) for the cadence and retention rules.

### Shops and event quests

The two operator jobs that used to need a `psql` session now have endpoints and CLI commands.

```bash
erupe-cli shop list 8/1                                   # a shop tab, cheapest first
erupe-cli shop add 8/1 --id 123456 --item 501 --cost 300
erupe-cli shop set 8/1 --id 123456 --cost 250             # only what you pass changes
erupe-cli shop delete 8/1 --id 123456

erupe-cli eventquest list
erupe-cli eventquest set --id 4 --active 7 --inactive 0   # one row's schedule
erupe-cli eventquest reset --at 2026-12-15T00:00:00Z       # the whole rotation from that instant
```

- A shop tab shows at most **256 rows** in game. `shop list` prints every row and warns when there are more, because the extra ones are simply not visible to players; move a listing to another tab or raise its cost rather than wonder why it does not appear.
- `--cost`, `--item`, `--quantity` and `--level` only send what you pass, so `shop set --id N --cost 250` leaves the rest alone. But `shop add` writes **all** the fields, so an omitted one takes its default: pass `--cost` and `--item` at least, then `set` the rest.
- The row id is the item hash the client knows and remembers purchase counts against. Erupe never generates one and never lets you change it.

Edits are live at once: shop rows are read per request. Event-quest edits are visible to the client on its next quest-list refresh.

### Discord administration

The bot can run a few operator commands from Discord, if you give it its own credential:

```json
"Discord": {
  "Enabled": true,
  "BotToken": "…",
  "AdminAPIKey": "erupe_…",
  "AdminRoleIDs": ["123456789012345678"]
}
```

Create the key with the scopes you want the commands to have:

```bash
erupe-cli key create --name discord --scope read:players --scope admin:raviente --scope admin:events
```

- `/status`, `/players` need `read:players`; `/ravi-start`, `/ravi-stop` need `admin:raviente`; `/event-start`, `/event-stop` need `admin:events`.
- `AdminAPIURL` is only needed when the API is **not** in the channelserver process; otherwise it defaults to `http://127.0.0.1:<API.Port>`.
- `AdminRoleIDs` is the human check: **empty means nobody**, so a leaked key is not enough on its own.
- Commands are registered with Discord only when `AdminAPIKey` is set, so an existing bot does not suddenly grow admin commands.

Every action goes through the HTTP API with that key, so it shows up in the audit trail under the key's id.

### Audit trail

Every operator mutation is written to the `admin_audit` table with the account, the API key used (empty for a session token), the action, a short target and the client address. `erupe-cli audit` reads it back, newest first:

```bash
erupe-cli audit --limit 20
erupe-cli audit --actor 1 --json
```

Revoking a key keeps its history: the audit rows survive with the key reference cleared.


## `binsync`

Downloads quest, scenario and Hunting Road JSON from a remote manifest into `BinPath`. Each file is checked twice before it replaces anything: its SHA-256 against the manifest, then its content through the same compiler Erupe uses at load time (`quests/*.json`, `scenarios/*.json`, `rengoku_data.json`). Anything else is refused rather than installed blind, and the file is written atomically. It is the headless counterpart of the setup wizard's **Sync Now** button — for scripted installs, Docker, and re-syncing as quest data receives corrections. Local JSON files not named in the manifest are reported as orphans but never deleted, since they may be hand-authored.

```bash
binsync --config config.json
binsync --manifest-url https://data.example.org/erupe/manifest.json --bin-path game-data
```

| Flag | Meaning |
|------|---------|
| `--config` | `config.json` to read (default `config.json`); flags below override it |
| `--manifest-url` | Overrides `BinSync.ManifestURL` |
| `--bin-path` | Overrides `BinPath`; auto-detected otherwise (same `bin` → `game-data` resolution as the server) |

`BinSync.Enabled` must be true for the wizard to offer the step. The manifest format, hashing and atomic install rules are in [`docs/binsync-format.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/binsync-format.md). Re-running is safe and cheap: unchanged files are skipped.

## `saveutil`

Direct PostgreSQL access for save data — no server needed, so it works while Erupe is down. The player-facing equivalent is [self-service transfer](Server-Operations#transferring-a-character-to-another-server).

```bash
go build -o saveutil ./cmd/saveutil/

saveutil export        --config config.json --char-id 42 [--output char42.json]
saveutil import        --config config.json --char-id 42 --file char42.json
saveutil grant-import  --config config.json --char-id 42 [--ttl 24h]
saveutil revoke-import --config config.json --char-id 42
```

| Command | What it does |
|---------|--------------|
| `export` | Prints (or writes) the character row as `{"character": {...}}`, blobs in base64. Same shape as `GET /v2/characters/{id}/export` minus the manifest |
| `import` | Writes the save blobs onto a character **unconditionally** — no token, no ownership check. The bypass for a character the player cannot transfer normally |
| `grant-import` | Mints a one-time import token, for players who should not issue their own (`SavedataExport.Enabled` off) |
| `revoke-import` | Cancels a pending token |

`import` recomputes the savedata hash, so the character loads cleanly afterwards. It does not check the blob against the export's hash — that check lives in the HTTP endpoint. Prefer `grant-import` over `import` when the destination is reachable: it keeps the ownership guarantee.

## `patchtree`

Generates and inspects the manifest for a game-file tree. Only needed when you host the tree on a **separate** web server; with `API.PatchTree.Enabled`, Erupe does this itself on startup.

```bash
go build -o patchtree ./cmd/patchtree/

patchtree gen  --root /var/www/patch     # writes <root>/key.txt
patchtree list --root /var/www/patch     # prints the manifest to stdout
```

`--root` holds `mhfdat/{exe,dat}`. See [Client Distribution → Hosting the patch tree](Client-Distribution#hosting-the-patch-tree) for the layout and the nginx example.

## `questconv`

Producer-side counterpart to `binsync`: converts retail `.bin` quests and scenarios to JSON and builds the manifest `binsync` consumes. For whoever curates the shared data set, not for ordinary server operators.

```bash
go build -o questconv ./cmd/questconv/

questconv export   --bin-path game-data --out export/ [--verify]
questconv manifest --dir export/ --out export/manifest.json
```

`--verify` recompiles each exported file and diffs it against the original binary, warning on any mismatch — run it before publishing a new data set. Format reference in [`docs/quest-file-format.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/quest-file-format.md).

## Building them

From `server/Erupe`:

```bash
go build -o erupe-cli ./cmd/erupe-cli/
go build -o binsync    ./cmd/binsync/
go build -o saveutil   ./cmd/saveutil/
go build -o patchtree  ./cmd/patchtree/
go build -o questconv  ./cmd/questconv/
```

The release archives are built by `.github/workflows/release.yml` on `v*` tags, for Linux and Windows amd64. The version string is injected at build time (`-X erupe-ce/common/buildinfo.Version=…`); a `go build` from a working tree reports the development version.
