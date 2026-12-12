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

Developer-only binaries (`protbot`, `replay`, `positiontap`) are on [Developer Tooling](Developer-Tooling).

## `erupe-cli`

A thin client for the [HTTP API](API-Reference). It never touches PostgreSQL and never speaks the game protocol: everything goes through `/v2/*` with an operator token, so the server stays the single source of truth.

```bash
erupe-cli login --username admin            # prompts nothing: use $ERUPE_PASSWORD or --password
erupe-cli status                            # API health and version
erupe-cli players                           # who is connected, and where
erupe-cli ravi status                       # Raviente state per channel
erupe-cli ravi start [--channel 54001]      # omit --channel to pick the busiest
erupe-cli ravi stop [--channel 54001] [--force]
erupe-cli help
```

Global flags: `--server URL`, `--token TOKEN`, `--json` (machine-readable output). Settings are resolved in this order:

| Setting | Order of precedence |
|---------|---------------------|
| Token | `--token` → `ERUPE_API_TOKEN` → config file |
| Server | `--server` → `ERUPE_SERVER` → config file → `http://localhost:8080` |
| Password (login only) | `--password` → `ERUPE_PASSWORD` |

`login` saves the token to `$ERUPE_CLI_CONFIG`, else `erupe/cli.json` inside the OS user config directory (`$XDG_CONFIG_HOME`, or `~/.config` by default; `erupe-cli.json` in the working directory if that cannot be determined). The account must have `users.op = true`; see [the first operator](Server-Operations#config-editor-admin).

Typical use is a cron job or a shell alias on the server host: `erupe-cli players | grep -c .` to count players, or `erupe-cli ravi status` as a healthcheck before a siege.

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
