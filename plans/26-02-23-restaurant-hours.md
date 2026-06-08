# Plan: Add Restaurant Hours, "Open Now" Filter, Lunch/Dinner Indicators

## Context

A user requested: "I would love to see hours and be able to filter by what's open now! Or a lunch vs. dinner filter." We'll use the Google Places API (free $200/mo credit, ~48 calls/day) to fetch operating hours daily via a GitHub Action. The app loads the resulting `hours.json` at runtime and enables time-aware filtering.

## Data Flow

```
ONE-TIME SETUP:
  fetch-place-ids.py reads data-2026.js mapUrl fields
  → resolves Google Maps short links to Place IDs
  → writes place-ids.json (committed)

DAILY (GitHub Action, 2 days before → 1 day after event):
  fetch-hours.py reads place-ids.json
  → Google Places API (48 calls)
  → writes hours.json with ALL restaurants (null for missing hours)
  → committed to repo

RUNTIME (client-side):
  app.js → fetch("hours.json") → hoursData
  → "Open Now" / Lunch / Dinner filters
  → hours in popups + sidebar
```

## Step 0: Google Cloud Setup (manual, one-time)

1. Go to console.cloud.google.com, create project "sbburgerweek"
2. Enable "Places API" (or "Places API (New)")
3. Create API key (APIs & Services → Credentials → Create Credentials → API Key)
4. Restrict key to "Places API" only
5. Add key as GitHub repo secret: `GOOGLE_PLACES_API_KEY`

## Step 1: One-Time Place ID Lookup

### Create `fetch-place-ids.py` (repo root)

Uses the `mapUrl` field from restaurant data — these are Google Maps short links (`maps.app.goo.gl/xxx`) that resolve to full Google Maps URLs containing Place IDs or enough info to extract them.

Strategy:
1. Parse `data-2026.js` to extract restaurant names and `mapUrl` values (regex for JS object fields)
2. For each `mapUrl`, follow the redirect (HTTP HEAD with `urllib`) to get the expanded URL
3. Extract the Place ID from the expanded URL (Google Maps URLs contain `/place/` paths or `ftid` params, or use the resolved coordinates with a Nearby Search as fallback)
4. If redirect approach fails for some entries, fall back to "Find Place From Text" API using name + lat/lng
5. Write `place-ids.json` keyed by restaurant name → Place ID
6. Print results: matched count, warnings for any failures

- Python stdlib only, uses `GOOGLE_PLACES_API_KEY` env var (only needed for fallback API calls)
- No separate `restaurants-lookup.json` needed — reads directly from `data-2026.js`

### Run locally
```bash
GOOGLE_PLACES_API_KEY=xxx python3 fetch-place-ids.py
```
- Verify `place-ids.json` — spot-check a few entries
- Commit `place-ids.json` to repo

## Step 2: Hours Fetch Script

### Create `fetch-hours.py` (repo root)
- Reads `place-ids.json`
- For each Place ID, calls Google Places Details API with `fields=opening_hours`
- Parses `opening_hours.periods` array (day 0=Sun..6=Sat, time "HHMM")
- Handles midnight-spanning hours (split into two day entries)
- Derives `lunch: true/false` (any period includes time before 15:00) and `dinner: true/false` (any period includes time after 17:00)
- **All restaurants from `place-ids.json` get an entry in `hours.json`** — if the API returns no hours for a restaurant, its value is `null` (not omitted). This way the client can distinguish "no hours data" from "missing entry" and render accordingly.
- Python stdlib only

Output `hours.json`:
```json
{
  "_updated": "2026-02-23T13:00:00Z",
  "Arnoldi's": {
    "periods": [
      {"day": 0, "open": "1100", "close": "2100"},
      {"day": 1, "open": "1100", "close": "2100"}
    ],
    "lunch": true,
    "dinner": true
  },
  "Some Food Truck": null
}
```

## Step 3: GitHub Action

### Create `.github/workflows/fetch-hours.yml`
- Schedule: `cron: "0 13 17-26 2 *"` (6am PT daily, **Feb 17–26** = 2 days before event start Feb 19 through 1 day after event end Feb 25)
- Also `workflow_dispatch` for manual runs
- Pattern matches `snapshot-tracking.yml`:
  - `permissions: contents: write`
  - `actions/checkout@v4`
  - Run `python3 fetch-hours.py` with `GOOGLE_PLACES_API_KEY` secret
  - Commit: git config bot → git add hours.json → skip if unchanged → commit with `[skip ci]` → pull --rebase → push

## Step 4: App Integration

### Modify `app.js`
4 changes:

**a) Load hours data** (near existing upvotes fetch):
- `fetch("hours.json")` → populate `hoursData` object
- On success: set `hoursLoaded = true`, unhide hours filter buttons, call `renderList()`
- On failure: silently ignore, filters stay hidden

**b) Add `isOpenNow(name)` helper:**
- Gets current day (`Date.getDay()`) and time ("HHMM")
- Checks against `hoursData[name].periods` for matching day + time range
- Returns `true`, `false`, or `null` (no data / entry is null)

**c) Add hours filter buttons** (after existing tag filter buttons):
- Three buttons: 🟢 Open Now, ☀️ Lunch, 🌙 Dinner
- Wrapped in a `<span id="hoursFilters">` hidden until hours load
- New state: `activeHoursFilter` (independent of `activeTag` — they combine with AND)
- Click handler: toggle filter, track event `filter-hours`, call `renderList()`
- In `renderList()` filter logic, add `matchesHours` check alongside existing `matchesTags`
- Restaurants with `null` hours are excluded from hours filters (conservative)

**d) Show hours in UI:**
- **Popup**: After address line, show "🟢 Today: 11am–9pm" (or 🔴 if closed). If hours are `null`, show "Hours not available"
- **Sidebar**: Small "Open" / "Closed" badge next to restaurant name (omitted if `null`)
- Add `formatTime(hhmm)` helper for "11am", "9pm", "11:30am" formatting

### Modify `style.css`
- `.popup-hours` — hours line in popup
- `.hours-dot.open` / `.hours-dot.closed` — green/red badge in sidebar
- Mobile-appropriate sizing

### No changes to:
- `embed/map/embed.js` — embed stays simple, no hours features
- `index.html` — hours loaded via fetch(), not script tag
- `data-2026.js` — restaurant data unchanged

## Step 5: Fork Workflow Integration

### Modify `config.js`
Add a new field for forks to optionally provide their own Google Places API key:
```js
// Google Places API key for hours fetching (null to disable hours feature)
// Only used by fetch-hours.py and fetch-place-ids.py, never exposed client-side
googlePlacesApiKey: null,
```

Note: This field is **NOT used at runtime** — it's documentation/config for the fork workflow. The actual API key lives in GitHub Secrets. But having it in config.js signals to forkers that this feature exists and what's needed.

### Modify `apply-theme.py`
- Parse new `googlePlacesApiKey` field (but don't write it anywhere — it's a secret)
- No HTML updates needed for hours (it's all runtime via fetch)
- The script doesn't need to do anything special — `hours.json` is generated by the Action, not by apply-theme.py

### Update `README.md` fork instructions
Add a section explaining the hours feature setup:
1. Get a Google Places API key
2. Add as `GOOGLE_PLACES_API_KEY` GitHub repo secret
3. Run `python3 fetch-place-ids.py` after setting up restaurant data
4. The GitHub Action handles the rest

## Step 6: Commit Initial hours.json

- Run `fetch-hours.py` locally to generate `hours.json` with real data
- Commit so the feature works immediately without waiting for the Action

## Graceful Degradation

- `hours.json` fails to load → filters stay hidden, no hours in UI, everything else works
- Restaurant has `null` hours → "Hours not available" in popup, no open/closed badge, excluded from hours filters
- Restaurant has valid hours → full functionality
- `isOpenNow` returns `null` → no open/closed badge shown

## Files Summary

| File | Action |
|------|--------|
| `fetch-place-ids.py` | Create — one-time Place ID lookup using mapUrl redirects |
| `place-ids.json` | Create — Place ID mapping (committed) |
| `fetch-hours.py` | Create — daily hours fetch script |
| `hours.json` | Create — hours data, all restaurants included, null for missing (committed, updated daily) |
| `.github/workflows/fetch-hours.yml` | Create — daily Action (Feb 17–26) |
| `app.js` | Modify — hours loading, filters, popup/sidebar display |
| `style.css` | Modify — hours UI styles |
| `config.js` | Modify — add googlePlacesApiKey field (documentation/fork config) |
| `README.md` | Modify — add hours setup instructions for forks |

## Verification

1. Run `fetch-place-ids.py` locally → check `place-ids.json` has ~48 entries
2. Run `fetch-hours.py` locally → check `hours.json` has entries for ALL restaurants (some may be null)
3. Serve locally (`python3 -m http.server`) → verify:
   - Hours filter buttons appear after page load
   - "Open Now" filters correctly based on current time
   - Lunch/Dinner filters show appropriate restaurants
   - Popups show today's hours with open/closed indicator
   - Null-hours restaurants show "Hours not available" in popup
   - Sidebar shows open/closed badge (omitted for null)
   - Removing `hours.json` → filters disappear, app works fine
4. Trigger GitHub Action manually → verify it commits updated `hours.json`
