# Erupe Config File
### General Configuration

| Variable               | Description                                                                                                         | Default      | Options                                                                               |
|------------------------|---------------------------------------------------------------------------------------------------------------------|--------------|---------------------------------------------------------------------------------------|
| Host                   | The IP or host address to allow connections from                                                                    | 127.0.0.1    |                                                                                       |
| BinPath                | Folder holding quest, scenario, Hunting Road and content files. `bin` is kept for upgrades: it resolves to `game-data/` when `bin/quests` is empty or missing, so new installs use `game-data/` | bin          |                                                                                       |
| ContentPath            | Directory of `<table>/*.json` [content files](Database-Setup#content-files) synchronised into the database on start and on `POST /v2/admin/content/reload`; empty = `<BinPath>/content`| ""           |                                                                                       |
| Language               | Default language of server-side strings (chat replies, guild invite mails, cafe/timer broadcasts). Players override it per account with `!lang`, see [Localization](Localization) | jp           | en/jp/fr/es/zh                                                                        |
| DisableShutdownCountdown | Shut down at once instead of counting down in game first (lets scripts restart unattended). Replaces the deprecated `DisableSoftCrash`, which is ignored | false | |
| ShutdownCountdownSeconds | Seconds of in-game countdown before a shutdown | 10 | |
| ShutdownDrainSeconds | Extra seconds to wait for players to disconnect before closing their sessions | 30 | |
| HideLoginNotice        | Hides the notices that appear on login, from both `LoginNotices` and the `notices` table                            | true         |                                                                                       |
| LoginNotices           | Array of MHFML-formatted login notices (see below). Notices created through the admin API are appended after these    |              |                                                                                       |
| PatchServerManifest    | Bare host (no scheme) the sign server hands to the original launcher for `/mhf_file.php`; see [Client Distribution](Client-Distribution) |              | Required for PS3 clients                                                              |
| PatchServerFile        | Bare host (no scheme) the original launcher fetches `/mhfdat/…` from; usually the same as above                       |              | Required for PS3 clients                                                              |
| DeleteOnSaveCorruption | Flags characters with corrupted savedata as deleted, can be used as punishment for cheaters                         | false        |                                                                                       |
| DisableSaveIntegrityCheck | Skips the SHA-256 check of saves at load. Only needed when importing saves from another server; prefer clearing `savedata_hash` for the one character | false | |
| ClientMode             | Changes the targeted Client Version, see [Client Versions](Client-Versions)                                          | ZZ           | S1.0 … ZZ                                                                             |
| QuestCacheExpiry       | Number of seconds decrypted Event Quest data will be cached                                                         | 300          |                                                                                       |
| CommandPrefix          | Sets the in-game Chat Command prefix                                                                                | !            |                                                                                       |
| AutoCreateAccount      | Allows users that don't exist to auto create their account from initial login                                       | true         |                                                                                       |
| DefaultCourses         | Sets the Courses that will always be enabled by their ID (added to `users.rights`)                                  | 1, 23, 24    | See [Enumerations](Enumerations#course-types)                                         |
| EarthStatus            | Enables Pallone Fest, Tower and Conquest War events                                                                 | 0            |1=Conquest 2=Conquest, 11=Pallone, 12 = Pallone Reward, 21=Tower                                                      |
| EarthID                | A random event ID                                                                                                   | 0            |                                                                                       |
| EarthMonsters          | Sets the IDs of the monsters targeted in the Conquest War                                                           | 0            |                                                                                       |
| SaveDumps.Enabled      | Enables save dumps to a folder that is set at `SaveDumps.OutputDir`                                                 | true         |                                                                                       |
| SaveDumps.RawEnabled   | Enables saving an uncompressed copy of the savedata                                                                 | false        |                                                                                       |
| SaveDumps.OutputDir    | The folder that save dumps are saved to                                                                             | save-backups |                                                                                       |
| LoopDelay              | Milliseconds each session waits between two passes of its packet loop. Lower is more responsive and costs more CPU   | 50           | min 1                                                                                  |
| SavedataExport.Enabled | Let players download their own save (`GET /v2/characters/{id}/export`) and issue an import token on another server; see [Server Operations](Server-Operations#transferring-a-character-to-another-server) | false | |
| SavedataExport.TokenTTL | Lifetime in seconds of a self-service import token                                                                 | 3600         | 60–604800                                                                              |
| SavedataExport.MaxExportsPerHr | Save downloads per account per hour (0 = unlimited)                                                         | 6            |                                                                                        |
| SavedataExport.MaxTokensPerHr | Import tokens issued per account per hour (0 = unlimited)                                                   | 6            |                                                                                        |

#### MHFML Tags (Login Notice Formatting)

Login notices use MHFML (Monster Hunter Frontier Markup Language) tags:

| Tag | Effect |
|-----|--------|
| `<BODY>` | Start new text block |
| `<BR>` | Line break |
| `<CENTER>`, `<LEFT>`, `<RIGHT>` | Text alignment |
| `<SIZE_2>` | Normal text size |
| `<SIZE_3>` | Large text size |
| `<C_4>` | Red text |
| `<C_5>` | Yellow text |
| `<C_7>` | White text |

**Example notice:**
```json
"LoginNotices": [
  "<BODY><CENTER><SIZE_3><C_4>Welcome to Our Server!<BR><BODY><LEFT><SIZE_2><C_5>Join our Discord: discord.gg/example"
]
```

### `DebugOptions` Configuration

| Variable            | Description                                                                                 | Default | Options    |
|---------------------|---------------------------------------------------------------------------------------------|---------|------------|
| CleanDB             | Deletes all data in the `users`, `characters`, `guilds` tables permanently                  | false   |            |
| MaxLauncherHR       | Always return HR7 on login to allow you to bypass World HR requirements                     | false   |            |
| LogInboundMessages  | Enables logging inbound messages to stdout                                                  | false   |            |
| LogOutboundMessages | Enables logging outbound messages to stdout                                                 | false   |            |
| LogMessageData      | Enables logging the data transferred as a hexdump                                           | false   |            |
| MaxHexdumpLength    | Maximum number of hex bytes that will be dumped to stdout                                   | 256     |            |
| DivaOverride        | Forces the Diva Defense event state: `1`–`3` a phase, `0` inactive, `< 0` no override      | -1      | -1/0/1/2/3 |
| FestaOverride       | Forces the Hunter Festival event state, same values as `DivaOverride`                       | -1      | -1/0/1/2/3 |
| TournamentOverride  | Forces the Hunting Tournament event state, same values as `DivaOverride`                    | -1      | -1/0/1/2/3 |
| DisableTokenCheck   | This disables the random token that is generated at login from being checked, very insecure | false   |            |
| QuestTools          | Enables various quest debug logs                                                            | false   |            |
| AutoQuestBackport   | Backports newer quests to servers on `ClientMode` Z1 and below                              | true    |            |
| ProxyPort           | See [rockisch/mhf-dev-proxy](https://github.com/rockisch/mhf-dev-proxy)                     | 0       |            |
| CapLink.Values      | Sets values that are checked by the game client                                             |         |            |
| CapLink.Key         | A string secure key                                                                         |         |            |
| CapLink.Host        | The host address of the CapLink API                                                         |         |            |
| CapLink.Port        | The port of the CapLink API                                                                 | 80      |            |

### `GameplayOptions` Configuration

| Variable                       | Description                                                                              | Default | Options         |
|--------------------------------|------------------------------------------------------------------------------------------|---------|-----------------|
| MinFeatureWeapons              | Minimum number of Active Feature weapons to generate daily                               | 0       |                 |
| MaxFeatureWeapons              | Maximum number of Active Feature weapons to generate daily (old name: `FeaturedWeapons`) | 1       |                 |
| MaximumNP                      | Maximum number of N Points held by a player                                              | 100000  |                 |
| MaximumRP                      | Maximum number of Ryoudan (Clan) Points held by a player                                 | 50000   |                 |
| MaximumFP                      | Maximum number of Festa Points held by a player                                          | 120000  |                 |                                                           
| TreasureHuntExpiry             | The number of seconds until a Clan Treasure Hunt expires                                 | 604800  |                 |
| DisableLoginBoost              | Disables the Login Boost system                                                          | false   |                 |
| DisableBoostTime               | Disables the daily NetCafe Boost Time                                                    | false   |                 |
| BoostTimeDuration              | The number of seconds NetCafe Boost Time lasts for                                       | 7200    |                 |
| ClanMealDuration               | The number of seconds a Clan Meal can be activated for after cooking                     | 3600    |                 |
| ClanMemberLimits               | Sets the max Clan Members after hitting Rank thresholds (Max. 100)                       | [[0,30],[3,40],[7,50],[10,60]] | [Rank, Members] |
| RPAccrualNormalSeconds         | Seconds of play outside NetCafe that award one RP                                        | 1800    |                 |
| RPAccrualCafeSeconds           | Seconds of play in NetCafe that award one RP                                             | 900     |                 |
| BonusQuestAllowance            | Number of Bonus Point Quests to allow daily                                              | 3       |                 |
| DailyQuestAllowance            | Number of Daily Quests to allow daily                                                    | 1       |                 |
| LowLatencyRaviente             | Experimental mode to instantly update global Raviente hitpoints                          | false   |                 |
| RegularRavienteMaxPlayers      | Changes the maximum players able to sign up to fight Regular Raviente (HR2)              | 8       |                 |
| ViolentRavienteMaxPlayers      | Changes the maximum players able to sign up to fight Violent Raviente (HR5)              | 8       |                 |
| BerserkRavienteMaxPlayers      | Changes the maximum players able to sign up to fight Berserk Raviente (G1)               | 32      |                 |
| ExtremeRavienteMaxPlayers      | Changes the maximum players able to sign up to fight Extreme Raviente (G1+G50 weapon)    | 32      |                 |
| SmallBerserkRavienteMaxPlayers | Changes the maximum players able to sign up to fight Small Berserk Raviente (G1)         | 8       |                 |
| GUrgentRate                    | Adjusts the rate of G Urgent quests spawning                                             | 0.10    |                 |
| GCPMultiplier                  | Adjusts the multiplier of GCP rewarded for quest completion                              | 1.00    |                 |
| HRPMultiplier                  | Adjusts the multiplier of Hunter Rank Points rewarded for quest completion               | 1.00    |                 |
| HRPMultiplierNC                | Adjusts the multiplier of Hunter Rank Points rewarded for quest completion in a NetCafe  | 1.00    |                 |
| SRPMultiplier                  | Adjusts the multiplier of Skill Rank Points rewarded for quest completion                | 1.00    |                 |
| SRPMultiplierNC                | Adjusts the multiplier of Skill Rank Points rewarded for quest completion in a NetCafe   | 1.00    |                 |
| GRPMultiplier                  | Adjusts the multiplier of G Rank Points rewarded for quest completion                    | 1.00    |                 |
| GRPMultiplierNC                | Adjusts the multiplier of G Rank Points rewarded for quest completion in a NetCafe       | 1.00    |                 |
| GSRPMultiplier                 | Adjusts the multiplier of G Skill Rank Points rewarded for quest completion              | 1.00    |                 |
| GSRPMultiplierNC               | Adjusts the multiplier of G Skill Rank Points rewarded for quest completion in a NetCafe | 1.00    |                 |
| ZennyMultiplier                | Adjusts the multiplier of Zenny rewarded for quest completion                            | 1.00    |                 |
| ZennyMultiplierNC              | Adjusts the multiplier of Zenny rewarded for quest completion in a NetCafe               | 1.00    |                 |
| GZennyMultiplier               | Adjusts the multiplier of G Zenny rewarded for quest completion                          | 1.00    |                 |
| GZennyMultiplierNC             | Adjusts the multiplier of G Zenny rewarded for quest completion in a NetCafe             | 1.00    |                 |
| MaterialMultiplier             | Adjusts the multiplier of Monster Materials rewarded for quest completion                | 1.00    |                 |
| MaterialMultiplierNC           | Adjusts the multiplier of Monster Materials rewarded for quest completion in a NetCafe   | 1.00    |                 |
| GMaterialMultiplier            | Adjusts the multiplier of G Monster Materials rewarded for quest completion              | 1.00    |                 |
| GMaterialMultiplierNC          | Adjusts the multiplier of G Monster Materials rewarded for quest completion in a NetCafe | 1.00    |                 |
| ExtraCarves                    | Grant n extra chances to carve ALL carcasses                                             | 0       |                 |
| ExtraCarvesNC                  | Grant n extra chances to carve ALL carcasses in a NetCafe                                | 0       |                 |
| GExtraCarves                   | Grant n extra chances to carve ALL G Rank carcasses                                      | 0       |                 |
| GExtraCarvesNC                 | Grant n extra chances to carve ALL G Rank carcasses in a NetCafe                         | 0       |                 |
| DisableHunterNavi              | Disables the Hunter Navi                                                                 | false   |                 |
| MezFesSoloTickets              | Number of solo tickets given weekly                                                      | 5       |                 |
| MezFesGroupTickets             | Number of group tickets given weekly                                                     | 1       |                 |
| MezFesDuration                 | The duration of MezFes in seconds (start time = end of week - duration)                  | 172800  |                 |
| MezFesSwitchMinigame           | Switches the group minigame from Volpakkun Together to Tokotoko Partnya                  | false   |                 |
| EnableKaijiEvent               | Enabled the Kaiji event in the Rasta Bar (G10 only)                                      | false   |                 |
| EnableHiganjimaEvent           | Enables the Higanjima event in the Rasta Bar                                             | false   |                 |
| EnableNierEvent                | Enables the Nier event in the Rasta Bar                                                  | false   |                 |
| DisableRoad                    | Disables the Hunting Road                                                                | false   |                 |
| SeasonOverride                 | Enables quests to use the current Season and time                                        | false   |                 |

### `API` Configuration

The REST API (default port 8080) used by mhf-outpost, web sign-up pages and save export. Endpoints are listed in [Server Operations → API Server](Server-Operations#api-server).

| Config Item         | Description                                                                                          | Default | Options |
|---------------------|------------------------------------------------------------------------------------------------------|---------|---------|
| Enabled             | Start the API server                                                                                 | true    |         |
| Port                | Listening port                                                                                       | 8080    |         |
| PatchServer         | Origin (`http://host[/subdir]`) of the game-file tree, returned as `patchServer` by `POST /v2/login` so mhf-outpost can sync; see [Client Distribution](Client-Distribution) |         | Leave empty if you host no files |
| PatchTree.Enabled   | Serve the game-file tree from the API port (`/mhf_file.php`, `/mhfdat/`) and regenerate its manifest on startup; sets `PatchServer` to `http://<Host>:<Port>` if empty | false   |         |
| PatchTree.Root      | Directory holding `mhfdat/{exe,dat}` (and the generated `key.txt`)                                   | patch   |         |
| Banners             | `[{"src", "link"}]` images shown by launcher UIs (`GET /launcher`)                                    | []      |         |
| Messages            | `[{"message", "date", "kind", "link"}]` notices shown by launcher UIs (`kind`: 0 default, 1 new)    | []      |         |
| Links               | `[{"name", "icon", "link"}]` shown by launcher UIs                                                   | []      |         |
| LandingPage.Enabled | Serve a browser landing page at `/`                                                                  | true    |         |
| LandingPage.Title   | Landing page title                                                                                   |         |         |
| LandingPage.Content | Landing page body, raw HTML allowed                                                                  |         |         |

### `Database` Configuration

PostgreSQL connection. Erupe refuses to start if it cannot reach the database with these settings.

| Config Item | Description | Default |
|-------------|-------------|---------|
| Host        | Database hostname or IP | `localhost` |
| Port        | Database port | 5432 |
| User        | Database role Erupe connects as | `postgres` |
| Password    | Password of that role. **No default**: set it, or leave it empty for trust authentication on a local socket | (empty) |
| Database    | Database name; it must already exist, see [Database Setup](Database-Setup) | `erupe` |

### `Sign` and `Channel` Configuration

| Config Item | Description | Default |
|-------------|-------------|---------|
| Sign.Enabled | Start the sign server (authentication, session creation) | true |
| Sign.Port | Sign server port; clients must be able to reach it | 53312 |
| Channel.Enabled | Start the channel servers (gameplay). Ports are the channel ports in `Entrance.Entries`, not an option of their own | true |

Turning one off is only useful when a second process handles that role on the same machine; clients need all three.

### `Entrance` Configuration

The entrance server hands clients the server list and the player's character list.

| Config Item | Description | Default |
|-------------|-------------|---------|
| Entrance.Enabled | Start the entrance server | true |
| Entrance.Port | Entrance server port | 53310 |
| Entrance.Entries | Array of `World` entries: the rows players see in the server list, each with its own channel servers | Newbie, Normal, Cities, Tavern, Return, MezFes (port 54001–54008) |

A `World` entry (`Entrance.Entries[n]`) has:

| Field | Description | Default |
|-------|-------------|---------|
| IP | Address clients connect to. Empty = `Host` | (empty) |
| Type | Server type, see [World Entries](#world-entries-configuration). `MezFes` (6) worlds are hidden on `ClientMode` Z1 and below, `Return` (5) on G6 and below | 1 |
| Season | Field kept for compatibility; the wire value may be ignored by clients, which judge activity from the reported player count | 0 |
| Recommended | Quest availability, see [Recommended](#recommended). Only sent to G1 and later clients | 0 |
| Name | Server name shown to players, encoded as CP932 for every client (see [Localization](Localization#the-encoding-constraint)) | |
| Description | Server description | |
| AllowedClientFlags | Client platforms allowed to join, see [AllowedClientFlags](#allowedclientflags) | 0 |
| Channels | Array of `{Port, MaxPlayers, Enabled}`: each channel server listens on `Port` and accepts `MaxPlayers` players; `Enabled` omitted means enabled | |

Adding a channel is just adding an entry to a world's `Channels` with a free port opened in the firewall — see [Server Operations](Server-Operations#firewall-configuration).

### `Screenshots` Configuration

The in-game screenshot BBS: the client uploads to `POST /api/ss/bbs/upload.php` and the image is served from `GET /api/ss/bbs/{id}`.

| Config Item | Description | Default |
|-------------|-------------|---------|
| Enabled | Accept screenshot uploads | true |
| Host | Host the client uploads to (the API host seen by players) | `127.0.0.1` |
| Port | Port the client uploads to (normally the API port) | 8080 |
| OutputDir | Folder screenshots are written to | `screenshots` |
| UploadQuality | JPEG quality of stored screenshots, 1–100 | 100 |

### `Capture` Configuration

Records the raw packet stream to `.mhfr` files for replay and analysis with `cmd/replay` (see [Developer Tooling](Developer-Tooling#packet-capture)). Off by default.

| Config Item | Description | Default |
|-------------|-------------|---------|
| Enabled | Record traffic to `.mhfr` files | false |
| OutputDir | Folder capture files are written to | `captures` |
| ExcludeOpcodes | Opcodes to leave out of captures (pings, positions, …) | [] |
| CaptureSign / CaptureEntrance / CaptureChannel | Record each server's sessions | true |

### `BinSync` Configuration

Lets the setup wizard and `cmd/binsync` download quest, scenario, Hunting Road and content data from a remote manifest instead of copying files by hand; see the [binsync format](https://github.com/Houmgaor/Erupe/blob/develop/docs/binsync-format.md).

| Config Item | Description | Default |
|-------------|-------------|---------|
| Enabled | Offer the sync step and allow `binsync` to run | false |
| ManifestURL | HTTP(S) URL of the remote `manifest.json` | |

### Logging
Erupe has no logging configuration: it logs to stdout with a development-format zap logger (human-readable, one line per event). To write logs to a file and rotate them, redirect stdout, e.g. with systemd (`StandardOutput=append:/var/log/erupe/erupe.log`), Docker's `--log-driver`, or `erupe-ce >> erupe.log 2>&1` behind `logrotate`.

### Discord
There is limited Discord capability in Erupe. The feature allows you to relay messages from your server into a channel.
This may be either be removed or revamped in a future version.

### Commands
There are several chat commands that can be turned on and off. Most are for admin or debugging purposes.

| Name     | command       | Description                                    | Default  | Options                                                                               |
|----------|---------------|------------------------------------------------|----------|---------------------------------------------------------------------------------------|
| Help     | help          | Shows enabled Chat Commands                    | enabled  |                                                                                       |
| Rights   | rights VALUE  | Sets the rights integer for your account       | disabled |                                                                                       |
| Teleport | tele X,Y      | Teleports the user to specific x,y coordinates | disabled |                                                                                       |
| Reload   | reload        | Reloads all users and character objects        | enabled  |                                                                                       |
| KeyQuest | kqf FLAGS     | Sets the Key Quest Flag for your character     | disabled |                                                                                       |
| Course   | course OPTION | Enables/Disables a course for your account     | enabled  | See [Enumerations](Enumerations#course-types) |
| PSN      | psn USERNAME  | Links the specified PSN to your account        | enabled  |                                                                                       |
| Discord  | discord       | Generates a token to link your Discord account | enabled  |                                                                                       |
| Ban      | ban CID TIME  | Bans an account (operators only, regardless of `Enabled`) | disabled | TIME: 1s/1m/1h/1d/1mo/1y |
| Timer    | timer         | Toggles the quest timer                        | enabled  |                                                                                       |
| Playtime | playtime      | Shows your playtime                            | enabled  |                                                                                       |
| Language | lang LANG     | Shows or changes your language preference      | enabled  | en/jp/fr/es/zh                                                                        |

### Ravi Sub Commands
| Name     | command                        | Description                   |
|----------|--------------------------------|-------------------------------|
| Raviente | ravi start                     | Starts Ravi Event             |
| Raviente | ravi cm / ravi checkmultiplier | Checks Ravi Damage Multiplier |
| Raviente | ravi ss                        | Send Sedation Support         |
| Raviente | ravi sr                        | Send Resurrection Support     |
| Raviente | ravi rs                        | Request Sedation Support      |


### World `Entries` Configuration

| Config Item        | Description                  | Options                                                    |
|--------------------|------------------------------|------------------------------------------------------------|
| Type               | Server type                  | 1=Normal, 2=Cities, 3=Newbie, 4=Tavern, 5=Return, 6=MezFes |
| Recommended        | Changes quest availability   | See below table                                            |
| AllowedClientFlags | Sets clients allowed to join | See below table                                            |

### `Recommended` 
* 0 = All quests
* 1 = Up to 2☆ Quests  
* 2 = Up to 4☆ star Quests 
* 4 = All Quests in HR (Enables G Experience Tab) 
* 5 = Only G Rank Quests 
* 6 = Minigame World

### `AllowedClientFlags`
* 0 = All clients
* 2 = Wii U
* 64 = Blank
* 512 = PC
* 4096 = PC,PS3/PS4
* 4098 = PS3/PS4
* 8258 = PS Vita
* 12288 = PC/PS3(R)

### Courses (Subscription Types)

See [Enumerations](Enumerations#course-types) for the full course type list.

Courses are stored as a bitfield in `users.rights`. Players toggle available courses with the [`!course` command](Player-Commands#course).

There are two settings involved: the `Courses` array in `config.json` lists which courses the `!course` command may toggle, and `DefaultCourses` lists the IDs every account always has, added to whatever is in `users.rights`. When an account loads, Erupe rebuilds the active course set from `rights` plus `DefaultCourses`, drops any course whose bit is not set, and adds a few derived courses the client expects (25 when NetCafe is active, 30 when N or NetCafe is active, 31 when Hiden is active). `!course` flips the bit in `users.rights` on the spot.

#### Bitfield Encoding

The bit position equals the course ID (`value = 2^ID`), matching [Enumerations](Enumerations#course-types).

| Course | ID (Bit) | Value |
|--------|----------|-------|
| Trial | 1 | 2 |
| HunterLife | 2 | 4 |
| Extra | 3 | 8 |
| ExtraB | 4 | 16 |
| Mobile | 5 | 32 |
| Premium | 6 | 64 |
| Pallone | 7 | 128 |
| Assist | 8 | 256 |
| N | 9 | 512 |
| Hiden | 10 | 1024 |
| HunterSupport | 11 | 2048 |
| NBoost | 12 | 4096 |
| NetCafe | 26 | 67108864 |
| HLRenewing | 27 | 134217728 |
| EXRenewing | 28 | 268435456 |

Add values together for combinations. Example: HunterLife + Extra + NetCafe = 4 + 8 + 67108864 = **67108876**.

#### Manual Database Override

`users.rights` is the source of truth: write the sum of the bits you want, and add `DefaultCourses` on top (those are always available, bits or not).

```sql
-- Trial + HunterLife + Extra + ExtraB + Mobile + Premium + Pallone (128+64+32+16+8+4+2 = 254)
UPDATE users SET rights = 254 WHERE username = 'player';

-- HunterLife + Extra + NetCafe (4 + 8 + 67108864)
UPDATE users SET rights = 67108876 WHERE username = 'player';
```

The default `rights` for a new account is 12 (HunterLife + Extra). A few values are derived at load and should not be stored: 25, 30 and 31 are added by Erupe itself (see above), and 20–24 are internal flags, not subscriptions.

#### Example Configs

**Open server (all courses available):**
```json
"DefaultCourses": [1, 2, 3, 4, 5, 6, 7, 8, 9, 23, 24]
```

**Restricted server (core only):**
```json
"DefaultCourses": [1, 2, 23, 24]
```

**Free-to-play (NetCafe only):**
```json
"DefaultCourses": [9, 23, 24]
```

# Database Configuration Schemas
The following can be edited via the database for gameplay customization.
- Distributions
- Certain Shop Types (5/6/7/8/10)
- Event Quests
- Frontier Point Items
- Festival
- Gacha
- Net-Cafe
- [Scenarios](Scenarios)

There are examples of these in `server/migrations/seed/`, loaded automatically on a fresh database (see [Database Setup](Database-Setup#default-content-seeds)).

# Production Security Checklist

Before running a public-facing server, verify:

- [ ] `DebugOptions.CleanDB: false` — prevents wiping the database on startup
- [ ] `DebugOptions.DisableTokenCheck: false` — enables session token validation
- [ ] `DebugOptions.MaxLauncherHR: false` — prevents bypassing HR requirements
- [ ] `AutoCreateAccount: false` — require manual account creation (or use the API)
- [ ] Strong `Database.Password` set (not blank, not default)
- [ ] `Rights` command disabled in `Commands` array (or restricted to operators)
- [ ] `KeyQuest` command disabled (unless intentional)
- [ ] Note that `Ban`, `Rights`, `Teleport` and `KeyQuest` are operator-only: they check `users.op`, so `Enabled: true` exposes them to operators, never to players
- [ ] `SavedataExport.Enabled: false` unless players must move characters between servers; if enabled, keep `MaxExportsPerHr`/`MaxTokensPerHr` low
- [ ] Firewall configured for only necessary ports (see [Server Operations](Server-Operations#firewall-configuration))
- [ ] Database not exposed publicly (bind PostgreSQL to `localhost` or internal network)
- [ ] Server output collected (journald, Docker logging driver…) for monitoring and incident response
- [ ] `SaveDumps.Enabled: true` for character backup recovery