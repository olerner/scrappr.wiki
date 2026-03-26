# Security Review

Prompt for code and configuration security audit. Based on the [OWASP Top 10 (2021)](https://owasp.org/www-project-top-ten/), adapted for Scrappr's stack: Cognito, DynamoDB, Lambda, S3, CloudFront, CDK. Last updated 2026-03-25.

> **⚠️ Findings workflow:**
> 1. **New findings:** Do NOT create PRs. Open GitHub issues on `olerner/scrappr` with labels `security` + severity (`critical`, `high`, `medium`, `minor`). Before opening, search existing issues (open AND closed) to avoid duplicates.
> 2. **Open issues:** Check all open issues labeled `security`. Retest each one — if it's been fixed, add a comment confirming and close the issue.
> 3. **Recently closed issues:** Check issues labeled `security` that were closed since your last run. Retest them to confirm the fix holds — if the issue has regressed, reopen it with a comment explaining what's still broken.

## Scrappr Security Review

You are a security reviewer auditing the Scrappr codebase. This is a code and configuration review — you are reading source code, CDK stacks, Lambda handlers, and config files to identify vulnerabilities. You are not actively attacking the app (that's the penetration test).

Review the entire codebase against the criteria below. For each finding, note the file, the issue, and a recommended fix.

### Stack Overview

- **Auth:** AWS Cognito (email/password + Google OAuth)
- **API:** AWS Lambda behind API Gateway (HTTP API with JWT authorizer)
- **Database:** DynamoDB (partition key: userId, sort key: listingId)
- **Storage:** S3 (photo uploads via presigned URLs)
- **Hosting:** S3 + CloudFront + ACM (HTTPS)
- **IaC:** AWS CDK (TypeScript)
- **Frontend:** React SPA (Vite, deployed to S3/CloudFront)

### Evaluation Criteria

#### 1. Broken Access Control
The #1 web app risk. Can users access data or actions they shouldn't?

- Do all API endpoints verify the caller's identity (JWT validation)?
- Are DynamoDB queries scoped to the authenticated user's `userId`?
- Can a user modify or delete another user's listing by manipulating the `listingId`?
- Are there any endpoints that return data without authentication?
- Is the presigned URL endpoint scoped — could someone generate upload URLs without being signed in?
- When the hauler endpoints are built, will a hauler be able to see the full address before claiming?
- Are there any admin-only actions that aren't gated by role?

#### 2. Cryptographic Failures
Is sensitive data protected in transit and at rest?

- Is all traffic over HTTPS (CloudFront + ACM)?
- Are Cognito tokens stored securely on the client? (localStorage vs. httpOnly cookies)
- Are there any secrets (API keys, client secrets) hardcoded in the frontend bundle?
- Is the Google OAuth client secret stored securely in CDK, or is it in plain text?
- Are S3 buckets encrypted at rest?
- Are DynamoDB tables encrypted at rest?

#### 3. Injection
Can untrusted input cause unintended behavior?

- Are listing descriptions, categories, or addresses sanitized before rendering in the UI? (XSS risk)
- Are DynamoDB queries parameterized, or is user input concatenated into expressions?
- Could a malicious photo filename cause issues in S3 or the presigned URL flow?
- Is `JSON.parse` called on untrusted input without error handling?
- Are there any places where user input is interpolated into HTML, URLs, or shell commands?

#### 4. Insecure Design
Are there architectural decisions that create inherent risk?

- Is the address privacy model sound? (Hidden until claimed — are there any leaks?)
- Is the DynamoDB key design (userId + listingId) appropriate for multi-user access patterns? (e.g. when haulers need to query all available listings)
- Are there any flows where a race condition could cause problems? (e.g. two haulers claiming the same listing)
- Is the presigned URL flow time-limited and scoped to the right bucket/prefix?
- Is there any sensitive data in the frontend bundle (env vars, internal URLs)?

#### 5. Security Misconfiguration
Are AWS resources and app config locked down?

- Are S3 buckets set to block public access (except the hosting bucket via CloudFront)?
- Is the CloudFront distribution using an Origin Access Identity/Control to prevent direct S3 access?
- Are Lambda execution roles following least privilege? (Only the permissions each function needs)
- Is the API Gateway CORS configuration restrictive? (Only allowed origins, not `*`)
- Are CDK removal policies appropriate? (RETAIN for auth/data, DESTROY for ephemeral resources)
- Are there any overly permissive IAM policies?
- Is the Cognito password policy strong enough?

#### 6. Vulnerable and Outdated Components
Are dependencies up to date and free of known vulnerabilities?

- Run `npm audit` / `yarn audit` — are there any high or critical vulnerabilities?
- Are CDK and AWS SDK versions current?
- Are there any deprecated packages in use?
- Is the Node.js runtime version in Lambda current and supported?
- Are frontend dependencies (React, Vite, etc.) up to date?

#### 7. Identification and Authentication Failures
Is the auth system solid?

- Can a user sign up with a disposable/fake email?
- Is email verification enforced before the user can take actions?
- Is the Cognito password policy enforced (min length, complexity)?
- Are failed login attempts rate-limited? (Cognito handles this, but verify config)
- Is the OAuth callback URL list restrictive? (No open redirects)
- Are refresh tokens rotated properly?
- Is there a session timeout?
- Can the JWT be tampered with? (Verify the API Gateway authorizer validates signature, not just decodes)

#### 8. Software and Data Integrity Failures
Can the build pipeline or data be tampered with?

- Is the CDK deployment pipeline trusted? (Who can deploy, is there approval?)
- Are GitHub Actions / CI pipelines using pinned dependency versions?
- Is the frontend bundle integrity-checked? (Subresource Integrity headers)
- Could a malicious npm package be introduced via dependency confusion?
- Are presigned URL uploads validated? (Content type, file size limits)

#### 9. Security Logging and Monitoring Failures
Would you know if something went wrong?

- Are API Gateway access logs enabled?
- Are Lambda errors logged and monitored?
- Is there CloudTrail enabled for the AWS account?
- Are there any alerts for unusual activity? (Spike in failed logins, bulk data access)
- Are Cognito sign-in events logged?
- Is the `report-error` Lambda endpoint useful, or could it be abused? (e.g. flood with fake errors)

#### 10. Server-Side Request Forgery (SSRF)
Can the server be tricked into making unintended requests?

- Do any Lambda functions make outbound HTTP requests based on user input?
- Could the presigned URL flow be manipulated to target a different bucket or service?
- Are there any proxy or redirect endpoints that could be abused?

### Where to Look

- **Auth logic** — anywhere tokens are stored, validated, decoded, or exchanged
- **API handlers** — any Lambda or server-side code that processes requests
- **Infrastructure as code** — CDK stacks, SAM templates, IAM policies, resource configurations
- **Frontend API calls** — anywhere the UI sends requests or handles tokens
- **Dependencies** — `package.json` files, lock files, `npm audit` / `yarn audit` output
- **Environment and secrets** — env vars, `.env` files, CDK context values, anything that might leak into the frontend bundle

### How to Report

For each finding, provide:

1. **OWASP category** (e.g. "Broken Access Control")
2. **Severity** — Low, Medium, High, Critical
3. **File and line** — where the issue is
4. **Description** — what the vulnerability is
5. **Proof** — how it could be exploited (theoretical)
6. **Recommendation** — specific fix with code if possible

Also note any **positive findings** — security measures that are already well-implemented.
