# LIVE-TV-001 — Native TV feel for live TV

Status: **proposed** (pitch, round 2 of
[LIVE-LIST-001](https://github.com/viptv-org/design/pull/270)). Source
revision: app `8cced0e1` (`edge`), `features/live/TvLiveScreen.kt`,
`LiveGuide.kt`, `features/player/TvPlayerScreen.kt`,
`TvPlayerControls.kt`, `cast/CastController.kt`. Owner, 2026-12-10
([design#271](https://github.com/viptv-org/design/issues/271)): "we want to
mimic the native tv feel … example guides and stuff."

This spec covers the full guide, the mini guide over the playing channel, the
channel banner while surfing, number entry and last-channel recall. Channel
names, detail lines and guide markup follow the LIVE-LIST-001 shared rules
(clean name, **[City], [ST]**, **LIVE** / **NEW** badges, **Empty event slot**).

## What makes it feel native

References were checked through public pages; screenshots are referenced by
URL only and no product's branding or art is reused.

| Pattern | Seen in | Source |
|---|---|---|
| Time grid: channel column (number, logo, name), 30-minute columns, a now line, programmes as blocks sized by duration | Cable/satellite boxes, Sling grid guide, Plex grid view, YouTube TV, TiviMate TV Guide | [Sling grid](https://techcrunch.com/2017/05/31/sling-tv-becomes-more-like-old-tv-with-the-addition-of-a-traditional-guide/), [Plex grid](https://www.engadget.com/2018/06/13/plex-tv-grid/), [YouTube TV guide](https://blog.youtube/news-and-events/youtube-tv-live-guide-and-library/) |
| The guide opens on the playing channel and current time, and one key returns to playback | Apple HIG, Plex | [HIG live-viewing apps](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps), [Plex forum](https://forums.plex.tv/t/dvr-guide-jumps-back-to-first-channel-on-appletv/429659/3) |
| Playback keeps running while browsing: a preview window in the guide, or the guide over the bottom of the video | Apple HIG (PiP / background), TiviMate preview, Pluto TV guide | [HIG](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps), [TiviMate setup notes](https://project3-ard.pages.dev/en/blog/tivimate-guide) |
| Genre / category filters across the top or down the side, plus Favourites and Recents | YouTube TV filters, Sling (My Channels, Sports, Movies, Kids), Google TV Live tab (topic and genre, Favorites, Recents) | [Sling on Apple TV](https://www.macrumors.com/2019/01/03/sling-tv-update-enhancements-apple-tv-app/), [Google TV help](https://support.google.com/googletv/answer/11167990) |
| Condensed rows: more channels per screen, the focused cell expands; **Jump to live** on mobile | YouTube TV (TV 2023, mobile 2026) | [9to5Google 2026](https://9to5google.com/2026/01/11/youtube-tv-live-guide-redesign-2/) |
| Mini guide over the playing channel: about a quarter of the screen, scroll other channels' now/next without leaving | Pluto TV (Roku: Down while watching), TiviMate channel list | [Cord Cutters News](https://cordcuttersnews.com/pluto-tv-is-rolling-out-a-new-user-experience-to-make-channel-surfing-easier/) |
| Content footer: a darkened strip of channel cards over playback, the playing one badged or tinted, same categories as the guide, invoked and dismissed by opposite gestures | Apple HIG | [HIG](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps) |
| Instant feedback on channel change: confirm the destination before the stream loads | Apple HIG, every set-top box banner | [HIG](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps) |
| Channel Up/Down change channel while watching and page the guide; 0–9 enter a number; Last jumps back | Channels DVR, Samsung TV Plus | [Channels remote docs](https://getchannels.com/docs/apps/remote-control/advanced/), [Samsung TV Plus](https://www.samsung.com/us/support/answer/ANS00082442/) |
| A progress mark on the in-progress programme | Apple HIG, YouTube TV, TiviMate | [HIG](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps) |

No public description of LG Channels' banner or guide was found; Samsung TV
Plus and Google TV are documented only at the level above.

## What the data gives us

From LIVE-LIST-001, measured on the owner's connection: 9,410 channels, 110
categories, about 29 % with now/next. `get_short_epg` returns at most four
programmes, which reached 66 minutes to 6 hours ahead in the 40-channel
sample; some start after now (BBC World News began at 2:45 for a 2:54 render).
`provider_live.ordinal` is a dense 0–9,409 list position; the provider's own
`num` is not stored.

## Today

The TV Live screen is a list with a detail panel, or a time grid when any
visible row has a guide. The player treats a channel like a title: no channel
up/down, no banner, no mini guide, no number entry, no last channel. Only the
phone's cast controller steps channels (PLAY-CAST-001).

## Shared rules (every option)

- **Channel number** is the channel's position in the provider's list
  (`ordinal + 1`, 1–9,410), shown before the logo everywhere a channel is
  listed. It is the number that number entry tunes.
- **No guide is a Live block.** A channel with no programme in view draws one
  block across the whole time window (or the Now and Next columns): a red dot,
  **Live**, then its detail line (**Sports**, **Anchorage, AK**,
  **Fairview vs Dawson Creek (Home) · Wed 10:00 PM**). An empty event slot
  reads **Empty event slot** without the dot. Never empty cells, never
  **Program information unavailable**.
- **Guided rows** draw what the guide returned, nothing invented: a gap before
  the first programme stays blank, a block under 3 minutes in view is not
  drawn, a block that started before the window starts with **‹**, and the
  grid scrolls right only as far as the guide goes.
- **Now:** a 2-wide red line through the grid with the time in a red tag on
  the ruler; the programme on now is `raised`, later ones `surface`.
- **Surfing.** While a channel plays with no overlay, Channel Up/Down (and
  D-pad Up/Down on remotes without channel keys) move through the group the
  channel was started from, wrapping at the ends. The banner draws the new
  channel in the same frame; the stream starts once no key has arrived for
  400 ms, so holding Up walks the banner without opening a stream per channel.
  The banner hides 4 s after the last key.
- **Last channel.** The remote's Last/Previous key, or D-pad Left while
  playing live with no overlay, returns to the previous channel; the banner
  shows **Last [number] [name]**. Recents list the last 20 channels, newest
  first.
- **Number entry.** Digits (remote 0–9, a keyboard on desktop and web) open
  the entry box with the typed digits and the dashes left (**377–**) and the
  channel that number would tune. It tunes 1.5 s after the last digit, on OK,
  or at the fourth digit; a number with no channel reads **No channel [n]**
  and tunes nothing. Back clears it.
- **Mini guide** opens on OK while playing (TV) or a tap (phone), starts on
  the playing channel, and hides after 8 s idle or on Back. Its categories
  are the guide's, Recent first.
- **Full guide** opens from the Live tab and from the remote's Guide key; it
  opens on the playing channel's row at the current half hour, OK on a
  programme on now tunes it, and Back returns to playback.
- **Guides load for visible rows only**, one `get_short_epg` per channel as
  now; a guide that arrives later replaces the Live block in place.

## Options

Renders (private, not committed): TV 1920 × 1080 at density 2 and phone
390 × 844 portrait / 844 × 390 landscape, each with the guide and with the
same channels without it, plus number entry. Each option draws the full guide,
the mini guide and the banner.

### A — Grid guide (recommended)

The cable-box grid: focused programme and a playing-channel preview on top,
category chips, then a 90-minute grid with the now line; the mini guide is a
channel list down the left of the video, the banner a bottom info bar with
number, logo, progress, Next and **Last**. Phone: the grid with a sticky logo
column and **Jump to now**.
From: set-top boxes, Sling, YouTube TV, TiviMate, Plex.
Why: the most recognisably "TV" layout, and Live blocks make unguided rows look
deliberate; cost is the widest build (grid scrolling and focus in two axes).

### B — Now & Next

No time scale: each row shows On now (progress, minutes left) and Next, and
the focused row grows to show the description; the playing channel is pinned
on top. The mini guide is a footer of channel cards (Recent, Favourites, …),
the banner a compact card top-left.
From: YouTube TV's condensed rows, Google TV Live tab, Apple HIG content footer.
Why: unguided rows lose nothing and one-axis focus is simplest; it reads less
like a cable guide than A.

### C — Picture in guide

The playing channel stays in the top-right while the grid fills the lower half
with category headers inline; the mini guide is the same grid over the bottom
half of the video, and the banner shows the channels above and below while
surfing.
From: Pluto TV, Samsung TV Plus, Sling.
Why: you never lose the picture, but only 5–6 rows fit on TV and the phone
version is player-first.

## Acceptance

- MSG Sportsnet 2 (no guide) shows **● Live · Sports** across the whole
  window in the grid and the mini guide, and its banner has no bar, times or
  **Next**.
- NESN (guide) shows **Outside the Fame 2:30 – 3:00** under the now line and
  **PWHL Hockey : Seattle Torrent at San Jose Sea Lions** with **LIVE** after it.
- Pressing Channel Up five times quickly from 3625 shows five banners and
  opens one stream, for the fifth channel.
- Typing 3, 7, 7, 8 tunes **3778 NESN** at the fourth digit; typing 9999
  shows **No channel 9999**.
- Left after tuning 3778 from 3625 returns to 3625 with **Last 3778 NESN**.
- Opening the full guide while 3625 plays focuses 3625 at the current half
  hour.

## Unknown

- Whether to show the provider's own `num` instead of the list position needs
  the backend to store it; positions change when the provider reorders.
- Fire TV's basic remote has no channel or number keys, so surfing there is
  D-pad only; which keys the owner's remote sends was not checked on a device.
- The 400 ms debounce, 4 s banner and 8 s mini-guide timeouts are proposed
  values, not measured against a reference box.
- M3U and XMLTV guides were not measured (LIVE-LIST-001).
