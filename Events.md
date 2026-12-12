# Events

Server-side event systems, what each one does, and how far Erupe implements it. Event mechanics vary wildly in maturity: some are complete, some answer the client with an empty or stub reply, and some are documented reverse-engineering notes only.

Status legend: **Implemented** (players can play it), **Partial** (the loop exists, some results are placeholders), **Not exposed** (the server answers nothing usable, so it is invisible in game), **Not implemented**.

| Event | Status | Driven by |
|-------|:---:|---|
| [MezFes](#mezfes) | Partial | `GameplayOptions.MezFes*`, computed weekly |
| [Diva Defense](#diva-defense) | Implemented | `events` table (`diva`), `DebugOptions.DivaOverride` |
| [Hunter Festa](#hunter-festa) | Implemented | `events` table (`festa`), `DebugOptions.FestaOverride` |
| [Hunting Tournament](#hunting-tournament) | Partial | `tournaments` table |
| [Tower / Sky Corridor](#tower--sky-corridor) | Implemented | `tower`, guild columns |
| [Conquest War](#conquest-war) | Partial | `events` table + `EarthStatus` |
| [VS Tournament](#vs-tournament) | Partial | `events` table (`vs`) |
| [Interceptor's Base](#interceptors-base-fort-attack) | Not exposed | — |

Most cycles are restarted through the operator API rather than edited in SQL; see [API Reference → Events](API-Reference#events-content-config):

```bash
curl -s -X PUT http://localhost:8080/v2/admin/events/festa \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"startTime":"2026-09-19T15:00:00Z"}'
```

Each `PUT` replaces that event type's rows with one starting at the given time; the game derives the whole schedule (registration, hunt, reward phases) from that single row.

## MezFes

The weekly Mezeporta Festival. There is no database row: Erupe computes the current week from the clock and advertises the schedule and ticket counts to the client at sign-in (`signserver/dsgn_resp.go`) and through `GET /v2/server/status`. The save-side data (tickets held, stall state) is stored in the character's MezFes blob, `mezfes`.

| Option | Meaning | Default |
|--------|---------|---------|
| `MezFesSoloTickets` | Solo tickets advertised each week | 5 |
| `MezFesGroupTickets` | Group tickets advertised each week | 1 |
| `MezFesDuration` | Seconds the festival lasts, counted back from Monday 00:00 | 172800 |
| `MezFesSwitchMinigame` | Swaps Volpakkun Together for Tokotoko Partnya | false |

These values are **declarative**: they tell the client what this week's festival advertises, but no handler grants the tickets or scores the minigames — progression lives entirely in the `mezfes` blob the client saves, so whatever a player does there is kept as-is. The status endpoint lists eight stalls in a fixed order. A MezFes world (`Type: 6` in `Entrance.Entries`) is hidden on `ClientMode` Z1 and below.

## Diva Defense

A cooperative defence event. Its state is a row in the `events` table with `event_type = 'diva'`; restart it with `PUT /v2/admin/events/diva`. `DebugOptions.DivaOverride` forces a phase regardless of the table (`1`–`3` a phase, `0` inactive, negative = no override).

## Hunter Festa

The recurring guild festival. Like Diva Defense it is driven by an `events` row (`festa`), with `DebugOptions.FestaOverride` as an override. Souls submitted by players are stored and turned into a score per guild (`FestaService.SubmitSouls`); registration, voting and reward claims are handled by `handlers_festa.go`. Festival prizes and trials live in the `festa_prizes` and `festa_trials` tables, editable through [content files](Database-Setup#content-files).

## Hunting Tournament

The official 公式狩猟大会. Tournaments are rows in `tournaments`, with cups in `tournament_cups` and shared target lists in `tournament_sub_events`. Registration, entry, quest entry and result submission are implemented.

**Partial:** the leaderboard is ordered by submission order rather than by quest clear time, and reward delivery on `AcquireTournament` is not wired to the prize tables. A fresh install ships a demo tournament starting immediately (see [Server Operations](Server-Operations#hunting-tournament)). Full notes: [`docs/hunting-tournament.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/hunting-tournament.md).

## Tower / Sky Corridor

天廊 (Tenrou). Players climb floors solo, collect gems (decorations), and guilds run the Tenrouirai mission. This one **is implemented**: `handlers_tower.go` covers tower info, posts, the guild mission, the present box and gems, with `TowerService` handling gem additions and capping the guild progress.

State lives in the `tower` table (per-character floor and progress) and in columns on `guilds`/`guild_characters` for the guild mission. Gems are stored as a string on the character and updated through `TowerRepository.UpdateGems`. Full notes: [`docs/tower.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/tower.md).

The handlers do not check `ClientMode`: the Tower answers whatever client is configured, even on Z2 and later where retail removed it from the world. In practice players only reach it on a pre-Z2 client.

## Conquest War

討伐征戦 (Seibatsu), a weekly race to level up target monsters on a per-player leaderboard. `handlers_seibattle.go` answers the client's requests — status, leaderboard reads, beat levels and ranking rewards — backed by the `events` table and the `EarthStatus`/`EarthID`/`EarthMonsters` configuration, which select the active global event and its target monsters.

**Partial:** the reward tables and some ranking reads are placeholders; treat scores as non-authoritative. Notes: [`docs/conquest-war.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/conquest-war.md).

## VS Tournament

A separated PvP-adjacent tournament driven by an `events` row of type `vs`, restartable with `PUT /v2/admin/events/vs`. Entry and quest packets are handled; the full ranking loop is not.

## Interceptor's Base (Fort Attack)

迎撃拠点, a guild fortress defended against Elder Dragons. **Not exposed:** `MsgMhfEnumerateEvent` currently replies with an empty event list, so the client never offers the event. What is known about its packets, the fort durability meter and the register-based shared state is in [`docs/fort-attack-event.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/fort-attack-event.md); implementing it starts there.

## See also

- [`docs/unimplemented.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/unimplemented.md) — every handler that is a stub or answers a fail ACK
- [Database Setup](Database-Setup) — the `events`, `festa_*`, `tournament*`, `tower` and prize tables
- [Erupe Configuration](Erupe-Configuration) — `GameplayOptions`, `EarthStatus`, `DebugOptions.*Override`
