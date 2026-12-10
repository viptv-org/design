# Add-ons that receive watch activity

Identifier: ADDON-WATCH-ACTIVITY-001.
Status: proposed. Source revisions: app `cb7a48f1` (add-on page, install form,
TV install confirm), backend research `docs/research/stremio-tracking-and-live.md`
§1 and §3 (viptv-org/backend#417).

A **tracking add-on** is a Stremio add-on whose manifest declares the `player`
resource, the `library` resource or both. VIPTV can send it what a profile
watches: play, pause and stop with the position (`player`), and My List
add/remove and watched/unwatched marks (`library`). The add-on forwards that to
a third-party service (Trakt, AniList, MDBList and others). This spec covers
who allows it, where that is shown and how it is taken back. Dispatch itself is
the backend's.

## Rules

1. **Nothing is sent without consent.** Consent belongs to one add-on and one
   profile. VIPTV sends a profile's events to a tracking add-on only while all
   of these hold:
   - the add-on is enabled for the account and turned on for the profile;
   - the profile is not a kids profile;
   - the profile's consent covers every tracking resource the add-on's current
     manifest declares;
   - the overlap rule below does not hold it off.
2. **Install asks once, for the profile doing the install.** The install
   step shows the consent checkbox, unticked, and **Install** stays disabled
   until it is ticked. Installing records consent for the active profile only.
   Every other profile starts **Off**.
3. **Other profiles turn it on themselves.** The add-on's **Send watch
   activity** switch, on that profile, is the consent. The note beside it always
   says what is sent and where, so turning it on is an informed choice and needs
   no extra dialog.
4. **Upgrades that add a resource ask again.** When a refreshed manifest
   declares a tracking resource the profile has not consented to (a catalog
   add-on that starts declaring `player`, or a `player` add-on that adds
   `library`), sending stops for every profile whose consent no longer covers
   it. The switch shows **Off** with the update note until the viewer turns it
   on again. An upgrade that drops a resource changes nothing visible; VIPTV
   simply stops sending what the manifest no longer declares.
5. **Revoking is the switch.** Turning **Send watch activity** off stops
   sending for that profile at once, and events still queued for that add-on and
   profile are dropped. Removing the add-on removes every profile's consent; a
   later install asks again.
6. **Kids profiles never send.** A kids profile has no consent to give: its
   switch is off and disabled, and the add-on's tag says so. Turning **Kids
   profile** on clears that profile's consent for every tracking add-on;
   turning it off later leaves them off.
7. **A linked native provider wins.** When the active profile has Simkl
   linked natively and the add-on is a Simkl tracker, the install step warns
   and the add-on installs with that profile's switch **Off**, without a
   checkbox, because nothing will be sent. The viewer can turn it on later;
   that switch is the explicit choice to send to both. The server decides the
   match (manifest `id`, `name` or transport host naming Simkl) and reports it;
   the client never guesses. Unlinking Simkl does not turn the add-on on.
8. **Delivery is best effort.** VIPTV never shows an event as delivered, and
   no screen reports per-event success or failure. An add-on that answers with
   errors is not surfaced here.

Imports never consent. Tracking add-ons adopted by the Stremio import
([stremio-import.md](stremio-import.md)) install with every profile **Off**, and
the import's add-on review shows the **Receives your watch activity** tag with
**"Off until you turn it on in Add-ons."**

Local builds have no server to dispatch from. They install a tracking add-on,
show its tag, and draw the switch off and disabled with **"Watch activity needs
a server account."**

## Install

The install flow is the existing one: the phone **Add an add-on** sheet, the
desktop and web inline **Add from a link** form, and the TV **Add an add-on**
page followed by **Install this add-on?**. Only what happens after **Install**
changes.

1. **Install** reads **Checking…** with its spinner in the frame it is pressed
   (`components.md` §9 rule 3); the field stays filled and disabled.
2. The server reads the manifest. A manifest without `player` or `library`
   installs exactly as today (**Installing…**, then the row appears).
3. A tracking manifest answers with what the consent step needs: name,
   version, host, logo, which tracking resources it declares, whether the active
   profile is a kids profile, and whether a native link overlaps. Nothing is
   saved yet.
4. The same container turns into the consent step: the phone sheet's content
   is replaced, desktop and web open the centred 460 dialog, and TV draws the
   consent content in the **Install this add-on?** panel.

### Consent step

Top to bottom:

- Logo tile (44 phone and desktop, 72 × scale TV) with the add-on **name** and
  **"From [host] · v[version]"**.
- The **Receives your watch activity** tag.
- The body line for what it declares (`copy.md` §Add-ons that receive watch
  activity): `player` only, `library` only, or both.
- **"Only [Profile] is affected. Other profiles can turn it on in Add-ons."**
- The checkbox row **"Allow [Addon] to receive [Profile]'s watch activity"**,
  unticked.
- **Install** (primary, disabled until the box is ticked) and **Cancel**.

Kids variant: no checkbox. The body is replaced by **"Kids profiles never send
watch activity. [Addon] installs for the account; other profiles can turn it
on."** and **Install** is enabled.

Overlap variant: no checkbox. A warning block (alert icon in `accent`,
`surface.2`, radius 12) above the actions: **"[Profile] already sends its
watching to Simkl."** and **"VIPTV keeps sending to Simkl and leaves [Addon]
off for this profile, so nothing is counted twice. You can turn it on in
Add-ons."** **Install** is enabled.

States:

- Ticking or unticking the box changes it and **Install**'s enabled state in
  the same frame. Nothing is saved until **Install**.
- **Install** reads **Installing…** with its spinner; the box and **Cancel**
  are disabled while it runs. A second press is ignored.
- Success closes the container and the new row appears, scrolled into view,
  with the profile's switch **On** (or **Off** in the kids and overlap
  variants).
- Failure keeps the step as it was, with the box still ticked, and shows the
  server's line in `danger` above the actions; **Install** retries.
- **Cancel**, the phone sheet's scrim or grabber, desktop Escape or ×, and TV
  BACK return to the address step with the address kept. Nothing is installed.
- A manifest that can no longer be read on **Install** shows the existing
  "That does not look like an addon URL." line on the address step.

### Re-install and duplicates

Installing an address that is already installed keeps "This addon is already
installed." and never changes consent.

## The add-on list

Phone, tablet, desktop and web keep the inventory row (logo, name, summary,
**Reconfigure**, **Remove**, switch). A tracking add-on's card adds a
**watch-activity strip** under the row, inside the same surface-1 card, split
from it by a hairline:

- Leading: a 20 activity icon in `text.secondary`, in the row's 44 logo column.
- The **Receives your watch activity** tag, 8 above the title: a `fill.tag`
  pill, radius 6, 12/600, 4 × 8 padding. On a kids profile it reads
  **Receives watch activity · Not on kids profiles**.
- Title: **Send watch activity** (15/600).
- Note (13, `text.secondary`, wraps, never ellipsizes): the state note below.
- Trailing: the switch, same component and colors as the row switch, aligned
  with the title.

The row's summary line never carries the tag. A tracking-only add-on's
summary reads **Watch activity**; a mixed add-on keeps its provides summary.
On TV the tag sits on the row's summary line, after the summary.

An add-on whose only capability is tracking has no row switch: the strip's
switch is its only per-profile control, and turning it on also turns the
add-on on for the profile. A mixed add-on (catalogs or streams plus tracking)
keeps its row switch for its other features. While that row switch is off, the
strip's switch is off and disabled with **"Turn on [Addon] for this profile
first."**

The **Provides** filter on the page gains **Watch activity**, which lists
tracking add-ons.

### Strip states

| State | Switch | Note |
|---|---|---|
| On | On | The body line for what it declares, ending **"…to [host]."** |
| Off (never allowed or turned off) | Off | **"Off for [Profile]. Nothing is sent."** |
| Upgrade asks again | Off | **"[Addon] updated and now also asks for [what]. Turn on to allow it."** |
| Overlap, off | Off | **"Simkl is linked to [Profile], so your watching already reaches Simkl. Turning this on sends it to both."** |
| Overlap, on | On | **"Sending to both Simkl and [Addon]."** |
| Kids profile | Off, disabled | **"Kids profiles never send watch activity."** |
| Add-on disabled for the account | Off, disabled | the existing **"Disabled for this account"** |
| Mixed add-on, row switch off | Off, disabled | **"Turn on [Addon] for this profile first."** |
| Local build | Off, disabled | **"Watch activity needs a server account."** |

`[what]` is **"what you play"** for `player` and **"your My List and watched
marks"** for `library`.

### The switch

- It flips and its note changes in the frame of the press, before the server
  answers (`components.md` §9 rule 2). A small spinner (16) sits before the
  switch while the save runs; the switch stays usable and a press during the
  save is ignored.
- A failed save puts the switch and note back and shows
  **"Couldn't change watch activity."** with **Retry** under the strip.
- The pending state is keyed by add-on and profile, so the TV panel and the
  phone strip for the same add-on share it.
- Assistive technology reads the switch as **"Send watch activity to [Addon]
  for [Profile]"** with its on/off state and the note as its description.
- Who may change it: any session that may change the profile's add-on switches
  (`integration-permissions.md`); a kids profile's PIN gate still applies to
  leaving it, and a kids profile cannot turn this on at all.

## TV

- **Install this add-on?** keeps its panel (900 × scale, radius 24 × scale,
  padding 48 × scale) and adds the consent content above its actions. The
  checkbox row is 80 × scale tall, radius 22 × scale, a 36 × scale box at the
  start and the label in 26 × scale; focused it is off-white like a TV
  settings row. OK ticks or unticks it. **Install** is skipped by focus while
  disabled.
- Focus opens on the checkbox row for a tracking add-on, on **Install** for
  the kids and overlap variants. Up and Down move between the checkbox and the
  action row; Left and Right move between **Install** and **Cancel**. BACK
  returns to the address page with focus on **Install**.
- The add-on list row shows the tag under the name. For a tracking-only
  add-on, OK on the row toggles **Send watch activity** (optimistic, as above);
  for a mixed add-on OK keeps toggling the row switch. The right-hand
  description panel shows the strip's title, state and note for the focused
  row.
- **Manage [Addon]** gains **Send watch activity: On** / **Send watch activity:
  Off** before **Reconfigure** for a tracking add-on. OK toggles it in place,
  the panel stays open and focus stays on it. The kids, mixed-off and local
  states draw it disabled with their note under the panel title.
- Holding OK never toggles watch activity.

## Acceptance

1. **ADDON-WATCH-01** Installing a `player`/`library` add-on from profile A
   shows the consent step; **Install** is disabled until the box is ticked;
   after install, A's switch is **On** and every other profile's is **Off**.
2. **ADDON-WATCH-02** An add-on with neither resource installs as today, with
   no consent step, tag or strip.
3. **ADDON-WATCH-03** Cancel, scrim, Escape and BACK from the consent step
   return to the address step with the address kept and nothing installed.
4. **ADDON-WATCH-04** Profile B turns the switch on: it flips in the same
   frame, the note shows what is sent and to which host, and B's events start
   reaching the add-on. A failed save reverts the switch with
   **"Couldn't change watch activity."** and **Retry**.
5. **ADDON-WATCH-05** Turning the switch off stops B's events immediately,
   including queued ones; A is unaffected.
6. **ADDON-WATCH-06** A manifest refresh that adds `library` to a
   consented `player` add-on stops sending for every profile, shows the
   upgrade note, and resumes only for a profile that turns it back on.
7. **ADDON-WATCH-07** A kids profile sees the kids tag and a disabled switch,
   installs without a checkbox, and never sends an event. Turning Kids
   profile on clears that profile's consents; turning it off leaves them off.
8. **ADDON-WATCH-08** With Simkl linked to the profile, installing a Simkl
   tracking add-on shows the overlap warning, installs with the switch off and
   keeps sending to Simkl only. Turning it on sends to both and the note says
   so.
9. **ADDON-WATCH-09** Removing a tracking add-on and installing it again asks
   for consent again, and no profile starts **On** except the installing one.
10. **ADDON-WATCH-10** A Stremio import that adopts a tracking add-on installs
    it with every profile **Off** and sends nothing.
11. **ADDON-WATCH-11** On TV the checkbox takes focus first, OK ticks it,
    **Install** becomes reachable only once ticked, and **Manage [Addon]**
    toggles watch activity in place with focus kept.
12. **ADDON-WATCH-12** At 390 wide the strip's note wraps without clipping the
    switch, and the consent step's checkbox label and actions fit without
    horizontal scroll.

## Unknowns

- Which events the backend sends for a profile that has the add-on on but plays
  an item whose ID matches none of its `idPrefixes`: none, by the research doc;
  no screen reports it.
- The exact wire shape of the consent-required install answer and the
  per-profile watch-activity field belongs to the backend issue.
