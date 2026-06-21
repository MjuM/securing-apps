# Real-world gotchas (things that look fine and aren't)

Hard-won traps. Each one shipped "working" and was quietly insecure or broken.

## Docker publishes ports *around* your firewall (ufw)
Docker writes its own iptables rules. `docker run -p 8191:8191 …` binds to
`0.0.0.0` and is reachable from the internet **even though `ufw` never allowed
8191** — `ufw status` looks clean while the port is wide open. Verify from an
*external* host, not just `ufw status`.
Fixes: publish to localhost only (`-p 127.0.0.1:8191:8191`), or filter in the
`DOCKER-USER` iptables chain. *Seen in the wild:* a FlareSolverr container exposed
publicly as an open proxy this way.

## Mobile browsers force HTTPS — plain HTTP "works on desktop, dies on mobile"
Chrome/Safari (and HTTPS-Only modes) try `https://` first. If your origin only
serves HTTP and the firewall **drops** (not rejects) 443, the phone hangs until
timeout — so it "loads on my PC but not my phone". The symptom (timeout) hides the
cause (no TLS). Fix: serve real HTTPS (a tunnel/cert), don't rely on bare-IP HTTP.

## Default-deny firewalls DROP, so wrong-port attempts time out (not refuse)
With `ufw` default-deny, a connection to a closed port gets no RST — it hangs.
"It just spins forever" frequently means "that port is firewalled", not "the
server is down". Test the *right* port before debugging the app.

## Escaping the obvious field but not the obscure one (XSS)
You remember to escape the username and forget the avatar/emoji/status/bio field
that also gets `innerHTML`'d. Attackers go for the field you forgot. Sanitize at
the source AND escape on every render path. Don't trust that "this field is just an
emoji" — the client can send anything.

## Trusting the client for game/business rules
If the browser decides who won, what a card is, or whether an action is allowed, a
modified client cheats freely. Make the **server authoritative**: it holds the
state and the rules; the client sends *intents* and renders *results*. Also send
each client only the data it's allowed to see (private hands, other users' fields).

## Hand-rolled protocol parsers with no size limits = free DoS
Accumulating incoming bytes (WebSocket frames, multipart, etc.) without a cap lets
one client grow your buffers until OOM. Always cap frame/message/buffer size and
close offenders. Same for "unbounded list per user" — cap it.

## A turn/step that waits on a human can freeze forever
Anything blocking on a peer/user action needs a timeout + safe default. *Seen in
the wild:* a turn-based game stalled a whole room when one player disconnected on
their turn — fix was a turn timeout that auto-plays a default so the game proceeds.

## In-memory state means a crash wipes everything
Single-process, state-in-RAM is simple but a crash (or deploy) loses all live
state, and you can't scale to a second instance. Fine for ephemeral things; for
anything that must survive, persist it (DB/Redis) or use a platform that does
(e.g., Durable Objects). Decide this on purpose, not by accident.

## Secrets in git history persist after deletion
Removing a committed secret in a later commit doesn't remove it from history (and
it may already be scraped). Rotate the secret, then scrub history if needed.

## "Internal" traffic isn't automatically safe
Plaintext between services, an unauthenticated internal admin panel, a DB reachable
on the LAN — all get popped after any foothold. Encrypt and authenticate internal
hops too; don't treat the network perimeter as the only wall.
