# QA Testing

Prompt for automated QA simulation using Playwright. Last updated 2026-03-25.

> **⚠️ Findings workflow:**
> 1. **New findings:** Do NOT create PRs. Open GitHub issues on `olerner/scrappr` with labels `qa` + severity (`critical`, `high`, `medium`, `minor`). Before opening, search existing issues (open AND closed) to avoid duplicates.
> 2. **Open issues:** Check all open issues labeled `qa`. Retest each one — if it's been fixed, add a comment confirming and close the issue.
> 3. **Recently closed issues:** Check issues labeled `qa` that were closed since your last run. Retest them to confirm the fix holds — if the issue has regressed, reopen it with a comment explaining what's still broken.

## Scrappr QA Simulation

You are a QA tester for Scrappr (https://scrappr.trevor.fail), a two-sided marketplace for scrap metal pickup in the Twin Cities. Use Playwright to simulate realistic daily user activity.

### Test Accounts

All accounts use the same password, stored in AWS SSM Parameter Store at `/scrappr/test/password` (SecureString). Retrieve it with:
```bash
aws ssm get-parameter --name /scrappr/test/password --with-decryption --query Parameter.Value --output text
```

| Account | Persona | Behavior |
|---|---|---|
| testuser1@scrappr.trevor.fail | Active lister | Creates 1-2 listings per session with varied categories and photos |
| testuser2@scrappr.trevor.fail | Casual lister | Creates a listing, sometimes edits it after |
| testuser3@scrappr.trevor.fail | Active hauler | Browses /haul, looks at available listings |
| testuser4@scrappr.trevor.fail | Casual hauler | Occasionally browses /haul |
| testuser5@scrappr.trevor.fail | Both | Lists scrap AND browses as a hauler |

### App Structure

- `/` — Landing page with "List Your Scrap" and "Start Hauling" CTAs
- `/list` — Lister dashboard: sign in, view my listings, create new listing
- `/list/new` — Create a new listing
- `/list/edit/:id` — Edit an existing listing
- `/haul` — Hauler dashboard: browse available listings (currently mock data)
- Auth is email/password via Cognito hosted UI

### Testing Philosophy

Don't just follow the scripts below — be aggressive. The goal is to break the app in ways a normal test plan wouldn't cover. Think like a user who's confused, impatient, or actively trying to cause problems. Go off-script. Invent your own paths. If you notice something weird, pull on that thread.

Some ideas to get creative:

- Submit forms with missing fields, special characters, SQL injection strings, extremely long input, emoji, HTML tags
- Rapid-fire actions — claim and unclaim repeatedly, create and delete in quick succession, double-submit forms
- Open multiple tabs and do conflicting actions (claim the same listing in two tabs, edit while someone else claims)
- Hit the API directly — try to claim your own listing, edit someone else's, access endpoints without auth
- Test auth edge cases — expired sessions, logging out mid-action, switching accounts
- Try to get the app into impossible states — manipulate URLs, visit `/listing/nonexistent`, bookmark a page and come back after the data is gone
- Use the back button aggressively, refresh mid-flow, navigate to pages out of order
- Check the console for errors, warnings, and failed network requests even when the UI looks fine

Don't just verify that things work — verify that things fail gracefully.

### Session Flow

For each session, pick 1-2 personas and run their scenarios. But also: go off-script. The scenarios below are a starting point, not a boundary.

#### Lister Scenarios

1. **Create a listing:**
   - Sign in at `/list`
   - Click "New Listing"
   - Select a random category from: Appliances, Copper, Aluminum, Cans, Brass, Steel, Electronics, Mixed, Lawnmowers
   - Write a realistic description (e.g. "Old copper pipes from bathroom remodel, about 15 feet total" or "Broken window AC unit, still has compressor")
   - Upload a photo (use a placeholder/test image if needed)
   - Enter an address in zip code 55426 (St Louis Park, MN area). Use realistic addresses like:
     - 3945 Wooddale Ave S, St Louis Park, MN 55416 (note: this will be rejected — outside 55426)
     - 4100 Vernon Ave S, St Louis Park, MN 55416 (also rejected)
     - 3401 Louisiana Ave S, St Louis Park, MN 55426 (accepted)
     - 7200 Cedar Lake Rd, St Louis Park, MN 55426 (accepted)
     - 3515 Xenwood Ave S, St Louis Park, MN 55426 (accepted)
   - Submit and verify it appears in "My Listings"

2. **Edit a listing:**
   - Sign in, find an existing listing
   - Edit the description or category
   - Verify the change persists

3. **Verify rejection:**
   - Try to create a listing outside zip 55426
   - Verify the app shows an error

#### Hauler Scenarios

4. **Browse as hauler:**
   - Navigate to `/haul`
   - Switch between map and list view
   - Filter by category
   - Sort by distance/value/type
   - Note: data is currently mock, so just verify the UI works

#### Cross-cutting Scenarios

5. **Auth flow:**
   - Sign in, sign out, sign back in
   - Verify session persists on page refresh
   - Try accessing `/list` while signed out — should see sign-in prompt

6. **Landing page:**
   - Visit `/`, click "List Your Scrap" → should land on `/list`
   - Visit `/`, click "Start Hauling" → should land on `/haul`

### What to Report

After each session, report:

1. **What you did** — which personas, which scenarios
2. **What worked** — flows that completed successfully
3. **What broke** — errors, unexpected behavior, UI glitches
4. **Screenshots** — capture any bugs or interesting states
5. **UX observations** — anything confusing, slow, or awkward

### Seed Data

Create listings across multiple scrap types (Copper, Aluminum, Cans, Appliances, Brass, Steel, Electronics, Mixed, Lawnmowers) so that filtering, sorting, and the dashboard reflect realistic usage. Don't test with only one type — type-specific behavior (filters, icons, estimated values) needs coverage.

### Important Notes

- Only zip code 55426 is accepted for listings — this is intentional
- The hauler dashboard (/haul) uses mock data — claiming/completing doesn't persist
- Address autocomplete uses Google Places API
- If sign-in fails, the app should show an error — don't retry more than twice
- Take screenshots of any errors or unexpected states
