# MVP Buildout

Everything a user can do in the app as of 2026-03-26.

## Listing Scrap

Anyone can list scrap metal for free pickup:

- Choose from 9 categories: Appliances, Copper, Aluminum, Cans, Brass, Steel, Electronics, Mixed, Lawnmowers
- Some items are blocked (Refrigerators, Freezers, Dehumidifiers, Microwaves, Propane tanks, E-waste, Tires) — the app explains why and suggests contacting waste management
- Upload a photo of the item
- Write a description
- Enter an address using autocomplete — only St. Louis Park, MN (zips 55426 and 55416) is accepted right now
- Each category shows an estimated payout range so haulers know what it's worth
- Certain categories (Appliances, Lawnmowers) prompt a reminder to drain fluids before pickup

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
