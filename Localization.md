# Localization

Erupe serves content in five languages and lets every player pick their own. This page covers what is translated, how the choice is stored, and the one constraint that shapes everything: **the wire is Japanese-encoded, and in practice CP932 (Windows-31J)**.

Supported codes, identical everywhere: `en`, `jp`, `fr`, `es`, `zh`.

## Two layers

| Layer | Setting | Scope |
|-------|---------|-------|
| Server default | `Language` in config.json | Anything that has no per-player context (Raviente world broadcasts, setup messages) |
| Per player | `users.language`, set with `!lang` | Every reply addressed to that session |

At login, the channel session loads the player's `language`; an empty or missing value falls back to the server default, and an unknown code falls back to English. The choice is cached per session and re-read when it changes, so `!lang fr` takes effect on the next reply without reconnecting.

## What is translated

- **Chat command replies** — `!help`, `!course`, `!kqf`, `!rights`, `!tele`, errors, and so on (`lang_en.go`, `lang_fr.go`, `lang_es.go`, `lang_zh.go`, `lang_jp.go` in `server/channelserver/`).
- **Guild invite mails**, cafe and timer broadcasts, kiju prayer bead names and descriptions.
- **Quest and scenario text**, when the source JSON supplies more than one language.
- **Database content** (gacha names, campaign titles, distribution names/descriptions): a text column may hold a plain string or a language map.

Each string table is compiled into the binary; there is no runtime locale file to install.

## Adaptive text in JSON and the database

A text field where localization is supported accepts either form:

```json
"title": "Rathalos"
```

```json
"title": { "jp": "リオレウス", "en": "Rathalos", "fr": "Rathalos", "es": "Rathalos", "zh": "雄火龙" }
```

Resolution order, for a player whose language is `lang`:

1. The requested language, if present and non-empty
2. `jp` — the canonical source language of Frontier
3. `en`
4. Any other non-empty entry in the map
5. Empty string, which the client accepts as an empty text field

Bare strings keep working unchanged, so existing single-language files remain valid. When a field is a map, the stored value is the JSON object itself (see the distribution and campaign columns), and the admin API resolves it to the server language when it answers.

The same map form is accepted by [content files](Database-Setup#content-files) and by the seed JSON loader, so operators can translate shop rows, prizes and event names without touching SQL.

## Quest text and the quest cache

Quest text is compiled per language: a localized quest field is resolved with the player's language when the quest is built, and the decoded quest cache is keyed by `(questID, language)`, so two players on the same quest in different languages each get their own compiled copy. The first player to load a quest pays the compilation; the rest hit the cache.

## The encoding constraint

The game client expects **CP932** (Windows-31J, also sold as Microsoft's Code Page 932) on the wire. This is the encoding Windows games have used since the 2000s, and it is what the extension characters in Japanese item and monster names need — `①`, `ⅰ`, `髙`, `～` all have CP932 code points and no plain Shift-JIS one:

| Text | CP932 bytes | Plain Shift-JIS |
|------|-------------|-----------------|
| `①` | `87 40` | not encodable |
| `ⅰ` | `EE EF` | not encodable |
| `髙` | `EE E0` | not encodable |
| `～` | `81 60` | not encodable |

In code, the distinction is hidden: `golang.org/x/text/encoding/japanese.ShiftJIS` is **CP932 with a different name**. Its own source says so (`ShiftJIS is the Shift JIS encoding, also known as Code Page 932 and Windows-31J`), and encoding `①` through it yields `87 40`. So when the wiki, the code or a packet dump says "Shift-JIS" for MHF traffic, read it as **CP932/Windows-31J**; the two names are used interchangeably here because the repository does. Converting with a strict, non-CP932 Shift-JIS table would silently drop the very characters Japanese names rely on.

Erupe converts every outgoing string before serialization, and CP932 cannot represent accented Latin letters. Rather than dropping them, Erupe transliterates:

| Input | Sent as |
|-------|---------|
| `é`, `è`, `ê`, `ë` | `e` |
| `à`, `â`, `ä`, `å` | `a` |
| `ç` | `c` |
| `ñ` | `n` |
| `œ`, `æ` | `oe`, `ae` |
| `ß` | `ss` |
| `«`, `»` | `"` |

Kana and CJK pass through untouched (they are CP932's native range). The table covers Latin-1 and Latin Extended-A, so most European text folds cleanly; anything with no ASCII equivalent — emoji, Cyrillic, Greek — is dropped. Practically: French, German and Spanish text is **readable but unaccented** in game; do not expect `Épée` to render with its accents.

CP932, like Shift-JIS, has no single-byte é, so this happens even for UTF-8 text that arrives correctly: the fold is the last step before serialization, not a sign that the source was wrong.

## Setting the language

Players: [`!lang`](Player-Commands#lang) (show or change). Operators can also set it directly:

```sql
UPDATE users SET language = 'fr' WHERE username = 'player';
```

`NULL` means "use the server default".

## Adding a language

A new code means five things: a `lang_<code>.go` string table implementing the same `i18n` struct, an entry in `supportedLangs` (`sys_language.go`), a case in `getLangStringsFor`, the code added to the `Language` option list in `config/fields_meta.go`, and the `!lang` validator picks it up from `supportedLangs`. Until a table exists, unknown codes fall back to English, so partial work never breaks the server.

## See also

- [Erupe Configuration](Erupe-Configuration) — `Language`
- [Commands](Commands) / [Player Commands](Player-Commands#lang) — `!lang`
- `server/channelserver/localized_string.go` — the resolver and its fallback order
- `common/stringsupport/` — the CP932 conversion (`UTF8ToSJIS`, named for the older spelling) and the transliteration table
