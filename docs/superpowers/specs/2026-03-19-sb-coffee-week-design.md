# SB Coffee Week 2026 — Fork Setup Spec

## Overview

Fork `sbburgerweek` into a new repo `sbcoffeeweek`, re-themed for Santa Barbara Coffee Week 2026 (March 19–28). Same map architecture, same Santa Barbara geography, different food category.

**Source article:** https://www.independent.com/2026/03/18/here-comes-santa-barbara-coffee-week/

## Event Details

| Field | Value |
|-------|-------|
| Event name | SB Coffee Week 2026 |
| Dates | March 19–28, 2026 |
| Emoji | ☕ |
| Domain | sbcoffeeweekmap.com |
| Locations | 14 businesses, 26 map pins (multi-location spots get separate entries) |
| Data source | The Independent article |
| Culminates in | Coffee Culture Fest (March 28) |

## Config Values (`config.js`)

```js
const THEME = {
  eventName: "SB Coffee Week 2026",
  eventDates: "Mar 19–28",
  emoji: "☕",
  ogLine1: "Santa Barbara",
  ogLine2: "Coffee Week 2026",
  itemLabel: "coffee",
  itemLabelPlural: "coffees",
  siteUrl: "https://sbcoffeeweekmap.com",
  description: "Interactive map of all participating cafes and restaurants. Search, filter by area, and get directions.",
  sourceLabel: "Source: The Independent",
  sourceUrl: "https://www.independent.com/2026/03/18/here-comes-santa-barbara-coffee-week/",
  venmoUser: "samgutentag",
  venmoNote: "Buy me a coffee?",
  tipTiers: [
    { size: "s", label: "Side of Biscotti", emoji: "🍪", amount: 1 },
    { size: "m", label: "Coffee", amount: 5 },
    { size: "l", label: "Coffee and a Snack", amount: 10 },
  ],
  storageKey: "sbcoffeeweek-checklist",
  printTitle: "SB Coffee Week 2026 — My Picks",
  eventStartDate: "2026-03-19",
  eventEndDate: "2026-03-28",
  mapCenter: [34.42, -119.7],
  mapZoom: 13,
  githubRepoUrl: "https://github.com/samgutentag/sbcoffeeweek",
  dataLiveDate: "2026-03-18",
  trackUrl: null,       // set after Worker deployment
  cfAnalyticsToken: null, // set after Cloudflare setup
  contactDomain: "samgutentag.com",
  googlePlacesApiKey: null,
};

THEME.nextEvent = null;
```

**Note:** `itemLabel: "coffee"` produces `sbcoffeeweek2026@samgutentag.com` for the contact email, and UI text like "26 coffees found."

## Category Tags (replaces dietary tags)

The burger week tags (`vegetarian`, `glutenFree`, `hasFries`) are replaced with coffee-week-specific category tags that map to the article's three sections:

| Tag | Label | Icon (placeholder) | Description |
|-----|-------|---------------------|-------------|
| `justCoffee` | "Just Coffee" | `icon-vegetarian.svg` | $5–$10 coffee drinks only |
| `coffeeWithFood` | "Coffee + Food" | `icon-gf.svg` | $5–$10 coffee paired with food |
| `coffeeAsCocktail` | "Cocktail" | `icon-fries.svg` | $10 alcoholic coffee drinks/beer |

These are boolean fields on each restaurant entry, same pattern as the dietary tags. Filter buttons in sidebar replace the vegetarian/gluten-free/fries buttons.

**Multi-tagging:** Each location gets exactly one primary category tag set to `true`. Third Window Brewing (beer + food pairing) is categorized as `coffeeWithFood` since its offering is a drink-and-food combo.

### Icon placeholders

The existing burger week SVG icons (`icon-vegetarian.svg`, `icon-gf.svg`, `icon-fries.svg`) will be kept as placeholders. TODO comments will be added in the code pointing to https://www.svgrepo.com for finding replacement icons. The icons appear in three places:
- **Filter buttons** in the sidebar (app.js `tagDefs` array)
- **Popup badges** next to restaurant names (app.js `getDietaryIconsHtml()`)
- **Sidebar list badges** next to restaurant names (app.js `createDietaryIconEls()`)
- **Print view** tag rendering

### Code changes required for tags

- **`app.js`**: Replace `tagDefs` array entries with new tag keys/labels/icons. Update `getDietaryIconsHtml()`, `createDietaryIconEls()`, and print view rendering. Add TODO comments for icon replacement.
- **`embed/map/embed.js`**: No changes needed — the embed does not have tag filter buttons or tag display logic.
- **`style.css` / `embed/map/embed.css`**: No changes needed — filter buttons are generated dynamically and styled generically.
- **`data.js` / `data-2026.js`**: Replace `vegetarian`/`glutenFree`/`hasFries` fields with `justCoffee`/`coffeeWithFood`/`coffeeAsCocktail`.

## Area Definitions

Based on the 14 participating locations:

| Area | Color | Locations |
|------|-------|-----------|
| Downtown | #e63946 | Dune (Anacapa, State St), Lighthouse (Chapala, Haley), Paloma, Sama Sama, Goodland Waffles, Third Window (Haley), SB Roasting Company |
| Upper State | #e9c46a | Renaud's (3315 State, 1324 State, 3305 State/Gelson's) |
| Westside | #457b9d | Lighthouse (Cliff Dr) |
| Goleta | #2a9d8f | Dune (Calle Real, Storke), Lighthouse (Turnpike, Calle Real), CAYA/Leta Hotel, Marisella/Bacara, Del Pueblo Café, Crushcakes (5392 Hollister) |
| Carpinteria | #8338ec | Lucky Llama, Carp Moon, Third Window (Linden) |
| Montecito | #f4a261 | Renaud's (Coast Village Rd) |

## Participating Locations (14 businesses, 26 pins)

### Just Coffee ($5–$10) — `justCoffee: true`

1. **Del Pueblo Café** — 5134 Hollister Ave, Goleta (1 pin)
   - La Lucha Latte ($5), Mi Plátano Canelo Latte ($5), Arcoíris Cold Brew ($5)
   - Hours: 9:45am–2pm, closed March 28

2. **Dune Coffee** — 4 locations (4 pins)
   - 528 Anacapa St (Downtown); 5915 Calle Real, Goleta; 1101 State St (Downtown); 250 Storke Rd, Goleta
   - Espresso Tonic ($5), Zip Zinger Three Ways ($10, dine-in only)

3. **Lighthouse Coffee** — 5 locations (5 pins)
   - 1819 Cliff Dr Ste C (Westside); 711 Chapala St (Downtown); 401 E Haley St (Downtown); 199 S Turnpike Rd, Goleta; 5696 Calle Real, Goleta
   - Orange Honey Vanilla Latte ($5)

4. **Lucky Llama Coffee House** — 5100 Carpinteria Ave, Carpinteria (1 pin)
   - Mayan Mocha ($5)

5. **Santa Barbara Roasting Company** — 321 Motor Way, Downtown (1 pin)
   - RoCo Flat White ($5)

### Coffee with Cuisine ($5–$10) — `coffeeWithFood: true`

6. **Carp Moon Café** — 4991 Carpinteria Ave, Carpinteria (1 pin)
   - Café de Olla ($5, with banana bread), Shaken Moon Espresso ($10, with waffles)

7. **Crushcakes & Café** — 2 locations (2 pins)
   - 1315 Anacapa St (Downtown); 5392 Hollister Ave (Goleta)
   - Brown Bear Cold Foam ($5), with muffin/scone ($10)

8. **Goodland Waffles & Melts** — 1131 State St, Downtown (1 pin)
   - Salted Maple Latte ($5), with waffle ($10)

9. **Renaud's Patisserie** — 4 locations (4 pins)
   - 3315 State St (Upper State); 1324 State St (Upper State); 1187 Coast Village Rd, Montecito; 3305 State St/Gelson's (Upper State)
   - Drip Coffee & Croissant ($5), Coffee & Croissant BLT ($10)

### Coffee as Cocktail/Beer ($10) — `coffeeAsCocktail: true`

10. **CAYA Restaurant (The Leta Hotel)** — 5650 Calle Real, Goleta (1 pin)
    - Espresso Martini ($10), 11am–11pm

11. **Marisella (Ritz-Carlton Bacara)** — 8301 Hollister Ave, Goleta (1 pin)
    - Italian Carajillo ($10), happy hour only Mon–Fri 4–5pm

12. **Paloma** — 702 Anacapa St, Downtown (1 pin)
    - Frozen Espresso Martini ($10), dine-in only

13. **Sama Sama Kitchen** — 1208 State St, Downtown (1 pin)
    - Kopi Gila ($10), evenings only

14. **Third Window Brewing Co.** — 2 locations (2 pins) — `coffeeWithFood: true`
    - 406 E Haley St Ste 3 (Downtown); 720 Linden Ave, Carpinteria
    - Oatey McOatface ($5), with Espresso Cheesecake ($10, dine-in, kitchen hours)
    - Note: categorized as coffeeWithFood (beer + food pairing), not coffeeAsCocktail

**Total: 26 map pins**

## What Changes vs. What Stays

### Changes required
- `config.js` — all new values (listed above)
- `data.js` — skeleton with new restaurants, empty menuItems, new area colors, new tag fields
- `data-2026.js` — full data with all menu items from the article
- `app.js` — replace `tagDefs` array, update dietary icon functions, add TODO comments for icon replacement from svgrepo.com
- `workers/track/wrangler.toml` — worker name: `sbcoffeeweek-track`, dataset: `sbcoffeeweek`
- Run `apply-theme.py` to propagate config changes

### No changes needed
- `apply-theme.py` — works as-is
- `track.js` — works as-is (reads from THEME)
- `stats/stats.js` — works as-is
- `embed/map/embed.js` — no tag filters exist in the embed
- `style.css` / `embed/map/embed.css` — filter buttons styled generically
- `fetch-hours.py` / `fetch-place-ids.py` — work as-is
- GitHub Actions workflows — just uncomment crons and update date ranges

## Deployment Steps

1. Fork repo on GitHub as `samgutentag/sbcoffeeweek`
2. Clone locally
3. Update `config.js` with values above
4. Replace tag definitions and icon functions in `app.js` (add TODO comments for svgrepo.com icons)
5. Create `data.js` (skeleton) and `data-2026.js` (full data) with all 26 pins
6. Run `python3 apply-theme.py`
7. Test locally with `python3 -m http.server 8000`
8. Enable GitHub Pages
9. Purchase and configure DNS for `sbcoffeeweekmap.com`
10. (Optional) Set up Cloudflare Worker for tracking (`sbcoffeeweek-track` / `sbcoffeeweek` dataset)
11. (Optional) Set up hours workflow
