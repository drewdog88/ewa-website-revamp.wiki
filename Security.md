# Security & Bot Protection

This page documents the site's security posture: how the public site is indexed by search engines but shielded from AI scrapers, how automated login attempts are blocked, and where each control lives. It complements [How It Works](How-It-Works)#authentication (session cookies) and [Backups & Recovery](Backups-and-Recovery) (encryption at rest).

---

## At a glance

| Concern | Control | Where it lives | Enforced? |
|---|---|---|---|
| **Search engine indexing** | `index, follow` meta tag + `robots.txt` allow rules | `index.html`, `public/robots.txt` | Advisory (search engines honor it) |
| **AI training/scraper bots** | Hard `403` at the edge for known AI crawler user-agents | `middleware.ts` (Vercel Edge Middleware) | **Enforced** — verified live |
| **AI bots (polite layer)** | `Disallow` rules for ~21 AI user-agents | `public/robots.txt` | Advisory only |
| **Automated login attempts** | _None at present_ — bcrypt + generic error messages only (see note below) | `api/auth/login.js` | Password check only |
| **DDoS / volumetric traffic** | Vercel System Mitigations | Vercel platform (default-on) | **Enforced** (managed) |
| **Bot Management (basic)** | Vercel Bot Management toggle | Vercel dashboard → Firewall → Bot Management | **Enforced** (managed) |
| **Credentials at rest** | bcrypt password hashing; secrets never in repo | `api/auth/login.js`, env vars | **Enforced** |

---

## Search indexing (intentionally on)

The public site is meant to be found on Google. Two things make that work:

- **`index.html`** carries `<meta name="robots" content="index, follow" />`. (During development this was `noindex, nofollow` — see the note in [Operations](Operations) if indexing ever stops working.)
- **`public/robots.txt`** explicitly allows the major search crawlers.

The browser tab title is set here too: `<title>(EWA) Eastlake Wolfpack Association</title>`. This is a static SPA, so the `<title>` in `index.html` is the source of truth — there is no runtime override.

> **Blocking `Google-Extended` does not hurt Search.** `Google-Extended` is Google's *AI training* crawler, separate from `Googlebot` (Search). We block the former and welcome the latter.

---

## AI scraper blocking (enforced at the edge)

`robots.txt` is a polite request that well-behaved crawlers honor — misbehaving ones ignore it. So the real enforcement is **Vercel Edge Middleware** (`middleware.ts`), which returns a hard `403` to any request whose `User-Agent` matches a known AI training/scraping bot.

**Blocked user-agents:** `GPTBot`, `ChatGPT-User`, `OAI-SearchBot`, `ClaudeBot`, `Claude-Web`, `anthropic-ai`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `PerplexityBot`, `Bytespider`, `Amazonbot`, `meta-externalagent`, `FacebookBot`, `Diffbot`, `Omgili(bot)`, `ImagesiftBot`, `YouBot`, `cohere-ai`, `PetalBot`, `Timpibot`.

**Not affected:** `Googlebot`, `Bingbot`, and normal human visitors get a normal `200`.

The middleware `matcher` runs only on page navigations, skipping `/assets/*` and any path with a file extension — this keeps edge-middleware invocations (and cost) minimal.

**Verified behavior (live):**

| Request | Result |
|---|---|
| `curl -A GPTBot https://www.eastlakewolfpack.org` | `403` |
| `curl -A ClaudeBot https://www.eastlakewolfpack.org` | `403` |
| `curl -A Googlebot https://www.eastlakewolfpack.org` | `200` |
| Normal browser | `200` |

---

## Login protection

The admin login (`POST /api/auth/login`) currently protects only against wrong credentials: it looks up the user by exact (case-sensitive) username and `bcrypt.compare`s the password. There is **no** rate limiting, lockout, CAPTCHA, or bot check on it today.

> **Removed: Vercel BotID.** BotID (invisible bot detection) was briefly added to this endpoint via `initBotId` (client) + `checkBotId` (server). It was **removed** because BotID's server check fails *closed* — without a fully-enabled client challenge it returns `isBot: true` for every request, so it 403'd all logins, including real ones. Because the login UI (`LoginScreen.tsx`) renders *every* error as "Invalid username or password," this looked like a bad-password problem and was hard to diagnose. **Lesson: if BotID is re-added, verify a real browser login succeeds end-to-end before considering it done, and confirm BotID is enabled in the Vercel project dashboard.**
>
> The `botid` dependency and the inert BotID proxy rewrites in `vercel.json` may still be present but are unused. They can be removed as cleanup.

### Login error messages are intentionally generic

`LoginScreen.tsx` shows "Invalid username or password" for any failure — it does not distinguish "no such user" from "wrong password." That's good practice (no username enumeration), but it also masks *infrastructure* failures (a 403/500 looks identical to a bad password), so check the endpoint's actual HTTP status when diagnosing login issues.

### If the admin password is lost

There is **no forgot-password or reset flow** in the app. The only way to (re)set the admin password is the `scripts/seed-admin.mjs` script, which upserts the `admin` user with a bcrypt hash of a password you supply (or a generated one it prints once). It writes to the DB in `NEW_DATABASE_URL` (`.env.migrate`) — confirm that host matches the live site's `DATABASE_URL` before relying on it.

---

## Platform-managed controls (Vercel)

Two protections are managed by Vercel and don't live in the repo:

- **System Mitigations** — automatic DDoS and volumetric-traffic filtering. On by default for all projects. Confirmed **Active** via `vercel firewall overview`.
- **Bot Management (basic)** — enabled in the dashboard (Firewall → Bot Management). This is a separate managed feature from WAF custom rules.

**No custom WAF rules are configured**, by choice. `vercel firewall overview` reports `Firewall: Not configured / Attack Mode: Off / System Mitigations: Active`. The edge middleware already handles AI-bot blocking, so a duplicate WAF rule would be redundant. If a WAF custom rule is ever wanted, it can be added via the CLI (`vercel firewall rules add` → `vercel firewall publish`) — no dashboard required.

### Verifying config from the CLI

```bash
# Overview: custom rules, IP blocks, attack mode, DDoS mitigations
npx vercel firewall overview

# List any custom WAF rules
npx vercel firewall rules ls
```

> The Bot Management toggle does **not** surface under `firewall overview` — that command covers custom rules, IP blocks, attack mode, and system mitigations only. Confirm the Bot Management toggle in the dashboard.
>
> Do **not** read the Vercel CLI auth token file directly. Use the `vercel` CLI itself for authenticated operations — it handles the token internally.

---

## Data & credential security

Covered in depth elsewhere, summarized here for completeness:

- **Passwords** are bcrypt-hashed; the plaintext is never stored. See [How It Works](How-It-Works)#authentication.
- **Session cookies** are `HttpOnly`, `Secure`, `SameSite=Lax`, signed with `JWT_SECRET`.
- **Secrets never enter the repo.** All secrets are Vercel/GitHub environment variables. See [Configuration](Configuration).
- **Backups are age-encrypted** before leaving the build; the nightly job intentionally fails rather than upload an unencrypted dump. See [Backups & Recovery](Backups-and-Recovery).

---

## Notes

- **The middleware is the enforcement layer; `robots.txt` is the courtesy layer.** Removing the middleware would drop the site back to honor-system AI blocking.
- **Adding a new AI bot to the blocklist** means editing the `BLOCKED_BOTS` regex in `middleware.ts` and redeploying — that's the single source of truth for enforced blocking.
- **BotID basic mode is free; Deep Analysis is a paid add-on.** The site uses basic mode.
