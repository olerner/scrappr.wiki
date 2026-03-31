Dedicated page for monetization ideas, ranging from day-one revenue streams to longer-term plays. See also the [[Executive Summary]] for the full business context.

---

## Track 1: Hauler Subscription

Scrapprs pay a monthly platform fee for access to the listing feed, map tools, and route optimization features. This is the primary day-one revenue stream because it requires no third-party partnerships and scales directly with hauler acquisition.

| Tier  | Monthly Fee | Features                                                                    |
| ----- | ----------- | --------------------------------------------------------------------------- |
| Basic | $12/month   | Listing feed access, map view, claim up to 10 listings/month                |
| Pro   | $29/month   | Unlimited claims, route optimizer, material filters, priority notifications |
| Fleet | $79/month   | Multi-hauler management, analytics dashboard, bulk claim tools              |

At 200 active Pro haulers, the subscription track generates approximately $5,800 per month in recurring revenue. This is achievable in a single metro market with aggressive hauler acquisition.

## Track 2: Scrap Yard Partnership

Scrappr partners with local and regional scrap yards to drive hauler volume. Partner yards receive preferential routing in the app: when a hauler completes a pickup, Scrappr surfaces the nearest partner yard as the recommended drop-off. In exchange, partner yards pay Scrappr a per-pound referral fee or flat monthly access fee.

- **Referral fee model:** $0.01 to $0.02 per pound of metal routed through the platform to partner yards
- **Flat access model:** $200 to $500 per month for preferred routing status in a given radius
- **Data model (long-term):** aggregate supply intelligence sold to commodity traders or waste management operators

The yard partnership model aligns Scrappr's revenue with actual metal throughput. As the platform grows, so does the value of the routing relationship.

## Track 3: Early Access Window for Paid Haulers

New listings enter an exclusive early-access window before they appear in the public feed. Only haulers on a paid subscription tier see listings during this window. After the window expires, the listing becomes visible to all haulers (including free-tier users).

### How it works

1. Scrappee creates a listing.
2. For the first **N minutes** (e.g., 30 min or 1 hour), the listing is only visible to haulers on Basic, Pro, or Fleet tiers.
3. After the window expires, the listing appears in the public browse feed for everyone.
4. Paid haulers who claim during the early window get first pick of the highest-value or most convenient listings.

### Why this works

- **Strong upgrade incentive:** Free haulers see listings disappear before they can claim them, creating a clear "you're missing out" signal that drives conversion.
- **Rewards paying customers:** Paid haulers get a real, tangible advantage — not just cosmetic features. The best copper, the closest pickups, the easiest loads go to them first.
- **Doesn't hurt scrappees:** Listings still get claimed (often faster, since paid haulers are more active). Scrappees don't notice or care about the delay — their listing just gets picked up.
- **Simple to implement:** One timestamp field (`visibleToAllAt`) on the listing, one filter condition on the browse query. No complex matching or auction logic.

### Variations to consider

- **Tiered windows:** Pro/Fleet see listings immediately, Basic sees them after 15 min, free sees them after 1 hour.
- **Category-based:** Early access only applies to high-value categories (copper, aluminum, appliances) while low-value items (steel, tin) go straight to public.
- **Surge pricing:** During high-demand periods (spring cleanouts, post-holiday), extend the early-access window or offer a premium "first pick" feature for an extra fee.

## Track 4: Future Ideas

- **Promoted listings (scrappee-side):** Scrappees pay a small fee to boost their listing to the top of the feed for faster pickup. Useful for time-sensitive cleanouts.
- **Route optimization upsell:** Advanced route planning as a premium feature — batch multiple nearby pickups into an optimized driving route.
- **Scrap price alerts:** Push notifications when commodity prices hit a hauler's target threshold. Premium feature or ad-supported.
- **Verified hauler badge:** Background check + insurance verification for a one-time or annual fee. Scrappees can filter for verified haulers only.
- **White-label / B2B:** Property managers, contractors, or demolition companies pay for bulk listing tools and guaranteed pickup SLAs.
