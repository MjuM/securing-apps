# Access control — patterns & common bugs

Read this when building authentication, authorization, roles, or multi-tenant
permissions.

## authN vs authZ (keep them separate)
- **Authentication**: proving identity. Sessions, OAuth/OIDC, magic links, passkeys.
- **Authorization**: what that identity may do. Roles, permissions, ownership.
- A request flows: authenticate → load identity → authorize the specific action on
  the specific resource → act.

## Where checks must live
- **Server-side, at the action.** The UI hiding a control is UX, never a security
  boundary. Assume the attacker calls your API directly with a crafted client.
- **Centralize** the authorization decision (a guard/middleware/policy function) so
  the rule lives in one auditable place. Scattered `if (user.role === 'admin')`
  checks drift and one gets forgotten.

## Roles & permissions models (pick the simplest that fits)
- **Role-based (RBAC)**: users have roles; roles grant permissions. Good default.
- **Resource-scoped roles**: roles per team/project/org ("admin of *this* org"),
  not global. Most SaaS needs this.
- **Attribute/relationship-based (ABAC/ReBAC)**: "can edit if owner OR shared-with".
  Reach for it only when RBAC gets awkward.
- Model an explicit **owner** on resources and check ownership for mutations.

## The bugs that actually get exploited
- **IDOR / broken object-level authZ** (OWASP #1): the endpoint checks *you're logged
  in* but not *you own this row*. Mitigation: every fetch/mutation re-checks
  ownership/tenant, server-side, using the session identity — never an id from the
  request as the source of truth.
- **Privilege escalation via mass-assignment**: client sends `{role:"admin"}` in a
  profile update and the server blindly saves it. Mitigation: allow-list updatable
  fields; never bind request bodies straight to privileged columns.
- **Forced browsing**: guessing admin URLs/endpoints. Mitigation: authorize every
  route, including "hidden" ones.
- **JWT pitfalls**: `alg:none`, unverified signature, no expiry, no revocation.
  Verify signature + `exp`; keep a revocation path; don't store secrets in the
  (readable) payload.

## Bearer tokens / capability ids
Any unguessable id that grants access without a further check (API key, reconnect
token, share link) IS the credential. Make it high-entropy, scope it minimally,
give it an expiry, and make it revocable. A 4-character room code is fine to *join
an ephemeral game*; it is not fine to *protect anything that matters*.

## Sessions & passwords
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax/Strict`; rotate session on login and
  on privilege change; absolute + idle timeouts.
- Passwords: hash with `argon2id` (or `bcrypt`/`scrypt`); enforce length over
  complexity; check against breached-password lists; offer MFA for sensitive apps.
- Prefer a vetted provider (OAuth/OIDC, your framework's auth) over hand-rolling.
