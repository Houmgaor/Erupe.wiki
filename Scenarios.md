# Scenarios

Story and cutscene scenarios. This page documents how Erupe finds and serves them, then lists the retail catalogue by category.

> **Provenance:** titles, dates and scenario IDs come from retail data and cannot be checked against the server. What *can* be checked: the server names categories **0, 1, 3, 6 and 7** only. The shipped `scenario_counter` seed nonetheless contains rows for categories **4 (15 rows) and 5 (27 rows)** — the client displays whatever is in that table, so those categories work, they are simply unknown to the server's own comments and get no "item exchange" flag. One seed row is suspicious and worth reviewing before relying on it: `scenario_id 0, category_id 4`, which would point at the Basic scenario 17.

## How a scenario is found

When the client asks for a scenario, Erupe builds the file name from the request's identifiers:

`<BinPath>/scenarios/<CategoryID>_0_0_0_S<MainID>_T<Flags>_C<ChapterID>`

It tries `.bin` first, then `.json`. Both work: `.bin` is what the retail client ships, `.json` is the human-editable form (see [JSON format](#json-format)).

## Which scenarios the client offers

The in-game list is **not** built from the files on disk: it comes from the `scenario_counter` table (`scenario_id`, `category_id`). Erupe answers `MsgMhfInfoScenarioCounter` with those rows, and **trims the list to 128 entries**. A scenario file that is not listed there is never offered; a listed one whose file is missing will fail when selected.

The "item exchange" flag the client shows is not stored: Erupe derives it from the category, marking 3, 6 and 7 as exchanges and everything else as not.

`scenario_counter` can be maintained as a [content file](Database-Setup#content-files), which avoids SQL:

```bash
mkdir -p game-data/content/scenario_counter
# one JSON file per scope, rows keyed by scenario id
```

## JSON format

Scenarios convert losslessly to JSON and back, keeping the sub-header chunks, UTF‑8 strings (flags 0x01/0x02), inline episode listings (0x08) and JKR-compressed chunks as opaque base64 blobs (0x10/0x20). Format reference: [`docs/scenario-format.md`](https://github.com/Houmgaor/Erupe/blob/develop/docs/scenario-format.md).

## What the categories actually are

The retail client has two scenario families, and Erupe's categories map onto them ([ja.wikipedia](https://ja.wikipedia.org/wiki/モンスターハンター_フロンティア_オンライン), sections シリーズクエスト and ストーリークエスト):

| Retail family | Introduced | Erupe categories | What it is |
|---------------|-----------|------------------|------------|
| シリーズクエスト (series quests), from the receptionist NPC | **Forward.2** (28 September 2011) | 0 Basic, 1 Veteran (and the item-exchange rows 3/6/7 belong to it) | Deliveries and hunts that advance a short chain. The **Basic** series is always available and teaches the game; the **Veteran** series was released as timed events with unique rewards. |
| ストーリークエスト (story quests), at the Prayer Tree Spring | **G3** (16 October 2013) | 4 (Diva main), 5 (Diva side) | The Diva storyline, with cutscenes. |

So a Basic or Veteran row dated before **28 September 2011** is wrong, and a Diva row dated before **16 October 2013** is wrong.

## Dates: what to trust

The **scenario IDs and titles** are the useful part of this catalogue: they come from retail data, and the IDs match the shipped `scenario_counter` seed.

The **dates** have not been matched to a surviving source. Beyond the introduction dates above, keep two rules in mind:

- `2099/12/31` means "no end": the scenario stayed available until service closure on 18 December 2019, not that such a date was ever configured.
- Rows that are out of chronological order against the introduction of their family are wrong. If a date above looks out of place, it probably is; correcting one against the [official chronology](https://web.archive.org/web/20191221122142/https://www.mhf-z.jp/archive) is the preferred fix. Nothing better than "indicative" can be promised for the rest.

## Scenario Types

| Type | ID | Item exchange |
|------|:--:|:--:|
| Basic / Beginner Quests | 0 | |
| Veteran Quests | 1 | |
| Other Item Exchanges | 3 | yes |
| Diva Main Story | 4 | not in server code, seeded anyway |
| Diva Side Story | 5 | not in server code, seeded anyway |
| Pallone Item Exchanges | 6 | yes |
| Diva Item Exchanges | 7 | yes |

# Basic/Beginner Quests
Title                         | Start      | End        | Scenario ID
------------------------------|------------|------------|------------
初心者ハンター快進撃！              | 2011/09/28 | 2099/12/31 | 17
# Veteran Quests 
## Monster Hunter Frontier Forward Era Scenarios
Title                         | Start      | End        | Scenario ID
------------------------------|------------|------------|------------
その夢、露の如く              | 28/09/2011 | 26/10/2011 | 43
ミズキと芳香の枝                   | 26/10/2011 | 16/11/2011 | 5
ディスカバリーリポート                   | 16/11/2011 | 07/12/2011 | 6
智臨迷宮                      | 07/12/2011 | 04/01/2012 | 7
甲殻ダッシュ！                     | 05/12/2012 | 26/12/2012 | 8
ミズキと共鳴の箱                   | 01/02/2012 | 29/02/2012 | 9
創生と流転の姫君                | 29/02/2012 | 21/03/2012 | 10
Beyond   The Sky              | 21/03/2012 | 18/04/2012 | 11
赤いねこと金のさかな                  | 18/04/2012 | 09/05/2012 | 12
２人でバラエティー入魂！(合計70魂)     | 09/05/2012 | 16/05/2012 | 14
４人でバラエティー入魂！(合計99魂)     | 12/04/2017 | 19/04/2017 | 13
ミズキとさすらいの彫刻家               | 23/05/2012 | 13/06/2012 | 16
レインボーリサーチ                     | 13/06/2012 | 04/07/2012 | 17
紫雲のより糸          | 04/07/2012 | 18/07/2012 |18
バラエティー入魂(合計80魂)          | 18/07/2012 | 25/07/2012 | 19
ちょっぴり素敵なお手伝い              | 25/07/2012 | 15/08/2012 | 21
超竜戦隊ハンターファイブ              | 15/08/2012 | 05/09/2012 | 22
目指せ剛種！秘密の大特訓         | 29/08/2012 | 19/09/2012 | 23
家具屋と剛力モンスター              | 05/09/2012 | 26/09/2012 |24
採掘師と希少鉱石               | 20/02/2013 | 13/03/2013 | 27

## Monster Hunter Frontier G Era Scenarios

Title                         | Start      | End        | Scenario ID
------------------------------|------------|------------|------------
ミズキの集中トレーニング                | 10/07/2013 | 14/08/2013 | 25
教官の凄腕トレーニング               | 10/07/2013 | 14/08/2013 | 26
爆破の先に続く道                 | 07/11/2012 | 05/12/2012 | 28
続！甲殻ダッシュ！！                 | 05/12/2012 | 26/12/2012 | 29
ミズキのハンター養成所？               | 26/12/2012 | 23/01/2013 | 30
小さな友と結んだ絆                 | 23/01/2013 | 20/02/2013 | 31
甘いお菓子に想いを添えて             | 13/03/2013 | 10/04/2013 | 32
風に乗せて捧ぐ歌                  | 17/04/2013 | 15/05/2013 | 34
春の陽気と安眠のヒケツ              | 15/05/2013 | 05/06/2013 | 35
想い出の香り                     | 05/06/2013 | 10/07/2013 | 36
メゼポルタリゾート                     | 14/08/2013 | 11/09/2013 | 37
家具屋と剛力モンスター              | 18/09/2013 | 16/10/2013 | ??
ミズキと黒の団長                   | 30/04/2014 | 25/06/2014 | 38
イルマリスのヘビィロテ                   | 25/06/2014 | 01/10/2014 | 39
ミズキと謎の手紙                   | 15/07/2015 | 02/09/2015 | 41
ミズキと水着～討伐三味！～           | 19/08/2015 | 02/09/2015 | 42
ミズキとメガ個体調査！               | 01/04/2016 | 01/04/2016 | 46
ミズキと異国の設計図               | 03/07/2019 | 04/09/2019 | 47
ミズキの討伐マラソン！                 | 31/08/2016 | 07/09/2016 | 48

## Monster Hunter Frontier Z Era Scenarios

Title                         | Start      | End        | Scenario ID
------------------------------|------------|------------|------------
ミズキとＧ級バラエティー入魂！(合計200魂) | 12/04/2017 | 19/04/2017 | 49
メゼポルタ10年の軌跡                | 12/07/2017 | 09/08/2017 | 58
百鬼夜行   狩り憑くせ！怪異譚【山】 | 09/08/2017 | 06/09/2017 | 59
百鬼夜行   狩り憑くせ！怪異譚【川】 | 12/08/2017 | 06/09/2017 | 60
百鬼夜行   狩り憑くせ！怪異譚【雲】 | 15/08/2017 | 06/09/2017 | 61
ミズキの討伐マラソン！リターンズ            | 13/09/2017 | 20/09/2017 | 62
ミズキの不思議な運動会             | 04/10/2017 | 11/10/2017 | 63
受付嬢達の思い出                | 17/07/2019 | 04/09/2019 | 64
旧・怪異譚【山/川/雲】           | 08/08/2018 | 05/09/2018 | 66
旧・怪異譚【雨】                 | 15/08/2018 | 05/09/2018 | 67
旧・怪異譚【鳴】                 | 22/08/2018 | 05/09/2018 | 68
旧・怪異譚【風】                 | 22/08/2018 | 05/09/2018 | 69
ミズキと極秘の設計図               | 20/03/2019 | 03/04/2019 | 65
ミズキとカニパ！                      | 12/12/2018 | 09/01/2019 | 70
ミズキとb級モンスター                  | 12/06/2019 | 26/06/2019 | 77
ミズキとb級モンスター                  | 12/06/2019 | 26/06/2019 | 79
百鬼夜行   狩り憑くせ！旧・怪異譚  | 17/07/2019 | 04/09/2019 | ??

## End of Service Quests
Title                 | Start      | End        | Scenario ID
----------------------|------------|------------|------------
１年目・ミズキと歴史を振り返る | 2019/08/07 | 2019/12/18 |82
２年目・ミズキと歴史を振り返る|2019/08/14|2019/12/18|83
３年目・ミズキと歴史を振り返る|　2019/08/21|2019/12/18|84
４年目・ミズキと歴史を振り返る|2019/08/28|2019/12/18|85
５年目・ミズキと歴史を振り返る|2019/09/04|2019/12/18|86
６年目・ミズキと歴史を振り返る|2019/09/11|2019/12/18|87
７年目・ミズキと歴史を振り返る|2019/09/18|2019/12/18|88
８年目・ミズキと歴史を振り返る|　2019/09/25|2019/12/18|89
９年目・ミズキと歴史を振り返る|2019/10/02|2019/12/18|90
１０年目・ミズキと歴史を振り返る|2019/10/09|2019/12/18|91
１１年目・ミズキと歴史を振り返る|2019/10/16|2019/12/18|81
１２年目・ミズキと歴史を振り返る|2019/10/23|2019/12/18|92
完結・ミズキと歴史を振り返る|2019/10/30|2019/12/18|93
ミズキ足のヒミツ|2019/12/11|2019/12/18|