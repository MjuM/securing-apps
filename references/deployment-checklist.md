# Pre-launch deployment checklist

Run this gate before exposing anything to the internet. It's ordered by how often
each item actually causes incidents. Check the box or write down why it doesn't
apply — "N/A because no accounts" is a valid, deliberate answer.

## Identity & access
- [ ] AuthN uses a vetted mechanism (provider/framework), not hand-rolled crypto.
- [ ] AuthZ enforced server-side on **every** sensitive endpoint.
- [ ] Object-level checks: users can only access resources they own/are members of
      (tried changing an id to someone else's — got denied).
- [ ] No mass-assignment of privileged fields (role, tenant, isAdmin).
- [ ] Tokens/cookies: scoped, expiring, revocable; cookies HttpOnly+Secure+SameSite.

## Data
- [ ] Every query scoped by tenant/owner; ideally DB-enforced (RLS).
- [ ] Clients receive only fields they're allowed to see.
- [ ] PII minimized; sensitive data encrypted at rest + in transit.
- [ ] Backups exist and a restore has been tested (or state is intentionally
      disposable).

## Input & output
- [ ] All input validated server-side (type/length/range/allow-list).
- [ ] SQL parameterized; no string-built queries.
- [ ] Output escaped/sanitized for its context (HTML/attr/JS/URL); CSP set.
- [ ] No user input shelled out / used to build outbound URLs without an allow-list.
- [ ] Security headers: HSTS, X-Content-Type-Options, Referrer-Policy, CSP.

## Transport & secrets
- [ ] TLS on web, WS (wss), and DB connections.
- [ ] No secrets in client code or git; `.env` gitignored; secret scanner on.
- [ ] Any leaked secret rotated.

## Abuse & availability
- [ ] Rate limits on auth, signup, and expensive/creation endpoints.
- [ ] Request/message/upload size caps; connection caps; timeouts on external calls.
- [ ] Brute-force protection (lockout/fail2ban); CDN/WAF in front of public origin.
- [ ] No unbounded buffers/lists; no step that can stall forever on a missing actor.

## Infrastructure
- [ ] Services run as non-root, least-privilege (systemd sandbox / non-root container).
- [ ] Firewall default-deny; only needed ports open; `ss -tlnp` audited vs intent.
- [ ] Verified Docker/other tooling isn't publishing ports around the firewall
      (checked from an external host).
- [ ] SSH key-only + fail2ban; host auto-patching on.
- [ ] Internal services bound to localhost / behind the reverse proxy or tunnel.

## Logging & monitoring
- [ ] Security-relevant events audited (who/what/when/where), append-only, off the
      app DB, queryable.
- [ ] Audit logs don't contain secrets/PII.
- [ ] You'd find out if something broke or was abused (alerts/metrics).

## Supply chain
- [ ] Lockfiles committed; dependency audit clean; CVE-patching process in place.

## Final
- [ ] You actively tried to break it: malformed request, tampered id, raw socket,
      oversized payload, missing auth — not just the happy path.
