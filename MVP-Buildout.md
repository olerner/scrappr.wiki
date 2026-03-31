# MVP Buildout

Features and product decisions for the MVP.

## Listing Scrap

Anyone can list scrap metal for free pickup:

- Choose from 9 categories: Appliances, Copper, Aluminum, Cans, Brass, Steel, Electronics, Mixed, Lawnmowers
- Some items are blocked (Refrigerators, Freezers, Dehumidifiers, Microwaves, Propane tanks, E-waste, Tires) — the app explains why and suggests contacting waste management
- Upload a photo of the item
- Write a description
- Enter an address using autocomplete — only St. Louis Park, MN (zips 55426 and 55416) is accepted right now
- Each category shows an estimated payout range so haulers know what it's worth
- Certain categories (Appliances, Lawnmowers) prompt a reminder to drain fluids before pickup
- Optional checkbox to share your phone number with the hauler — only revealed after the listing is claimed (like the address)

## Managing Listings

- Edit or delete your listing as long as nobody has claimed it yet
- Save addresses to an address book for reuse across listings

## Browsing & Claiming (Hauler Side)

- Browse available listings on a map or in a list
- Filter by scrap category
- Sort by estimated value
- Claim a listing with a two-tap confirmation (tap once to confirm, tap again to claim)
- You can't claim your own listings
- Once you claim, the full address is revealed — before that you only see the general area on the map
- Release a claim if you change your mind — the listing goes back to available

## Pickup

- After picking up the scrap, the hauler marks it as complete
- Only the hauler who claimed it can mark it done

## Claim Expiry

- If a hauler doesn't complete a pickup within 2 hours, the claim automatically releases
- The hauler gets a warning email before it expires
- Both the lister and hauler are notified when a claim expires

## Email Notifications

Listers receive an email when:
- Someone claims their listing
- A claim is released
- Pickup is completed
- A claim expires

Haulers receive an email when:
- Their claim is about to expire
- Their claim has expired

## Accounts & Auth

- Sign up with email/password or Google
- No explicit role — anyone can list scrap at `/list` and haul scrap at `/haul`
- Sign in, sign out, session persists across refreshes

## Service Area

- Currently limited to St. Louis Park, MN (zip codes 55426 and 55416)
- The landing page and listing form make this clear upfront

## Address Privacy

- Available listings show only a general area on the map — no street address
- The full address is only revealed to the hauler after they claim the listing

## Known Limitations

- **Someone grabs the scrap before the hauler arrives** — If a neighbor or passerby takes the scrap off the curb before the claimed hauler gets there, the app can't prevent that. The lister can delete the listing if they know it's gone. If the hauler shows up and it's not there, they release the claim — no penalty. No compensation or dispute system for MVP.

## Open Questions

- **Are photos required or optional?** — The listing form accepts a photo but it's not settled whether at least one should be required. Listings without photos get dramatically less engagement on every marketplace. Leaning toward requiring at least 1.
- **Test photo upload on phone** — Need to verify the photo upload flow works well on mobile devices (camera capture, gallery pick, file size handling).

## Post-MVP Features

These came up during product discussion and are explicitly deferred:

| Feature | Notes |
|---|---|
| Share listing | Low effort to add a "copy link" button later since listings already have URLs. Could be a growth lever (Facebook Marketplace, Nextdoor, etc.) |
| GPS pin instead of address | Let scrappees drop a pin on a map instead of typing an address. Removes friction ("no address needed") and works for curb/alley pickups where a street number doesn't help. |
| Hauler directory | A public list of haulers who will come get your junk. Scrappees can browse and contact haulers directly, complementing the listing feed. |
| "Can I scrap this?" QA tool | An in-app tool (or chatbot) where users ask "can I scrap this?" and get an answer — what category it is, whether it's accepted, prep instructions, estimated value. Reduces uncertainty for first-time scrappees. |
| Material prep guide | Educational content: how to prepare materials for pickup. E.g., strip insulation from copper wire, drain fluids from appliances, crush loose cans, separate ferrous from non-ferrous. |
| Electronics & tools categories | Expand accepted categories to include electronics and tools — both have scrap value but need special handling guidance. |
| Power user badges | Gamification for active haulers — badges like "metal stick" (magnetic testing tool), "can crusher," volume milestones. Rewards engagement and builds trust signals for scrappees. |
| Ratings/reviews | Scrappees rating scrapprs. Need volume before ratings are meaningful. |
| Route optimization | Show haulers a suggested pickup route across active claims. Could integrate Google Directions API. |
| Show nearest scrap yards to scrappees | Could let scrappees self-serve (drive it to the yard). Philosophically tricky — the value prop is "you don't have to deal with it." Worth discussing as a post-MVP experiment. |
