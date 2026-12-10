# IPTV-PROVIDERS-001 — One IPTV providers page, pick a connection method

Status: **proposed** for [design#278](https://github.com/viptv-org/design/issues/278).
Not built. The owner picks the wording and layout from the rendered concepts
listed in the PR.

The owner, 2026-12-10: "what would be better for it since we have multiple
connection methods maybe the iptv menu should show multiple connection methods".

Baseline this replaces: **Settings › Xtream connections**
([ACCT-SPLIT-001](account-and-profile-settings.md#xtream-connections-baseline))
and the **Xtream live TV** and **M3U live TV** cards on **Settings › Source
integrations**. Backend routes and connection types stay exactly as they are;
only the entry, the grouping and the copy change.

## Intent

A subscriber has a login or a playlist link, not an "Xtream connection". One
Settings page holds every IPTV subscription and playlist, and adding one starts
by asking which of those the provider sent. Each answer is a **connection
method** with its own form. A new method (a portal and MAC address, for
example) is one more row in the picker and one more form, with no change to the
page.

## Name

The Settings row and page are **IPTV providers**. CONTEXT.md already defines a
**Provider** as an IPTV subscription, and "IPTV" is the word a subscriber uses
for what they bought. Rejected: **Live TV sources** (a **Source** is one
playable stream, and these also carry movies and series) and **TV
subscriptions** (a free playlist is not a subscription).

## Where it lives

- **Account** group, in the place of **Xtream connections**, directly after
  **Add-ons**: Account · Password · Household PIN · Devices & sessions · Add a
  device · Add-ons · **IPTV providers** · Source integrations · VOD matches ·
  Playback gateways · Sign out · Delete account.
- **Source integrations** keeps VIPTV Sources only; its Xtream and M3U cards are
  gone.
- The TV Settings menu lists **IPTV providers** after **Add-ons**.
- Source row menu (SRC-ROW-MENU-001): **Configure [provider]** for an Xtream or
  M3U source opens IPTV providers with that provider's row focused and ringed,
  the same arrival marker Add-ons uses.

## Page

Lead: **"Your IPTV subscriptions and playlists. Their live channels, movies and
series show up across VIPTV."**

Rows are grouped by who can watch them. A group with no rows is not drawn.

| Group | Holds | Backend |
|---|---|---|
| **For everyone on this account** | Account Xtream connections | `providers` table, `/iptv/connections` |
| **For [profile] only** | The current profile's Xtream login and playlist | `PUT/DELETE /profiles/:id/source-integrations` with `xtream` or `m3u` |

Each row: method icon (key for **Server and login**, list for **Playlist
link**), title, a line **[method] · [content]**, and the status at the end.

- Account connection: title is its name; content is its enabled scopes (**Live
  TV**, **Movies**, **Series**, or **No content enabled**); status is the sync
  state from the baseline (**Up to date**, **Syncing**, **Sync queued**, **Sync
  failed**, **Sync cancelled**, **Not synced yet**), and **Disabled** when it
  is off. The default live connection carries the **Default live** pill.
- Profile login: title **[Profile]'s login**, content **Live TV**.
- Profile playlist: title **[Profile]'s playlist**, content **Live TV**, plus
  **Guide added** when it has a guide link.

The last row is **Add an IPTV provider**. Under it: **"Only the account owner
can add or change providers. Saved logins and links are never shown again."**

With no rows the page shows one card: **No IPTV providers yet** · **"Add the
login or playlist link your provider sent you. Live channels and the guide
appear on Live TV."** · **Add an IPTV provider**.

A failed load reads **"Could not load IPTV providers."** with **Retry**. The
[own-account integration permission](integration-permissions.md), when it
ships, decides who may write; until then a member sees the rows without the add
row and reads **"Only the account owner can change IPTV providers."**, and a
failed request shows its own error instead, never both.

### Row actions

Selecting a row opens its actions: a sheet on touch, a popover on pointer, a
right-side panel on TV headed by the method and group, the title, and the
content and status line.

| Row | Actions |
|---|---|
| Account connection | **Sync now** · **Edit name and content** · **Replace password** · **Use as default live** (when eligible) · **Remove** |
| Profile login | **Replace login** · **Remove** |
| Profile playlist | **Replace link** · **Remove** |

Edit, Replace password, Sync now, the default-live notice, operator migration
and the account Remove confirmation keep their baseline copy. A profile Remove
asks **Remove [Profile]'s playlist?** (or **login**) with **"Its channels stop
showing for [Profile]. Viewing history is kept."** · **Remove** · **Cancel**.

## Add an IPTV provider: the method picker

Title **Add an IPTV provider**, lead **"How did your provider give you
access?"**. One row per method, in this order:

| Method | Tag | Description | Opens |
|---|---|---|---|
| **Server and login** | XTREAM | "A server address, username and password." | [Server and login form](#server-and-login-form) |
| **Playlist link** | M3U | "A link to an .m3u or .m3u8 playlist, and a guide link if you have one." | [Playlist link form](#playlist-link-form) |

Under the rows: **"Not sure? Your provider's welcome email names one of these:
an address with a username and password, or a link ending in .m3u."**

The tag is the industry name, so a subscriber whose email says "Xtream" or
"M3U" still finds it; the title stays plain language.

A method the server does not offer (its integration schema reads
`Unavailable`) stays in the list, dimmed and not selectable, with the
description replaced by **"Not available on this server."** The picker is shown
even with one available method, so the flow never changes shape.

**Adding a method** adds one row (icon, title, tag, one-sentence description of
what the provider sends), one form and one group rule; nothing else on the page
changes. The concept renders show a third row, **Portal and device ID** ·
STALKER · "A portal address and the MAC address your provider registered.", to
prove the layout holds three; it is not part of this proposal.

## Server and login form

Title **Server and login**, eyebrow **Add an IPTV provider**, lead **"Enter the
details your provider sent you."** (phone: **"Enter the details from your
provider's welcome email."**).

| Field | Rule |
|---|---|
| **Name** | Shown only for **Everyone on this account**. Starts empty; left empty, it saves as the server address's host |
| **Server address** | Required, `http` or `https` URL |
| **Username** | Required |
| **Password** | Required, masked, with **Show** / **Hide** |
| **Who can watch it** | **Everyone on this account** (default) or **Only [Profile]** |
| **What to show** | **Live TV**, **Movies**, **Series**, all on; shown only for **Everyone on this account** |

**Everyone on this account** saves an account Xtream connection
(`POST /iptv/connections`). **Only [Profile]** saves the profile's Xtream login
(live only), and when the profile already has one the button reads **Replace
login** with **"This replaces [Profile]'s current login."** above it.

The primary action is **Connect** (**Checking login…** while it runs) and stays
disabled until the required fields are valid. Under it on touch: **"VIPTV
checks the login with your provider before saving."** A rejected save keeps
every value except the password, outlines the fields the error names, and shows
the baseline mapped error above the fields (for example **"The provider
rejected this login. Check the username, password and subscription."**); the
action then reads **Try again**.

## Playlist link form

Title **Playlist link**, eyebrow **Add an IPTV provider**, lead **"Paste or
type the playlist link your provider sent you."** (phone: **"Paste the
playlist link your provider sent you."**).

| Field | Rule |
|---|---|
| **Playlist link** | Required, `http` or `https` URL; hint **"Usually ends in .m3u or .m3u8."**; touch layouts show **Paste** inside the field |
| **Guide link (optional)** | Optional URL; hint **"An XMLTV link fills in what's on now and next."** |
| **Who can watch it** | Read-only **Only [Profile]**, hint **"A playlist belongs to one profile. Add it on another profile to share it."** |

The action is **Add playlist** (**Checking playlist…** while it runs), or
**Replace playlist** with **"This replaces [Profile]'s current playlist."**
when the profile has one. Under it on touch: **"Saved links are never shown
again."**

## Success and return

- Saving returns to the page with the new or replaced row focused and the
  notice **"[Name] added. Its channels appear on Live TV once it syncs."**
  (playlist: **"Playlist added for [Profile]. Its channels appear on Live TV
  once it loads."**).
- Opened from Live's empty state, saving returns to Live, which loads the new
  provider.

## TV

- The page sits in the Settings content area. Up/Down move through the rows
  and the add row; Left returns to the menu; Back returns focus to the menu
  row.
- Enter on a row opens the right-side actions panel, focus on its first
  action; Back closes it and restores focus to the row.
- Enter on **Add an IPTV provider** opens the picker as a full-screen page
  (the Add an add-on pattern), focus on the first available method. Back or
  **Cancel** returns to the add row.
- Enter on a method opens its form full-screen with focus on the first empty
  field. Back returns to the picker with that method focused. Fields use the
  on-screen keyboard.
- Beside the form, **Where to find this** shows what the welcome email looks
  like (placeholder values in the email's own layout) and **"Typing is quicker
  on a phone or computer: open VIPTV there, then Settings › IPTV providers."**

## Phone and tablet, desktop and web

- Phone and tablet: the picker is a bottom sheet over the page; choosing a
  method replaces it with a tall form sheet with a back button (to the picker)
  and a close button (to the page). The primary action is pinned at the bottom.
- Desktop and web: the picker and the form are one dialog; the form has a back
  control to the picker.
- Escape, the scrim or close dismiss from any step and return focus to the
  add row.

## Live empty state

LIVE-EMPTY-001 changes copy only:

- No source: body **"Add your IPTV provider's login or playlist link, or
  install a live add-on. Channels, the guide and favourites appear here."**;
  the primary **Set up live TV** opens the method picker directly; the
  secondary stays **Add-ons**.
- No channels and first request failed: the secondary **Source integrations**
  becomes **IPTV providers**.

## Acceptance

1. **IPTV-PROV-01** The Account group lists **IPTV providers** after Add-ons
   on every platform; no **Xtream connections** row exists; Source integrations
   shows VIPTV Sources only.
2. **IPTV-PROV-02** An account with one account Xtream connection and a profile
   playlist shows two groups, the account row first, each with method, content
   and status.
3. **IPTV-PROV-03** **Add an IPTV provider** opens the picker with **Server and
   login** and **Playlist link**; a method the server marks unavailable is
   dimmed with "Not available on this server." and cannot be chosen.
4. **IPTV-PROV-04** Server and login with **Everyone on this account** creates
   an account connection with the chosen scopes; with **Only [Profile]** it
   creates or replaces the profile login and hides Name and What to show.
5. **IPTV-PROV-05** Playlist link creates or replaces the profile playlist,
   with and without a guide link.
6. **IPTV-PROV-06** A rejected login shows the mapped error above the fields,
   keeps every value except the password, and reads **Try again**.
7. **IPTV-PROV-07** Back from a form returns to the picker with that method
   focused; Back from the picker returns focus to the add row; Back from the
   actions panel returns focus to its row (TV).
8. **IPTV-PROV-08** A member sees every row, no add row and no actions, and
   reads the owner line; a failed request shows its error instead.
9. **IPTV-PROV-09** **Set up live TV** on Live's empty state opens the picker;
   saving returns to Live and loads channels.
10. **IPTV-PROV-10** **Configure** on an Xtream or M3U source opens IPTV
    providers with that row focused and ringed.

## Unknowns

- The method names: **Server and login** / **Playlist link** with the industry
  tag, or the owner's working names **Xtream login** / **M3U playlist**. The
  renders use the first.
- Whether profile-only Xtream logins should stay offered at all, or Server and
  login should always create an account connection and the scope choice go.
- Playlists cannot be account-wide or named today; both need backend work and
  are out of scope.
- Whether Source integrations, left with VIPTV Sources only, should be renamed.
