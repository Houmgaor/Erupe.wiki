# API Reference

Erupe runs an optional HTTP API (default port 8080, `API.Enabled`). It serves launchers, the web registration flow, the save transfer endpoints and the operator console. The full machine-readable contract is [`docs/openapi.yaml`](https://github.com/Houmgaor/Erupe/blob/develop/docs/openapi.yaml); this page is the map, with the access rules that matter day to day.

## Authentication

There is no JWT. `POST /v2/login` (or the legacy `POST /login`) returns a session token that is a row in `sign_sessions`; send it on every authenticated call:

```
Authorization: Bearer <token>
```

A missing or unknown token answers `401 unauthorized` everywhere. Errors always use the same envelope:

```json
{ "error": "machine_readable_code", "message": "Human readable text" }
```

Operator calls (`/v2/admin`) add one requirement: the account must have `users.op = true`, otherwise `403 forbidden`. Nothing in the API grants that first flag; see [Server Operations](Server-Operations#config-editor-admin).

The bearer credential can be either a session token from `/v2/login` or an **API key** (`erupe_…`) created with `POST /v2/admin/api-keys`. A key is limited to its scopes, and an admin scope still needs `users.op` on its owner. See [Operator Tools](Operator-Tools#api-keys-give-scripts-their-own-credential).

## Public endpoints

No token needed.

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/v2/login` | Authenticate; returns token, characters, courses, patch server |
| POST | `/v2/register` | Create an account |
| GET | `/v2/launcher` | Banners, messages and links for launcher UIs (`API.Banners`…) |
| GET | `/v2/version` | Server version and `ClientMode` |
| GET | `/v2/health` | Liveness; pings the database, `503` when it is unreachable |
| GET | `/v2/server/status` | MezFes schedule, featured weapon, active Festa/Diva |
| GET | `/v2/server/info` | `clientMode`, normalized `manifestId` (e.g. `g101`), name and version |
| GET | `/` | Landing page, when `API.LandingPage.Enabled` |
| GET | `/dashboard`, `/api/dashboard/stats` | Read-only server statistics |

### `POST /v2/login`

Request `{"username": "…", "password": "…"}`; `400 invalid_username` or `400 invalid_password` otherwise. Response (`AuthData`):

| Field | Meaning |
|-------|---------|
| `user.token`, `user.tokenId`, `user.rights` | Session token (the Bearer token), its ID, course bitfield |
| `currentTs`, `expiryTs`, `entranceCount` | Clock and return expiry sent to the client |
| `characters` | The account's characters (`id`, `name`, `hr`, `gr`, …) |
| `courses`, `mezFes`, `patchServer`, `notices` | Launcher-side decorations |

## Character endpoints

Bearer token required. Every character call is scoped to the caller's account; a character that belongs to somebody else answers exactly like one that does not exist (`404`).

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/v2/characters` | Create a character (reuses an unfinished one; 16 per account) |
| POST | `/v2/characters/{id}/delete`, DELETE `/v2/characters/{id}` | Delete a character |
| GET | `/v2/characters/{id}/export` | Download the save, see [Transferring a Character](Server-Operations#transferring-a-character-to-another-server) |
| POST | `/v2/characters/{id}/import-token` | Issue a one-time import token |
| POST | `/v2/characters/{id}/import` | Import a save with that token |

### Save transfer

`GET …/export` returns `{ "manifest": {...}, "character": {...} }`. The manifest names `format` (`erupe-save-export/1`), `clientMode`, `serverVersion`, `characterId` and `name`; the character object is the database row with `bytea` columns as base64. It requires `SavedataExport.Enabled` and is refused with:

| Status | Code | Cause |
|--------|------|-------|
| 404 | `not_found` | Unknown character, someone else's, or export disabled (`export_disabled`) |
| 409 | `character_incomplete` | The character is still being created |
| 409 | `integrity_check_failed` | The stored save fails its checksum |
| 409 | `import_pending` | An import token is pending for this character |
| 429 | `rate_limited` | More than `SavedataExport.MaxExportsPerHr` in an hour; `Retry-After` in seconds |

`POST …/import-token` returns `{ "import_token": "…", "expires_at": "…" }` (`201`), replacing any token already pending, subject to `MaxTokensPerHr`. `POST …/import` takes that token with the exported `character` object: the blob must match its `savedata_hash` (`400 integrity_check_failed` otherwise), and a token that is invalid, expired or from another account answers `403 import_denied`. The token is consumed on success.

## Operator endpoints (`/v2/admin`)

Bearer token **and** `users.op`. Every mutation is written to the audit trail (`admin_audit`) with the operator's user ID and, when a key was used, the key id.

### Accounts

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/admin/users?q=&limit=` | Search accounts |
| GET | `/v2/admin/users/{id}` | Account detail with characters |
| PATCH | `/v2/admin/users/{id}` | `{"op": bool}`, `{"rights": n}` and/or `{"language": "fr"}` (empty clears it); you cannot drop your own op |
| POST | `/v2/admin/mail` | System mail to `{"recipients": [ids]}`, `{"userId": n}` or `{"all": true}`; `subject`/`body` are strings or language maps resolved per recipient |
| POST | `/v2/admin/users/{id}/password` | `{"password": "…"}` |
| POST | `/v2/admin/users/{id}/ban` | Optional `{"expires": "<RFC 3339>"}`, permanent otherwise |
| DELETE | `/v2/admin/users/{id}/ban` | Unban |

### Savedata snapshots

`admin:users` scope, every call audited. 404 when `SavedataBackups.Enabled` is false.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/admin/characters/{id}/snapshots` | List (id, timestamp, size, HR/GR, whether a house row was captured); no blobs |
| GET | `/v2/admin/characters/{id}/snapshots/{snapshotID}` | The compressed save, byte for byte as stored; `X-Snapshot-Taken-At` header |
| POST | `/v2/admin/characters/{id}/snapshots/{snapshotID}/restore` | Write it back; 409 while the character is logged in |

See [Savedata snapshots](Server-Operations#savedata-snapshots) for what is captured, when, and how a restore is undone.

### Notices and distributions

| Method | Path | Purpose |
|--------|------|---------|
| GET / POST | `/v2/admin/notices` | Login notices after the static `LoginNotices`; `{"body", "expires"?}` |
| DELETE | `/v2/admin/notices/{id}` | Remove a notice |
| GET / POST | `/v2/admin/distributions` | Gift-box distributions; `POST` adds `items: [{itemType, itemId, quantity}]` |
| GET / DELETE | `/v2/admin/distributions/{id}` | Detail with items / delete |

### API keys and audit

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/v2/admin/api-keys` | `{"name", "scopes": [...], "expiresAt"?}`; the response carries `token` **once** |
| GET | `/v2/admin/api-keys` | The caller's keys: id, name, prefix, scopes, dates (never the token) |
| DELETE | `/v2/admin/api-keys/{id}` | Revoke; effective on the next request |
| GET | `/v2/admin/audit?limit=&actor=` | Operator mutations, newest first |

### Live updates, metrics, Discord

| Method | Path | Auth | Purpose |
|--------|------|:---:|---------|
| GET | `/v2/admin/stream?interval=5` | token, `read:players` | Server-sent events: `ready`, then a `snapshot` every interval (1–300 s) with players **and** Raviente in one frame |
| GET | `/metrics` | **none** | Prometheus text format; 404 unless `Prometheus.Enabled` |

**The stream is read with `fetch()`, not `EventSource`.** There is no `?token=` parameter: a credential in a URL lands in proxy logs, browser history and `Referer` headers. Send the normal `Authorization: Bearer` header and read the response body as a stream.

```js
const res = await fetch("/v2/admin/stream", {
  headers: { Authorization: `Bearer ${token}` },
});
const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
```

**`/metrics` takes no token**, because Prometheus cannot follow a refresh flow. Turn it on only when the API port is reachable by the scraper alone, or allow-list `/metrics` at the reverse proxy. It exports `erupe_build_info`, `erupe_uptime_seconds`, `erupe_database_up`, `erupe_players_connected`, `erupe_channels`, per-channel `erupe_channel_players` and `erupe_raviente_*`, plus an operator API latency histogram and `erupe_admin_requests_total` by status.

The Discord bot can run six of these commands (`/status`, `/players`, `/ravi-start`, `/ravi-stop`, `/event-start`, `/event-stop`) with its own scoped key; see [Operator Tools](Operator-Tools#discord-administration).

### Session actions

Explicit endpoints, never a generic "run this chat command" call, so each can be scoped and audited on its own.

| Method | Path | Purpose | Extra requirement |
|--------|------|---------|:---:|
| POST | `/v2/admin/players/{charID}/kick` | Disconnect a player. **Not a ban:** nothing is persisted, they can reconnect at once. `{"reason"}` is audited only. | — |
| POST | `/v2/admin/channels/{port}/reload` | Re-send the stage to everyone in it (`{"stageId"}`); the operator form of the in-game reload. `port` 0 = every channel. | — |
| POST | `/v2/admin/users/{id}/courses` | `{"course": "NBoost", "enabled": true}`. Course **names**, never rights bits; persisted and pushed to the live session. | — |
| PUT | `/v2/admin/characters/{id}/keyquest` | `{"kqf": "<32 hex>"}`. Changes what the client believes about its progress. | `admin:users` **and** config |
| POST | `/v2/admin/players/{charID}/teleport` | `{"stageId": "hs_l0u1"}`. The stage must already exist. | `admin:users` **and** config |

The first three accept `read:players`; the last two need `admin:users` **on top**, so a monitoring key can never rewrite progress or move a player. Each of the last two also needs its switch:

| Config | Default | Meaning |
|--------|:---:|---------|
| `SessionActions.Enabled` | `true` | Turns the whole family off (403 naming the switch). Not exempt for session tokens. |
| `SessionActions.AllowKeyQuest` | `false` | Enables the key quest override (G10+ only) |
| `SessionActions.AllowTeleport` | `false` | Enables teleportation |

Both defaults match the in-game commands, which are off for the same reasons.

Scopes are `admin:users`, `admin:events`, `admin:raviente`, `admin:content` and `read:players`. A route outside a key's scopes answers `403 forbidden`; an unknown scope at creation answers `400 unknown_scope`; an expired or revoked key answers `401` like an unknown one.

### Events, content, config

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/admin/events` | Rows of the `events` table |
| PUT | `/v2/admin/events/{type}` | Start or restart at `{"startTime"}` (default now); `type` is `festa`, `diva`, `vs` or `mezfes` |
| DELETE | `/v2/admin/events/{type}` | Stop (remove the rows) |
| POST | `/v2/admin/content/reload` | Re-apply [content files](Database-Setup#content-files) without a restart |
| GET / POST | `/v2/admin/shops/{type}/{id}` | List a shop tab, or add a row |
| PATCH / DELETE | `/v2/admin/shops/{type}/{id}/{item}` | Change or remove one shop row |
| GET | `/v2/admin/event-quests` | Every `event_quests` row |
| PATCH | `/v2/admin/event-quests/{id}` | Change one row's schedule |
| POST | `/v2/admin/event-quests/reset` | Restart the rotation for every row at `{"startTime"}` (default now) |
| GET / PATCH | `/v2/admin/config` | Read or change `config.json` ([config editor](Server-Operations#config-editor-admin)) |

Shop rows are the `shop_items` table, one row at a time from [Operator Tools](Operator-Tools#shops-and-event-quests). The row `id` is the item hash the client and the purchase counters use, so it is **given, never generated**, and cannot change once created: a taken id answers `409`, a write to an id in another tab answers `404`. A tab holds at most **256 rows the client shows** (`maxItemRows`); past that, `truncated: true` says the tail is invisible in game — the API never hides a row it was asked for.

`LoginNotices` is the one config option applied **without a restart**: a PATCH writes it through to the running server, and the editor marks it `hotReload` instead of `pending` (unsetting it means an empty list). Every other option, including those in a file edited by hand, still waits for a restart.

### Live game state

These read the channel servers in memory. They answer `503 unavailable` when the API runs without them (for example in a separate process).

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/v2/admin/players` | `{"players": [...]}`: `charId`, `name`, `stageId`, `channelId`, `channelPort`, `playtime` |
| GET | `/v2/admin/raviente` | `{"channels": [...]}`: siege state per channel (`players`, `started`, `multiplier`, …) |
| PUT / POST | `/v2/admin/raviente/start` | Start a siege on `?channel=<port>` or `{"channel": n}`, default the channel with the most sign-ups |
| DELETE / POST | `/v2/admin/raviente/stop` | Reset a siege; `force` is required while players are signed up |

Start answers `404 channel_not_found` for an unknown port and `409` when nobody signed up or the siege already runs; stop answers `409` while players are up unless forced.

## Other endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/ss/bbs/upload.php` | Screenshot upload from the game (`Screenshots.Enabled`) |
| GET | `/api/ss/bbs/{id}` | Serve a stored screenshot |
| GET | `/mhf_file.php`, `/mhfdat/{kind}/{path}` | Client patch tree, only when `API.PatchTree.Enabled`; see [Client Distribution](Client-Distribution#hosting-the-patch-tree) |

## Legacy paths

The original launcher-era paths are still served and behave like their `/v2` counterparts: `GET /launcher`, `POST /login`, `POST /register`, `POST /character/create`, `POST /character/delete`, `POST /character/export`. New integrations should use `/v2`.

## Examples

```bash
# Log in and list players from the operator API
TOKEN=$(curl -s -X POST http://localhost:8080/v2/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"…"}' | jq -r .user.token)

curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8080/v2/admin/players | jq

# Restart Diva Defense tonight at midnight JST
curl -s -X PUT http://localhost:8080/v2/admin/events/diva \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"startTime":"2026-09-19T15:00:00Z"}'
```
