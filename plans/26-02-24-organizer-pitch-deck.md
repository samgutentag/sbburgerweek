# Organizer Pitch Deck Outline

## Slide 1: The Problem

- Event has 41+ restaurants, no central discovery tool
- Participants rely on a static article list — no directions, no hours, no filtering
- Organizers have zero visibility into which restaurants get traffic

## Slide 2: What We Built (for free, as a fan)

- Interactive map with real-time hours, directions, dietary filters
- Embeddable widget any partner site can drop in
- Custom domain: sbburgerweekmap.com

## Slide 3: The Numbers

Pull real data from the stats dashboard:

- X total map views during Burger Week 2026
- X direction clicks = X people who navigated to a restaurant
- X% conversion rate (views → navigation intent)
- Top 5 most-clicked restaurants
- Peak usage hour: [time] (when people are deciding where to eat)

## Slide 4: What Organizers Get with Deeper Integration

- **Real-time dashboard**: see which restaurants are trending *right now*
- **Featured placements**: spotlight sponsor restaurants with badges
- **Announcement banner**: push event updates (sold out, extended hours, rain plan)
- **Leaderboard for prizes**: data-driven "Most Popular" awards
- **Conversion tracking**: prove ROI to participating restaurants
- **Voting/awards integration**: "People's Choice" powered by upvote data
- **Email capture**: build a mailing list for next year

## Slide 5: What Restaurants Get

- Their own analytics card (views, directions, calls, website clicks)
- "Trending Now" / "Popular This Hour" badges driving more traffic
- Deep links they can share on their own social media
- Embeddable widget for their own website
- Post-event report: "Your restaurant was #X most popular"

## Slide 6: What It Costs

- Infrastructure: ~$0 (Cloudflare free tier, GitHub Pages)
- Your time: the main cost — position this as sponsorable
- Suggest tiers: basic listing (free) → featured placement ($X) → custom analytics report ($X)

## Slide 7: Vision for 2027

- Official partnership: map linked from event website + social
- Restaurant onboarding portal: restaurants submit their own menu items
- Multi-city expansion: fork the config and deploy for Taco Week, Pizza Week, etc.
- Sponsor integration: local businesses can sponsor map features
- Post-event recap report for The Independent / local press

## Data You Can Show Right Now

| Metric | What It Proves | Source |
|--------|---------------|--------|
| Total map views | Reach/impressions | `?detail=true` views |
| Direction clicks (Apple + Google) | **Purchase intent** — people actively navigating to restaurants | directions-apple/google |
| Conversion rate (views → directions) | How effectively the map drives foot traffic | Stats Insights tab |
| Peak hours | When people are planning vs. actually going | `?hourly=true` |
| Area popularity | Which neighborhoods draw the most interest | filter-area events |
| Device split (mobile vs desktop) | Mobile = on-the-go, ready to visit NOW | RUM data |
| Shares per restaurant | Organic word-of-mouth amplification | share events |
| Upvote leaderboard | Community favorites (social proof) | upvote counts |
| Dietary filter usage | Demand for vegetarian/GF options | filter-tag events |
| Embed reach | Third-party sites driving traffic to the map | embed tracking |

## Concrete Next Steps

1. **Export real stats** — run `pull-data.sh` after the event ends to get the full dataset
2. **Build a one-page recap** — top restaurants, total engagement, conversion funnel
3. **Send it to The Independent** — they're the source, they'd love to publish "most popular restaurants" data
4. **Reach out to the organizer** — share the recap + pitch the 2027 partnership
5. **Create a demo fork** — show how the same platform works for "SB Taco Week" with just a config change

## The Strongest Sell

You already proved the concept works, with real users, real data, and zero cost to them. The ask isn't "can I build something?" — it's "let me do more of what's already working."
