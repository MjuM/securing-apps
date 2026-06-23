---
name: securing-apps
description: >-
  Security hardening playbook for ANY application or project — web apps, APIs,
  realtime/WebSocket servers, multiplayer games, SaaS, internal tools, scripts
  exposed on a server. Use this whenever you start a new project, add auth /
  accounts / roles / multi-tenancy, build logging, handle user input, expose a
  service publicly, deploy to a VPS or container, set up a firewall / reverse
  proxy / tunnel, or review existing code for security. Trigger it even when the
  user just says "is this secure?", "harden this", "before I ship", "review for
  vulnerabilities", "set up the server", or describes deploying/exposing
  something — security is easy to forget, so reach for this skill proactively
  rather than waiting for the word "security". Also use it to run an adversarial
  red-team / crash-test before production — when the user says "try to break my
  app", "red team this", "pentest it", "act like a hacker", "find the holes
  before I ship", or "validate before go-live" — see the final section.
---

# Securing apps

Security is not a feature you add at the end — it's a set of decisions you make
at every layer. This skill is a **practical playbook**: work through the domains
below, decide what applies to the project at hand, and apply the secure default.
Most projects don't need all of it — a static landing page needs almost none, a
multi-tenant SaaS needs all of it. The skill helps you notice what's relevant and
not skip the thing that bites later.

## How to use this

1. **Threat-model first (2 minutes).** Before touching code, answer: *What am I
   protecting? From whom? What's the worst case if it leaks or breaks?* The answer
   tells you which domains below matter. A party game protects "no real data";
   a fintech app protects money and PII. Scale the effort to the stakes.
2. **Go domain by domain.** Each section states the principle, *why* it matters,
   and the secure default. Apply what fits.
3. **Run the pre-launch checklist** (`references/deployment-checklist.md`) before
   exposing anything to the internet — it's the gate that catches the classics.
4. **Read `references/gotchas.md`** for real-world traps that look fine and aren't
   (Docker bypassing the firewall, mobile forcing HTTPS, etc.).

The golden rule that underlies almost everything here: **never trust the client.**
Anything that runs on a user's device — browser JS, mobile app, a custom client
hitting your API — can be modified. Validation, authorization, and game/business
rules must be enforced on the **server**, which you control. The client is for
display and convenience only.

---

## 1. Authentication & authorization

These are two different things and conflating them is a classic bug.
- **Authentication (authN)** = *who are you?* (login, sessions, tokens).
- **Authorization (authZ)** = *what are you allowed to do?* (roles, permissions).

Principles:
- **Enforce authZ on the server, on every request** — not by hiding buttons in the
  UI. Hiding an "admin" button stops nobody; the check must be at the API. If your
  client decides permissions, you have no permissions.
- **Roles / RBAC**: model permissions as roles (admin, member, viewer…) and check
  the role server-side at the action. Keep the rule in *one* place (a middleware or
  guard), not scattered `if` checks that drift out of sync.
- **Scope every action to the resource/tenant it touches.** "Can this user edit
  *this* document?" — not just "is this user an editor?". The most common real-world
  breach is **IDOR** (changing `id=123` to `id=124` and accessing someone else's
  data). Always check ownership/membership, not just role.
- **Least privilege**: give each user, token, and service the *minimum* it needs.
  A read-only integration gets a read-only token.
- **Sessions/tokens**: short-lived, revocable, `HttpOnly` + `Secure` + `SameSite`
  cookies for web sessions; rotate on privilege change. Treat any opaque
  id stored client-side (a "reconnect token", an API key) as a **bearer token** —
  whoever holds it *is* that identity, so it must be unguessable and revocable.
- **Don't roll your own crypto/auth** when a vetted library or provider (OAuth/OIDC,
  your framework's auth) exists. Password hashing = `argon2`/`bcrypt`/`scrypt`,
  never plain SHA.

For depth (token patterns, multi-tenant role models, common authZ bugs):
read `references/access-control.md`.

## 2. Multi-tenant data isolation

If multiple users/orgs share one system, the #1 risk is **one tenant reading
another's data**. Isolation must be enforced where the data lives, not hoped for
in the app code.
- **Every query is scoped by owner/tenant.** `WHERE tenant_id = :current` on
  *every* read and write. Missing one filter = a leak.
- **Prefer enforcement below the app layer.** Postgres **Row-Level Security (RLS)**
  makes the database refuse cross-tenant rows even if the app code forgets a filter.
  Defense in depth beats relying on every developer remembering.
- **Field-level isolation too.** Send each client only the fields it's allowed to
  see. (In a card game, a player receives only *their* hand — opponents' cards never
  leave the server. Same idea as not sending other users' emails to the browser.)
- **Logical vs physical isolation.** In-memory separation (e.g., one object per
  room/session) is fine for ephemeral data; persistent multi-tenant data wants
  DB-level guarantees.
- **Object references**: use unguessable ids (UUIDs) or always authorize the
  reference — never assume a sequential id is safe to expose.

## 3. Input handling & injection

All input is hostile until validated. The injection family (XSS, SQLi, command
injection, path traversal, SSRF) all come from mixing untrusted data into a
trusted context (HTML, SQL, a shell, a filename, an outbound URL).
- **Validate on the server**: type, length, range, allow-list of shapes. Reject
  early. Client-side validation is UX, not security.
- **SQL**: parameterized queries / prepared statements **always**. Never build SQL
  by string concatenation.
- **XSS**: never inject untrusted strings into HTML. Escape on output
  (`<>&"'` → entities) and/or sanitize, and cap length. Frameworks that auto-escape
  (React/Svelte/etc.) help, but watch `dangerouslySetInnerHTML`/`v-html`/`innerHTML`.
  *Real example:* a game escaped player **names** but injected the **emoji** field
  raw into `innerHTML` — a crafted client could set emoji to `<img onerror=…>` and
  run JS in every other player's browser. Fix: sanitize at the source *and* escape
  on render (defense in depth).
- **Command/path/SSRF**: avoid shelling out with user input; if unavoidable, use
  arg arrays not shell strings. Resolve and confine file paths. For outbound
  requests built from user input, allow-list destinations (prevents SSRF into your
  internal network/metadata endpoints).
- **Set a `Content-Security-Policy`** to blunt XSS impact; set security headers
  (`X-Content-Type-Options: nosniff`, `Referrer-Policy`, HSTS).

## 4. Secrets & transport

- **TLS everywhere.** HTTPS for pages, WSS for WebSockets, TLS for DB connections.
  No exceptions for "internal" traffic you can avoid. On an HTTPS page the browser
  **blocks** `ws://`/`http://` subresources (mixed content) — use `wss://`/`https://`.
- **Secrets never live in the client or the repo.** No API keys in front-end JS, no
  passwords in git. Use env vars / a secrets manager. Add a secret scanner
  (`gitleaks`, GitHub secret scanning) and a `.gitignore` for `.env`.
- **If a secret ever lands in git history, rotate it** — deleting the file doesn't
  remove it from history, and it may already be indexed.
- **Don't put sensitive data in URLs/query strings** (they land in logs, history,
  referrers).

## 5. Audit logging

When something goes wrong (or a regulator/customer asks "who did this?"), you need
a trustworthy record. Most teams discover they have none at the worst moment.
- **Log the security-relevant events**: logins (success/fail), permission changes,
  admin actions, data exports, payment events — with **who, what, when, from where
  (IP/device)**.
- **Append-only / immutable.** An attacker who compromises the app must not be able
  to rewrite history. Write-once storage, or ship logs off-box immediately.
- **Separate from application data.** Don't keep the audit trail in the same
  database the app can freely write — a compromise of the app then owns the audit
  trail too. Ship to a dedicated log store / SIEM / managed logging (e.g., a
  separate DB, Cloudflare Logpush, CloudWatch, an ELK stack).
- **Queryable & retained.** Structured (JSON) logs you can actually search, with a
  retention policy that matches your compliance needs.
- **Don't log secrets/PII** into those logs (passwords, tokens, full card numbers).
- Distinguish **app/debug logs** (ephemeral, for developers) from the **audit log**
  (durable, for security/compliance). They're different things with different rules.

## 6. Abuse, rate-limiting & availability

An open endpoint with no limits is a free DoS and a free brute-force target.
- **Rate-limit** per IP / per account / per action (login attempts, signups, API
  calls, room/resource creation). Throttle or lock after repeated failures.
- **Cap resources**: max request/message size, max connections, max objects per
  user, timeouts on every external call. Unbounded buffers and unbounded growth are
  classic memory-exhaustion DoS. *Real example:* a hand-rolled WebSocket server
  accumulated incoming bytes with no cap — one client could OOM it; fix = cap frame
  and buffer size and close offenders.
- **Avoid stalls**: anything waiting on a human/peer needs a timeout + safe default,
  so one disconnected/idle actor can't freeze the system for everyone.
- **Brute-force protection** on auth (fail2ban for SSH, lockouts/CAPTCHAs for
  login). **DDoS**: front public services with a CDN/WAF (e.g., Cloudflare).
- Note that behind a proxy/CDN the client IP is in `X-Forwarded-For`, not the socket
  — rate-limit on the *real* IP, not your proxy's.

## 7. Infrastructure & deployment hardening

The app can be perfect and the box still owns you.
- **Run services as a non-root, least-privilege user.** A bug in a process running
  as root = full machine compromise. With systemd, prefer `DynamicUser=yes` +
  sandboxing (`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`,
  `RestrictAddressFamilies`, `MemoryMax`). Containers: non-root `USER`, read-only
  rootfs, drop capabilities.
- **Firewall: default-deny inbound**, open only the ports you need. Audit what's
  actually listening (`ss -tlnp`) vs what you *think* is exposed — they differ.
- **SSH**: key-only (`PasswordAuthentication no`), no root password login, +
  `fail2ban`. Keep the box patched (`unattended-upgrades`).
- **Reverse proxy** (nginx/Caddy) in front: terminate TLS, add headers, proxy
  internal services so they bind to `localhost` and aren't directly exposed.
- **Tunnels** (Cloudflare Tunnel etc.) give valid TLS + hide the origin and need no
  open inbound port — great for exposing a localhost service safely.
- Minimize the attack surface: every extra exposed service is more to secure.

For the deeper infra details and the **firewall gotchas**, read
`references/infra-hardening.md` and `references/gotchas.md`.

## 8. Dependencies & supply chain

- **Fewer dependencies = smaller attack surface.** Each dep (and its transitive
  deps) is code you run and trust. Sometimes the secure choice is *no* library.
- **Lockfiles** committed; **audit** regularly (`npm audit`, `pip-audit`,
  `cargo audit`, Dependabot/Renovate). Patch known CVEs.
- **Pin and verify** what you pull (image digests, checksums). Be wary of typosquats.

## 9. Privacy & data minimization

- **Collect the least data you can.** Data you don't store can't leak. The most
  secure PII is the PII you never collected.
- Know your obligations (GDPR/CCPA…): lawful basis, deletion/export rights,
  breach notification. Encrypt sensitive data at rest and in transit.
- Have an incident plan: how you detect, contain, notify. Hoping it won't happen
  is not a plan.

---

## The 60-second secure-default checklist

Before shipping/exposing anything, sanity-check:

- [ ] Authorization checked **server-side** on every sensitive action (not just UI)
- [ ] Every data query scoped to its owner/tenant (no IDOR)
- [ ] All user input validated/escaped server-side (no injection, XSS escaped)
- [ ] TLS on everything; no secrets in client or git
- [ ] Rate limits + size/connection caps + timeouts on public endpoints
- [ ] Services run non-root; firewall default-deny; SSH key-only + fail2ban
- [ ] Audit log for sensitive actions, append-only, off the app DB
- [ ] Dependencies locked + audited
- [ ] Only the minimum data collected; PII protected
- [ ] You actually tried to break it (sent a malformed request, changed an id,
      opened a raw socket) — not just clicked the happy path

If a box doesn't apply to this project, say so explicitly — that's a decision, not
an oversight.

---

## 10. Red-team it before you sign off (mandatory final gate)

Hardening tells you what you *built*; red-teaming tells you what an attacker can
*break*. They're different mindsets, and skipping the second is how "secure-looking"
apps ship with holes. **Before giving the final go-live green light, run this phase.**

**Rules of engagement:** only do this against your own app or a system you're
authorized to test. This is an *adversarial review of your own work* — not a license
to attack anything else.

### Switch persona — think like the attacker
Drop the builder's mindset and deliberately play a highly skilled, cynical attacker
whose only goal is to destroy *this specific app*. Assume nothing is clean: every
input is hostile, every user is malicious, every "internal" call can be forged. Read
the code, the API routes, and the client integration with destructive intent — hunt
for what the happy path quietly assumes.

### Attack from each trust level
Ask, concretely, "what's the worst I can do as…":
- an **anonymous** visitor (no login),
- an **authenticated low-privilege** user,
- one **tenant/user reaching for another's** data,
- someone who **stole a token / session / cookie**.

The boundary between these levels is where most real breaches live.

### Walk the usual suspects systematically (OWASP Top 10 + business logic)
Don't freestyle — go down the list so nothing gets skipped:
- **Broken access control / IDOR** — change an id, hit an admin route directly, drop
  the auth header. Does the server still enforce ownership, or just hide the button?
- **Injection** — SQL, command, XSS (stored + reflected), template, headers, and
  **SSRF** (can you make the server fetch internal/localhost/cloud-metadata URLs?).
- **Auth & session** — token forgery, missing expiry/revocation, weak reset flows,
  `alg:none` JWTs, session fixation, CSRF on state-changing requests.
- **Mass assignment / privilege escalation** — send `role`, `is_admin`, `tenant_id`
  in a request body and see if it sticks.
- **File handling** — path traversal, unrestricted upload, and parser exploits on
  uploaded files (the Calibre/ImageMagick/ffmpeg/office-doc class of CVEs).
- **Rate / resource abuse** — no limits = free brute-force, scraping, DoS; unbounded
  payloads/buffers; any action that can stall the whole system.
- **Info disclosure** — verbose errors, stack traces, debug endpoints, secrets in
  responses or logs, too much data returned by a list endpoint.
- **Business-logic abuse** — the stuff scanners miss: negative/oversized quantities,
  replay, out-of-order workflow steps, "free" actions, race conditions, abusing a
  legitimate feature in an unintended way.

### Actually attempt it — don't just theorize
A finding you only imagined is a guess. Send the malformed request, change the id,
open a raw socket, upload the evil file, replay the token — and report what *actually*
happened. (`references/gotchas.md` lists traps that look fine until you poke them.)

### Deliverable — one entry per finding
- **[Attack scenario]** — concretely how you'd break it (e.g. "POST /api/order with
  `qty:-5` to credit the account"; "swap `user_id` to read another tenant's invoices").
- **[Exploitability]** — Low / Medium / High / Critical, weighing how easy it is *and*
  how bad the impact is (who can do it, what they get).
- **[Countermeasure]** — the precise fix that blocks it.

### Then close the loop
Fix the findings, **re-run the attack to confirm the fix actually blocks it** (a fix
you didn't re-test is a hope, not a fix), and update the threat model.

**Sign-off rule:** don't green-light production while any **Critical** or **High**
finding is open. Anything you deliberately leave unfixed must be an *explicit, written
risk-acceptance* — never a silent omission.
