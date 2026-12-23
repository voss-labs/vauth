# vauth Changelog

A detailed record of the last 10 commits in `vauth`, summarizing what is working, what changed, and why—styled after the [Neon changelog](https://neon.com/docs/changelog).

---

### Oct 9, 2026 – Integration guide for adopting products and discovery URL fix

**New `INTEGRATING.md` guide for products adopting `vauth`**

With `VERP` and `vroom` already integrated, the only prior reference was the VERP postmortem (`research/integration-issues.md`). `INTEGRATING.md` (`6b9490c`) now provides a complete step-by-step guide from scratch: requesting a client via PR, configuring `better-auth` to match VERP (with explanations for every non-default option), mounting the handler, binding identities to product records, Workers-specific differences from `vroom`, local development without client credentials, verification steps, and common errors.

#### Fixes & improvements
- **CLI (`6b9490c`):** Fixed `npm run clients` so it prints `VOSS_DISCOVERY_URL` using `DISCOVERY_URL` (derived from `PUBLIC_ORIGIN`) instead of `BETTER_AUTH_URL`. Previously, running the CLI locally while writing to production printed `http://localhost:5173/...`, causing `INVALID_OAUTH_CONFIGURATION` failures.

---

### Aug 22, 2026 – Workers observability configuration

#### Fixes & improvements
- **Observability (`3fc6b02`):** Added observability settings (logs and traces) to `wrangler.jsonc`.

---

### Jul 15, 2026 – `@vosslabs.org` sign-in, client rotation/revocation, and durable KV rate limiting

**Durable rate limiting backed by Workers KV**

Better Auth's default rate limiter uses an in-memory store, which on Cloudflare Workers is per-isolate and ephemeral—rotating isolates allowed attackers to bypass OTP-send spam and code brute-force limits. The rate limiter is now wired through `rateLimit.customStorage` backed by a Workers KV namespace (`994a07d`), deliberately avoiding the global `secondaryStorage` option so auth sessions remain off eventually-consistent KV.

KV is resolved lazily via a cached dynamic import of `cloudflare:workers`, keeping `buildAuth()` synchronous and ensuring the module still loads under plain Node for the schema CLI. Verified in production to return HTTP `429` after the window fills. (Note: because KV is eventually consistent, a very fast burst can slip a few requests through before writes propagate; it reliably blocks sustained abuse across isolates.)

**`@vosslabs.org` sign-in and client secret lifecycle management**

`isInstitutionalEmail` now checks an exact-match domain set so VOSS Labs team members can sign in with `@vosslabs.org` alongside students and faculty using `@vit.edu.in` (`9e75aad`). Client management also gained secret rotation (re-register) and revoke/re-enable workflows in both the CLI (`manage.ts`) and the `/super-admin` console (`super-admin.clients.tsx`), using Web Crypto hashing that matches the CLI.

#### Fixes & improvements
- **Auth (`9e75aad`):** Updated error copy and sign-in client checks to use a shared label; gitignored college spreadsheets to prevent PII from landing in a public repo.
- **Console / CLI (`9e75aad`):** Added super-admin-gated, CSRF-guarded, and audited `setClientDisabled` and `rotateClientSecret` actions in `admin.server`. Rotating a secret displays the new paste block once.
- **Security (`994a07d`):** Hardened OTP-send and verification endpoints with durable Workers KV rate limiting across isolates.

---

### Jul 14, 2026 – Security hardening, `/super-admin` console rebuild, and account page layout

**Privilege-escalation fix and pre-public security hardening**

A pre-open-source security audit (`003f8b5`) uncovered a high-severity privilege-escalation bug where a support-tier `identity_admin` could disable or revoke a `super_admin`. Every `disable`, `enable`, and `revoke-sessions` action now checks the target's role and refuses unless the actor strictly outranks it. The last remaining `super_admin` can neither be disabled nor demoted.

In addition, Better Auth's rate limiter was explicitly enabled with tight per-path rules on OTP send/verify endpoints (`allowedAttempts: 3`), since Workers does not set `NODE_ENV=production` by default.

**Rebuilt `/super-admin` console and horizontal account page**

Rebuilt the admin console at `/super-admin` with tables and a sidebar (`99a06ac`), and redesigned the account page with a horizontal layout (`7363dea`) pulled in 10% from the viewport edges (`40952a0`).

#### Fixes & improvements
- **Security (`003f8b5`):** Closed the `identity_admin` → `super_admin` privilege-escalation hole, explicitly enabled OTP rate limiting, and tightened implicit CSRF protection.
- **Docs (`e448415`):** Documented everything that broke while integrating VERP and why.
- **Chore (`3416618`):** Silenced a false-alarm discovery warning.
