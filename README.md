# securing-apps — a security hardening skill

A practical, reusable **security playbook for any application or project** —
packaged as a [Claude](https://claude.com/claude-code) *skill* so it can be
applied whenever you start, deploy, or review a project.

It's not a checklist of buzzwords: each item explains *why* it matters and gives
the secure default, scaled to the stakes of the project (a static page needs
almost none of this; a multi-tenant SaaS needs all of it).

## What it covers

- **Authentication & authorization** — authN vs authZ, RBAC, least privilege,
  server-side enforcement, the bugs that actually get exploited (IDOR, mass
  assignment, JWT pitfalls)
- **Multi-tenant data isolation** — per-tenant scoping, Row-Level Security,
  field-level privacy
- **Input handling & injection** — XSS, SQLi, command/path/SSRF, validate + escape
- **Secrets & transport** — TLS/WSS everywhere, no secrets in client or git
- **Audit logging** — who/what/when/where, append-only, separate from app data
- **Abuse, rate-limiting & availability** — limits, caps, timeouts, brute-force, DDoS
- **Infrastructure hardening** — non-root services, systemd sandbox, firewall,
  SSH, reverse proxy, tunnels
- **Dependencies & supply chain**, **privacy & data minimization**
- A **60-second secure-default checklist** and a full **pre-launch deployment
  checklist**
- A **real-world gotchas** file (Docker bypassing the firewall, mobile forcing
  HTTPS, trusting the client, unbounded parsers, …)

## Structure

```
securing-apps/
├── SKILL.md                          # the playbook (start here)
└── references/
    ├── access-control.md             # authN/authZ patterns & exploited bugs
    ├── infra-hardening.md            # servers, containers, firewall, SSH, proxy
    ├── deployment-checklist.md       # the pre-launch gate
    └── gotchas.md                    # traps that look fine and aren't
```

## Use it as a Claude skill

Copy the `securing-apps/` folder into your skills directory (e.g.
`~/.claude/skills/securing-apps/`). Claude will consult it automatically when you
start a project, deploy, expose a service, build auth, or ask "is this secure?".

You can also just read it as a human checklist — it stands on its own.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, harden everything.
