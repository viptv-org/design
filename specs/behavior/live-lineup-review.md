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

Show the action only when this signed-in profile can use the organizer,
the server advertises review and the active saved **Rebuilt lineup** is
**US Combined**. A highlighted preset, a preview or **Combined sources**
never qualifies on its own. Keep the old server's controls and requests
unchanged. Review ignores sensitivity and preserve settings. Disable entry
while the organizer is busy.

## Review

- Opening reads one snapshot. Use only empty numbers in the preset, in
  number order, at most 463 groups and eight suggestions per group. A hidden
  channel, a failed stream or a missing programme leaves its number occupied.
  Never infer gaps from the filtered guide or preview.
- Count missing numbers and numbers with suggestions. Show the latter
  first. **Show all missing** includes the rest in place, still in number
  order. Offer the chip only when both kinds exist. With no suggestions,
  show every group with its reason. A complete lineup gets its own message.
- Each group names the number, station and category. Each choice shows the
  original stream label after sanitizing, the configured source name, the
  server's match evidence and guide status. Show why the server withheld
  conflicting sources even if another choice remains. Withhold ambiguous
  matches. Never expose credentials, addresses, internal IDs or raw errors.
  A listing describes the schedule only. Review never probes a stream or
  claims a confidence percentage, working playback or spoken language.
- Start with no checks, even for a single suggestion. Activate a source
  to check it, another in that group to replace it, or the checked one to
  clear it. Keep focus there. Update the count immediately. Scrolling,
  resizing and toggling the chip preserve choices by number and source
  identity. At 50, disable only new numbers. Replacing or clearing still
  works. No bulk selection.

## Add and undo

**Add** requires at least one choice. Send only those number and source
pairs against the reviewed lineup. The server rechecks eligibility and
vacancy and saves the whole set or none. No fallback to rebuild. Keep all
existing channels, their numbers, source order, manual choices, guide pins,
categories and favourites intact.

On success clear the checks, announce the count and refresh the review and
Live directory. Keep the organizer open and the guide's filters intact.
Show **Undo last addition** beside the result even if no gaps remain. It
applies only to this session's latest successful addition for this profile
and preset. Keep it on reopening the panel with no draft choices. A later
save replaces it. The server must still recognize that exact batch and its
unchanged additions. Undo removes only those additions, consumes the action
and refreshes both views. It never restores a saved copy of the lineup or
exposes an older undo.

## Waiting and recovery

| State | Response |
|---|---|
| Opening or refreshing | Show skeleton rows in place. A failed or invalid read offers **Try again** for the read alone. Keep any confirmed save result separate. |
| Adding or undoing | Show pending feedback on that button immediately. Lock changes and ignore duplicates until the request settles. Back can leave. A sent write may still finish. Report it in the same organizer without reopening the panel. |
| Confirmed failure with no change | Keep choices and focus. Show the reason inline. A fresh press retries only a retryable action. |
| Stale review, changed batch or uncertain outcome | Retire unsafe actions and clear the draft. Offer **Refresh** to read the current lineup. Never replay a write, silently substitute a source or claim success after a timeout. |
| Unsupported or forbidden | Remove review data and actions, explain the refusal and allow return. Follow the existing sign-in flow on expiry. |
| Account, connection, profile or active lineup changes | Close review, discard the draft, results and undo, and ignore late replies. Recheck access before another review. |

## Input and return

- Start on **Close**. Tab and Shift+Tab stay inside the panel in reading
  order. TV Up/Down walk Close, any result action, filter, list and footer
  in order, stopping at the ends. Keep read-only groups reachable on TV.
  Right from a row jumps to enabled **Add**. Left from Add restores that
  row, scrolling it into view. Left from a row returns to the filter or
  Close. Other horizontal moves do nothing. Direction keys repeat at the
  system rate. No guide, number or tuning shortcuts behind the panel.
- Press shows feedback. Tap, click, OK, Enter and Space activate once on
  release on the same eligible target. A drag, cancelled press or changed
  target does nothing. No hold threshold or repeat action. Show a check
  independently of focus. Announce the group, source, evidence, listing
  and checked state as one choice. Announce counts, errors and results
  without stealing focus. If the focused action disappears, focus Close.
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
2. **LIVE-LINEUP-REVIEW-02** — Give **214 · Harbour News** two sources with
   different guide states, **215 · Orchard Sport** conflicting labels only
   and **216 · Lantern** no matches. Check counts, filter, reasons and
   original safe labels. Test zero suggestions and zero gaps separately.
3. **LIVE-LINEUP-REVIEW-03** — With 463 gaps, scroll, choose, replace and
   clear. At 50 choices verify the cap and TV shortcut. Hold OK through
   a delayed save. Exactly one batch lands. A neighbouring occupied channel
   keeps its favourite, guide pin and ordered sources. Add a second batch,
   reopen and undo it. The first batch stays.
4. **LIVE-LINEUP-REVIEW-04** — Fail a read, retry, fill a chosen number
   elsewhere, then submit. No partial save. Change an addition before
   undo and verify nothing is removed. Lose a write reply and refresh.
   No retry sends another write without a fresh choice and activation.
5. **LIVE-LINEUP-REVIEW-05** — Back during reads and writes, revoke access
   and switch profiles with replies pending. No leaked state, focus jump
   into rebuild or repeated dismissal. Check long labels and large text at
   360 and 390 wide, 844 × 390, tablet, 1280 and 1440 desktop/web, and TV
   at 1280 × 720 and 1920 × 1080.

Geometry is proposed. Render, accessibility and device checks await app
implementation.
