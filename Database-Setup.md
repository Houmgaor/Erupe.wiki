# Database Setup

Erupe uses PostgreSQL and manages the schema itself. There is nothing to
restore or apply by hand: the binary carries its migrations and default
content, and runs them on startup.

## How the schema is managed

```
server/migrations/
├── sql/    0001_init.sql, 0002_….sql, …   schema migrations, embedded in the binary
└── seed/   *.sql                          default content, loaded once on a fresh database
```

On every start Erupe:

1. Creates the `schema_version` table if it is missing.
2. Detects a database that predates the migration system (tables present, no
   `schema_version` rows) and marks the `0001_init.sql` baseline as applied, so
   an install from before 9.2 upgrades in place.
3. Applies every `sql/NNNN_*.sql` not yet recorded in `schema_version`, in
   numerical order, each in its own transaction. A failing migration stops
   the server with the error in the log; nothing after it runs.
4. If the database was **empty** before this start, loads every `seed/*.sql`
   (shops, event quests, gacha, Festa/Diva/Tournament defaults, campaigns).
   Seeds are not tracked in `schema_version` and are not re-run on later
   starts — an existing database keeps whatever content its operator has
   curated.

The version number is simply the highest applied migration. `0001` is the
consolidated baseline (formerly the `init.sql` dump plus the `patch-schema/`
series); numbers are not necessarily contiguous.

### Fresh install

```bash
createdb -U postgres erupe      # or let the setup wizard do it
./erupe-ce                      # applies 0001…, then the seeds
```

Log lines to expect on the first run:

```
Applying migration 0001: 0001_init.sql
…
Database: Applied N migration(s), now at version V
Database: Applied 13 seed data file(s)
```

### Upgrading

Stop the server, replace the binary, start it. Pending migrations are
applied before it accepts connections. Back up first (below): migrations
can rewrite data, and there is no automatic rollback.

To see where a database stands:

```sql
SELECT version, filename, applied_at FROM schema_version ORDER BY version;
```

### Adding a migration (developers)

Create `server/migrations/sql/NNNN_short_description.sql` with the next free
number. It must be plain SQL that PostgreSQL can run in one transaction, and
should be idempotent where practical (`IF NOT EXISTS`, `ON CONFLICT`). Schema
changes belong here; **content does not** — a pricing tweak or a new shop row
shipped as a migration reaches every operator's live database and can only be
undone with another migration (see `0024`/`0026` for the cautionary example).
Default content goes in `seed/`, which only affects new installs.

## Default content (seeds)

| File | Content |
|------|---------|
| `EventQuests.sql` | Event quest rotation (~200 entries) |
| `RoadShopItems.sql` | Hunting Road shop |
| `FPointItems.sql` | Frontier Point shop |
| `OtherShops.sql` | Miscellaneous shops |
| `DivaShops.sql`, `DivaDefaults.sql` | Diva Defense shop and event defaults |
| `FestaDefaults.sql` | Festa prize tiers |
| `TournamentDefaults.sql` | Hunting Tournament defaults |
| `GachaDemo.sql` | Three example gachas (normal, step-up, box) |
| `DistributionDemo.sql` | Example gift-box distributions |
| `CampaignDemo.sql` | Example campaigns |
| `NetcafeDefaults.sql` | Net Cafe bonuses |
| `ScenarioDefaults.sql` | Scenario counter initialisation |

They are demo-quality: enough to see every system working, not a curated
live-server economy. Operators edit the tables afterwards (see
[Common Admin Operations](#common-admin-operations)); those edits survive
upgrades because seeds never re-run. To reload a seed on an existing database,
run the file with `psql` — most seeds are plain `INSERT`s without
`ON CONFLICT`, so clear the table first or expect duplicates.

## Key Tables

### Users & Characters

| Table | Purpose |
|-------|---------|
| `users` | Accounts (bcrypt password, rights bitmask, PSN ID, Discord token) |
| `characters` | Character data with ~17 bytea savedata fields |
| `sign_sessions` | Active authentication tokens |
| `bans` | Ban records with optional expiry |

### Game Content

| Table | Purpose |
|-------|---------|
| `distribution` + `distribution_items` | Gift box system (login bonuses, GM gifts) |
| `event_quests` | Event quest rotation (quest_type, quest_id, cycling timestamps) |
| `gacha_shop` + `gacha_entries` + `gacha_items` | Gacha lottery (normal, step-up, box) |
| `shop_items` | Shop inventory (cost, HR/SR/GR requirements) |
| `fpoint_items` | Frontier Point shop |
| `cafebonus` | Net Cafe time-based bonuses |
| `scenario_counter` | Scenario/cutscene unlock tracking |

### Guilds (8 tables)

| Table | Purpose |
|-------|---------|
| `guilds` | Guild info (name, leader, RP, icon, recruiting) |
| `guild_characters` | Membership and roles |
| `guild_applications` | Pending invites/applications |
| `guild_posts` | Bulletin board |
| `guild_adventures` | Guild adventure tracking |
| `guild_hunts` | Guild hunt records |
| `guild_meals` | Guild meal cooking |
| `guild_alliances` | Inter-guild alliances |

### Events

| Table | Purpose |
|-------|---------|
| `events` | Active events (type: festa/diva/vs/mezfes) |
| `festa_registrations` | Festa sign-ups |
| `festa_trials` + `festa_prizes` | Festa scores and rewards |
| `feature_weapon` | Daily featured weapon rotation |
| `tower` | Tower mode progress (TR, TRP, TSP) |
| `rengoku_score` | Rengoku survival scores |
| `kill_logs` | Monster kill tracking |

## Common Admin Operations

Most of these have an API equivalent since 9.5 — see
[Server Operations → Operator Endpoints](Server-Operations#operator-endpoints-v2admin).
The SQL remains valid for scripts and one-offs.


### Add an event quest
```sql
INSERT INTO event_quests (max_players, quest_type, quest_id, mark)
VALUES (4, 28, 23045, 2);
```
See [Enumerations](Enumerations#event-quests) for quest type and mark values.

### Create a gift distribution
```sql
INSERT INTO distribution (type, deadline, event_name, description, times_acceptable)
VALUES (1, '2099-12-31', 'Welcome Gift', 'A gift for new hunters', 1)
RETURNING id;

INSERT INTO distribution_items (distribution_id, item_type, item_id, quantity)
VALUES (<returned_id>, 7, 482, 10);
```
See [Enumerations](Enumerations#distribution-types) for type/item_type values.

### Ban a user
```sql
INSERT INTO bans (user_id, expires_at)
VALUES (<user_id>, NOW() + INTERVAL '7 days');
```

### Reset Raviente
```sql
SELECT ravireset(0);
```

### Check active sessions
```sql
SELECT u.username, s.token FROM sign_sessions s
JOIN users u ON u.id = s.user_id;
```

## Backup & Restore

### Backup

```bash
# Full backup (custom format, recommended)
pg_dump -U postgres -Fc erupe > erupe_backup.dump

# Plain SQL backup
pg_dump -U postgres erupe > erupe_backup.sql

# Compressed plain SQL
pg_dump -U postgres erupe | gzip > erupe_backup.sql.gz
```

### Restore

```bash
# From custom format
dropdb -U postgres erupe
createdb -U postgres erupe
pg_restore -U postgres -d erupe erupe_backup.dump

# From plain SQL
dropdb -U postgres erupe
createdb -U postgres erupe
psql -U postgres -d erupe -f erupe_backup.sql

# From compressed SQL
gunzip -c erupe_backup.sql.gz | psql -U postgres -d erupe
```

### Maintenance

```bash
# Reclaim space and update query planner statistics
psql -U postgres -d erupe -c "VACUUM ANALYZE;"

# Check database size
psql -U postgres -d erupe -c "SELECT pg_size_pretty(pg_database_size('erupe'));"
```

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Connection refused` | PostgreSQL not running or wrong port | Verify service is running: `systemctl status postgresql`. Check `Port` in config. |
| `password authentication failed` | Wrong password or user | Verify `Database.Password` in `config.json`. Check user exists: `psql -U postgres -c "\du"` |
| `database "erupe" does not exist` | Database not created | Run `createdb -U postgres erupe` |
| `permission denied for table` | User lacks privileges | `GRANT ALL ON ALL TABLES IN SCHEMA public TO <user>;` |
| `Database migration failed: applying NNNN_….sql` | A migration hit an error (usually a manual schema edit that conflicts with it) | Read the SQL error in the log, fix the conflicting object, restart; the migration retries |
| Server starts but shops/quests are empty | Database was not empty on first start, so seeds were skipped | Load the wanted `server/migrations/seed/*.sql` files with `psql` |
| Old install: "Detected existing database without schema_version tracking" | Expected once when upgrading from before 9.2 | Nothing to do |

## Performance Tuning

For servers with many concurrent players, consider tuning PostgreSQL:

```conf
# /etc/postgresql/*/main/postgresql.conf

shared_buffers = 2GB          # 25% of available RAM
work_mem = 16MB               # Per-operation memory
maintenance_work_mem = 512MB  # For VACUUM, CREATE INDEX
```

For high connection counts, consider [PgBouncer](https://www.pgbouncer.org/) for connection pooling. Restart PostgreSQL after changing `postgresql.conf`.
