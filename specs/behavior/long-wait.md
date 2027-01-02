# PLAY-LONG-WAIT-001 — A long wait for the picture

Status: **proposed** ([app#2206](https://github.com/viptv-org/app/issues/2206),
[app#2228](https://github.com/viptv-org/app/issues/2228),
[app#2302](https://github.com/viptv-org/app/issues/2302),
[app#2315](https://github.com/viptv-org/app/issues/2315),
[app#2391](https://github.com/viptv-org/app/issues/2391),
[app#2411](https://github.com/viptv-org/app/issues/2411),
[app#2497](https://github.com/viptv-org/app/issues/2497)).
Source revision: app `2de66e2e9` on `edge`: `state/ControllerPlayback.kt`,
`state/ControllerBestMatch.kt`, `features/player/PlayerFailurePage.kt`.

## Intent

After a start in the middle or a skip, the device first decodes from the
previous keyframe up to the wanted place, and the position stands still. A slow
or busy device needs longer for that than a source gets to answer. The player
keeps waiting while the wait gets anywhere, says so, and blames the source only
when the source is the reason.

## Rule

A wait begins when the player reports that it is opening or buffering. It ends
when it plays, when the position moves, or when the viewer goes to another
place, which begins a new wait.

- **Still getting somewhere:** frames come out of the decoder, or media arrives
  while the player doesn't hold enough to play on. Media that arrives on top of
  enough doesn't count.
- **The player doesn't answer:** for 5 s it hasn't reacted to anything, because
  the device's decoder holds it up. That is the device's time. Nothing it
  reported before says anything about the source. An answer counts as getting
  somewhere.
- **Given up after 30 s** in which none of this happened.
- **Given up after 2 minutes** in any case. Two keyframes are rarely more than
  250 frames apart. A device that needs longer than 2 minutes for those decodes
  about 2 frames a second and can't play the film. A torrent gets the same time
  to start.
- Back, **Close playback** and **Streams** work during the whole wait.
- Live has its own rule, see [Live](#live).
- A torrent keeps its own start budget.
- A player that can't tell what it is doing is given up after 30 s.

An automatic start gives a source 20 s for its first picture. That time doesn't
end the start when the source has delivered enough or the player doesn't answer.
The wait then ends by the rules above.

The player can also give up by itself: it can't let go of the picture, or it
says it plays and the position doesn't move. That is the device too, before and
after the first picture.

## The decoder or the sound output fails

A decoder or a sound output that fails after the picture has moved was playing
this film until then, so that is the device too. An example is sound that moves to
another output which can't take it. A decoder that the system takes away for
another app is always the device, also before the first picture.

- The player starts again once at the same place, without a message. The last
  picture stays until it plays on.
- While the film is paused or the app is in the background, it starts again when
  the viewer presses **Play**, goes to another place or comes back to the app.
  This doesn't count as the restart at that place.
- A second failure within 10 s of that place shows the device page. A failure at
  another place gets its own restart.
- A film or an episode that plays through the server goes on in a new session at
  that place, as after a skip. The limits above stay the same.
- A download that is damaged at that place goes on as a download that can't be
  played.
- [Live](#live) reconnects instead.

When the server can't open that new session, for a restart or for a skip, the
failure page shows with the server's reason. The place stays the one the viewer
wanted: **Try again** and another source start there, also when **Try again** is
refused again. No other source starts by itself, also after an automatic start.

A decoder or a sound output that fails before the picture has moved is a matter of
the source, as in [SRC-BEST-MATCH-001](source-best-match.md#fallback).

## Live

A live channel has no place to lose, and enough media without a picture is often
a broken feed (no keyframes, a wrong video). That is what backup sources are
for. After 30 s without a picture:

- **The player doesn't answer, gives up by itself, or
  [its decoder or sound output fails](#the-decoder-or-the-sound-output-fails):** the
  device. The channel reconnects to the same source and never moves to a backup
  source.
- **Enough media and no picture:** it reconnects to the same source once. Still
  no picture: it goes on to the next backup source, like after any other failure.

A live start straight from the source goes on through the server after 10 s
without a picture. At the first start this is the one reconnect. After a picture
was up, it is a part of it.

Reconnecting has the limit that every live failure has: five tries for one
source, after 3, 5, 8, 15 and 30 s. When the tries are used up, the next backup
source starts, or the failure page shows when none may follow.

The count starts again only after the channel has played for a minute without a
break: the picture moved, or the sound for a channel with sound only. Paused time
doesn't count, and waiting for media begins the minute anew. Until then a source
that was given up isn't tried again as a backup either. A channel that shows a
few seconds and dies, over and over, so comes to an end.

A live server may send several seconds at once and then nothing for up to 20 s.
That connection is healthy. On Android and Android TV, a channel played straight
from its stream, without a playlist, keeps it for 25 s without data.

When such a connection ends after 20 s or more of the channel, the app opens the
next one while the media in hand still plays, once 10 s or less of it are left.
The channel goes on without a stop, without **Reconnecting** and without using a
try. Sound track, subtitles and volume stay.

The server decides where the new connection starts, and that can be up to a minute
back. A picture that was already shown isn't shown again: the app leaves out the old
seconds and goes on with the first full picture after the last one shown. Picture,
sound and subtitles start there together, so a few seconds can be missing. A
reconnect to the same source follows the same rule.

- **How it finds the place:** by the stream's own clock. When the server started
  that clock again, by the pictures: the same picture in both connections is the
  same place.
- **It can't find the place:** the clock started again and no picture is the same.
  The new connection plays from its start, and seconds can show twice. The app never
  leaves out seconds on a guess, because leaving out new ones is a stop.
- **It brings only old seconds:** it isn't shown. The media in hand plays out, then
  the rules below apply.
- **It brings old seconds so slowly that no new picture comes within 25 s:** the same,
  and the connection after that plays from its start. A channel that repeats is
  better than one that never comes back.

- **The next connection is refused, or says that it ends:** it isn't shown. The
  media in hand plays out, then the rules below apply.
- **It starts with the same data as the one that ended:** a clip that repeats, not
  a channel. It isn't played again, unless the app only sees this in the last 3 s:
  then it plays once more. Its end uses a try, or shows the page below when it is a
  minute or more long.
- **Paused:** nothing is opened until **Play**.

A channel has no end. When its stream ends without a failure and no next
connection follows, because the connection was closed or its playlist says it is
over, it reconnects like after a failure, with the same waits, tries and backup
sources.

- **It had played for 20 s or more without a break:** it reconnects at once and
  the end uses no try, however often this happens. Some providers close every
  connection after less than a minute. A clip that repeats does use a try.
- **It comes back with the end of what already played,** in a playlist that is
  over: still down. The old seconds aren't shown, and it counts as a try.
- **A recording listed as a channel** does end. It says so when it starts: its
  length or size is known, or its playlist is complete. At its end, a minute or
  more from its start, it isn't opened again and no backup source starts. The page
  says that [the recording has ended](#what-the-viewer-sees).
- **A recording that doesn't say so** gives itself away by repeating. A minute
  or more long: the same page. A shorter one uses up its tries.
- **What repeats:** a connection that starts with the same data as the one that ended.
  Equal length proves nothing there, since servers can cut a live channel into
  equal pieces. A player that can't compare the data goes by two ends at the same
  place.
- **Paused, or the app is away:** nothing is opened and no try is used, after an
  end and after a failure. The last picture stays. **Play**, or coming back,
  reconnects at once.

The native desktop app never moves to a backup source by itself, see
[PLAY-RECOVERY-001](player-playback-controls.md#local-desktop-and-same-source-recovery--play-recovery-001).

## What the viewer sees

After 10 s of waiting, the player notice pill appears and stays until the wait
ends:

| Reason | Text |
|---|---|
| Media still arrives, not enough yet | **Still loading, slower than usual.** |
| Enough media and no picture yet, or the player doesn't answer | **This device needs a little longer.** |

It is a polite live region, takes no focus and hides while paused. Another
player notice covers it.

When the player gives up, the
[failure page](../../viptv-design-system/components.md#10-player-controls) names
the reason:

| Reason | Headline | Text | First action |
|---|---|---|---|
| Too little media | **This source stopped working** | unchanged | unchanged |
| Enough media and no picture, the player didn't answer or gave up by itself, or [its decoder or sound output failed](#the-decoder-or-the-sound-output-fails) twice at one place | **This device couldn't show the video** | **This device had trouble playing the video. Try again, or choose a source in lower quality.** | **Try again** |
| The server [can't open the film again](#the-decoder-or-the-sound-output-fails) after a restart or a skip | **This source stopped working** | The server's reason, then **Try again, or choose another source.** A reason that already says to try again is followed by **Or choose another source.** | **Try again** |
| A [recording listed as a channel](#live) is over | **This recording has ended** | **This channel plays a recording. Replay it or choose another source.** | **Replay** |
| A download that can't be played | **This download stopped working** | **The file on this device didn't play. Try again, or choose another source.** | **Try again** |

With a position above 0 the text ends **to continue from [time].** **Choose
another source** and **Back** follow.

**Try again** starts the same source or file again at the place the viewer
wanted.

A slow device never moves the viewer to another source by itself: the next one
would likely end the same way, and a download is already on the device. This
holds for an automatic start and a download with a connection. [Live](#live)
goes to a backup source only when enough media brings no picture twice. A format
the device can't decode from the start is a matter of the source and still moves
on as in [SRC-BEST-MATCH-001](source-best-match.md#fallback).

The first reason stays. Nothing the player reports after the page is up changes
it, starts another source or turns a download into a stream. **Try again** begins
a new attempt with its own reason.

A film or an episode isn't opened again behind any failure page, also when its
session on the server has ended meanwhile. **Try again**, another source and the
next source then start a new session at the kept place, however long the page was
up. A pause the viewer made before the failure stays. An automatic start still
goes on to the next source.

A download that can't be played moves on to a stream when there is a connection,
with the notice **This download could not play. Trying the next best source…**

## Diagnostics

The failure report says which case it was: no media, media too slow, media but
no decoded frame, decoded frames without the position moving, a player that
didn't answer, one that gave up by itself, or a decoder or sound output that
failed. It adds the number of decoded frames, and no title or address.

On Android and Android TV, each connection of a channel played straight from its
stream leaves one line in the device log: how it ended, how long it was open, how
much it brought, where it started against the last picture shown, and what the app
did about that. The last two also go to the server with the playback report.

## Acceptance

1. A skip on a slow device whose picture comes after 40 s: the pill shows from
   10 s, the picture follows, no failure page.
2. A decoder that does nothing for 30 s with enough media: the device page, with
   **Try again** focused.
3. Decoding that never reaches the place: the device page after 2 minutes.
4. A source that sends nothing for 30 s: **This source stopped working**.
5. A download on a slow device: the device page, no switch to a stream.
6. **Try again** continues at the wanted place, with and without a connection.
7. Phone portrait and landscape, tablet, TV, desktop and web show the pill clear
   of the title, the transport and the timeline.
8. An automatic start whose source has delivered enough and whose decoder shows
   nothing: still waiting at 20 s, the device page at 30 s, no other source.
9. A decoder that holds up the player before anything is loaded: **This device
   needs a little longer.** from 10 s, the device page after 30 s, no other
   source.
10. The player reports a failure of its own while the device page is up: the page
    stays, **Try again** works.
11. The app goes to the background while the decoder hangs: the device page on
    return, no other source, no switch from a download to a stream.
12. A live channel with backup sources whose player doesn't answer or gives up:
    it reconnects to the same source each time. After five tries without a
    picture the device page shows. No backup source starts.
13. A live channel with backup sources that delivers enough and shows no picture:
    it reconnects to the same source once, through the server if the direct way
    shows nothing. Still no picture: the next backup source starts.
14. A decoder that fails once in the middle of a stream or a whole download: it
    plays on from the same place, with no page, no message and no other source.
15. The same decoder fails again at that place: the device page with **Try again**
    focused, on **Best match** and with a download and a connection too. A failure
    10 minutes later restarts once more.
16. A paused film whose decoder is taken away in the background: on return it
    shows its picture and is still paused, and **Play** goes on at the same place.
    The same again three times: no page.
17. A decoder that fails before the picture has moved: **This device can't decode
    this stream**, as before.
18. A sound output that fails once in the middle of a film: it plays on from the
    same place, as in 14. Again at that place: the device page, as in 15.
19. The server session of a film ends while a failure page is up: ten minutes
    later the page is still there and nothing was opened. **Try again**, another
    source and the next source start at the kept place. Paused before the
    failure: still paused after it.
20. The server is full when a film starts again after a decoder failure, and when
    the viewer skips, on **Best match** too: the failure page with the server's
    reason and **Try again** focused, no other source. **Try again** while it is
    still full: the same page. Once there is room, **Try again** and another
    source play on at the place the viewer wanted.
21. The server of a live channel closes the connection after 45 s, over and over:
    **Reconnecting** each time, the channel plays on at once, and it never stops
    for good. It closes the connection in the first 20 s: the channel plays on 3 s
    later. It comes back with a playlist that is over: still
    **Reconnecting**, no old picture, five tries, then the failure page.
22. A channel that is a file of known length plays to its end: **This recording
    has ended** with **Replay** focused, no reconnect, no other source, also ten
    minutes later. **Replay** starts it from the beginning.
23. A live channel stops while it is paused, or while the app is in the
    background for 20 minutes: nothing is opened. **Play**, or the return,
    reconnects at once. That is the first of the five tries.
24. A live channel plays 10 s and ends, over and over: after five tries the next
    backup source starts, or the failure page shows. One that plays for more than
    a minute between two ends goes on reconnecting to the same source.
25. On Android TV, a live channel without a playlist whose server sends nothing for
    10 s, over and over, with enough media in hand: one connection, no stop, no
    repeat.
26. The same channel closes each connection after 45 s with 20 s of media in hand:
    the next one follows without a stop and without **Reconnecting**. The next one
    is refused: the media in hand plays out, then **Reconnecting**.
27. The same channel closes each connection after exactly 72 s: it goes on. A
    72 s clip without a stated length: **This recording has ended** after it has
    played once.
28. The same channel starts each connection 20 to 50 s before the last picture
    shown: it goes on with new pictures, in sync with the sound, and no second shows
    twice. At most the seconds up to the next full picture are missing.
29. The server starts its clock again with the new connection. It holds the last
    pictures shown: as in 28. It holds none of them: it plays from its start, without
    a stop.
30. The next connection brings only seconds that were already shown: none of them
    shows, the media in hand plays out, then **Reconnecting**.
31. Each connection starts 50 s back and sends no faster than it plays: **Reconnecting**
    once, then the channel plays on, with seconds that show twice.
32. The clock inside one connection jumps 10 s ahead: everything after the jump
    plays.
