# SB Coffee Week 2026 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fork the sbburgerweek repo into a new sbcoffeeweek repo, re-themed for Santa Barbara Coffee Week 2026 (March 19–28), with updated config, data for 26 map pins, and new category-based filter tags.

**Architecture:** Same static HTML/CSS/JS architecture — config-driven theming via `config.js`, Leaflet map with MarkerCluster, sidebar with search/filter/sort. The main changes are: new config values, new restaurant data, and swapping dietary filter tags for coffee category tags (`justCoffee`, `coffeeWithFood`, `coffeeAsCocktail`).

**Tech Stack:** Vanilla HTML/CSS/JS, Leaflet, CARTO tiles, Cloudflare Workers (tracking), GitHub Actions (hours/snapshots), Python 3 stdlib (`apply-theme.py`)

**Spec:** `/Users/samgutentag/Developer/sbburgerweek/docs/superpowers/specs/2026-03-19-sb-coffee-week-design.md`

---

## Pre-Implementation: Fork the Repo

This must be done manually before any tasks begin:

```bash
# 1. Fork on GitHub: github.com/samgutentag/sbburgerweek → samgutentag/sbcoffeeweek
# 2. Clone locally:
git clone https://github.com/samgutentag/sbcoffeeweek.git
cd sbcoffeeweek
```

All tasks below assume you're working in the cloned `sbcoffeeweek` repo.

---

### Task 1: Update config.js

**Files:**
- Modify: `config.js`

- [ ] **Step 1: Replace THEME values**

Replace the entire `THEME` object and `THEME.nextEvent` line, but **preserve the `getEventState()` and `canCastVotes()` functions** that follow (lines 85–106 in the original). Those functions are part of `config.js` and must remain.

Replace with:

```js
// Theme configuration — edit this file to rebrand for a different food event.
// After editing, run: python3 apply-theme.py
// This updates og-image, CNAME, HTML fallbacks, and README to match.

const THEME = {
  // Event identity
  eventName: "SB Coffee Week 2026",
  eventDates: "Mar 19–28",
  emoji: "☕",

  // OG image text (two lines for the social preview image)
  ogLine1: "Santa Barbara",
  ogLine2: "Coffee Week 2026",

  // Labels (what to call the featured item)
  itemLabel: "coffee",
  itemLabelPlural: "coffees",

  // Site URL (used for OG meta tags, embed snippets, print page)
  siteUrl: "https://sbcoffeeweekmap.com",

  // Description (used for meta tags)
  description:
    "Interactive map of all participating cafes and restaurants. Search, filter by area, and get directions.",

  // Header
  sourceLabel: "Source: The Independent",
  sourceUrl: "https://www.independent.com/2026/03/18/here-comes-santa-barbara-coffee-week/",

  // Venmo tip jar (set venmoUser to null to hide the link)
  venmoUser: "samgutentag",
  venmoNote: "Buy me a coffee?",

  // Tip jar tiers — size: "s" (custom emoji), "m" (half theme emoji), "l" (full theme emoji)
  // The "m" tier is auto-featured (orange border). Tracking: tip-s, tip-m, tip-l
  tipTiers: [
    { size: "s", label: "Side of Biscotti", emoji: "🍪", amount: 1 },
    { size: "m", label: "Coffee", amount: 5 },
    { size: "l", label: "Coffee and a Snack", amount: 10 },
  ],

  // LocalStorage namespace
  storageKey: "sbcoffeeweek-checklist",

  // Print page
  printTitle: "SB Coffee Week 2026 — My Picks",

  // Event start date — used for analytics/stats time filters (ISO date)
  eventStartDate: "2026-03-19",

  // Event end date — concluded banner/modal auto-shows after this date (ISO date, null to never show)
  eventEndDate: "2026-03-28",

  // Map center and zoom level
  mapCenter: [34.42, -119.7],
  mapZoom: 13,

  // GitHub repo URL (used in About modal, footer links)
  githubRepoUrl: "https://github.com/samgutentag/sbcoffeeweek",

  // Data launch date — before this date, data.js (skeleton) is loaded.
  // On or after this date, data-<year>.js (full menu details) is loaded.
  // Format: "YYYY-MM-DD" in local time, activates at 12:01 AM. Set null to always load full data.
  dataLiveDate: "2026-03-18",

  // Event tracking — Cloudflare Worker URL (null to disable)
  trackUrl: null,

  // Cloudflare Web Analytics (null to disable)
  cfAnalyticsToken: null,

  // Contact email domain — generates sb{itemLabel}week{year}@{domain}
  // Set null to hide the contact link
  contactDomain: "samgutentag.com",

  // Google Places API key for hours fetching (null to disable hours feature)
  // Only used by fetch-hours.py and fetch-place-ids.py, never exposed client-side.
  // The actual API key should be stored as a GitHub repo secret: GOOGLE_PLACES_API_KEY
  googlePlacesApiKey: null,
};

// Next event promo (shown in off-season banner). null for generic "check back" message.
THEME.nextEvent = null;
```

- [ ] **Step 2: Verify config loads**

Run: `python3 -m http.server 8000` and open `http://localhost:8000`
Expected: Page loads (data will be wrong until we update data files, but no JS errors in console)

- [ ] **Step 3: Commit**

```bash
git add config.js
git commit -m "feat: update config.js for SB Coffee Week 2026"
```

---

### Task 2: Update category tags in app.js

**Files:**
- Modify: `app.js:392-396` (tagDefs array)
- Modify: `app.js:398-412` (getDietaryIconsHtml)
- Modify: `app.js:415-430` (createDietaryIconEls)
- Modify: `app.js:921-940` (tag filter row)
- Modify: `app.js:1765-1775` (print view tags)

- [ ] **Step 1: Replace tagDefs array (line 392-396)**

Replace:
```js
  var tagDefs = [
    { key: "vegetarian", icon: "icon-vegetarian.svg", label: "Vegetarian" },
    { key: "glutenFree", icon: "icon-gf.svg", label: "Gluten Free" },
    { key: "hasFries", icon: "icon-fries.svg", label: "Fries" },
  ];
```

With:
```js
  // TODO: Replace placeholder SVG icons with coffee-themed icons from https://www.svgrepo.com
  var tagDefs = [
    { key: "justCoffee", icon: "icon-vegetarian.svg", label: "Just Coffee" },
    { key: "coffeeWithFood", icon: "icon-gf.svg", label: "Coffee + Food" },
    { key: "coffeeAsCocktail", icon: "icon-fries.svg", label: "Cocktail" },
  ];
```

No changes needed to `getDietaryIconsHtml`, `createDietaryIconEls`, tag filter row rendering, or print view — they all read from `tagDefs` dynamically and will pick up the new keys/labels/icons automatically.

- [ ] **Step 2: Verify no other hardcoded references to old tag keys**

Search for `vegetarian`, `glutenFree`, `hasFries` in `app.js` — the only hits should be in the `tagDefs` array you just replaced.

- [ ] **Step 3: Commit**

```bash
git add app.js
git commit -m "feat: replace dietary tags with coffee category tags in app.js"
```

---

### Task 3: Create data-2026.js with full restaurant data

**Files:**
- Create: `data-2026.js` (overwrite existing burger week data)

- [ ] **Step 1: Write the full data file**

Replace the entire contents of `data-2026.js` with all 26 restaurant pins. Each entry uses the existing data format with the new tag fields (`justCoffee`, `coffeeWithFood`, `coffeeAsCocktail`) instead of `vegetarian`/`glutenFree`/`hasFries`.

Structure:
```js
// SB Coffee Week 2026 — Restaurant Data
// Event: March 19–28, 2026
// Source: Santa Barbara Independent
const SOURCE_URL =
  "https://www.independent.com/2026/03/18/here-comes-santa-barbara-coffee-week/";

const AREA_COLORS = {
  "Downtown": "#e63946",
  "Upper State": "#e9c46a",
  "Westside": "#457b9d",
  "Goleta": "#2a9d8f",
  "Carpinteria": "#8338ec",
  "Montecito": "#f4a261",
};

const restaurants = [
  // --- Downtown ---
  {
    name: "Dune Coffee (Anacapa)",
    address: "528 Anacapa St, Santa Barbara, CA",
    website: null,   // look up during implementation
    phone: null,     // look up during implementation
    instagram: null, // look up during implementation
    area: "Downtown",
    lat: 34.4178,    // look up exact coordinates
    lng: -119.6870,
    mapUrl: null,    // look up Google Maps link
    appleMapsUrl: null,
    justCoffee: true,
    coffeeWithFood: false,
    coffeeAsCocktail: false,
    menuItems: [
      { name: "Espresso Tonic", description: "Espresso over tonic water. Available dine-in and to-go. $5" },
      { name: "Zip Zinger Three Ways", description: "Espresso, macchiato, and drip coffee featuring a blend of Honduras, Colombia, and Ethiopia beans. Dine-in only. $10" },
    ],
  },
  // ... remaining 25 entries following the same pattern
  // Full list of all 26 pins from the spec:
  //
  // JUST COFFEE (justCoffee: true):
  //   1. Del Pueblo Café — 5134 Hollister Ave, Goleta
  //   2. Dune Coffee (Anacapa) — 528 Anacapa St, Downtown
  //   3. Dune Coffee (Calle Real) — 5915 Calle Real, Goleta
  //   4. Dune Coffee (State St) — 1101 State St, Downtown
  //   5. Dune Coffee (Storke) — 250 Storke Rd, Goleta
  //   6. Lighthouse Coffee (Cliff Dr) — 1819 Cliff Dr Ste C, Westside
  //   7. Lighthouse Coffee (Chapala) — 711 Chapala St, Downtown
  //   8. Lighthouse Coffee (Haley) — 401 E Haley St, Downtown
  //   9. Lighthouse Coffee (Turnpike) — 199 S Turnpike Rd, Goleta
  //  10. Lighthouse Coffee (Calle Real) — 5696 Calle Real, Goleta
  //  11. Lucky Llama Coffee House — 5100 Carpinteria Ave, Carpinteria
  //  12. Santa Barbara Roasting Company — 321 Motor Way, Downtown
  //
  // COFFEE WITH FOOD (coffeeWithFood: true):
  //  13. Carp Moon Café — 4991 Carpinteria Ave, Carpinteria
  //  14. Crushcakes & Café (Anacapa) — 1315 Anacapa St, Downtown
  //  15. Crushcakes & Café (Hollister) — 5392 Hollister Ave, Goleta
  //  16. Goodland Waffles & Melts — 1131 State St, Downtown
  //  17. Renaud's Patisserie (3315 State) — 3315 State St, Upper State
  //  18. Renaud's Patisserie (1324 State) — 1324 State St, Upper State
  //  19. Renaud's Patisserie (Coast Village) — 1187 Coast Village Rd, Montecito
  //  20. Renaud's Patisserie (Gelson's) — 3305 State St, Upper State
  //  21. Third Window Brewing (Santa Barbara) — 406 E Haley St Ste 3, Downtown
  //  22. Third Window Brewing (Carpinteria) — 720 Linden Ave, Carpinteria
  //
  // COFFEE AS COCKTAIL (coffeeAsCocktail: true):
  //  23. CAYA Restaurant — 5650 Calle Real, Goleta
  //  24. Marisella — 8301 Hollister Ave, Goleta
  //  25. Paloma — 702 Anacapa St, Downtown
  //  26. Sama Sama Kitchen — 1208 State St, Downtown
];
```

Each entry needs:
- Exact lat/lng coordinates (look up from Google Maps)
- Google Maps share link (`mapUrl`)
- Apple Maps link (`appleMapsUrl`) or `null`
- Website URL, phone, Instagram handle (look up each business)
- Menu items with descriptions from the article
- Exactly one category tag set to `true`

**Important:** Many locations already exist in the burger week `data.js` skeleton (Crushcakes, CAYA, Third Window) — reuse their coordinates, mapUrl, appleMapsUrl, website, phone, and instagram values where available.

- [ ] **Step 2: Verify data file loads**

Run: `python3 -m http.server 8000` and open `http://localhost:8000`
Expected: Map shows 26 pins color-coded by area, popups show menu items, sidebar lists all locations

- [ ] **Step 3: Commit**

```bash
git add data-2026.js
git commit -m "feat: add full restaurant data for SB Coffee Week 2026 (26 locations)"
```

---

### Task 4: Create data.js skeleton

**Files:**
- Create: `data.js` (overwrite existing burger week skeleton)

- [ ] **Step 1: Write skeleton data file**

Same structure as `data-2026.js` but with `menuItems: []` for every entry. This is what loads before `dataLiveDate`. **Important:** The tag fields (`justCoffee`, `coffeeWithFood`, `coffeeAsCocktail`) must still be present on every entry — without them, the tag filter buttons will show zero results when `data.js` loads pre-launch.

```js
// SB Coffee Week 2026 — Restaurant Data
// Event: March 19–28, 2026
// Source: Santa Barbara Independent
const SOURCE_URL =
  "https://www.independent.com/2026/03/18/here-comes-santa-barbara-coffee-week/";

const AREA_COLORS = {
  "Downtown": "#e63946",
  "Upper State": "#e9c46a",
  "Westside": "#457b9d",
  "Goleta": "#2a9d8f",
  "Carpinteria": "#8338ec",
  "Montecito": "#f4a261",
};

const restaurants = [
  // Same 26 entries as data-2026.js but with menuItems: []
  // Copy from data-2026.js and replace all menuItems arrays with []
];
```

- [ ] **Step 2: Verify skeleton mode works**

Open `http://localhost:8000?year=9999`
Expected: Map shows pins, popups show "Details coming soon!", sidebar lists locations

- [ ] **Step 3: Commit**

```bash
git add data.js
git commit -m "feat: add skeleton data file for SB Coffee Week 2026"
```

---

### Task 5: Run apply-theme.py

**Files:**
- Modifies (automatically): `og-image.svg`, `og-image.png`, `CNAME`, `index.html`, `embed/index.html`, `embed/map/index.html`, `stats/index.html`, `README.md`, `workers/track/index.js`, `.github/workflows/snapshot-tracking.yml`

- [ ] **Step 1: Run the theme script**

```bash
python3 apply-theme.py
```

Expected output: Lists each file it updated. May warn about ImageMagick if not installed (PNG won't generate but SVG will).

- [ ] **Step 2: Verify OG image**

Open `og-image.svg` in a browser — should show "Santa Barbara Coffee Week 2026" with ☕ emoji.

- [ ] **Step 3: Verify HTML updates**

Open `http://localhost:8000` — check:
- Page title says "SB Coffee Week 2026"
- Favicon is ☕
- Header shows "SB Coffee Week 2026 — Mar 19–28"
- Source link points to the Independent article

- [ ] **Step 4: Verify CNAME**

```bash
cat CNAME
```

Expected: `sbcoffeeweekmap.com`

- [ ] **Step 5: Commit all theme-generated changes**

```bash
git add og-image.svg og-image.png CNAME index.html embed/index.html embed/map/index.html stats/index.html README.md workers/track/index.js .github/workflows/snapshot-tracking.yml
git commit -m "feat: apply theme for SB Coffee Week 2026"
```

---

### Task 6: Update workers/track/wrangler.toml

**Files:**
- Modify: `workers/track/wrangler.toml`

- [ ] **Step 1: Update worker config**

Replace contents with:

```toml
name = "sbcoffeeweek-track"
main = "index.js"
compatibility_date = "2024-01-01"

[vars]
ACCOUNT_ID = "95bdaad9a0525e9a9af474a004504732"

[[analytics_engine_datasets]]
binding = "TRACKER"
dataset = "sbcoffeeweek"
```

Note: `RUM_SITE_TAG` removed — will add back if/when Cloudflare RUM is configured.

- [ ] **Step 2: Commit**

```bash
git add workers/track/wrangler.toml
git commit -m "feat: update Worker config for sbcoffeeweek"
```

---

### Task 7: Enable Worker event writes

**Files:**
- Modify: `workers/track/index.js`

- [ ] **Step 1: Verify POST handler is active**

Check `workers/track/index.js` near the end of the file. If there's an early `return` before `writeDataPoint` (added when winding down burger week), remove it. Ensure the `writeDataPoint` call is uncommented:

```js
env.TRACKER.writeDataPoint({
  blobs: [action, label],
  indexes: [action],
});
```

If the handler is already active (no early return, writeDataPoint uncommented), no changes needed.

- [ ] **Step 2: Replace dataset name in Worker SQL queries**

Search for `sbburgerweek` in `workers/track/index.js` — there are 6 occurrences in SQL `FROM` clauses. Replace all with `sbcoffeeweek` to match the new Analytics Engine dataset.

```bash
# Verify all occurrences
grep -n "sbburgerweek" workers/track/index.js
# Replace all
sed -i '' 's/sbburgerweek/sbcoffeeweek/g' workers/track/index.js
```

- [ ] **Step 3: Verify SQL timestamps were updated by apply-theme.py**

Search for `toDateTime` in `workers/track/index.js` — all timestamps should reference `2026-03-19` (the coffee week start date, set by `apply-theme.py` from `eventStartDate` in config.js).

- [ ] **Step 4: Commit (if changes were needed)**

```bash
git add workers/track/index.js
git commit -m "feat: enable tracking writes and update dataset for Coffee Week"
```

---

### Task 8: Create Analytics Engine dataset and deploy Worker

This task requires manual Cloudflare dashboard and CLI work.

- [ ] **Step 1: Create Analytics Engine dataset**

1. Log in to [Cloudflare dashboard](https://dash.cloudflare.com)
2. Go to **Workers & Pages** → **Analytics Engine**
3. Click **Create a dataset** → name it `sbcoffeeweek`

- [ ] **Step 2: Create API token (if not reusing existing)**

1. Cloudflare dashboard → **My Profile** → **API Tokens** → **Create Token**
2. Custom token with permissions:
   - **Account** → **Analytics Engine** → **Read**
   - **Account** → **Workers Scripts** → **Edit**
3. Copy the token

- [ ] **Step 3: Add Worker secret**

```bash
cd workers/track
wrangler secret put CF_API_TOKEN
# Paste your token when prompted
```

- [ ] **Step 4: Deploy the Worker**

```bash
cd workers/track
wrangler deploy
```

Expected output: Prints the Worker URL, e.g.: `https://sbcoffeeweek-track.developer-95b.workers.dev`

- [ ] **Step 5: Update config.js with Worker URL**

```js
trackUrl: "https://sbcoffeeweek-track.developer-95b.workers.dev",
```

- [ ] **Step 6: Re-run apply-theme.py and commit**

```bash
python3 apply-theme.py
git add config.js workers/track/ index.html embed/index.html embed/map/index.html stats/index.html
git commit -m "feat: enable click tracking via Cloudflare Worker"
```

---

### Task 9: Configure GitHub Actions workflows

**Files:**
- Modify: `.github/workflows/fetch-hours.yml`
- Modify: `.github/workflows/snapshot-tracking.yml`

- [ ] **Step 1: Update fetch-hours.yml cron schedule**

Uncomment the schedule block and update the date range to cover March 17–29 (2 days before through 1 day after):

```yaml
on:
  schedule:
    # Daily at 6am PT (13:00 UTC) — adjust date range for next event
    - cron: "0 13 17-29 3 *"   # Mar 17–29, daily
  workflow_dispatch:
```

- [ ] **Step 2: Update snapshot-tracking.yml cron schedule**

Update the schedule to run hourly during the event window (March 19–29):

```yaml
on:
  schedule:
    # Hourly during event week — adjust date range for next event
    - cron: "0 * 19-29 3 *"   # Mar 19–29, hourly
  workflow_dispatch:
```

Verify that `apply-theme.py` already updated the SQL timestamp filters in `snapshot-tracking.yml` to reference `2026-03-19`. If not, manually update them.

- [ ] **Step 2b: Replace dataset name in snapshot workflow SQL**

The snapshot workflow has SQL queries referencing `FROM sbburgerweek` (2 occurrences). Replace with `FROM sbcoffeeweek`:

```bash
grep -n "sbburgerweek" .github/workflows/snapshot-tracking.yml
sed -i '' 's/sbburgerweek/sbcoffeeweek/g' .github/workflows/snapshot-tracking.yml
```

- [ ] **Step 3: Add GitHub repo secrets**

Go to the new `sbcoffeeweek` repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Secret Name | Value |
|-------------|-------|
| `CF_ACCOUNT_ID` | `95bdaad9a0525e9a9af474a004504732` |
| `CF_API_TOKEN` | Your API token from Task 8 |
| `GOOGLE_PLACES_API_KEY` | Your Google Places API key |

- [ ] **Step 4: Commit workflow changes**

```bash
git add .github/workflows/fetch-hours.yml .github/workflows/snapshot-tracking.yml
git commit -m "feat: enable GitHub Actions cron schedules for Coffee Week"
```

---

### Task 10: Generate place IDs and initial hours

**Files:**
- Creates: `place-ids.json`
- Creates: `hours.json`

- [ ] **Step 1: Generate place IDs**

```bash
GOOGLE_PLACES_API_KEY=your_key python3 fetch-place-ids.py
```

Expected: Creates `place-ids.json` mapping restaurant names to Google Place IDs. Spot-check a few entries.

- [ ] **Step 2: Generate initial hours**

```bash
GOOGLE_PLACES_API_KEY=your_key python3 fetch-hours.py
```

Expected: Creates `hours.json` with operating hours for each restaurant.

- [ ] **Step 3: Commit**

```bash
git add place-ids.json hours.json
git commit -m "feat: add place IDs and initial hours data"
```

---

### Task 11: Enable GitHub Pages and configure DNS

Manual steps — no code changes.

- [ ] **Step 1: Enable GitHub Pages**

1. Go to `github.com/samgutentag/sbcoffeeweek` → **Settings** → **Pages**
2. Source: **Deploy from a branch** → **main** → **/ (root)** → **Save**

- [ ] **Step 2: Purchase and configure domain**

1. Purchase `sbcoffeeweekmap.com`
2. Add DNS records:

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | samgutentag.github.io |

3. **If using Cloudflare DNS:** Set proxy status to **OFF** (grey cloud) for all records
4. In repo Settings → Pages → Custom domain → enter `sbcoffeeweekmap.com` → Save
5. Check **Enforce HTTPS** once DNS check passes

- [ ] **Step 3: Push and verify**

```bash
git push origin main
```

Wait 1–2 minutes, then verify:
- `https://sbcoffeeweekmap.com` loads the map
- `https://sbcoffeeweekmap.com/stats` loads the stats page
- `https://sbcoffeeweekmap.com/embed/map` loads the embed

---

### Task 12: Delete old burger week data and cleanup

**Files:**
- Delete: `snapshots/` directory (burger week tracking snapshots)
- Delete: `plans/` directory (burger week feature plans)

- [ ] **Step 1: Remove burger-week-specific files**

```bash
rm -rf snapshots/
rm -rf plans/
```

- [ ] **Step 2: Remove old Venmo QR code (replace with yours or delete)**

If the existing `venmo_qr.png` is the same Venmo account, keep it. If not, replace or delete.

- [ ] **Step 3: Commit cleanup**

```bash
git add -A
git commit -m "chore: remove burger week snapshots and plans"
```

---

## Final Verification Checklist

After all tasks are complete:

- [ ] Map loads at `sbcoffeeweekmap.com` with 26 pins
- [ ] Pins are color-coded by area (6 areas)
- [ ] Clicking a pin shows coffee week menu items with descriptions
- [ ] Category filter buttons work: "Just Coffee", "Coffee + Food", "Cocktail"
- [ ] Area filter buttons work for all 6 areas
- [ ] Search works (try "Dune", "Lighthouse", "Renaud's")
- [ ] Share button generates correct link with `sbcoffeeweekmap.com` domain
- [ ] `/stats` page loads and shows engagement data (after tracking is enabled)
- [ ] `/embed/map` loads the embeddable map
- [ ] Tip jar shows "Side of Biscotti" / "Coffee" / "Coffee and a Snack" tiers
- [ ] OG image shows "Santa Barbara Coffee Week 2026" with ☕
- [ ] Mobile layout works (sidebar as bottom drawer)
- [ ] No JavaScript errors in console
