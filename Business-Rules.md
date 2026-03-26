# Business Rules

Product decisions for the MVP. Last updated 2026-03-25.

## User Roles

Users are not locked into a single side of the marketplace. Any authenticated user can list scrap and haul scrap. Roles represent **what kind of entity you are**, not what you do:

| Role | Description |
|---|---|
| User | Any individual person — can list scrap, haul scrap, or both |
| Scrapyard | A business that buys metal (future) |
| Admin | Platform admin |

A user can have multiple roles (e.g. an admin who also lists scrap).

## Listing Lifecycle

```
available → claimed → completed
```

- **Available** — visible to haulers, address hidden (general area only)
- **Claimed** — a hauler has committed to pick it up, full address revealed
- **Completed** — hauler confirms the pickup is done

No "en route" or "interested" states for MVP.

## Claiming

| Rule | Decision |
|---|---|
| First-come-first-served | Yes — no lister approval step |
| Multiple active claims per hauler | Yes — cap TBD |
| Claim expiry | Yes — auto-releases back to "available" (duration TBD) |
| Hauler can cancel own claim | Yes |
| Hauler can re-claim after abandoning | Yes |
| Lister can reject/cancel a claim | Not for MVP |
| Penalty for repeated abandoned claims | Not for MVP |

## Editing & Deleting

| Rule | Decision |
|---|---|
| Edit listing while available | Yes |
| Edit listing after claimed | Yes, but hauler must be notified (blocked until notifications exist) |
| Delete listing after claimed | Yes, but hauler must be notified (blocked until notifications exist) |
| Limit on active listings per lister | No limit |
| Quiet period before listing goes live | No |

## Pickup

| Rule | Decision |
|---|---|
| Who confirms pickup | Hauler only |
| Lister needs to be home | No — curb pickup |
| Pickup time windows | Not for MVP — lister puts availability in the description |
| Different claim windows for high-value items | No |

## Address Privacy

- Haulers see general area only (map pin, no street address) for available listings
- Full address revealed once the hauler claims the listing

## Open Questions

These need answers before building the claim system:

- [ ] **Claim cap** — How many active claims can a hauler have at once?
- [ ] **Claim expiry duration** — How long before an uncompleted claim auto-releases? (1 hour? 24 hours? End of day?)
