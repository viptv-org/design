# LIVE-LINEUP-REVIEW-001 — Review missing channels

**Baseline.** In app `0ea5100d776b1bae8e54268d7ef49047d0eac1e4`,
`features/live/LiveRoute.kt`, `LiveOrganizeScreen.kt` and
`TvLiveOrganizeScreen.kt` offer **Preview matches** and **Apply & Rebuild
Lineup**. The preview samples matched channels. Even with **Preserve existing
channels**, a rebuild can merge streams into a working channel.

**Proposed for KMP phone, tablet, desktop, web and Android TV.** Fill a
missing number in the saved lineup without changing how any other channel
plays. Use the [organizer panel](../../viptv-design-system/components.md#8-overlays)
and [review copy](../../viptv-design-system/copy.md#review-missing-channels).

## Entry

From **Live › Organize**, place **Review missing channels** above **Curated
Lineup Presets** on **Rebuild Lineup**. On TV put it above **Lineup Presets
& Sensitivity** in **Mode & Lineup**. Keep the organizer's entry focus.

**US Combined** is the only preset supported initially. Show the action
only when it is the active saved **Rebuilt lineup**, the signed-in profile
has [organizer access](integration-permissions.md#authority) and the server
advertises review.
Use the saved preset ID. Highlighting a preset, previewing it or selecting
**Combined sources** never enables review. Keep preview and explicit rebuild
available as usual. Review ignores sensitivity and preserve settings.
Disable entry while the organizer is busy.

## Review

- Opening reads one snapshot. Use only empty numbers in the preset, in
  number order, at most 463 groups and eight suggestions per group. A hidden
  channel, a failed stream or a missing programme leaves its number occupied.
  Never infer gaps from the filtered guide or preview.
- Count missing numbers and numbers with suggestions. Initially list only
  groups with suggestions. **Show all missing** includes the rest in number
  order without another request. Keep focus on the chip. Offer it only when
  both kinds exist. With no suggestions, show every group with its reason.
  A complete lineup gets its own message. In both empty states omit the
  instructions and Add.
- Each group names the number, station and category. Each choice shows the
  original stream label after sanitizing, the configured source name, the
  server's match evidence and guide status. Show why the server withheld
  conflicting sources even if another choice remains. Withhold ambiguous
  matches. Never expose credentials, addresses, internal IDs or raw errors.
  A listing describes the schedule only. Review never probes a stream or
  claims a confidence percentage, working playback or spoken language.
- Start with no checks, even for a single suggestion. Activate a source
  to check it, another in that group to replace it, or the checked one to
  clear it. Keep focus there and the panel open. Update the Add count
  immediately. Keep choices by number and source identity across scrolling,
  resizing and filter changes. At 50, disable only new numbers. Replacing
  or clearing still works. No bulk selection.

## Add and undo

Only pressing **Add** saves. Disable it at zero. Send only the chosen
numbers and their exact source identities against the reviewed lineup.
The server rechecks access, eligibility and vacancy and saves the whole
set or none. Never fall back to rebuild. Keep all existing channels, their
numbers, source order, manual choices, guide pins, categories and favourites
intact.

On success clear the checks, announce the count and refresh the review and
Live directory. Keep the organizer open and the guide's filters intact.
Show **Undo last addition** beside the result even if no gaps remain. It
applies only to this session's latest successful addition for this profile
and preset. Keep it on reopening the panel. Hide it while new choices are
checked. Clearing them brings it back. A later save replaces it.
The server must still recognize that exact batch and its unchanged
additions. Undo removes only those additions, consumes the action and
refreshes both views. It never restores a saved copy of the lineup or
exposes an older undo.

## Waiting and recovery

| State | Response |
|---|---|
| Opening or refreshing | Show skeleton rows in place. A failed or invalid read offers **Try again** for the read alone. Keep any confirmed save result separate. Ignore a read that arrives after dismissal or a newer request. |
| Adding or undoing | Show pending feedback on that button immediately. Lock changes and ignore duplicates until the request settles. Back can leave. |
| Confirmed failure with no change while review is open | Keep choices and focus. Show the reason inline. A fresh press retries only a retryable action. |
| Review dismissed during a write | The write may still finish. Report its result in the same organizer without restoring the draft, moving focus or reopening the panel. |
| Stale review, changed batch or uncertain outcome | Clear the choices and withdraw Add and Undo. **Refresh** reads the current lineup and starts a fresh review. Never replay a write, silently substitute a source or claim success after a timeout. |
| Unsupported or forbidden after entry | Remove review data and actions, explain the refusal and allow return. Follow the existing sign-in flow on expiry. |
| Account, connection, profile or active lineup changes | Close review, discard the draft, results and undo, and ignore late replies. Recheck access before another review. |

## Input and return

- Start on **Close**. Tab and Shift+Tab stay inside the panel in reading
  order. TV Up/Down walk Close, any result action, filter, list and footer
  in order, stopping at the ends. TV can focus read-only rows to scroll
  and read their reasons. OK there does nothing.
  Right from a row jumps to enabled **Add**. Left from Add restores that
  row, scrolling it into view. Left from a row returns to the filter or
  Close. Other horizontal moves do nothing. Direction keys repeat at the
  system rate. No guide, number or tuning shortcuts behind the panel.
- Press shows feedback. Tap, click, OK, Enter and Space activate once on
  release on the same eligible target. A drag, cancelled press or changed
  target does nothing. No hold threshold or repeat action. Show a check
  independently of focus. Announce the group, both labels, evidence,
  listing and checked state as one toggle. Announce counts, errors and
  results without stealing focus. If the focused action disappears, focus
  Close.
- Close, scrim, sheet dismissal, system or browser Back and Escape dismiss
  only review and discard unsaved choices. Consume the key through release
  and ignore repeats. Restore the organizer's scroll and focus to the
  opener, or to its section tab if the opener is gone. A separate Back
  leaves the organizer as usual.

## Acceptance

Use synthetic data on each layout.

1. **LIVE-LINEUP-REVIEW-01** — Open with US Combined saved and a different
   preset highlighted. Review names US Combined. Cancel and check the
   highlight, preview, rebuild options and focus. No review action, focus
   stop or request on an older server, in local mode or without that active
   saved lineup and permission.
2. **LIVE-LINEUP-REVIEW-02** — For **214 · Harbour News** in **Local**, show
   **Harbour News HD** from **Blue** and **HBR News** from **Green** with
   different guide states and neither checked. With conflicts only for
   **215 · Orchard Sport** and no matches for **216 · Lantern**, expect
   **3 missing · 1 with suggestions**. Show all to read the two reasons.
   Test zero suggestions and zero gaps separately.
3. **LIVE-LINEUP-REVIEW-03** — With 463 gaps, scroll, choose, replace and
   clear. At 50 choices verify the cap and TV shortcut. Hold and release
   OK, then repeat during a delayed save. Exactly one batch lands. An occupied channel
   keeps its favourite, guide pin and ordered sources. Add a second batch,
   reopen and undo it. The first batch stays.
4. **LIVE-LINEUP-REVIEW-04** — Fail a read, retry, fill a chosen number
   elsewhere, then submit. No partial save. Change an addition before
   undo and verify nothing is removed. Lose a write reply and refresh.
   No retry sends another write without a fresh choice and activation.
5. **LIVE-LINEUP-REVIEW-05** — Fail a save with review open. Choices and
   focus stay put. Retry, press Back and move focus before the failure
   arrives. The organizer reports it once and keeps focus. Review stays
   closed and the draft stays cleared. Press Back during a read, revoke
   access and switch profiles with replies pending. No leaked state or
   repeated dismissal. Check long labels and large text at
   360 and 390 wide, 844 × 390, tablet, 1280 and 1440 desktop/web, and TV
   at 1280 × 720 and 1920 × 1080.

Geometry is proposed. Render, accessibility and device checks await app
implementation.
