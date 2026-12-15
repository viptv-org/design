# ACCT-SPLIT-001 — Account, profile and device settings

Status: **implemented**, not device-verified. The grouped shell, the Profile
page and every This device and Account row below exist on phone, tablet,
desktop, web and TV at the source revision cited next. Implemented is not
verified: no device evidence exists for these layouts (see [Unknowns](#unknowns)).

**Proposed** ([design#291](https://github.com/viptv-org/design/issues/291)): the
group order in [The five groups](#the-five-groups), with Account above This
device and About and Help in their own last group. The app at `62e0c949`
still draws Profile, Playback, This device (with About and Help), Account;
app#1456 and tv-web#206 implement the new order.

Not built: the **Notifications** row has no page (app#243); recovery codes and
editing the account's display name or username have no route; the phone
**Watch on TV** page has no **Open the remote** action and no **Remote button**,
**Vibrate on press**, **Keep screen on**, **Change TV** or **Forget this TV**
rows yet, and the error and permission lifecycle plus the browser dialog are
app#489 and later, still proposed (`components.md` §11). A TV signs in from
another device's **Account › Add a device**, not the phone remote.

Source revisions: the KMP app's Settings at app `62e0c949`
(`features/settings/`, `state/ControllerAccountDevices.kt`,
`state/ControllerAccountDeletion.kt`, `state/ControllerAccountPassword.kt`,
`state/SettingsPage.kt`, `state/SettingsRoute.kt`). **Source integrations**
below specifies the unified IPTV/Xtream, M3U and VIPTV Sources page (superseding
the earlier standalone Xtream connections baseline); **VOD matches** and
**Playback gateways** describe **baseline** app behavior and cite their own
revisions.
Backend routes are cited from `server/src/routes.rs`,
`server/src/auth/middleware.rs`, `server/src/auth/actions.rs` and
`server/src/kids/` in viptv-org/backend. A paired device session carries its
account's role and has the same permissions as a password sign-in
(viptv-org/backend#388).

[Roles](#roles) is **proposed**
([design#287](https://github.com/viptv-org/design/issues/287)): backend#459 and
app#1440 implement it. Until they land, the baseline is backend `04bcbfc`, where
the Household PIN, device sign-outs and gateway writes answer
`403 owner_required` to a member account session.

Reference boards exist for the parts, not for the split: `M3Settings`,
`T3Settings`, `D3SetGeneral`, `W3Account`, `W3Recovery`, `M3Recovery`,
`D3Recovery`, `W3Parental`, `M3Parental`, `M3ProfileEdit`, `Tv3ProfileEdit`,
`Tv3SetAbout`, `Tv3SetParental`, `Tv3SignOut`, `SkSettings` and `SkSettingsOff`
in `viptv-design-system/reference/screens/`. Where a board and this contract
disagree, this contract wins for the group order and the row lists; the boards
win for geometry and type.

## Intent

Settings is one door with four rooms and a way out. A viewer changes the thing
they are looking at: the person watching (Profile), how it plays (Playback), the
household they signed in to (Account), or the machine in their hand (This
device). **About & Help** closes the list: it changes nothing, so it never sits
between the rows that do.

The groups keep four kinds of row apart. A flat list makes "Account" read as
"my profile", and a sidebar headed **Account** makes a per-profile preference
look account-wide. The labels answer "whose setting is this?" before a row
is opened.

## Who owns what

Every row below is one setting or one action, with its real owner. "Account",
"Profile" and "Server owner" are the terms in [CONTEXT.md](../../CONTEXT.md).
[Roles](#roles) states who may write each one.

| Setting or action | Owner | Routes |
|---|---|---|
| Display name, `@username`, role | Account | `GET /auth/me`; no edit route |
| Password | Account | `POST /auth/password` (current and new password) |
| Recovery codes | Account | issued once at register/recover; no list or regenerate route |
| Household PIN | Account | `GET /parent/status`, `POST /parent/unlock`, `PUT /parent/pin` |
| Add-ons (inventory) | Account | `GET /addons`; `POST /addons`, `PATCH/DELETE /addons/:id` |
| Add-on on/off for a profile | Profile | `GET/PUT /profiles/:id/addon-activation`, `GET/PUT /profiles/:id/integrations` |
| Source integrations (IPTV/Xtream accounts, M3U playlists and VIPTV Sources) | Account | `GET/POST/PATCH/DELETE /iptv/connections` (credentials, status/check, refresh, adult/XXX filter, live-default and Live TV category/lineup routes), `GET/PUT /profiles/:id/source-integrations`, `DELETE /profiles/:id/source-integrations/:connection` |
| VOD match overrides | Account | `GET/PUT /iptv/matches` |
| Playback gateways and their grants | The account that registered the gateway | `GET/POST /gateways`, `PATCH/PUT/DELETE /gateways/:id`, `GET/PUT /gateways/:id/grants`, `POST /gateways/:id/check` |
| Share a gateway with all server accounts | Server owner, on a gateway it registered | `share_with_all_accounts` on `POST /gateways`, `PATCH/PUT /gateways/:id` |
| Devices and sessions | Account | `GET /account/devices`, `GET /auth/sessions`; `DELETE /account/devices`, `DELETE /account/devices/:id`, `DELETE /auth/sessions`, `POST /auth/device/revoke`, `DELETE /devices/:id`; proposed: `PATCH /account/devices/:id` (rename) and signing out every session but the current one (backend#463) |
| Server administration: account directory, any account's devices, audit log | Server owner | `GET /auth/accounts`, `GET /admin/devices`, `DELETE /admin/devices/:id`, `GET /auth/events` |
| Add a device (pairing code approval) | Account | `POST /auth/device/lookup|approve|deny` for any session |
| Delete account | Account | `DELETE /auth/account` (username, password, household PIN) |
| Profile name and avatar | Profile | `PATCH /profiles/:id`, `DELETE /profiles/:id` |
| Kids flag and age limit | Profile | `GET/PUT /profiles/:id/kids` |
| Approved and blocked titles | Profile | `GET/POST /profiles/:id/approvals`, `GET /parent/search` |
| Profile lock (local builds) | Device + profile | local store only |
| Language: default audio and subtitles | Profile | `GET/PUT /profiles/:id/preferences` |
| Source selection, quality, HDR, subtitle mode, size and colour | Profile | `GET/PUT /profiles/:id/preferences` |
| Linked services (Simkl — watch tracking/sync and "More like this" enrichment) | Profile | `GET/DELETE /profiles/:id/simkl`, `POST /profiles/:id/simkl/authorize` |
| Import from Stremio | Profile | `POST /profiles/:id/imports/stremio/preview|…/review|…/apply` |
| Autoplay next episode | Device | app-local; `PLAY-NEXT-AUTOPLAY-001` |
| Display (accent, text size, reduce motion, screen saver, fit) | Device | TV local store |
| App updates, diagnostics, licences | Device | app updates: the signed-in server's `/updates/android/update.json` and the APK it names |

### Roles

Proposed ([design#287](https://github.com/viptv-org/design/issues/287)).

- **Every account manages itself.** An account session, `owner` or `member`,
  password or paired, writes every row owned by **Account** above for its own
  `account_id`: the Household PIN, its own devices and sessions (one, or all of
  them), add-ons, source integrations, VOD matches, and the gateways it
  registers with their grants. No own-account write answers `owner_required`.
- **The server owner administers the server.** `role == "owner"` adds only the
  **Server owner** rows: the account directory, listing and revoking any
  account's devices, the audit log, the last-owner guard on
  `DELETE /auth/account` (`409 last_owner`, "Other accounts still need an
  owner. Have them delete their accounts first."), and sharing its own gateway
  with all server accounts. A member calling one answers `403 owner_required`.
  The app has no page for the directory, cross-account devices or the audit
  log.
- **Only kids profiles are restricted.** Every non-kids profile watches,
  favourites, saves to My List and plays without limits. While the active
  profile is a kids profile and the household PIN has not unlocked the
  session, every own-account write above answers `403 parent_required`, and
  the matching capability below reads false. Reads stay open, and **Sign out**
  of this device is never gated.
- **Other accounts are invisible.** An identifier that belongs to another
  account (a device, session, add-on, connection or gateway the caller cannot
  use) answers `404` with that resource's not-found code, exactly as an
  identifier that does not exist. A write never reaches another account's
  rows.

`GET /auth/me` and `/bootstrap` report three booleans under `capabilities`:

| Capability | True when | Gates |
|---|---|---|
| `manage_account` | `role == "owner"` | Server administration and **Share with all server accounts** |
| `manage_own_account` | an `owner` or `member` account session whose active profile passes the parent check | Household PIN, device and session sign-outs, **Register gateway** |
| `manage_integrations` | the same condition as `manage_own_account` | Add-ons, source integrations, VOD matches ([ACCOUNT-INTEGRATIONS-01](integration-permissions.md)) |

A server that omits `manage_own_account` or `manage_integrations` is older
than this rule: the client keeps that capability's writes for
`role == "owner" && manage_account` and shows a member the legacy read-only
note. It never infers member permission from a missing field, and an explicit
false wins over that fallback. Per-gateway writes also need the gateway's own
`can_manage`.

A settings page whose writes are gated (Household PIN, Devices & sessions,
Add-ons, Source integrations, VOD matches, Playback gateways) shows one message
at a time: a failed request shows its error alone, otherwise a session whose
capability is false reads the page's read-only note. Never both, and never the
same sentence twice. The note for a restricted kids profile is **"Unlock
parental controls or switch to an adult profile to change this."**; the legacy
note on an older server is the page's own owner line in
[copy.md](../../viptv-design-system/copy.md#settings).

There is **no sign-in email** anywhere: an account is a `username`, a display
`name` and a password, and nothing sends mail. The identity page shows the
display name and `@username`, never an email row.

Simkl is profile-scoped and lives under **Profile › Linked services** for watch
tracking/sync and Simkl enrichment ("More like this"). Simkl is not a metadata
or catalog browsing provider. No account-wide link exists, so the Account group
has no **Linked services** row until one does.

## The five groups

The same five groups, in this order, on every platform: phone, tablet, desktop,
web, Android TV and tv-web. A row appears only where the platform implements
it, and a group with no rows on a platform is left out together with its label.

| # | Group | Rows |
|---|---|---|
| 1 | **Profile** | Profile · Switch profile (TV only) · Linked services · Parental controls · Import from Stremio |
| 2 | **Playback** | Playback · Subtitles & audio |
| 3 | **Account** | Account · Password · Household PIN · Devices & sessions · Add a device · Add-ons · Source integrations · VOD matches · Playback gateways · Sign out · Delete account |
| 4 | **This device** | Display (TV) · Downloads (where the platform has downloads) · Watch on TV (Android phone and tablet) · Notifications (only where implemented) |
| 5 | **About & Help** | About · Help |

- **About & Help** is always the last group, and **About** and **Help** are the
  last rows of Settings on every platform. Nothing is drawn below **Help**: no
  pinned row, no footer action.
- **Sign out** and **Delete account** are the last two rows of the Account group,
  in that order, on every platform where they exist, so they sit above This
  device and About & Help. They are never pinned to the bottom of a rail or
  list, and never moved below About & Help. On TV, where Delete account is
  absent, Sign out is the Account group's last row.
- Web, desktop and iOS have no This device rows today (Downloads, Watch on TV
  and Display are absent there), so their Settings shows four groups:
  Profile, Playback, Account, About & Help. No **This device** label is drawn
  over an empty group.

- **Profile** opens the page in [Profile](#profile): the current profile's name,
  avatar, kids flag, maturity limit, approved titles, lock, language, linked
  services and delete. The shell's profile card above the groups carries the
  switcher, so only TV needs a separate **Switch profile** entry (in its Settings list).
- **Parental controls** is the existing per-profile limits page (every profile's
  kids flag, age limit, approved and blocked titles). The household PIN that
  gates it is an account value and sits under Account. app#255 makes every one
  of those controls adjustable in the app.
- **Playback** and **Subtitles & audio** stay one page each, per profile, as
  `PLAY-NEXT-AUTOPLAY-001` and `PLAY-SUBTITLE-MODE-001` define them. **Autoplay
  next episode** keeps its note **"Plays the next episode after a 10-second
  countdown. Applies to this device."**
- **This device** holds what changes this machine only. **Display** exists on TV;
  **Downloads** where the platform downloads (`DOWNLOADS-001`).
  **Notifications** appears only once it has a real page (app#243); until then no
  layout shows the row, because a row that opens "not available on this
  connection yet" is not a setting. The phone and tablet **Watch on TV** row
  (AND-038) ships at app `09fef5c7`
  ([app#512](https://github.com/viptv-org/app/pull/512)): it reads **Off** until
  a TV is paired, then the TV name, with **Use this phone as a Vizio TV remote**
  as its note, and it opens the **Watch on TV** page — the setup flow, or a
  status card once a TV is paired. `watchOnTvAvailable()` gates it to
  non-television Android UI modes, so Android TV, iOS, desktop and web show no
  row. The setup flow and remote surface ship per `components.md` §11.
- **Account** holds the household's own state, and it is visible to everyone
  signed in: signing out stays reachable from every device, a member's TV and
  phone included. See [Account](#account) for the rows a device session cannot
  use. **Add a device** is the only place a TV signs in, and only an account
  session can approve it: the TV shows a code, and a phone, computer or the web
  dashboard approves it.
- **About & Help** holds **About** (About VIPTV: version, updates, credits and
  licences) and **Help**. Both exist without a server and need no account.

Local mode (no server) keeps the same shell and order. Profile and Playback rows
that need a server are absent rather than disabled, Account holds **Add a
device** and **Sign out**, whose row reads **Change connection** in local mode,
and This device and About & Help keep their rows.

## Settings shell per platform

### Phone (390 × 844)

`M3Settings` geometry, unchanged: header 102 high over a 0.78 ground with a 48
row inside it (44 back button, 17/700 centred title), content padding 110 / 16 /
120, groups 18 apart, group card radius 14 on a 0.06 white fill with rows
8 / 16 padded and a hairline between them, row label 15/600, note 13/500 in
`text-secondary`, value 14/400 in `text-secondary`, chevron in `text-tertiary`,
44 minimum target.

- The profile card stays at the top, above the first group: 56 avatar, name
  18/700, **Switch profile** 14/500, chevron.
- **Group label:** 11/700, +0.08em, uppercase, `text.tertiary`, 8 above its card
  and 2 below the previous card. No board draws group labels on phone; the type
  role is the eyebrow from `tokens.json` and the spacing follows the 18 group
  gap it sits inside.
- Sub-pages replace the list (pushed page with a 48 back row), never a dialog,
  except the dialogs named in [Inputs](#inputs).
- **Sign out** and **Delete account** close the Account card in danger text;
  Sign out opens the existing confirmation. The This device and About & Help
  cards follow below them.

### Tablet (1194 × 834)

`T3Settings` two-pane: 360 rail with 40 / 16 padding, rows 10 / 12 padded at
radius 14 with a 44 avatar in the profile card, section rows
8 / 16 at radius 12, 15/600 labels, the current row on a 0.10 white fill; detail
pane from x 360 with 40 padding, page title 26/700, group card radius 16 on a
0.05 white fill with 6 padding and 8 / 16 rows, note 13/500, value 14/400, toggle
45 × 26.

- Rail group labels: 11/700 uppercase, `text.tertiary`, 12/16 padding, 12 above
  the group's first row and 16 below its last.
- The rail keeps the profile card above the groups and the groups scroll under
  it; the detail pane scrolls on its own.

### Desktop app (1440 × 900)

`D3SetGeneral` two-pane: 260 rail with 28 / 16 padding, rows 8 / 12 at radius 8,
14/600 labels, the current row on a 0.10 white fill; content from x 260 with
28 / 48 padding, page title 24/700, group cards radius 12 on a 0.05 white fill
with 4 padding and 8 / 16 rows at radius 12, label 15/600, note 13/500, value
14/400, toggle 45 × 26, inline action 32 high at radius 10 with a 0.14 inset
ring.

- Rail group labels: 12/700, +0.06em, uppercase, `text.tertiary`, 8/12 padding.
- The desktop app is pointer-only (`DESK-PLAYBACK-2026-10-03`): no keyboard
  focus ring, no Tab order, no arrow navigation. Group labels are headings for
  assistive technology and nothing more.

### Web (1280 × 800, 1440 × 900)

`W3Account`: `main` on a 100 / 57 / 40 grid with 48 gap and columns
`240px minmax(0, 760px)`; nav title 26/700 with 0 / 12 / 14 padding; nav rows
min-height 40, 8 / 16 padded at radius 8, 14/600, current row on a 0.10 white
fill; content page title 24/700, lead line 14/400 `text-secondary`, group card on
a 0.05 white fill with 14 / 16 rows, an icon tile 40 at radius 10 on a 0.08
white fill, label 15/600, note 13/500, inline action 32 high at radius 10 with a
0.14 inset ring and 13/700, destructive action 240 × 40 at radius 12 on a
`rgba(229,72,77,0.14)` fill in `#FF8A80`.

- Nav group labels: 12/700 uppercase, `text.tertiary`, 12/16 padding.
- A window narrower than 640 uses the phone layout instead.

### TV (1920 × 1080)

`Tv3SetAbout` / `Tv3SignOut` geometry, unchanged: 560 sidebar on `surface-1`
with the **Settings** title at 96 / 96 (44/700), rows 440 × 72 at x 72 from
y 196, 24 side padding, radius 12, icon 28 and 18 gap, 26/500 label and 26/700
when current; content column at x 640, 1184 wide, page title 40/700, rows
1184 × 96 at radius 14 with 28 side padding, label 26/600, note 20/500, value
24/500, 8 gap between rows; a destructive row is 80 high with `#FF8A80` text.

- The rail gains **Profile** and its **Profiles** entry is renamed **Switch
  profile**, so the page and the switcher are not confusable. **Profile** opens
  the page in [Profile](#profile).
- Rail group labels sit in the expanded 520 labelled menu
  (`components.md` §7): 18/700, +0.08em, uppercase, `text.tertiary`,
  24 × scale above a group's first row and 8 × scale below its last. They are
  not focus stops.
- The rail scrolls as one list in the group order, so Down from the last
  Account row moves to Display and Down from Display to About. **About** and
  **Help** are the rail's last focus stops; Down on the last one does nothing.
- tv-web follows the same five groups in the same order on browser, webOS,
  Tizen and Roku hosts: **Sign out** is the Account group's last rail row in
  place of a row pinned to the rail's bottom, and **About VIPTV** sits in About &
  Help, not under Account.
- `Tv3SetParental` keeps its title **Parental controls** and moves under Profile:
  it lists every profile's limits with the profile pills at the top. The
  household PIN's last row (**PIN to leave [name]'s profile**) opens the PIN
  dialog from there, so TV needs no separate Household PIN page.

## Profile

One page, the current profile, title **Profile** (phone, tablet, desktop, web)
and the same rows on TV. Every row edits the profile that is selected; the
profile switcher at the top of the shell changes which one.

| Row | Value | Note | Opens |
|---|---|---|---|
| Name | `[name]` | — | Text entry (dialog on TV and desktop, sheet on phone) |
| Avatar | — (thumbnail at left) | — | The avatar picker: worlds as chips, a grid page at a time (15 on phone, 18 on tablet, desktop and TV), Previous / Next, **"[468] avatars. Pick a world, then pick your character."** |
| Kids profile | On / Off | **"Limits titles, search and Live for this profile."** | A toggle. Turning it on asks for the household PIN when none is set for the session |
| Maturity limit | **All ratings** or the chosen rating | **"Titles above this rating are hidden for this profile"** | Choice list: `G` `PG` `PG-13` `R` `NC-17` for movies and `TV-Y` `TV-Y7` `TV-G` `TV-PG` `TV-14` `TV-MA` for series, as `Tv3SetParental` draws them |
| Approved titles | `[N]` | **"Only these titles show in the kids library"** | The approved-titles page (`/parent/search` plus the profile's approvals). Shown only while Kids profile is on |
| Profile lock | On / Off | **"Ask for a PIN before this profile opens"** | Local builds: set, change or remove a 4–8 digit local PIN. Server accounts: the row opens Parental controls, because the household PIN is what locks a kids profile |
| Language | **"[Audio language] · [Subtitle language]"**, or **"Original language"** when unset | **"Default audio and subtitles for this profile"** | Playback › Subtitles & audio, which owns the one editor for these values |
| Delete profile | — | Danger row | **Delete [name]?** · **"This permanently removes this profile's watch history, favorites and preferences."** · Cancel · Delete profile (danger) |

- **Kids flag, maturity limit and approved titles are the same values** the
  Parental controls page edits. Whichever page saves, both show the new value.
- **Delete profile** is absent when it is the account's only profile, and when
  the server reports the profile as primary (`canDelete` false).
- **Language** is a summary, not a second editor: it opens the page that already
  holds the preferred audio and subtitle languages, so the two can never
  disagree. Menus are English only; no row offers a menu language.
- After a successful save the page stays put and shows the new value. A failed
  save keeps the typed value in the field and shows the error line; the row's
  stored value does not change.
- Back from Profile returns to the row that opened it on every layout, and on TV
  the remote returns to the **Profile** rail row.

## Account

Title **Account**. Rows, in order, each its own page or dialog:

1. **Account** — the identity page: **Name** `[display name]`, **Username**
   `@[username]`, **Role** `Owner` or `Member`. Read-only, because no route edits
   them. The name is set when the account is created.
2. **Password** — the page in [Change password](#change-password). The row is
   absent only on a server that predates the route (it answers 404).
3. **Household PIN** — set, change or remove the household PIN: **"Use a 4–8
   digit PIN to protect leaving kids profiles. Turn off kids mode on all profiles
   before removing the PIN."** Removing it is disabled while any profile has kids
   mode on, with **"Turn off kids restrictions on all profiles before removing
   the PIN."** Any account session with `manage_own_account` sets, changes or
   removes its own account's PIN.
4. **Devices & sessions** — the page in [Devices and sessions](#devices-and-sessions).
   Any account session with `manage_own_account` signs out its own devices.
5. **Add a device** — the page where a TV signs in, opened from a device that
   is signed in, paired or by password.
   **Add a device**, with
   **"Open VIPTV on the other device, choose Sign in, then enter the code it
   shows."** — or **"…then scan the code it shows."** where the platform offers
   scanning — then the 8-character code and **Continue**, **Sign in this
   device?** · **"Only continue if the code matches the one on that device."** ·
   **Sign in this device** / **Deny**, and **Device signed in** ("It can now pick
   its profile.") or **Denied** ("That device will not be signed in."). Both end
   on **Add another device**. Local mode has no server to approve a code, so the
   page reads **"TV sign-in uses a server account. Sign in to the same server on
   both devices to share profiles and progress."** with **Change connection**.
   This page, not a Settings row of its own, is how pairing is reached.
6. **Add-ons** — the existing inventory page. Add-ons belong to the account;
   any account session with `manage_integrations` installs, enables, disables
   or removes one. The switch
   on a row enables one for the current profile and the page says so. A source's
   **Configure [add-on]** (`components.md` §6, SRC-ROW-MENU-001) opens this page
   on that add-on: its row is scrolled into view, focused and drawn with the
   row's focus fill plus a 2 dp accent ring, on phone, tablet, desktop, web and
   TV. The ring is the arrival marker and is gone once the page is left; the row
   is otherwise the ordinary inventory row, so the switch turns the add-on off in
   one action. Back leaves Settings for the screen the picker was opened over,
   as Back from any Settings entry does; the picker is not restored. A row whose
   manifest declares `behaviorHints.configurable` also carries **Reconfigure**,
   which changes that add-on's own settings: the server hands out a short-lived
   link (`POST /api/addons/:id/configure-link`, relative to the server origin,
   five minutes), and the app opens it in the browser on phone, tablet, desktop
   and web. The token stays on the server: the client only ever holds the
   ticketed path. **Reconfigure** follows `manage_integrations`, like every
   other add-on write. On TV, where OK on a row toggles the switch, holding OK opens
   the **Manage [Addon]** panel and **Reconfigure** there opens the same link as
   a QR code with its address, "This code expires in 5 minutes." and **New
   code** for a stale one; a request the server refuses shows "Couldn't get the
   configure link." with the server's own line, **Try again** and **Close**.
7. **Source integrations** — the single place to manage the account's
   IPTV/Xtream accounts (multi-account, connection status/expiry/streams info,
   optional adult/XXX content filtering, sync/check, Live TV categories & lineup
   manager), M3U playlists and VIPTV Sources; see
   [Source integrations](#source-integrations). Any account session with
   `manage_integrations` adds, changes or removes its own connections.
8. **VOD matches** — provider titles and their metadata overrides; see
   [VOD matches](#vod-matches-baseline).
9. **Playback gateways** — the account's own gateways, gateways shared with it,
   and their access grants; see
   [Playback gateways](#playback-gateways-baseline).
10. **Sign out** — danger, last but one, with the existing confirmation. Title
    **Sign out of VIPTV on this phone?** on phone, **Sign out of VIPTV on this
    device?** on tablet, desktop and web, **Sign out of this TV?** on TV, with
    **"Your profiles and progress stay on your account."** · Cancel · Sign out
    (danger). In local mode the row reads **Change connection** and asks
    **Change connection?** with **"Your local library and progress stay on this
    device. You'll choose a server or local mode next."** (TV: **"Your local
    library and progress stay on this TV. You'll choose a server or local mode
    next."**) · Cancel · Change connection (danger).
11. **Delete account** — danger, last, the page in
    [Delete account](#delete-account).

A paired session has the same rows as a password sign-in. The TV does not
implement **Password**, **Household PIN** or **Delete account**, so those rows
are absent there; its **Devices & sessions** page renames and signs out other
devices but has no **Sign out of all devices**.

A member account session has the same Account rows and the same write actions
as the server owner's; [Roles](#roles) is the rule. The only owner-only control
on these pages is **Share with all server accounts** on Playback gateways.

Account-level provider pages sit after **Add-ons** and before **Sign out**:
**Source integrations**, **VOD matches** and **Playback gateways**. There is no
separate **Xtream connections** row or page; Xtream accounts live inside
**Source integrations**. Gateway access grants are managed from the Playback
gateways page by the account that registered the gateway.

### Source integrations

**Account › Source integrations** is the single place to manage all account
source integrations: **IPTV/Xtream accounts**, **M3U playlists** and **VIPTV
Sources** (unifying the previous standalone Xtream connections baseline at
[app `c053998c727b66ef601a81da25a136eccc0b211f`](https://github.com/viptv-org/app/commit/c053998c727b66ef601a81da25a136eccc0b211f)).

- **IPTV/Xtream accounts (multi-account):** lists every Xtream account
  configured on this VIPTV account (up to the server limit of 64 connections).
  Each connection shows its name, **Enabled** or **Disabled**, provider account
  status/expiry and active/max streams info when available, sync state (**Sync
  queued**, **Syncing**, **Up to date**, **Sync failed**, **Sync cancelled** or
  **Not synced yet**), enabled content scopes (**Live TV**, **Movies**,
  **Series**, or **No content enabled**), and its optional adult/XXX content
  filtering state. A failed check or refresh also shows the provider's mapped
  error. **Default live playlist** appears when at least one enabled live
  connection exists, lists the enabled live connections, and marks the selected
  row **Default live**.
- **Adding, editing and checking IPTV/Xtream accounts:** an authorized session
  adds an account with **Connection name**, **Server URL**, **Username**,
  **Password**, **Available content** choices (**Connection enabled**, **Live
  TV**, **Movies**, **Series**) and optional adult/XXX content filtering. The
  primary action is **Add connection** and stays disabled until required values
  are valid. Saved server URL, username and password are never rendered again
  after save; saved credentials are never shown. Editing changes the name,
  content scopes and adult/XXX content filter only, with the note **"The server
  address and username stay as they are. Saved credentials are never shown."**
  **Replace password** asks only for **New password**. Each connection offers
  **Edit**, **Replace password**, **Sync now** / connection check, **Use as
  default live** when eligible, **Live TV categories & lineup** management, and
  **Remove**. Sync shows its returned state and any provider error; the page
  notice reads **"Sync requested. Refresh the list to check progress."** and a
  saved default notice reads **"Default live playlist saved."**
- **Live TV categories & lineup manager:** inside **Source integrations**, each
  enabled live connection lets the owner curate Live TV categories and channel
  lineup visibility/order without leaving Settings or maintaining a second
  configuration screen.
- **M3U playlists:** managed on the same page alongside IPTV/Xtream accounts —
  add, configure, refresh/check and remove M3U playlist connections, and manage
  their Live TV categories and default live eligibility through the same source
  list.
- **VIPTV Sources:** configured, toggled and removed from the same unified page
  rather than a separate screen.
- **List states and removal:** the list offers adding a connection, **Refresh
  list**, and a connection count. An empty IPTV list reads **"No Xtream
  connections yet. Add one to browse its catalogues."** A failed initial load
  reads **"Could not load connections."** with **Retry**; while no request has
  loaded the list it reads **"Connections are not loaded."** Remove opens
  **Remove [connection name]?** with **"This removes the connection and its
  saved credentials. Its catalogues and live channels stop showing. Viewing
  history is kept."** and **Remove** / **Cancel**. A connection whose
  credentials have not been migrated shows **"Operator migration required before
  this connection can be changed."** and disables Edit, Replace password, Sync
  now and Remove.
- **Permissions and errors:** any account session with `manage_integrations`
  changes its own integrations, paired sessions included. A restricted kids
  profile reads **"Unlock parental controls or switch to an adult profile to
  change this."** and has no write actions; a member on a server that omits
  `manage_integrations` reads **"Only the account owner can change
  connections."** A failed request shows its error instead of the read-only
  line, never both. Server/provider errors use mapped copy, including **"The
  provider rejected this login. Check the username, password and
  subscription."**, **"This provider login is already in your account."**,
  **"This account has reached its limit of 64 connections."**, **"This server
  cannot store credentials, so connections cannot be changed here."**, and
  **"The provider could not be reached. Try again."**
- **Navigation and focus:** on TV, the page replaces the list in place. Enter
  opens a connection's action page; Up/Down move through the list and actions,
  Left returns to the rail, and Back returns focus to the **Source
  integrations** rail row. Forms and remove confirmation keep Cancel available
  and return focus to their opener. Touch layouts use a sheet; pointer layouts
  use a dialog for forms.

### VOD matches (baseline)

Source revision: [app `01a7fa3ae43d016df059bacf39b4bcefb01f6391`](https://github.com/viptv-org/app/commit/01a7fa3ae43d016df059bacf39b4bcefb01f6391).

**VOD matches** lists provider titles without a metadata match. The lead reads
**"Provider titles without a metadata match. Set the metadata ID a title should
resolve to."** Filters are **Provider** (default **All providers**), **Type**
(default **All types**, with **Movies** and **Series**) and **Search titles**.
Rows show the title, provider, type, optional year, **No metadata match** or
**Matched to [metadata ID]**, and **Match title** or **Edit match**. **Load more
titles** appears when another page is available.

Selecting a row opens **Match title** or **Edit match** with its title, type,
provider, the **Metadata ID** field, the hint **"For example tt0111161 or
tmdb:550."**, and **Save match** / **Cancel**. Saving updates that row in place
and leaves the page, row order, filters and scroll position intact. The save
button is disabled for a blank ID and while saving. Empty unfiltered results
read **"No unmatched titles."**; an empty filtered result reads **"No matching
titles. Change the filters or search."** A load failure shows its error and
**Retry**. A profile restriction reads **"VOD matches aren’t available for this
profile. Unlock parental controls or switch to an adult profile."**; an
unsupported server reads **"This server doesn’t support VOD matches. Update the
server and try again."** A missing provider title reads **"That title is no
longer in the provider catalog."**; an invalid metadata ID reads **"This title
cannot be matched to that metadata ID."** An unclassified failure reads
**"Could not load VOD matches. Try again."** or **"Could not save the match.
Try again."**

Any account session with `manage_integrations` saves its own matches. A save
rejected with `parent_required` reads **"Unlock parental controls or switch to
an adult profile to change this."**; on a server that omits
`manage_integrations`, a member's rejected save reads **"Only the account owner
can change matches."** A profile restriction while loading reads **"VOD matches
aren’t available for this profile. Unlock parental controls or switch to an
adult profile."**

On phone, desktop and web, the match form is a dialog. On TV, provider, type and
search chips sit above the D-pad list. The search panel
uses the on-screen keyboard and debounces changes by 300 ms. Enter opens the
match form; its **Metadata ID** is entered with the on-screen keyboard. Escape
closes the form and restores focus to the row; when the list is empty, focus
starts on **Search**. Saving keeps the list and viewport in place.

### Playback gateways (baseline)

Source revision: [app `f9da79f00f08fc78d83bc17191c221a52711cdb7`](https://github.com/viptv-org/app/commit/f9da79f00f08fc78d83bc17191c221a52711cdb7).

The **Playback gateways** page lead reads **"Gateways transcode and deliver
streams this device cannot play directly. Gateways are shared across the
account."** Each row shows the name, its [access line](#sharing-with-all-server-accounts),
endpoint, namespace, priority, **Enabled** or **Disabled**, and any capacity
check result: **Not ready**, **Capacity unknown**, or **Ready · [N] inputs, [N]
outputs, [N] viewers**. **Check capacity** becomes **Check again** after a
result. **Refresh** reloads the page; a load failure shows the error and **Retry**.
An empty list reads **"No gateways are configured for your account."**

Any account session with `manage_own_account` can **Register gateway**; the new
gateway belongs to that account and is private to it. On a gateway whose
`can_manage` is true (the caller registered it), the account can enable or
disable it, **Replace** its configuration, **Delete** it, and open **Access**. Register and Replace use
**Name**, **HTTPS endpoint**, **Namespace**, **Priority (0–10000)**, and a masked
**Integration key**; the key is required and is never prefilled. The action is
**Register** or **Replace**, with **Cancel**. Invalid priority reads **"Use a
priority from 0 to 10000."** A missing server encryption keyring disables
registration and explains **"The server's encryption keyring is not configured,
so no gateway can be registered until the operator configures it."** A failed
save reads **"Could not save the gateway. Try again."** or the mapped gateway
error.

Delete opens **Delete [gateway name]?** with **"Playback that uses this gateway
will stop until another gateway is configured or shared with your account."**
and **Delete** / **Cancel**. **Access to [gateway name]** explains **"Grant
access to another account ID. Revoked accounts lose this gateway at their next
playback."** It lists grantees as **Account [ID]**, or **"No account has access
yet."**; **Account ID** and **Grant** add access. **Revoke** opens **Revoke
access?** with **"Account [ID] will lose access to [gateway name]."** and
**Revoke** / **Cancel**. **Close** dismisses access management.

Only the account that registered a gateway changes its configuration or
grants. Every other account with access sees the row with `can_manage` false
and can check capacity and play through it, but has no enable, Replace, Delete
or Access action, never sees the integration key, and cannot read the grant
list. On TV, the registering account can toggle a gateway and check capacity;
TV does not expose registration, replacement, deletion, grant management or
the sharing switch. The D-pad enters the first gateway, moves to **Check
capacity**, and Left returns to the rail. A playback failure with code
`gateway_required` offers **Open Gateways** and opens this page.

### Sharing with all server accounts

Proposed ([design#287](https://github.com/viptv-org/design/issues/287)).

A gateway is private to the account that registered it. Two independent things
widen it:

- **Grants:** the registering account, `owner` or `member`, grants named
  account IDs from **Access**, as above.
- **Share with all server accounts:** a boolean `share_with_all_accounts` on the
  gateway, default false. Only the server owner sets it, and only on a gateway
  it registered. While it is true and the registering account's role is
  `owner`, every account on the server, including accounts registered later,
  lists the gateway, checks its capacity and plays through it.

An account can use a gateway when it registered it, holds a grant, or the
gateway is shared with all accounts. Playback picks among usable gateways by
priority, the same way for all three.

API rules for backend#459:

- `GET /gateways` returns `share_with_all_accounts` and `can_manage` on every
  row, to every account that can use the gateway. It never returns the key or
  the grants.
- `POST /gateways`, `PATCH /gateways/:id` and `PUT /gateways/:id` accept
  `share_with_all_accounts`. `true` from a caller whose role is not `owner`
  answers `403 owner_required` and changes nothing; `false` or an omitted field
  is accepted from the registering account. A `PUT` that omits it keeps the
  stored value.
- Writes and `GET /gateways/:id/grants` on a gateway the caller did not
  register answer `404 gateway_not_found`, shared or not.
- Turning sharing off keeps every grant. An account that loses access by it
  loses the gateway at its next playback, as a revoked grant does.
- Grants stay listed and editable while sharing is on.
- Existing gateways start with sharing off.

**Access line** on each row:

| Caller and gateway | Line |
|---|---|
| Registered by the caller, not shared | **Yours** |
| Registered by the caller, shared | **Yours · Shared with all server accounts** |
| Another account's, shared | **Shared with all server accounts** |
| Another account's, reached by a grant only | **Shared with your account** |

**The switch.** When `capabilities.manage_account` and the row's `can_manage`
are both true, the gateway's row and its Register and Replace forms carry a
switch **Share with all server accounts** with the note **"Every account on
this server can play through this gateway. They can't see its key or change
it."** Phone, tablet, desktop and web only; TV shows the access line and no
switch. Every other account sees no switch.

- Turning it on saves at once: the switch moves in the same frame, shows its
  pending state until the server answers, and the access line follows.
- Turning it off asks **Stop sharing [gateway name]?** · **"Accounts without
  their own access lose this gateway at their next playback."** · **Stop
  sharing** / **Cancel**. Cancel leaves the switch on.
- A failed save puts the switch back and shows **"Could not change sharing. Try
  again."**, or **"Only the server owner can share a gateway with all
  accounts."** for `owner_required`.
- When sharing is on, **Access to [gateway name]** adds **"Every account on
  this server can already use this gateway. Accounts granted here keep access
  if you stop sharing."** above the grant list.
- Tap/OK toggles; hold and repeat do nothing. Focus stays on the switch after
  saving and returns to it when the dialog closes.

Gateway errors use mapped copy, including **"The server's encryption keyring is
not configured, so gateways can't be saved. Ask the server operator."**, **"Use
a scoped gateway integration key starting with pgk_."**, **"Use a public HTTPS
gateway endpoint."**, **"The gateway rejected this integration key."**, **"The
key must allow this namespace and all required playback operations."**, **"The
gateway is not ready or could not be reached securely. Try again."**, and
**"Gateway checks are busy. Try again shortly."**

## Change password

Page title **Change password**, three fields: **Current password**, **New
password** (at least 12 characters, matching the register rule), **Confirm new
password**. Primary **Change password**, secondary **Cancel**.

- Success: return to the Account page and show **"Password changed. Other devices
  stay signed in."** — accurate, because no route revokes them; offering
  **Sign out all other devices** is the Devices page's job.
- Wrong current password: inline **"That password is not correct."** on the
  Current password field; the field is cleared, the new password is kept.
- Mismatch: inline **"Passwords do not match."** under Confirm.
- Rate limited: **"Too many attempts. Wait a minute and try again."**
- Server or network failure: **"Could not change your password. Try again."**
- Back, Cancel and Escape leave without saving and change nothing.

## Devices and sessions

Status: **proposed**. The baseline (app `ad1329a0`, `AccountDevicesScreen`,
`AccountDeviceRow`, `TvAccountDevices`; backend `8a21ad8`,
`engine_v3/account_devices.rs`) draws one flat list: a 40 icon tile with one of
two icons, the stored name or **This browser** / **Browser** / **VIPTV app**,
and **Now** or **Signed in [day]**. Every sign-in adds a row, so a device that
signs in again appears twice under the same name. The backend half is
viptv-org/backend#463 and the app half viptv-org/app#1449.

The page answers three questions for each row: which physical device is it,
is it still in use, and is it mine. It lists the account's own sessions only.
Any account session opens it, a paired TV included; a server that refuses the
list (`403`) leaves the Account row reading **Manage on the web**, which opens
the dashboard. Who may rename and sign out is [Roles](#roles): every write
below follows `manage_own_account`, and while it is false the page shows no
**Rename** or sign-out action and reads its [read-only note](#roles).

### One row per installation

- Every installation keeps one random `client_device_id` (local preferences on
  Android, iOS and desktop; `localStorage` on web) and sends it with every
  sign-in, registration, recovery and pairing. It survives sign-out and is new
  only after a reinstall or cleared browser data.
- A sign-in with a `client_device_id` the account already has replaces that
  installation's session: still one row, with its custom name kept and a new
  **Signed in** time.
- Two devices of the same model have different ids and stay two rows. Their
  names match until one is renamed, and the **Active** and **Signed in** times
  tell them apart.
- A session from a client that sends no id stays one row per sign-in, as in the
  baseline. It is never merged by name.

### Layout

The page title is **Devices & sessions** on every layout. Under it, the lead:
**"Everywhere [name]'s account is signed in. Signing a device out doesn't
delete anything from the account."**

1. **This device** — a group label over one card holding the device in use.
2. **Other devices** — a group label over one card holding every other
   session, most recently active first; a session never active sorts by its
   sign-in time. Empty: **"No other devices are signed in."** in place of the
   card.
3. The bulk actions: **Sign out all other devices** when at least one other row
   exists, then **Sign out of all devices** (not on TV).

Group labels use the Settings group-label role of each layout
([Settings shell per platform](#settings-shell-per-platform)) and are headings,
never focus stops.

### The row

| Part | Content |
|---|---|
| Icon | 40 tile at radius 10 on a 0.08 white fill, 20 Lucide icon in `text-primary`, picked by platform (table below) |
| Name | The session's name, else the platform's default name; 15/600, one line, ellipsized |
| Line 1 | **[Platform] · VIPTV [version]**, then **· [profile]** when the session has an active profile of this account. **VIPTV [version]** is dropped when the version is unknown |
| Line 2 | **[Activity] · Signed in [date], [time]** |

Activity is measured from the later of the session's last request and last
progress write, in the device's locale and clock:

| Age | Reads |
|---|---|
| This device, or under 5 minutes | **Active now** |
| Under 1 hour | **Active [N] min ago** |
| Under 24 hours | **Active [N]h ago** |
| The calendar day before | **Active yesterday** |
| Older | **Active [Mon D]**, with the year when it is not this year (**Active Dec 14, 2025**) |
| No activity recorded | omitted; line 2 is **Signed in [date], [time]** alone |

**Signed in [date], [time]** is the session's sign-in moment: **Signed in Dec
14, 3:42 PM** (24-hour clock: **Signed in Dec 14, 15:42**), with the year when
it is not this year. It never collapses to a day name.

Platform comes from the session's `X-VIPTV-Client` value (`[platform]/[version]`),
else from its kind:

| Client platform | Icon | Platform label | Default name |
|---|---|---|---|
| `web` | `Globe` | Web | **[Browser] on [OS]** sent by the browser, else **Web browser** |
| `android-phone` | `Smartphone` | Android | The device model (**Pixel 8**), else **Android phone** |
| `android-tv` | `Tv` | Android TV | **Fire TV** on Amazon hardware, else the model, else **Android TV** |
| `ios` | `Smartphone` | iOS | **iPhone** or **iPad** |
| `desktop-windows` | `Laptop` | Windows | **Windows computer** |
| `desktop-macos` | `Laptop` | macOS | **Mac** |
| `desktop-linux` | `Laptop` | Linux | **Linux computer** |
| `tv-web`, `webos`, `tizen`, `roku` | `Tv` | TV browser, webOS, Tizen, Roku | **[Platform label] TV** |
| none, kind `browser` | `Globe` | Web | **Web browser** |
| none, kind `device` | `MonitorSmartphone` | VIPTV app | **VIPTV app** |

- The web client names itself **[Browser] on [OS]** from its user agent:
  browser Chrome, Edge, Firefox, Safari, Opera or Samsung Internet, OS Windows,
  macOS, Linux, ChromeOS, Android, iPhone or iPad (**Chrome on Linux**,
  **Safari on iPhone**). An unknown browser reads **Browser on [OS]**; an
  unknown OS drops **on [OS]**.
- Each client sends its default name as `device_name` at sign-in. A blank or
  unchanged default never overwrites a name the viewer chose.
- No row shows an IP address, location, token or session id.

### Actions


| Action | Where | Result |
|---|---|---|
| **Rename** | Every row, This device included | The rename dialog |
| **Sign out** | Every other row | **Sign out [device name]?** · "This device will need to sign in again. Your profiles, lists and history stay on your account." · Cancel · Sign out (danger) |
| **Sign out all other devices** | Below the list, when another row exists | **Sign out all other devices?** · "Every device except this one will need to sign in again. Your profiles, lists and history stay on your account." · Cancel · Sign out other devices (danger) |
| **Sign out of all devices** | Below that, not on TV | **Sign out of all devices?** · "Every device, including this one, will need to sign in again. Your profiles, lists and history stay on your account." · Cancel · Sign out of all devices (danger). Confirming clears this device's session and returns to sign-in |

This device has no **Sign out** in the list; leaving it is **Account › Sign
out**. A write answered `403 parent_required` closes its dialog and the page
reads the restricted note from [Roles](#roles).

**Rename device** (dialog on tablet, desktop, web and TV; bottom sheet on
phone):

- Title **Rename device**, field **Device name** holding the current name with
  it selected, note "Only shown in your account's device list.", **Save** /
  **Cancel**.
- The name is trimmed and 1–80 characters; control characters are dropped as
  typed and the field stops at 80. **Save** is disabled while the trimmed name
  is empty or unchanged.
- **Save** reads **Saving…** and the dialog stays until the server answers.
  Success closes it and the row shows the new name; the list order does not
  change. Failure keeps the typed name and shows one line: "Use 1 to 80
  characters." (`400`), "This device is no longer signed in." (`404`, the
  list refreshes and the dialog closes), or "Could not rename the device. Try
  again."
- Cancel, Back and Escape close it without saving.

A sign-out in flight draws **Signing out…** on the confirming button; success
removes the row (focus rules below) and refreshes the list. A row that
disappears stays gone. A failed sign-out keeps the dialog with "Could not sign
out [device name]. Try again."

### Per layout

- **Phone (390):** the pushed sub-page with the 48 header row titled **Devices
  & sessions**, content 16 side padding, group label and cards as the Settings
  list draws them (radius 14, 0.06 white fill, hairlines between rows). A row
  is 12 / 16 padded, at least 72 high, with the icon, the name and both lines,
  and a 44 **More** button (`Ellipsis`) that opens a bottom sheet holding
  **Rename** and, on other rows, **Sign out** (danger). Line 2 never ellipsizes:
  when it does not fit it breaks at its **·**, so **Signed in [date], [time]**
  moves whole to the next line. **Sign out all other devices** is a
  danger-text row in its own card; **Sign out of all devices** is the 240 × 40
  danger button under it.
- **Tablet (1194), desktop (1440) and web (1280, 1440):** the detail pane or
  content column of the Settings shell; cards on a 0.05 white fill, rows
  14 / 16 padded, line 1 in `text-secondary`, line 2 in `text-tertiary`, both
  13/500 and one line each. The row ends in inline actions 32 high at radius 10
  with the 0.14 inset ring and 13/700 text: **Rename**, then **Sign out** in
  danger text on other rows. The bulk actions follow the list: **Sign out all
  other devices** as an inline danger action, then the 240 × 40 **Sign out of
  all devices** button. A web window under 640 wide takes the phone layout.
- **TV (1920 × 1080):** the content column at x 640, 1184 wide. Rows are
  1184 × 120 at radius 14 with 28 side padding: the 40 icon tile, the name
  26/600 and both lines 20/500 in `text-secondary`, one line each. Group labels
  are 18/700 uppercase `text-tertiary`. OK on a row opens the **[device name]**
  panel: both lines, then **Rename**, **Sign out** (danger, other rows only) and
  **Cancel**, with focus on **Rename**. Rename uses the device IME
  (`AND-KEYBOARD-001`). **Sign out all other devices** is an 80-high danger row
  after the list; TV has no **Sign out of all devices**, because the TV's own
  **Sign out** row covers leaving. Every sign-out confirmation opens with
  **Cancel** focused.

### Focus and return

- Phone, tablet, desktop and web return the viewer to the row whose action
  opened a dialog or sheet. After a sign-out the next row takes its place;
  with none left, the **Other devices** empty line shows and keyboard focus
  goes to the This device row.
- TV: the remote enters on the This device row. Up/Down walk the rows and the
  bulk row; Left returns to the **Devices & sessions** rail row; Back from the
  page lands there too. Closing the panel or a dialog returns focus to its row;
  after a sign-out focus moves to the next row, else the previous, else the
  This device row.

### States

- **Loading:** a This device card with one skeleton row and an Other devices
  card with three, each at the row height of its layout, under the real title
  and lead.
- **Failure:** the error line plus **Retry**, with the rows already loaded left
  as they were; a loaded page also offers **Refresh**.
- **Empty:** the This device card stays; **"No other devices are signed in."**
  replaces the Other devices card and **Sign out all other devices** is absent.
- **A row reappearing after its own sign-out** (a stale reply) is dropped.

## Delete account

Page title **Delete account**, danger. Body: **"This deletes [name]'s account,
its profiles, their history, My List, add-ons and paired devices. It cannot be
undone."** Fields: the account's username typed to confirm (**"Type [username]
to confirm"**), the account password, and the household PIN when one is set —
the PIN field is absent when the account has none. Primary **Delete account**
(danger, disabled until the typed username matches exactly, the password is not
empty and the PIN is well formed), secondary **Cancel**.

- Success: the app clears its session and opens the sign-in screen with
  **"Your account was deleted."**
- Wrong username or password: **"The username or password is not correct."**
- Wrong PIN: **"The parent PIN is not correct."**
- The last owner: **"Other accounts still need an owner. Have them delete their
  accounts first."**
- Failure: **"Could not delete your account. Nothing was changed. Try again."**
- Back, Cancel and Escape leave without deleting.

## Entry, Back and focus

- **Phone:** the Settings row on the profile sheet opens the list; the back arrow
  in the 48 header row leaves it. A sub-page's back arrow returns to the list with
  the list's scroll position kept. Android Back does the same. The groups do not
  change the list's position, so a viewer who was on Add-ons returns to Add-ons'
  row.
- **Tablet, desktop, web:** the rail is the navigation; opening a row never hides
  it, and the rail keeps the current row filled. Browser and app Back leave
  Settings. Desktop has no focus ring at all.
- **TV:** the rail is one focus column; Left from a content row returns to the
  rail row that opened the page, Up/Down clamp inside each column, and Back
  returns to the rail with the same row focused. A dialog returns the remote to
  the row that opened it. Nothing in the split changes these rules; only the row
  order and the two new rows do.
- Opening Settings from the player and pressing Back returns to the player
  (`settingsReturnsToPlayer` today) with the page it left, unchanged by this
  split.

## Inputs

- **Tap/OK** opens a row, toggles a switch, or picks a choice. Every row is one
  target; a row's value and chevron are inside it.
- **Long press, repeat and hold** do nothing in Settings on any layout; there is
  no hidden action behind a row.
- **Keyboard:** text fields are editable by clicking and typing on desktop; the
  TV uses the device IME (`AND-KEYBOARD-001`), and Back dismisses the IME before
  it leaves the dialog.
- Destructive rows and dialogs keep Cancel neutral and unfocused-by-default on
  desktop and TV, and put the destructive action second on phone.

## States

- **Loading:** the page's rows are drawn from what the app already has; a page
  whose data is still arriving shows its own skeleton rows (Devices) or its
  existing progress line (Parental controls). No page shows a full-screen spinner.
- **Failure:** the page keeps its title and any rows it can draw, and shows one
  error line plus a retry action. A failed save never claims success.
- **Empty:** Devices **"No other devices are signed in."**; Approved titles
  **"No approved titles yet."**; Linked services shows the connect action.
- **Disabled:** a row is disabled only when the server would reject it, with the
  reason as its note; otherwise the row is absent.
- **Session expired:** any page's 401 goes to sign-in with **"Session expired.
  Sign in again."**, as it does today.
- **Profile or account changed elsewhere:** late replies are dropped, never shown
  under the new profile (`HAF-05`, `pull-to-refresh.md`).

## Accessibility

- Group labels are headings for assistive technology, not list items, and are
  skipped by the TV remote.
- Every row is one node with its label, its value and its note, plus its role:
  switch rows expose on/off, choice rows expose the current value, and a disabled
  row exposes disabled with its note.
- Icon-only controls (avatar change, back, close) keep 44 targets on phone and
  tablet and an `aria-label`/content description.
- Contrast follows the tokens: labels `text-primary`, notes and values
  `text-secondary`, disabled 0.4 opacity with `text-tertiary`.
- The danger rows are the only red text on the page; focus never uses accent.

## Platform equivalents

| Action | Phone / tablet | Desktop / web | TV |
|---|---|---|---|
| Switch profile | Profile card → **Switch profile** | Rail profile card → **Switch profile** | **Switch profile** rail row → Who's watching? |
| Delete profile | Dialog over the Profile page | Dialog over the Profile page | Full-page dialog, Cancel focused |
| Sign out | Danger row → confirmation | Danger row → confirmation | Danger row → confirmation (`Tv3SignOut`) |
| Household PIN | Own page with 4–8 digit fields | Own page | Last row of Parental controls |
| Devices | Own page; row actions in a **More** sheet | Own page; inline **Rename** and **Sign out** | Own page; OK opens the row's panel; no **Sign out of all devices** |
| Add a device | Own page, code entry | Own page, code entry | Not on TV; a TV shows the code and is signed in from a phone, computer or the web dashboard that holds an account session |

Every action keeps a stated equivalent. TV shows the account rows it cannot use
as disabled with the reason, the Devices & sessions row reads **Manage on the
web** only when the server refuses the list, and the pages that need a browser session say where to use them.

## Acceptance

1. **ACCT-SPLIT-01** On phone, tablet, desktop, web, Android TV and tv-web, open
   Settings. The labelled groups appear in the order Profile, Playback, Account,
   This device, About & Help; no row sits outside a group except the profile
   card; **About** and **Help** are the last rows; on web, desktop and iOS no
   **This device** label is drawn and About & Help follows Account directly.
2. **ACCT-SPLIT-02** The Account group shows Account, Password, Household PIN,
   Devices & sessions, Add a device, Add-ons, Source integrations, VOD matches,
   Playback gateways, Sign out and Delete account (no standalone Xtream
   connections row), with Sign out and Delete account its last two rows; no row
   in it changes a single profile's playback.
3. **ACCT-SPLIT-03** The Playback group holds Playback and Subtitles & audio; on
   desktop and web the sidebar is no longer titled Account, and neither page is
   reachable from the Account group.
4. **ACCT-SPLIT-04** Profile opens the current profile's page; changing the name
   saves and the Profile page, the profile card and the switcher all show the new
   name without a restart. Cancelling changes nothing.
5. **ACCT-SPLIT-05** Turning Kids profile on asks for the household PIN when none
   is set; with the PIN set, the maturity limit and approved titles rows appear
   and save. The Parental controls page shows the same values after returning.
6. **ACCT-SPLIT-06** Language on the Profile page shows the profile's audio and
   subtitle languages, and opens Subtitles & audio; saving a language there is
   visible on the Profile row when it is shown again.
7. **ACCT-SPLIT-07** Delete profile on the only profile is absent; on a second
   profile it asks **Delete [name]?** and, on confirmation, returns to the
   profile switcher with the profile gone. Cancel returns to the Profile page.
8. **ACCT-SPLIT-08** Simkl appears under Profile › Linked services for watch
   tracking/sync and Simkl enrichment ("More like this") — never as a metadata
   or browsing provider and never under Account — and links and unlinks for the
   selected profile only. Switching profiles shows that profile's link state.
9. **ACCT-SPLIT-09** On TV, the rail shows group labels, a **Profile** row and a
   **Switch profile** row; the remote walks the labels without stopping on them,
   Left returns to the rail row that opened a page, and Back from a page lands on
   that row.
10. **ACCT-SPLIT-10** On TV, Password, Household PIN and Delete account are
    absent; Devices & sessions renames a device and signs out another one, has
    no **Sign out of all devices**, and Sign out keeps working.
11. **ACCT-SPLIT-11** Change password with a wrong current password shows
    **"That password is not correct."** and saves nothing; with a mismatch shows
    **"Passwords do not match."**; on success returns to Account with
    **"Password changed. Other devices stay signed in."**
12. **ACCT-SPLIT-12** Delete account is disabled until the typed username matches
    and the password is not empty; a wrong password or PIN fails without deleting
    anything; success clears the session and shows **"Your account was deleted."**
    on sign-in.
13. **ACCT-SPLIT-13** In local mode, no Account rows that need a server appear,
    the Account group holds **Add a device** and **Change connection**, and the
    Profile page offers the local profile PIN instead of a household PIN.
14. **ACCT-SPLIT-14** A failed load on Devices and on Parental controls keeps the
    page, shows one error line and a retry, and retrying recovers. An expired
    session from any row goes to sign-in with **"Session expired. Sign in again."**
15. **ACCT-SPLIT-15** On phone, Back from a sub-page returns to the list at the
    same scroll position with the same row visible; on tablet, desktop and web
    the rail stays visible and keeps the current row filled throughout.
16. **ACCT-SPLIT-16** From **Account › Source integrations**, an account
    session, `owner` or `member`, manages IPTV/Xtream accounts (multi-account add, status/expiry/streams info,
    content scopes, optional adult/XXX filtering, password replacement,
    sync/check, Live TV categories & lineup manager, eligible default live
    playlist and confirmed removal), M3U playlists and VIPTV Sources in one
    place. Saved server details and credentials never appear in the list or edit
    form. A session without write permission sees the stated read-only guidance;
    a connection requiring operator migration keeps its write actions disabled.
    Load, provider and sync failures keep the page available with mapped error
    copy and a retry path. TV Back returns focus to the **Source integrations**
    rail row.
17. **ACCT-SPLIT-17** A member filters and searches VOD matches, opens a title,
    saves its metadata ID and sees that row update without losing list
    position or filters. Empty, filtered-empty and failed-load states remain
    distinct. A save from a locked kids profile shows the restricted note; TV
    Escape returns focus to the title row and an empty list starts on Search.
18. **ACCT-SPLIT-18** A member registers and checks its own gateway, replaces
    or deletes it with confirmation, and grants or revokes another account's
    access. Another account's gateway shared with it shows **Shared with your
    account** or **Shared with all server accounts**, checks capacity, and has
    no change action. TV exposes the registering account's toggle and capacity
    check, and a `gateway_required` playback failure opens Gateways. Missing
    secret storage, load errors and gateway failures show their mapped copy and
    recovery action.
19. **ACCT-SPLIT-19** A member account session, by password and from a paired
    device, sets and removes its Household PIN, signs out one of its other
    devices and then all of its devices, and installs an add-on and a source
    integration, with no `owner_required` and no read-only note. Using another
    account's device, gateway, add-on or connection ID answers `404` and
    changes nothing.
20. **ACCT-SPLIT-20** A paired session gets **Add a device** on phone, tablet,
    desktop and web like a password sign-in, and approves a code.
21. **ACCT-SPLIT-21** On TV and tv-web, from the rail's first row, hold Down.
    Focus walks Profile, Playback, Account (ending on Sign out), This device,
    then About & Help, and stops on the last row; Back from About lands on the
    About rail row. On phone, scrolling to the end shows About and Help below
    every other group.
22. **ACCT-SPLIT-22** The server owner turns on **Share with all server
    accounts** on a gateway it registered; a member and an account registered
    afterwards list it with **Shared with all server accounts**, check its
    capacity and play through it. Turning it off asks **Stop sharing [gateway
    name]?**; afterwards a granted account keeps it and an ungranted one loses
    it at its next playback. A member never sees the switch, and a member's
    request with `share_with_all_accounts: true` answers `403 owner_required`.
    The setting survives a reload.
23. **ACCT-SPLIT-23** A member calling `GET /auth/accounts`,
    `GET /admin/devices`, `DELETE /admin/devices/:id` or `GET /auth/events`
    answers `403 owner_required`; the server owner's same calls succeed.
24. **ACCT-SPLIT-24** On a kids profile the household PIN has not unlocked,
    the Household PIN, device sign-out, gateway, add-on, source and match
    writes answer `403 parent_required`, each page shows **"Unlock parental
    controls or switch to an adult profile to change this."** and no write
    action, and **Sign out** of this device still works. After unlocking, the
    same writes succeed.
25. **ACCT-SPLIT-25** Against a server that omits `manage_own_account` and
    `manage_integrations`, a member sees the legacy read-only notes and no write
    actions, and the owner keeps every write.
26. **ACCT-SPLIT-26** On phone, tablet, desktop, web and TV, Devices & sessions
    shows **This device** in its own card above **Other devices**, ordered by
    last activity. Each row shows its platform icon, name, **[Platform] ·
    VIPTV [version]** and **Active [when] · Signed in [date], [time]**; a web
    sign-in from Chrome on Linux reads **Chrome on Linux**, never **Browser**.
27. **ACCT-SPLIT-27** Signing out and back in on the same installation leaves
    one row for it, with its custom name and a new sign-in time; two phones of
    the same model signed in to one account are two rows told apart by their
    times.
28. **ACCT-SPLIT-28** **Rename** on This device and on another row saves a 1–80
    character name that survives a reload on every layout. Blank or unchanged
    names cannot be saved, a failure keeps the typed name with its error line,
    and Cancel or Back changes nothing and returns focus to the row.
29. **ACCT-SPLIT-29** A member account renames its own devices and never sees
    another account's sessions; renaming another account's device ID answers
    `404`. On a kids profile the household PIN has not unlocked, **Rename** and
    every sign-out action are absent and the restricted note shows.
30. **ACCT-SPLIT-30** **Sign out all other devices** leaves only This device and
    its empty line; **Sign out of all devices** returns this device to sign-in.
    TV offers the first and not the second, and every TV sign-out confirmation
    opens on **Cancel**.
31. **ACCT-SPLIT-31** Loading shows one This device skeleton row and three Other
    devices skeleton rows; a failed load keeps the loaded rows with one error
    line and **Retry**; on TV, after a sign-out focus lands on the next row.

## Superseded

- `M3Settings`, `T3Settings` and `D3SetGeneral` draw one flat list and put
  **Account** last with no group labels. Their geometry and type stand; their row
  lists are replaced by the five groups above.
- `W3Account`'s nav is titled **Account** and lists Profiles, Devices, Add-ons,
  Source integrations, Parental controls, Playback and Subtitles & audio. Its
  geometry, row shapes and destructive button stand; the nav is retitled
  **Settings** with the five groups, and Playback, Subtitles & audio and Parental
  controls move out of the account group.
- `Tv3SignOut` and `Tv3SetAbout` list Account, Profiles, Playback, Subtitles &
  audio, Add-ons, Source integrations, Display, Parental controls, About with no
  group labels. The rail gains the group labels, **Profile**, and **Switch
  profile** in place of **Profiles**.
- The earlier order Profile, Playback, This device, Account, with About and Help
  inside This device, is superseded. On web, desktop and iOS it left About and
  Help alone in This device, above every Account row.
- tv-web's rail at `ba41438` (`src/ui/Settings.tsx`): Profile (Switch profile,
  Manage profiles), Playback (Playback preferences), This device (Appearance,
  Watch on TV), Account (Addons, About VIPTV) and a **Sign out** row pinned to
  the rail's bottom. Its order, About VIPTV under Account and the pinned Sign
  out are replaced by the five groups above.
- The app's current `AccountSettingsSidebar` (web), `SettingsSidebar` (desktop,
  phone) and `TvSettingsSidebar` row lists are replaced. `DESIGN_GAPS`-style
  placeholder pages (**Notifications**, **General**) are not carried over.
- The earlier standalone **Account › Xtream connections** row and page are
  superseded and unified into **Account › Source integrations**, alongside M3U
  playlists and VIPTV Sources.
- The issue text's "sign-in email" is corrected here: there is no email.
- The owner-only household writes of backend `04bcbfc` (Household PIN, device
  sign-outs, add-ons, source integrations, matches, gateways): [Roles](#roles)
  gives each account its own writes and keeps the owner role for server
  administration and gateway sharing.

## Unknowns

- No board shows group labels on phone, tablet, desktop or TV, or the Profile
  page. Their geometry is derived from the type roles and the surrounding board
  spacing and is marked above; a canvas board should follow.
- **No route lists or regenerates recovery codes.** `W3Recovery`, `M3Recovery`
  and `D3Recovery` cannot be built as drawn; the Account page has no Recovery
  codes row until a route exists.
- **No route edits the account's display name or username.**
- **No per-profile menu language exists** and the app has one string language, so
  the Language row covers audio and subtitles only.
- [Roles](#roles) and [Sharing with all server accounts](#sharing-with-all-server-accounts)
  have no implementation yet (backend#459, app#1440). No board draws the
  sharing switch or its dialog; they take the page's existing switch row and
  confirmation geometry.
- A gateway stays shared only while its registering account's role is
  `owner`. No route changes a role today, so this matters only once role
  changes exist.
- No route signs out every session but the current one, which **Sign out all
  other devices** needs (backend#463). Signing the rows out one by one is not
  atomic and is not the contract.
- Fire TV is told apart from other Android TV hardware only by the default name
  the app sends; `X-VIPTV-Client` reports both as `android-tv`. An iPad's
  `ios` client draws the phone icon.
- No board draws the proposed Devices & sessions page on any layout.
- No device evidence exists for the account page layouts. The unified Source
  integrations page and the baseline VOD matches and Playback gateways pages
  above have no device parity evidence.
