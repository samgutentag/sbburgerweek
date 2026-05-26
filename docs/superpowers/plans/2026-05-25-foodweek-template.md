# Food Week Template Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn sbburgerweek into a clean, generic template that can spawn independent repos for burger, coffee, sandwich, and burrito week events.

**Architecture:** Generic rename of ~50 burger-specific identifiers across 4 files (app.js, style.css, embed.js, embed.css), then creation of a new `sbfoodweek-template` GitHub repo from the cleaned state with placeholder config and example data. Finally, scaffold `sbsandwichweek` from the template with June 25–July 1 config.

**Tech Stack:** Vanilla JS/CSS, Python 3 (apply-theme.py), GitHub CLI (gh), Git

---

## File Map

### Files to modify (Phase 1 — generic renames in sbburgerweek)

| File | What changes |
|------|-------------|
| `app.js` | Rename burger→emoji variables/classes (~10 refs), remove hardcoded tag fallback, update header comment |
| `style.css` | Rename .burger-icon→.emoji-icon, .popup-burger→.popup-item (~6 refs), update header comment |
| `embed/map/embed.js` | Same renames as app.js (~19 refs), fix Venmo fallback string, update header comment |
| `embed/map/embed.css` | Same renames as style.css (~5 refs), update header comment |

### Files to create (Phase 2 — template repo)

| File | Purpose |
|------|---------|
| `sbfoodweek-template/config.js` | Placeholder config with generic values |
| `sbfoodweek-template/data.js` | Skeleton with 3 example restaurants |
| `sbfoodweek-template/data-template.js` | Full example data with populated menuItems |
| `sbfoodweek-template/.github/TEMPLATE_SETUP.md` | GitHub template quickstart |

### Files to create (Phase 4 — sandwich week)

| File | Purpose |
|------|---------|
| `sbsandwichweek/config.js` | Sandwich week config values |
| `sbsandwichweek/data.js` | Skeleton with SB area colors, no restaurants yet |

---

## Task 1: Create branch for generic renames

**Files:** None (git operation)

- [ ] **Step 1: Create and switch to feature branch**

```bash
cd /Users/samgutentag/Developer/sbburgerweek
git checkout -b template-cleanup
```

- [ ] **Step 2: Verify branch**

```bash
git branch --show-current
```

Expected: `template-cleanup`

---

## Task 2: Generic renames in app.js

**Files:**
- Modify: `app.js:1,392-396,466,566,616-650`

All renames use exact string replacement. The word "burger" appears in variable names, CSS class strings, Leaflet pane names, and comments — not in user-visible text.

- [ ] **Step 1: Update file header comment**

Replace line 1:
```js
// SB Burger Week 2026 — Map Application
```
With:
```js
// Food Week Map — Main Application
```

- [ ] **Step 2: Remove hardcoded tag filter fallback**

Replace lines 392-396:
```js
  var tagDefs = THEME.tagFilters || [
    { key: "vegetarian", icon: "icon-vegetarian.svg", label: "Vegetarian" },
    { key: "glutenFree", icon: "icon-gf.svg", label: "Gluten Free" },
    { key: "hasFries", icon: "icon-fries.svg", label: "Fries" },
  ];
```
With:
```js
  var tagDefs = THEME.tagFilters || [];
```

- [ ] **Step 3: Rename popup-burger class**

Replace all occurrences in app.js:
```
popup-burger
```
With:
```
popup-item
```
(Line 466: `'<p class="popup-burger">'` → `'<p class="popup-item">'`)

- [ ] **Step 4: Rename burger overlay section comment**

Replace:
```js
    // Show popup and burger overlay on hover
```
With:
```js
    // Show popup and emoji overlay on hover
```

- [ ] **Step 5: Rename burgerIcon variable and class references**

Replace all occurrences of `burgerIcon` with `emojiIcon` (lines 618, 635).

Replace all occurrences of `burger-icon-wrapper` with `emoji-icon-wrapper` (line 620).

Replace all occurrences of `burger-icon` with `emoji-icon` (line 619). Note: do this AFTER the wrapper rename to avoid partial matches.

- [ ] **Step 6: Rename burgerOverlay pane**

Replace all occurrences of `burgerOverlay` with `emojiOverlay` (lines 625-627, 637).

Replace the comment:
```js
  // Custom pane so the burger emoji renders above popups
```
With:
```js
  // Custom pane so the emoji overlay renders above popups
```

- [ ] **Step 7: Rename overlay functions**

Replace all occurrences of `showBurgerOverlay` with `showEmojiOverlay` (lines 632, 650).

Replace all occurrences of `removeBurgerOverlay` with `removeEmojiOverlay` (lines 633, 642).

- [ ] **Step 8: Verify no burger references remain**

```bash
grep -n "burger\|Burger" app.js
```

Expected: no output

---

## Task 3: Generic renames in style.css

**Files:**
- Modify: `style.css:1,1019-1025,1066,1518`

- [ ] **Step 1: Update file header comment**

Replace line 1:
```css
/* SB Burger Week 2026 — Styles */
```
With:
```css
/* Food Week Map — Styles */
```

- [ ] **Step 2: Rename all burger CSS classes**

Replace all occurrences of `.burger-icon-wrapper` with `.emoji-icon-wrapper`.

Replace all occurrences of `.burger-icon` with `.emoji-icon`. (Do AFTER wrapper rename.)

Replace all occurrences of `.popup-burger` with `.popup-item`.

Replace the comment:
```css
/* Burger icon overlay on selected marker */
```
With:
```css
/* Emoji icon overlay on selected marker */
```

- [ ] **Step 3: Verify no burger references remain**

```bash
grep -n "burger\|Burger" style.css
```

Expected: no output

---

## Task 4: Generic renames in embed/map/embed.js

**Files:**
- Modify: `embed/map/embed.js:1,425,524,571-595,603,637,1042,1047,1502`

Same rename pattern as app.js, plus one additional Venmo fallback string.

- [ ] **Step 1: Update file header comment**

Replace line 1:
```js
// SB Burger Week 2026 — Embed Map
```
With:
```js
// Food Week Map — Embed
```

- [ ] **Step 2: Rename popup-burger class**

Replace all occurrences of `popup-burger` with `popup-item` (line 425).

- [ ] **Step 3: Rename burger overlay section comment**

Replace:
```js
  // ── Burger emoji overlay ─────────────────────
```
With:
```js
  // ── Emoji overlay ────────────────────────────
```

- [ ] **Step 4: Rename burgerIcon variable and class references**

Replace all `burgerIcon` with `emojiIcon` (lines 573, 588).

Replace all `burger-icon-wrapper` with `emoji-icon-wrapper` (line 575).

Replace all `burger-icon` with `emoji-icon` (line 574). (AFTER wrapper rename.)

- [ ] **Step 5: Rename burgerOverlay pane**

Replace all `burgerOverlay` with `emojiOverlay` (lines 580, 581, 590).

- [ ] **Step 6: Rename overlay functions**

Replace all `showBurgerOverlay` with `showEmojiOverlay` (lines 524, 585, 603, 1042).

Replace all `removeBurgerOverlay` with `removeEmojiOverlay` (lines 586, 595, 637, 1047).

- [ ] **Step 7: Fix Venmo fallback string**

Replace line 1502:
```js
        " " + (THEME.venmoNote || "Buy me a burger?") + "</div>" +
```
With:
```js
        " " + (THEME.venmoNote || "Enjoyed the map?") + "</div>" +
```

- [ ] **Step 8: Verify no burger references remain**

```bash
grep -n "burger\|Burger" embed/map/embed.js
```

Expected: no output

---

## Task 5: Generic renames in embed/map/embed.css

**Files:**
- Modify: `embed/map/embed.css:1,824,1132-1139`

- [ ] **Step 1: Update file header comment**

Replace line 1:
```css
/* SB Burger Week 2026 — Embed Styles */
```
With:
```css
/* Food Week Map — Embed Styles */
```

- [ ] **Step 2: Rename all burger CSS classes**

Replace all `.burger-icon-wrapper` with `.emoji-icon-wrapper`.

Replace all `.burger-icon` with `.emoji-icon`. (AFTER wrapper rename.)

Replace all `.popup-burger` with `.popup-item`.

Replace the comment:
```css
/* ── Burger overlay ────────────────────────── */
```
With:
```css
/* ── Emoji overlay ──────────────────────────── */
```

- [ ] **Step 3: Verify no burger references remain**

```bash
grep -n "burger\|Burger" embed/map/embed.css
```

Expected: no output

---

## Task 6: Test renames locally

**Files:** None (verification)

- [ ] **Step 1: Start local server**

```bash
cd /Users/samgutentag/Developer/sbburgerweek
python3 -m http.server 8000 --bind 127.0.0.1
```

- [ ] **Step 2: Verify main site loads**

Open http://localhost:8000 — map should render, markers should appear, clicking a marker should show the emoji overlay and popup.

- [ ] **Step 3: Verify embed loads**

Open http://localhost:8000/embed/map — embed map should render with compact header bar, markers, popups.

- [ ] **Step 4: Verify stats page loads**

Open http://localhost:8000/stats — stats dashboard should render (may show "no data" which is expected with trackUrl: null).

- [ ] **Step 5: Stop the server and commit**

```bash
git add app.js style.css embed/map/embed.js embed/map/embed.css
git commit -m "refactor: rename burger-specific identifiers to generic names

Renames internal variable names, CSS classes, and Leaflet pane names
from burger-specific (burgerIcon, .burger-icon, burgerOverlay) to
generic (emojiIcon, .emoji-icon, emojiOverlay). No user-visible
changes — all display text already comes from THEME config.

Also removes hardcoded tag filter fallback in app.js (veggie/gf/fries)
in favor of THEME.tagFilters || [].

Prep work for making this repo a reusable template for multiple
food week events."
```

---

## Task 7: Prepare template repo content

**Files:**
- Create: `/Users/samgutentag/Developer/sbfoodweek-template/` (new directory)
- Create: config.js, data.js, data-template.js, .github/TEMPLATE_SETUP.md

This task copies the genericized sbburgerweek files into a new directory, strips event-specific content, and sets placeholder config.

- [ ] **Step 1: Create template directory and copy files**

```bash
mkdir -p /Users/samgutentag/Developer/sbfoodweek-template
cd /Users/samgutentag/Developer/sbburgerweek

# Copy all source files (excluding event-specific data)
cp app.js style.css track.js config.js apply-theme.py og-image.svg snapshot-hourly.sh \
   fetch-hours.py fetch-place-ids.py /Users/samgutentag/Developer/sbfoodweek-template/

# Copy directories
cp -r embed stats workers .github admin \
   /Users/samgutentag/Developer/sbfoodweek-template/

# Copy README (will be updated)
cp README.md /Users/samgutentag/Developer/sbfoodweek-template/
```

- [ ] **Step 2: Remove event-specific files from template**

```bash
cd /Users/samgutentag/Developer/sbfoodweek-template

# Remove burger-specific files
rm -f data-2026.js tracking-snapshot.js hours.json place-ids.json venmo_qr.png

# Remove snapshot data
rm -rf snapshots

# Remove .claude directory
rm -rf .claude

# Remove plans and specs (template shouldn't have these)
rm -rf plans docs
```

- [ ] **Step 3: Write placeholder config.js**

Write `/Users/samgutentag/Developer/sbfoodweek-template/config.js` with these placeholder values:

```js
// Theme configuration — edit this file to rebrand for your food event.
// After editing, run: python3 apply-theme.py
// This updates og-image, CNAME, HTML fallbacks, and README to match.

const THEME = {
  // Event identity
  eventName: "SB Food Week 2026",
  eventDates: "TBD",
  emoji: "🍽️",

  // OG image text (two lines for the social preview image)
  ogLine1: "Santa Barbara",
  ogLine2: "Food Week 2026",

  // Labels (what to call the featured item)
  itemLabel: "item",
  itemLabelPlural: "items",

  // Site URL (used for OG meta tags, embed snippets, print page)
  siteUrl: "https://YOUR-DOMAIN.com",

  // Description (used for meta tags)
  description:
    "Interactive map of all participating restaurants. Search, filter by area, and get directions.",

  // Header — link to the source article announcing your event
  sourceLabel: "Source: Your Source",
  sourceUrl: "https://example.com/your-event-article",

  // Venmo tip jar (set venmoUser to null to hide the tip jar entirely)
  venmoUser: null,
  venmoNote: "Enjoyed the map?",

  // Tip jar tiers — size: "s" (custom emoji), "m" (half theme emoji), "l" (full theme emoji)
  // The "m" tier gets an orange featured border. Tracking events: tip-s, tip-m, tip-l
  tipTiers: [
    { size: "s", label: "Small Tip", emoji: "🪙", amount: 1 },
    { size: "m", label: "Medium Tip", amount: 5 },
    { size: "l", label: "Big Tip", amount: 10 },
  ],

  // LocalStorage namespace (unique per event to avoid collisions)
  storageKey: "sbfoodweek-checklist",

  // Print page
  printTitle: "SB Food Week 2026 — My Picks",

  // Event start date — used for analytics/stats time filters (ISO date)
  eventStartDate: "2026-01-01",

  // Event end date — concluded banner/modal auto-shows after this date (ISO date, null to never show)
  eventEndDate: "2026-01-07",

  // Map center and zoom level — [latitude, longitude]
  mapCenter: [34.42, -119.7],
  mapZoom: 13,

  // GitHub repo URL (used in About modal and footer)
  githubRepoUrl: "https://github.com/YOUR_USERNAME/YOUR_REPO",

  // Data launch date — before this date, data.js (skeleton) loads.
  // On or after this date, data-<year>.js (full menu details) loads.
  // Format: "YYYY-MM-DD" in local time, activates at 12:01 AM. Set null to always load full data.
  dataLiveDate: null,

  // Event tracking — Cloudflare Worker URL (null to disable, see README Step 9)
  trackUrl: null,

  // Cloudflare Web Analytics (null to disable, see README Step 8)
  cfAnalyticsToken: null,

  // Contact email domain — auto-generates sb{itemLabel}week{year}@{domain}
  // Set null to hide the contact link in the About modal
  contactDomain: null,

  // Tag filters — category filters shown in the search/filter menu.
  // Each key must match a boolean property on restaurant objects in your data file.
  // Example: if you define { key: "vegetarian", ... }, each restaurant needs vegetarian: true/false.
  // Icons can be emoji strings ("🌱") or SVG filenames ("icon-vegetarian.svg") in the repo root.
  tagFilters: [
    // { key: "vegetarian", icon: "🌱", label: "Vegetarian" },
    // { key: "glutenFree", icon: "🚫", label: "Gluten Free" },
  ],

  // Hours filters — time-of-day filters (hidden until hours.json loads, see README Step 11)
  hoursFilters: [
    { key: "open", icon: "🟢", label: "Open Now" },
    { key: "lunch", icon: "☀️", label: "Lunch" },
    { key: "dinner", icon: "🌙", label: "Dinner" },
  ],

  // Google Places API key — documentation only, actual key goes in GitHub Secrets
  googlePlacesApiKey: null,
};

// Next event promo (shown in off-season banner). null for generic "check back" message.
THEME.nextEvent = null;

function getEventState() {
  var now = new Date();
  var liveDate = THEME.dataLiveDate ? new Date(THEME.dataLiveDate + "T00:01:00") : null;
  var startDate = THEME.eventStartDate ? new Date(THEME.eventStartDate + "T00:00:00") : null;
  var endDate = THEME.eventEndDate ? new Date(THEME.eventEndDate + "T23:59:59") : null;
  if (!THEME.trackUrl) return "off-season";
  if (endDate && now > endDate) return "post-event";
  if (startDate && now >= startDate) return "during";
  if (liveDate && now >= liveDate) return "pre-event";
  return "off-season";
}

function canCastVotes() {
  var state = getEventState();
  if (state === "pre-event" || state === "during") return true;
  if (state === "post-event" && THEME.eventEndDate) {
    var grace = new Date(THEME.eventEndDate + "T23:59:59");
    grace.setDate(grace.getDate() + 5);
    return new Date() <= grace;
  }
  return false;
}
```

- [ ] **Step 4: Write example data.js (skeleton)**

Write `/Users/samgutentag/Developer/sbfoodweek-template/data.js`:

```js
// Food Week — Restaurant Data (Skeleton)
// This file loads before the event data launch date (config.js → dataLiveDate).
// Restaurants appear on the map but menuItems are empty ("Details coming soon!").
// Copy this file to data-YYYY.js and populate menuItems for the live event.

const SOURCE_URL = "https://example.com/your-event-article";

// Area colors — define geographic zones and their marker colors.
// Each restaurant's `area` field must match a key here.
const AREA_COLORS = {
  Downtown: "#e63946",
  Westside: "#457b9d",
  Eastside: "#2a9d8f",
  Midtown: "#e9c46a",
};

const restaurants = [
  {
    name: "Example Restaurant",
    address: "123 State St, Santa Barbara, CA 93101",
    area: "Downtown",                               // Must match an AREA_COLORS key
    lat: 34.4208,                                    // Right-click pin in Google Maps → copy coordinates
    lng: -119.6982,
    mapUrl: "https://maps.app.goo.gl/example",       // Google Maps share link
    appleMapsUrl: null,                               // Apple Maps share link, or null
    website: "https://example.com",                   // or null
    phone: "805-555-1234",                            // or null
    instagram: "example_restaurant",                  // Handle only, no @. Or null
    // Tag booleans — must match keys in config.js → tagFilters
    // Example: if tagFilters has { key: "vegetarian", ... }, add vegetarian: true/false here
    menuItems: [],                                    // Empty = "Details coming soon!"
  },
  {
    name: "Another Restaurant",
    address: "456 De La Vina St, Santa Barbara, CA 93101",
    area: "Westside",
    lat: 34.4268,
    lng: -119.7110,
    mapUrl: "https://maps.app.goo.gl/example2",
    appleMapsUrl: null,
    website: null,
    phone: null,
    instagram: null,
    menuItems: [],
  },
  {
    name: "Third Place (Downtown)",
    address: "789 Cabrillo Blvd, Santa Barbara, CA 93103",
    area: "Downtown",
    lat: 34.4145,
    lng: -119.6868,
    mapUrl: "https://maps.app.goo.gl/example3",
    appleMapsUrl: null,
    website: "https://thirdplace.example.com",
    phone: "805-555-9876",
    instagram: "thirdplace",
    menuItems: [],
  },
];
```

- [ ] **Step 5: Write example data-template.js (full data)**

Write `/Users/samgutentag/Developer/sbfoodweek-template/data-template.js`:

```js
// Food Week — Restaurant Data (Full)
// Copy this file to data-YYYY.js (e.g. data-2026.js) for your event.
// This is the version with populated menuItems that loads on/after dataLiveDate.

const SOURCE_URL = "https://example.com/your-event-article";

const AREA_COLORS = {
  Downtown: "#e63946",
  Westside: "#457b9d",
  Eastside: "#2a9d8f",
  Midtown: "#e9c46a",
};

const restaurants = [
  {
    name: "Example Restaurant",
    address: "123 State St, Santa Barbara, CA 93101",
    area: "Downtown",
    lat: 34.4208,
    lng: -119.6982,
    mapUrl: "https://maps.app.goo.gl/example",
    appleMapsUrl: null,
    website: "https://example.com",
    phone: "805-555-1234",
    instagram: "example_restaurant",
    menuItems: [
      { name: "The Signature", description: "House specialty with all the fixings." },
      { name: "The Veggie", description: null },  // null = "More details coming soon!"
    ],
  },
  {
    name: "Another Restaurant",
    address: "456 De La Vina St, Santa Barbara, CA 93101",
    area: "Westside",
    lat: 34.4268,
    lng: -119.7110,
    mapUrl: "https://maps.app.goo.gl/example2",
    appleMapsUrl: null,
    website: null,
    phone: null,
    instagram: null,
    menuItems: [
      { name: "Classic Style", description: "Traditional preparation done right." },
    ],
  },
  {
    name: "Third Place (Downtown)",
    address: "789 Cabrillo Blvd, Santa Barbara, CA 93103",
    area: "Downtown",
    lat: 34.4145,
    lng: -119.6868,
    mapUrl: "https://maps.app.goo.gl/example3",
    appleMapsUrl: null,
    website: "https://thirdplace.example.com",
    phone: "805-555-9876",
    instagram: "thirdplace",
    menuItems: [
      { name: "The Monster", description: "Double portion with house sauce." },
      { name: "The Light One", description: "Smaller portion, big on flavor." },
    ],
  },
];
```

- [ ] **Step 6: Write .github/TEMPLATE_SETUP.md**

Write `/Users/samgutentag/Developer/sbfoodweek-template/.github/TEMPLATE_SETUP.md`:

```markdown
# Getting Started

You just created a food week map from the template. Here's what to do next:

1. **Edit `config.js`** — Set your event name, dates, emoji, domain, and tag filters
2. **Create `data-YYYY.js`** — Copy `data-template.js` to `data-2026.js` (or your year) and add your restaurants
3. **Run `python3 apply-theme.py`** — Generates OG image, updates HTML, CNAME, README
4. **Deploy** — Enable GitHub Pages (Settings → Pages → Deploy from main branch)
5. **Optional** — Set up a custom domain, Cloudflare analytics, click tracking, restaurant hours

See the [README](../README.md#fork-it--complete-setup-guide) for the full step-by-step guide.

## Staying in Sync with the Template

To pull future improvements from the template into your event repo:

```bash
git remote add template https://github.com/samgutentag/sbfoodweek-template.git
git fetch template
git merge template/main
# Resolve config.js conflict (keep your values), done
```
```

- [ ] **Step 7: Update wrangler.toml to placeholder values**

Edit `/Users/samgutentag/Developer/sbfoodweek-template/workers/track/wrangler.toml`:

```toml
name = "sbfoodweek-track"
main = "index.js"
compatibility_date = "2024-01-01"

[vars]
ACCOUNT_ID = "YOUR_CLOUDFLARE_ACCOUNT_ID"

[[analytics_engine_datasets]]
binding = "TRACKER"
dataset = "sbfoodweek"
```

- [ ] **Step 8: Comment out crons in workflow files**

Verify both `.github/workflows/fetch-hours.yml` and `.github/workflows/snapshot-tracking.yml` have their `schedule:` blocks commented out. They should already be commented from the burger week wind-down, but double-check.

- [ ] **Step 9: Initialize git and commit**

```bash
cd /Users/samgutentag/Developer/sbfoodweek-template
git init
git add -A
git commit -m "Initial template: generic food week map

Config-driven theming for any food event. Edit config.js,
add restaurant data, run apply-theme.py, deploy.

Based on SB Burger Week with all event-specific content removed."
```

- [ ] **Step 10: Create GitHub repo and push**

```bash
cd /Users/samgutentag/Developer/sbfoodweek-template
gh repo create samgutentag/sbfoodweek-template --public --source=. --push
```

Then in GitHub Settings for the repo, check "Template repository". (Manual step — note for Sam.)

---

## Task 8: Connect sbburgerweek to template

**Files:** None (git operation)

- [ ] **Step 1: Add template remote to burger week**

```bash
cd /Users/samgutentag/Developer/sbburgerweek
git remote add template https://github.com/samgutentag/sbfoodweek-template.git
git fetch template
```

- [ ] **Step 2: Verify remote**

```bash
git remote -v
```

Expected: should show `template` pointing to the foodweek-template repo.

---

## Task 9: Create sandwich week repo

**Files:**
- Create: `/Users/samgutentag/Developer/sbsandwichweek/config.js`
- Create: `/Users/samgutentag/Developer/sbsandwichweek/data.js`

- [ ] **Step 1: Create repo from template**

```bash
gh repo create samgutentag/sbsandwichweek --public --template samgutentag/sbfoodweek-template
git clone https://github.com/samgutentag/sbsandwichweek.git /Users/samgutentag/Developer/sbsandwichweek
```

- [ ] **Step 2: Update config.js for sandwich week**

Edit `/Users/samgutentag/Developer/sbsandwichweek/config.js` with these values:

```js
  eventName: "SB Sandwich Week 2026",
  eventDates: "Jun 25–Jul 1",
  emoji: "🥪",
  ogLine1: "Santa Barbara",
  ogLine2: "Sandwich Week 2026",
  itemLabel: "sandwich",
  itemLabelPlural: "sandwiches",
  siteUrl: "https://sbsandwichweekmap.com",
  description: "Interactive map of all participating restaurants. Search, filter by area, and get directions.",
  sourceLabel: "Source: TBD",
  sourceUrl: "https://example.com/sandwich-week-article",
  venmoUser: "samgutentag",
  venmoNote: "Buy me a sandwich?",
  tipTiers: [
    { size: "s", label: "Bag of Chips", emoji: "🫓", amount: 1 },
    { size: "m", label: "Half a Sandwich", amount: 5 },
    { size: "l", label: "Full Sandwich", amount: 10 },
  ],
  storageKey: "sbsandwichweek-checklist",
  printTitle: "SB Sandwich Week 2026 — My Picks",
  eventStartDate: "2026-06-25",
  eventEndDate: "2026-07-01",
  dataLiveDate: "2026-06-24",
  githubRepoUrl: "https://github.com/samgutentag/sbsandwichweek",
  contactDomain: "samgutentag.com",
```

Leave tagFilters as empty array with commented examples — Sam will define these once the event details are known.

- [ ] **Step 3: Create skeleton data.js with SB areas**

Write `/Users/samgutentag/Developer/sbsandwichweek/data.js`:

```js
// SB Sandwich Week 2026 — Restaurant Data
// Event: June 25–July 1, 2026
const SOURCE_URL = "https://example.com/sandwich-week-article";

const AREA_COLORS = {
  "Downtown SB": "#e63946",
  Goleta: "#2d6a4f",
  Carpinteria: "#1d3557",
  "Isla Vista": "#7b2cbf",
  "Other SB": "#e07a5f",
};

const restaurants = [
  // Add restaurants here — see data-template.js for the full field reference
];
```

- [ ] **Step 4: Run apply-theme.py**

```bash
cd /Users/samgutentag/Developer/sbsandwichweek
python3 apply-theme.py
```

Expected: updates og-image.svg/png, CNAME, HTML files, README with sandwich week branding.

- [ ] **Step 5: Add template remote**

```bash
cd /Users/samgutentag/Developer/sbsandwichweek
git remote add template https://github.com/samgutentag/sbfoodweek-template.git
```

- [ ] **Step 6: Commit and push**

```bash
cd /Users/samgutentag/Developer/sbsandwichweek
git add -A
git commit -m "feat: configure SB Sandwich Week 2026

Set up config for June 25–July 1 event. Skeleton data file
with SB area colors ready for restaurant data entry.
Domain: sbsandwichweekmap.com"
git push
```

---

## Task 10: Update sbburgerweek README with template sync instructions

**Files:**
- Modify: `/Users/samgutentag/Developer/sbburgerweek/README.md`

- [ ] **Step 1: Add template sync section to README**

After the "Fork It — Complete Setup Guide" heading area, add a section:

```markdown
## Syncing from Template

This repo is connected to [sbfoodweek-template](https://github.com/samgutentag/sbfoodweek-template) for shared code updates. To pull improvements:

\```bash
git fetch template
git merge template/main
# Resolve config.js conflict (keep your burger week values), done
\```
```

- [ ] **Step 2: Commit**

```bash
cd /Users/samgutentag/Developer/sbburgerweek
git add README.md
git commit -m "docs: add template sync instructions to README"
```
