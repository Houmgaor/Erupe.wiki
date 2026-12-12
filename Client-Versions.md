
# Client Versions

Every retail version, with the `ClientMode` string Erupe uses for it. `ClientMode` is the single switch that tells the server how to speak to the client; pick the one matching the game build your players connect with.

## Sources

The dates are retail history, not server behaviour; they cannot be checked against the Erupe sources. They were checked against:

- **Capcom's own chronology** — [モンスターハンター フロンティアの軌跡](https://web.archive.org/web/20191221122142/https://www.mhf-z.jp/archive) (official `mhf-z.jp` archive, preserved by the Wayback Machine because the site now answers 503). One dated entry per update from Season 1.0 to ZZ. This is the primary source for every `Season`, `Forward`, `G` and `ZZ` date below.
- **Japanese Wikipedia** — [モンスターハンター フロンティア オンライン](https://ja.wikipedia.org/wiki/モンスターハンター_フロンティア_オンライン), sections 沿革 (history) and 課金方式: console launch dates, the intermediate Z updates, the end of service, and the free-to-play final month.
- **Famitsu** — [MHF-G → MHF-Z announcement](https://www.famitsu.com/news/201608/28114325.html) (28 August 2016): Frontier Z on 9 November 2016, PS4 on 22 November 2016.
- **PR Times (Capcom press release)** — [MHF-ZZ update](https://prtimes.jp/main/html/rd/p/000000306.000013450.html): ZZ on 26 September 2018.
- **English Wikipedia** — [Monster Hunter Frontier Z](https://en.wikipedia.org/wiki/Monster_Hunter_Frontier_Z) and [Monster Hunter Frontier G](https://en.wikipedia.org/wiki/Monster_Hunter_Frontier_G): Windows launch on 21 June 2007, service end on 18 December 2019.

Where the official chronology and the launch news differ, both are given: the **archive date** is the update, the **launch date** is when a platform or shop opened. Rows with no citation are derived from patch logs or client data and are marked as such.

## What `ClientMode` changes

| Behaviour | Applies to |
|-----------|-----------|
| Save data layout (offsets in the `savedata` blob) | Every mode — a save only ports between servers of the **same** `ClientMode` |
| Quest body, fill and tune-length layout | `G10.1` and below differ; `Z1` and below differ again |
| Automatic quest backporting (`DebugOptions.AutoQuestBackport`) | `Z1` and below |
| `MSG_MHF_*` season/time flag handling and quest retuning | Version-dependent; see [Enumerations](Enumerations#quest-flags) |
| MezFes worlds (`Type: 6`) hidden | `Z1` and below |
| Return worlds (`Type: 5`) hidden | `G6` and below |
| `Recommended` value sent in the world list | `G1` and later only |
| Name/description encoding in the world list | `G1`–`G5` use a different layout |
| Raviente sedation/resurrection commands (`!ravi`) | `ZZ` only |

`ClientMode` is upper-cased on load, and every mode from `G10.1` down is stored with a **` (Debug only)`** suffix — that suffix is what `GET /v2/server/info` and the logs show, so it is expected, not an error. An **unknown value silently falls back to `ZZ`**; check the startup log if a server answers as ZZ when you configured something else.

## Version tables

### Platform availability is not the same as the update date

A row's **Platform** column lists the platforms the server ran on **at that time**, not platforms that launched that day. Console launches are separate events:

| Platform | Retail release | Service start | Service end |
|----------|:---:|:---:|:---:|
| Windows | — | 5 July 2007 | 18 December 2019 |
| Xbox 360 | — | 7 July 2010 (open beta from 24 June) | 1 August 2018 |
| PlayStation 3 | 20 November 2013 | 27 November 2013 (G3.1) | 18 December 2019 |
| Wii U | 11 December 2013 | 18 December 2013 (G3.1) | 1 August 2018 |
| PlayStation Vita | 13 August 2014 | 20 August 2014 (G5.1) | 18 December 2019 |
| PlayStation 4 | — | 22 November 2016 (Z1) | 18 December 2019 |

Sources: [ja.wikipedia 沿革](https://ja.wikipedia.org/wiki/モンスターハンター_フロンティア_オンライン) for the release/service dates, the [official chronology](https://web.archive.org/web/20191221122142/https://www.mhf-z.jp/archive) for the update-side dates. Retail release and service start differ by roughly a week on consoles — PS3 and Wii U opened on the **G3.1** update, the Vita on **G5.1**. Xbox 360 and Wii U closed on 1 August 2018; their players could migrate to PC.

The June 2007 dates belong to the **open beta**, not the retail launch: it started on 21 June and was suspended the same day under load, then reopened on 28 June. The service opened on 5 July with Season 1.0, which is the date listed in the version tables. The Xbox 360 likewise ran an open beta from 24 June to 7 July 2010 before full service.


Only the **ClientMode ID** column is valid in `config.json`. Some rows are sub-versions that share an ID with their parent: every Z1.x is `Z1`, every Z2.x is `Z2`, every Z3.x is `ZZ`. Those dotted forms (`Z1.1`, `Z2.3`) are not valid `ClientMode` values and fall back to `ZZ`; dotted modes that *are* valid are listed explicitly in the ID column, such as `G3.1` or `G10.1`.



| Version    | ClientMode ID | Date       | Platform | Clients Available |
|------------|---------------|------------|----------|-------------------|
| Season 1.0 | S1.0          | 05/07/2007 | PC       |                   |
| Season 1.5 | S1.5          | 05/09/2007 | PC       |                   |
| Season 2.0 | S2.0          | 30/01/2008 | PC       |                   |
| Season 2.5 | S2.5          | 23/04/2008 | PC       |                   |
| Season 3.0 | S3.0          | 02/07/2008 | PC       |                   |
| Season 3.5 | S3.5          | 03/09/2008 | PC       |                   |
| Season 4.0 | S4.0          | 17/12/2008 | PC       |                   |
| Season 5.0 | S5.0          | 08/04/2009 | PC       |                   |
| Season 5.5 | S5.5          | 17/06/2009 | PC       |                   |
| Season 6.0 | S6.0          | 16/09/2009 | PC       | PC                |
| Season 7.0 | S7.0          | 09/12/2009 | PC       |                   |
| Season 8.0 | S8.0          | 21/04/2010 | PC       |                   |
| Season 8.5 | S8.5          | 22/06/2010 | PC, X360 |                   |
| Season 9.0 | S9.0          | 29/09/2010 | PC, X360 |                   |
| Season 10  | S10           | 26/01/2011 | PC, X360 |                   |

## Monster Hunter Frontier Forward
| Version   | ClientMode ID | Date       | Platform | Clients Available | Notes        |
|-----------|---------------|------------|----------|-------------------|--------------|
| Forward.1 | FW.1          | 20/04/2011 | PC, X360 |                   | Goocoo added |
| Forward.2 | FW.2          | 28/09/2011 | PC, X360 |                   | Halk added   |
| Forward.3 | FW.3          | 01/02/2012 | PC, X360 |                   |              |
| Forward.4 | FW.4          | 23/05/2012 | PC, X360 | PC                |              |
| Forward.5 | FW.5          | 17/10/2012 | PC, X360 | PC                |              |

## Monster Hunter Frontier G
| Version | ClientMode ID | Date       | Platform                 | Clients Available | Notes                                                                            |
|---------|---------------|------------|--------------------------|-------------------|----------------------------------------------------------------------------------|
| G1      | G1            | 17/04/2013 | PC, X360                 | PC                |                                                                                  |
| G2      | G2            | 10/07/2013 | PC, X360                 | PC                |                                                                                  |
| G3      | G3            | 16/10/2013 | PC, X360, PS3, WIIU      | WIIU              |                                                                                  |
| G3.1    | G3.1          | 18/12/2013 | PC, X360, PS3, WIIU      | WIIU              |                                                                                  |
| G3.2    | G3.2          | 05/02/2014 | PC, X360, PS3, WIIU      | WIIU              |                                                                                  |
| G4 (GG) | GG            | 23/04/2014 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV     | Tonfa added, Pallone event added                                                 |
| G5      | G5            | 23/07/2014 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         |                                                                                  |
| G5.1    | G5.1          | 20/08/2014 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         |                                                                                  |
| G5.2    | G5.2          | 24/09/2014 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV         |                                                                                  |
| G6      | G6            | 19/11/2014 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV         | Tower event added                                                                |
| G6.1    | G6.1          | 18/02/2015 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         |                                                                                  |
| G7      | G7            | 15/04/2015 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV     |                                                                                  |
| G8      | G8            | 22/07/2015 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         | Tower Block 2 added                                                              |
| G8.1    | G8.1          | 14/10/2015 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         |                                                                                  |
| G9      | G9            | 18/11/2015 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         | Conquest War event added                                                         |
| G9.1    | G9.1          | 03/02/2016 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV     |                                                                                  |
| G10     | G10           | 21/04/2016 | PC, X360, PS3, WIIU, PSV | WIIU, PSV         | Switch Axe F added, HR1-999 compressed to HR 1-7, SR removed, Return Guild added |
| G10.1   | G10.1         | 13/07/2016 | PC, X360, PS3, WIIU, PSV | PC, WIIU, PSV     | Diva Defense (Prayer Week) event added                                           |

## Monster Hunter Frontier Z
| Version | ClientMode ID | Date       | Platform                      | Clients Available | Notes                                         |
|---------|---------------|------------|-------------------------------|-------------------|-----------------------------------------------|
| Z1      | Z1            | 09/11/2016 | PC, X360, PS3, WIIU, PSV, PS4 | PC, WIIU, PSV     | Diva Defense (Interception/Reward) Week added |
| Z1.1    | Z1            | 01/02/2017 | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         |                                               |
| Z1.2    | Z1            | 19/04/2017 | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         |                                               |
| Z2      | Z2            | 05/07/2017 (10th anniversary update) | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         | Hunter Road added, Tower removed              |
| Z2.1    | Z2            | 01/11/2017 | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         |                                               |
| Z2.2    | Z2            | 07/02/2018 | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         |                                               |
| Z2.3    | Z2            | 18/04/2018 | PC, X360, PS3, WIIU, PSV, PS4 | WIIU, PSV         |                                               |
| Z3 (ZZ) | ZZ            | 26/09/2018 | PC, PS3, PSV, PS4             | PSV               | Magnet Spike added, Mezeporta Festival added  |
| Z3.1    | ZZ            | 30/01/2019 | PC, PS3, PSV, PS4             | PC, PS3, PSV      |                                               |

## Corrections welcome

This page is only as good as its sources. If a date or platform entry is wrong, open an issue on the [Erupe repository](https://github.com/Houmgaor/Erupe) with the patch notes or archived news page that proves it — adding a citation is preferred over changing a value without one.
