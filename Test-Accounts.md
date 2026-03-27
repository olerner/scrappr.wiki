# Test Accounts

Shared test accounts for QA, UX review, and other browser-based testing.

## Password

All accounts use the same password, stored in AWS SSM Parameter Store at `/scrappr/test/password` (SecureString). Retrieve it with:
```bash
aws ssm get-parameter --name /scrappr/test/password --with-decryption --query Parameter.Value --output text
```

## Accounts

| Account | Persona | Behavior |
|---|---|---|
| testuser1@scrappr.trevor.fail | Active lister | Creates 1-2 listings per session with varied categories and photos |
| testuser2@scrappr.trevor.fail | Casual lister | Creates a listing, sometimes edits it after |
| testuser3@scrappr.trevor.fail | Active hauler | Browses /haul, looks at available listings |
| testuser4@scrappr.trevor.fail | Casual hauler | Occasionally browses /haul |
| testuser5@scrappr.trevor.fail | Both | Lists scrap AND browses as a hauler |
