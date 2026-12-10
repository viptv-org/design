# LIVE-LIST-001 — Live channel list with and without a programme guide

Status: **proposed** (pitch). Source revision: app `8cced0e1` (`edge`),
`features/live/LiveChannelRow.kt`, `LivePreview.kt`, `TvLiveChannelRow.kt`,
`TvLiveScreen.kt`, `LiveGuide.kt`; backend `engine_v3/live.rs`,
`provider/live.rs`. Owner report, 2026-12-10
([design#267](https://github.com/viptv-org/design/issues/267)): "the menu to
select looks bad … some live TV providers don't actually provide like what's
actually playing and then some do".

## What the data gives us

Measured read-only on the owner's connection (an Xtream provider) on
2026-12-10. Provider hosts, credentials and stream URLs are not recorded.

**Per channel, the list has only:** a raw name, a logo URL, a provider category
and an optional EPG id. Nothing in the channel list says what is on;
`get_live_streams` fields such as `num`, `tv_archive` and `added` are not
stored. Now and next come from one `get_short_epg` request per channel
(at most 4 programmes, cached 60 s), and the connection has no XMLTV URL.

| Measure | Channels | Share |
|---|---:|---:|
| Channels | 9,410 | |
| Categories | 110 | |
| Logo | 7,905 | 84 % |
| EPG id | 3,765 | 40 % |
| Guide returned, sample of 40 across categories | 18 | 45 % |
| Guide returned, of the 25 sampled channels with an EPG id | 18 | 72 % |
| Guide returned, of the 15 sampled channels without one | 0 | 0 % |
| Estimated with now/next, whole list (40 % × 72 %) | ≈ 2,700 | ≈ 29 % |

- **A guide is present only for a channel with an EPG id**, and not always
  then: the 24/7 channels, Sky Sports Arena, MSG Sportsnet 2 and one ABC
  affiliate carry an id but return nothing. Every returned guide had a
  programme on now and a next one.
- **Coverage follows the category.** US news, entertainment and most network
  affiliates have guides; PBS (7 of 224 with an id), every event category
  (ESPN+ 500, FloSports 1,000, NCAA, MiLB, Paramount+, Peacock), and most
  international groups (Brasil 0/251 logos, France, Italy, Philippines,
  Netherlands) have none.
- **Guide text carries markup:** titles end in Unicode superscripts
  `ᴺᵉʷ` / `ᴸᶦᵛᵉ`, and descriptions start with `S43 E63` and an episode
  title on the first line.
- **Names carry structure:** 73 % use `|` and 31 % `:`. Prefixes are countries
  or feeds (`US` 671, `CA` 283, `FR` 272, `BR` 251, `LAT` 208, `UK` 191…);
  US affiliates read `TX | HOUSTON | FOX - KRIV`; quality tags are common
  (`HD` 642, `UHD` 191, `FHD` 93, `SD` 74, `4K` 13, `H265` 15). Event channels hold
  the event in the name (`FuboSports 06: AC Milan vs Parma // UK Sun …`), and
  empty event slots read `NCAAF15:` or `(FLSP 610) | (2098-12-31 08:05:55)`.
  98 names repeat after dropping tags (199 channels); two rows are separator
  banners (`*****----__ CUBA __-----*****`).

## Today

The phone row replaces the channel name with the programme title when a guide
exists, so a guided row never says which channel it is, and the guide's
`ᴺᵉʷ` / `ᴸᶦᵛᵉ` superscripts show as text; without a guide it shows the raw
name (`TX | HOUSTON | FOX - KRIV`). The phone preview stretches the channel
logo across a 196-tall hero. TV without a guide shows raw names, truncated at
300 wide, beside **Program information unavailable** on every row; with a
guide on any visible row it switches to the time grid, whose channel column
truncates the raw names (`AK | ANCHORAGE…`).

## Shared rules (every option)

- **Clean name.** Drop the country/feed prefix, quality tags and `℠ ™`; for
  `ST | CITY | NET - CALL` the name is **`[network] · [call sign]`** and the
  detail line **`[City], [ST]`**, so 184 ABC stations never read alike. Keep the raw name for
  search and accessibility.
- **Detail line without a guide:** the affiliate's place, the event text
  from the name for an event channel (its id dropped and its timestamp as
  **Wed 10:00 PM**), otherwise the category in words
  (**News**, **24/7 channel**, **UK · Entertainment**).
- **Now / next only when known.** No progress bar, time, **Next** line or
  **Program information unavailable** placeholder on a channel without a
  programme on now. A guide that never arrives leaves the row as it was drawn.
- **Guide markup becomes data:** `ᴸᶦᵛᵉ` is the glass **LIVE** badge
  (components §LIVE), `ᴺᵉʷ` a **NEW** tag, a leading `S1 E2` the episode line.
- **Empty event slots** (`(2098-…)` or a name ending in `:`) sort last in
  their group and read **Empty event slot**; separator banners are dropped.
- **Guides load for visible rows only**, one request per channel as now.

## Options

Renders: real names, logos and guide text from the owner's connection, phone
390 and TV 1920 × 1080 at density 2, each with the guide and with the same
channels without it, plus today's screens. They are private PNGs sent with
the pitch, not committed.

### A — Clean list (recommended)

One row per channel: logo tile, clean name always on top, then either the
programme on now with badge, a 40-wide bar, minutes left and **Next [time]
[title]**, or the detail line. TV adds a group rail and a detail panel with
the programme, episode, description and next.
Why: the name never disappears, an unguided row is just shorter, and it fits
the existing list, search and favourites with the least change.

### B — Logo wall

A grid of logo tiles (3 across on phone, 6 on TV) with the name and one line
under each; a guided tile adds a thin bar on its logo. TV puts the focused
channel's now and next in a band above the grid.
Why: logos are on 84 % of channels and read fastest from a sofa, but names
under small tiles truncate and the programme gets one line.

### C — Shelves

Horizontal shelves per group, with an **On now** shelf first when any guide is
known; cards are logo + name + programme or detail. **Networks** and
**Places** chips regroup the 1,000 affiliates by network or state.
Why: browsing by mood suits TV, but 110 groups make long scrolling and one
group per shelf hides most channels.

## Acceptance

- A channel with a guide shows its clean name and the programme on now; one
  without shows its clean name and detail line and no bar, time or **Next**.
- `TX | HOUSTON | FOX - KRIV` reads **FOX · KRIV** / **Houston, TX**;
  `UK | MTV [UHD]` reads **MTV**.
- A title ending in `ᴸᶦᵛᵉ` shows the LIVE badge and no superscript.
- An empty event slot sorts after the group's other channels.
- Search for `KRIV` or `US | C-Span` still finds the channel.

## Unknown

M3U playlists were not measured (no M3U connection on this server); their
`tvg-id` / `tvg-logo` / `group-title` map onto the same rules. The XMLTV path
was not measured.
