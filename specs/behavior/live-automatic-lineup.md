# LIVE-AUTO-001 — Automatic live lineup

**Baseline.** Live Organize (`LiveOrganizeScreen.kt` and `TvLiveOrganizeScreen.kt`)
offers **Raw**, **Combined**, and **Rebuilt lineup** (static curated presets with
manual rebuild and missing-channel review).

**Proposed for KMP phone, tablet, desktop, web and Android TV.** Add a global,
multi-country, location-based **Automatic** mode (`mode = "auto"`) that stays
continuously up-to-date across connected IPTV providers without a hardcoded
channel ceiling or manual rebuild step. Existing **Rebuilt lineup**, **Combined**,
and **Raw** modes stay unchanged. Use the
[Automatic live lineup copy](../../viptv-design-system/copy.md#automatic-live-lineup).

## Entry and mode selection

From **Live › Organize**, list the mode selector in order:

1. **Automatic** (recommended default for new accounts with no saved mode)
2. **Rebuilt lineup** (unchanged; existing accounts keep their saved mode)
3. **Combined** (unchanged)
4. **Raw** (unchanged)

Existing accounts retain their saved `mode` until they explicitly switch.
Switching to **Automatic** activates `mode = "auto"` and opens the **Automatic
setup** section in place (standard organizer tab/card; TV **Mode & Lineup**
section). Only profiles with [organizer access](integration-permissions.md#authority)
can change mode or Automatic settings.

## Location and regions

- **Primary location**
  - **Country selector**: chooses the primary ISO country (defaults to the
    optional IP location hint when available, otherwise the country with the most
    linear channels across connected providers).
  - **Postal code or area input** (shown when the chosen country supports postal
    or regional resolution — US ZIP code, Canadian postal/FSA, UK postcode or
    region; optional city/area hint elsewhere).
  - **IP location hint**: when the backend returns an IP hint (from Cloudflare
    Managed Transform headers), pre-fill the draft location and display an
    editable suggestion chip (**Detected: [City, Region Postal]** · **Use** /
    clearable). The user can always type any postal code or country directly.
  - **Local station scope** (shown for US and Canada when a location is set):
    **Local market** (default — home market plus adaptive rural fallback when
    a primary network is absent), **Nearby (65 mi)** (home market plus adjacent
    border markets within 65 miles), or **Whole state** / **Whole province**.
- **More countries**
  - Multi-select country chips allowing any number of additional countries
    alongside the primary location (for example **United States · 49036** plus
    **Mexico**).
  - Highlights countries present in the account's connected IPTV sources first
    with channel counts; selecting a country absent from current sources stays
    valid and reports zero channels in the preview without error.
  - Category presentation in the Live TV guide: the primary country uses clean
    top-level categories (**Local**, **News**, **Sports**, **Regional Sports**,
    **Movies**, **Entertainment**, **Kids**, **Discovery**, **Music**,
    **General**); additional countries appear under country-prefixed categories
    (**[Country] · [Category]**, or **[Country]** when a single small group).

## Channel filters and adult safety

- **Active live events**: ON by default; empty or unscheduled event slots are
  always hidden.
- **FAST channels**: OFF by default (Pluto, Plex, Samsung TV Plus, Tubi, Roku).
- **24/7 loops**: OFF by default.
- **Hide channels without guide**: OFF by default; when OFF, unguided channels
  stay watchable and sort after guide-backed channels within each category.
- **Adult / XXX filtering**: always enforced according to each provider's adult
  filter, category/stream adult flags, and Kids profile rules. Automatic mode
  never bypasses adult restrictions.
- **No manual rebuild**: changes apply immediately after **Save**, and provider
  syncs refresh the Automatic directory in the background. Deterministic `auto:`
  channel IDs preserve per-profile favourites and manual EPG pins across syncs
  and filter adjustments.

## Preview, save, waiting and recovery

- Editing location, countries or filters updates the **Preview** summary
  (**[N] local · [M] channels · [P]% with guide**, plus per-country counts)
  debounced on demand or via **Preview**.
- **Save** persists settings (`PUT /api/iptv/live/auto/settings`), switches mode
  to `"auto"` when needed, shows **Saving…** and disables duplicate submits until
  settled, then refreshes the Live directory.
- Invalid postal code reports inline (**Postal code not found. Try a nearby
  postal code or switch to Whole state.**) without discarding edits.
- Network or server failure keeps the current draft and focus, displays
  **Couldn't save automatic lineup settings. Try again.**, and allows retry.
- Switching account or profile discards unsaved drafts and ignores late replies.

## Input, focus and accessibility

- Phone, tablet, desktop and web: standard reading-order Tab/Shift+Tab traversal
  across mode cards, primary country selector, postal/area field, scope chips,
  additional country chips, filter switches, **Preview** and **Save**.
- Android TV (10ft D-pad): Up/Down move between rows in **Mode & Lineup**;
  Left/Right cycle scope chips and additional country chips; OK toggles switches
  and chips or activates **Save**; Back returns to the organizer section rail
  without saving unsaved edits. Every toggle announces its label and checked
  state; preview counts and inline errors announce without stealing focus.

## Acceptance

1. **LIVE-AUTO-01** — Brand-new account with connected US and Mexico sources
   defaults to **Automatic**, pre-fills the editable IP location hint when
   provided, and shows clean top-level US categories plus **Mexico · [Category]**
   groups with sequential channel numbers (`1..N`).
2. **LIVE-AUTO-02** — Existing account with **Rebuilt lineup** saved remains on
   **Rebuilt lineup** after upgrade; switching to **Automatic** and back leaves
   the saved rebuilt lineup untouched.
3. **LIVE-AUTO-03** — Rural US ZIP `49036` resolves its home market locals in
   **Local market** scope, adds adjacent border markets in **Nearby (65 mi)**
   scope, filters out unrelated out-of-area US local stations, deduplicates
   shared affiliates across multiple providers with failover sources, and keeps
   all adult/XXX channels filtered out.
4. **LIVE-AUTO-04** — Entering an unknown US ZIP shows an inline validation
   error without losing edits; failing **Save** preserves the draft and retries
   cleanly on the next press.
5. **LIVE-AUTO-05** — On Android TV (1280 × 720 and 1920 × 1080) and phone/web
   (360 wide, 1280 desktop), every location control, country chip, filter switch
   and **Save** action is reachable by pointer, keyboard and D-pad with focus
   restored cleanly on Back.

Geometry is proposed. Render, accessibility and device checks await app
implementation.
