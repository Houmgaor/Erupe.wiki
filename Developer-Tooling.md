# Developer Tooling

Tools for working on Erupe itself: a protocol bot, packet capture, replay and a position logger. None of them ships in a release; build them from `server/Erupe` with `go build ./cmd/<name>/`. Operator tools (`erupe-cli`, `saveutil`, `binsync`…) are on [Operator Tools](Operator-Tools).

| Tool | What it does |
|------|--------------|
| [`protbot`](#protbot) | Headless client that drives sign → entrance → channel |
| [Packet capture](#packet-capture) | Records live traffic to `.mhfr` files |
| [`replay`](#replay) | Reads `.mhfr` files: text, JSON, statistics, replay |
| [`positiontap`](#positiontap) | MITM proxy logging player positions |

## `protbot`

A headless MHF client implementing the whole three-server flow. It is the quickest way to prove the server works without a game client: it logs in, enters the world, picks a character and sends the packets for each action.

```bash
go build -o protbot ./cmd/protbot/

protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action login
protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action lobby
protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action session
protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action chat --message "Hello"
protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action quests
protbot --sign-addr 127.0.0.1:53312 --user test --pass test --action gacha --gacha-id 1 --roll-type 0
```

| Flag | Meaning |
|------|---------|
| `--sign-addr` | Sign server address (default `127.0.0.1:53312`) |
| `--user`, `--pass` | Account credentials (required) |
| `--action` | `login`, `lobby`, `session`, `chat`, `quests`, `achievement`, `boost`, `gacha`, `rengoku` |
| `--message` | Chat text, for `--action chat` |
| `--gacha-id`, `--roll-type`, `--gacha-type` | For `--action gacha`; `--roll-type` 0 = single, 1 = ten-pull |
| `--roll` | Actually perform a **paid** roll; without it the bot only inspects the gacha state |

`protbot` shares Erupe's `common/` and `network/crypto` packages but carries its own `conn/` to stay independent of the server config. Its tests in `cmd/protbot/` double as protocol examples.

## Packet capture

With `Capture.Enabled` (see [configuration](Erupe-Configuration#capture-configuration)), every session's raw stream is recorded to `<Capture.OutputDir>/<server>_<date>_<address>.mhfr` — by default `captures/`, e.g. `channel_20261212_140311_10.0.0.5-54321.mhfr`. Each server role can be toggled separately (`CaptureSign`, `CaptureEntrance`, `CaptureChannel`), and `ExcludeOpcodes` keeps noisy packets (pings, positions) out of the file.

`.mhfr` is Erupe's own container (`network/pcap`): a 32-byte header with the `MHFR` magic and a format version, a padded metadata block (512 bytes minimum) holding session details such as character and user IDs, then one record per packet with its direction and timestamp. The padding allows metadata to be patched in place once the login reveals who the session belongs to.

Captures hold **decrypted** game traffic, including chat and credentials on the sign server: treat them as sensitive and keep `Capture.Enabled` off on a public server.

## `replay`

Inspects and replays `.mhfr` files.

```bash
go build -o replay ./cmd/replay/

replay --capture file.mhfr --mode dump      # human-readable text
replay --capture file.mhfr --mode json      # JSON export
replay --capture file.mhfr --mode stats     # opcode histogram, duration, counts
replay --capture file.mhfr --mode replay --target 127.0.0.1:54001
```

| Flag | Meaning |
|------|---------|
| `--capture` | Path to the `.mhfr` file (required) |
| `--mode` | `dump` (default), `json`, `stats`, `replay` |
| `--target` | `host:port` for `--mode replay` |
| `--speed` | Replay speed multiplier (default 1.0) |
| `--no-auth` | Skip auth-token patching; needs `DisableTokenCheck` on the target |

`stats` is the fastest way to see what a bug report actually contained: it lists the opcode histogram and the session's duration. Only `--no-auth` replay is currently supported, so a replay target must run with `DebugOptions.DisableTokenCheck`.

## `positiontap`

A man-in-the-middle proxy for the **channel** stream. It terminates the Blowfish crypto on both legs in memory, decodes `MSG_SYS_POSITION_OBJECT` (`0x42`) and the player-state payload in `MSG_SYS_CAST_BINARY` (`0x18`, sub-type 0), and forwards every packet untouched to the real channel server.

```bash
go build -o positiontap ./cmd/positiontap/

./positiontap -listen 127.0.0.1:54001 \
              -upstream frontier.example.org:54001 \
              -out positions.jsonl
```

Then point the client at `-listen` instead of the real channel. Each captured sample is one JSON line:

```json
{"t":"2026-12-12T14:03:11Z","dir":"s2c","source":"POSITION_OBJECT","obj_id":12345,"x":12.5,"y":0.0,"z":-3.25}
```

`source` is `POSITION_OBJECT` (with `obj_id`, the server-side object ID) or `PLAYER_STATE` (with `char_id`). The output is made for physics and collision work: it gives real trajectories, with the server unchanged.

## Related documentation in the repository

| Document | Topic |
|----------|-------|
| `docs/quest-file-format.md` | Quest `.bin` layout and the JSON sections |
| `docs/scenario-format.md` | Scenario `.bin` layout, chunks and JSON flags |
| `docs/binsync-format.md` | Manifest format for `binsync`/`questconv` |
| `docs/unimplemented.md` | Handlers that answer with a stub or fail ACK |
| `docs/tower.md`, `docs/conquest-war.md`, `docs/hunting-tournament.md`, `docs/fort-attack-event.md` | Event mechanics |
| `docs/reorg-proposals.md` | Proposed package restructuring |

Packet framing and crypto are documented in `network/` itself: `network/crypt_conn.go`, `network/crypto/`, `network/packetid.go` and one file per packet in `network/mhfpacket/`.
