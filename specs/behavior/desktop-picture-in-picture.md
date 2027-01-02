# PLAY-PIP-DESKTOP-001 — Picture in picture on desktop

Status: **proposed** for [app#2512](https://github.com/viptv-org/app/issues/2512).

The video moves into a small window that stays above other apps, and VIPTV
stays free for browsing. With the mouse away the window is only the picture.
With the mouse over it, the controls lie along the bottom.

It covers Windows, Linux and macOS. iPhone and iPad follow
[PLAY-PIP-001](ios-picture-in-picture.md), Android
[AUTOPLAY § Picture-in-picture](next-episode-autoplay.md#picture-in-picture),
and a browser draws its own window.

## The button

**Picture in picture** is the web player's control in the web player's place:

- below 1000 wide: after **Next episode** (or **Next channel**), before
  **Mute or unmute**;
- from 1000 wide: after **Fit**, before **Fullscreen**.

It is dimmed before the first picture, while a source opens and on the failure
page. Where VIPTV can't move the picture to another window it is absent.

## Opening and coming back

There is one player. It moves between the windows; it never starts again.

- The picture doesn't stop, jump or go black on the way, and no second stream
  opens. The place it leaves keeps drawing until the new one has drawn.
- Opening from fullscreen leaves fullscreen.
- VIPTV's main window goes to the page **Back** in the player leads to, passing
  over the source picker. It is fully usable: browse, search, change settings.
- The window never opens by itself: not when VIPTV is minimised, and not when
  another page opens. There is no setting for it.

| What the viewer does | The picture | Playback |
|---|---|---|
| **Open in player**, a double-click on the picture, F or Escape | Back in the full player; the main window comes forward, out of the Dock or taskbar when it was minimised | Unchanged |
| **Close**, or the system's close command | Window gone; the main window stays as it is | Paused, position saved |
| Plays a title or channel in the main window | Window gone; the new one plays there | The old one stops, position saved |
| Signs out, or chooses another profile (Kids and PIN profiles included) | Window gone | Stopped, position saved under the profile that was watching |
| The session expires | Window gone | Stopped; the last regular save remains |
| Quits VIPTV, or restarts it for an update | Window gone | Stopped, position saved |

Minimising the main window keeps the small one. The window belongs to the
profile that opened it and never shows over **Who's watching?**, a PIN page or
another profile.

After **Open in player**, **Back** leads where it would have led without the
window. Focus is on the player, as after opening it. After **Close** or a
replacement, focus in the main window doesn't move.

## Shape, size and place

- The window has no title bar and no border of the system. Windows 11 rounds its
  corners as it does for every window; on Linux and macOS they are square.
- It has the shape of the video, so there are no black bars. Every edge and
  corner resizes it, and the shape stays. The edge or corner opposite the
  pointer stays where it is.
- The first time it is 480 wide (a tall video: 480 high), 24 from the right and
  bottom of the free screen area.
- Smallest: 240 wide, or 100 high for a very wide video. Largest: as much of
  the free screen area as the shape allows.
- The top band moves it: the whole width, 44 high (36 below 340 wide), except
  the two buttons in it. It works with the controls shown or hidden. The window
  goes anywhere and stays where it is left. Nothing snaps.
- The outer 6 px resize, 14 px at the corners. They win over the band, and the
  buttons win over both. The pointer shows the system's resize arrows there.
- A video with another shape (the next episode, another channel) keeps the
  width and the nearest screen corner.
- VIPTV remembers size and place on this device. If that place is no longer
  on a screen, the window opens whole on the nearest one.

## On top

The window is above every other app. The pin turns that off and on, and the
choice is remembered. On is the accent on an accent 0.16 disc; off is
`text.primary`. Where the system doesn't let an app stay on top, the pin is
absent.

## Mouse away: only the picture

No progress line, title or button. These still show
without the mouse, because they ask for an answer or belong to the picture:
subtitles, **Skip intro**, its undo notice, **Up next**, the still-watching
question, a wait and a failure.

## Mouse over: the controls

They fade in when the mouse enters the window and out when it leaves. They stay
while it is over the window, during a drag or a resize, and while the keyboard
is in them. A key that does something shows them for 4 s.

Over the picture: black from 0.66 at the top to clear at 32 %, and from clear at
50 % to 0.86 at the bottom.

- **Top:** the title 14/18 600 and a line 12/16 500 under it, 14 from the left.
  At the right, 8 from the edge, **Open in player** and **Close**, 32 round,
  glyphs 17 and 18.
- **Bottom:** the timeline, 4 high, with its knob, 9 above the row; the row is
  12 from the sides and 10 from the bottom.
- **Row:** **Play** or **Pause** 40 round in the accent, the rest 34 round with
  19 glyphs, in the order of the table.

| Control | From 420 wide | 340 to 419 | Below 340 |
|---|---|---|---|
| Title and second line | ✓ | ✓ | – |
| Open in player, Close | ✓ | ✓ | ✓ 26 round |
| Timeline | ✓ | ✓ | ✓ no knob |
| Play or Pause | ✓ | ✓ | ✓ 28 round |
| Back and Forward 10 seconds | ✓ | ✓ | ✓ 28 round |
| Mute or unmute | ✓ | ✓ | ✓ 28 round, at the right |
| Volume slider, 58 wide | ✓ | – | – |
| Time | ✓ | – | – |
| Subtitles | ✓ | ✓ | – |
| Keep on top | ✓ | ✓ | – |

- The second line is the year and the time left for a film
  (`2026 · 1h 04m left`), and the episode and the time left for an episode
  (`S1 E2 · 31m left`).
- **Subtitles** turns them off, and on again with the track last chosen. On is
  the accent. Without a subtitle track it is absent. Tracks, size and audio are
  chosen in the full player.
- A control that is absent leaves no gap.

## Mouse and keys

| Input | What it does |
|---|---|
| Click on the picture | Play or pause, as in the player |
| Double-click on the picture | Back to the full player |
| Scroll up or down | Volume by 5 %, with the level in the notice pill |
| Space, K | Play or pause |
| Left and Right, J and L | 5 and 10 seconds back or forward |
| Up, Down, M | Volume, mute |
| Page Up, Page Down | Next or previous channel |
| F, Escape | Back to the full player |
| Tab | Into the controls: the row, then **Open in player** and **Close** |

Keys go to the window the viewer clicked last. Keyboard media keys and the
system's media controls follow the playing video wherever it is.

A double-click on the top band does nothing.

## Subtitles and prompts

- **Subtitles** are the player's, provider subtitles included, with the viewer's
  look. The size follows the window's height and is never below 12. They rise
  above the controls.
- **Skip intro** and the other skips stand at the right, above the subtitles'
  place, as long as they do in the player. After an automatic skip its notice
  and **Undo** take that place.
- **Up next** lies along the bottom over the same shade: the still 112 × 63, the
  eyebrow **Up next**, the title, the episode and its length, then **Next episode
  in [N]** and **Watch credits**. Below 340 wide it is the title, the primary
  button and a 28 round × named **Watch credits**. The rules and the countdown
  are [AUTOPLAY's](next-episode-autoplay.md). The next episode starts in the
  window. On **Always ask** the window ends, and the source picker opens in the
  main window.
- **Are you still watching?** has **Continue watching** and **Back to the show**.
  **Back to the show** ends the window and opens the show in the main window.
  Below 340 wide it is a 28 round × with that name.
- **The end** of a film or a last episode returns to the full player's end page,
  without taking the screen from another app.
- **A wait** shows the ring, 28, in the middle. A source that fails keeps the
  window while VIPTV tries the next one.
- **The failure page** is **This source stopped working** (or the headline the
  player would show) over `color.bg`, with one button, **Open in player**. The
  choices wait there.

## Live TV

The top shows the channel's number and name, and under it the programme and its
end (`Evening News · until 6:30`). There is no timeline, time or skip. The row
is **Play** or **Pause**, **Previous channel**, **Next channel**, **Mute or
unmute**, the slider, **LIVE**, then **Favourite channel** and **Keep on top**.

- Below 420 the slider and **LIVE** go. Below 340 it is **Play** or **Pause**,
  the two channel buttons and **Mute or unmute**.
- Another channel opens in the window. The favourite is the guide's, and it
  shows in the same frame.

## While the window shows

- The main window has no trace of the player: no bar, no placeholder.
- Continue Watching in the main window follows each save.
- [Close an idle player](idle-player-close.md) counts a paused window like a
  paused player.
- The screen stays awake as it does for the player.

## Accessibility

- The window's name is **Picture in picture · [Title]**.
- Every button has the name in this spec, and the toggles say on or off.
- With reduced motion the controls appear and go without a fade.

## Acceptance

1. **PLAY-PIPD-1:** a film, an episode and a live channel move into the window
   and back without a pause, a black frame or a second stream, in the Windows,
   Linux and macOS packages.
2. **PLAY-PIPD-2:** with the mouse away only the picture shows. With the mouse
   over it the controls of the table for that width show, and nothing overlaps
   from 240 wide to the whole screen.
3. **PLAY-PIPD-3:** every edge and corner resizes and keeps the shape. The top
   band moves the window, with the controls hidden too, and its two buttons
   still work. Nothing snaps.
4. **PLAY-PIPD-4:** size, place and the pin survive a restart. A place on a
   screen that is gone comes back whole on one that is there.
5. **PLAY-PIPD-5:** while the window plays, the main window opens pages,
   searches and scrolls, and the picture goes on with the main window minimised.
6. **PLAY-PIPD-6:** **Open in player** returns without a jump, and **Back** then
   leads where it did before the window.
7. **PLAY-PIPD-7:** **Close** pauses and saves. Continue Watching resumes there.
8. **PLAY-PIPD-8:** another title, sign-out, another profile and quitting end
   the window, and the position is saved under the profile that was watching.
   Two players never run at once.
9. **PLAY-PIPD-9:** Up next, Skip intro, subtitles, channel up and down and the
   favourite work in the window.
10. **PLAY-PIPD-10:** Space, scroll and double-click do what the table says.

## Unknowns

- The move is measured in the packaged Windows and Linux apps on virtual
  machines: 4 to 39 ms from the request to the first picture in the other
  window, at most 55 ms between two pictures, no black frame and one connection
  to the video. Real graphics hardware is not measured.
- On macOS only an unpackaged build is measured, because VIPTV has no macOS
  package yet.
- A Linux desktop without a compositor shows a dark patch for a few frames where
  the small window was.
- Some Linux desktops (Wayland without X11) decide themselves where a window
  goes and whether it stays on top.
- On Linux with the optional GPU picture path the button is absent, because that
  path ties the picture to one window.
