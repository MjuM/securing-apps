# Infrastructure hardening (servers, containers, network)

Read this when deploying to a VPS/server, setting up systemd services, Docker, a
firewall, a reverse proxy, or SSH.

## Run as least privilege
- **Never run app services as root.** A remote-code-execution bug then = whole
  machine. Use a dedicated unprivileged user.
- **systemd** sandboxing (cheap, high value):
  ```ini
  [Service]
  DynamicUser=yes            # transient unprivileged user, no manual useradd
  NoNewPrivileges=yes
  ProtectSystem=strict       # filesystem read-only except declared paths
  ProtectHome=yes
  PrivateTmp=yes
  PrivateDevices=yes
  RestrictAddressFamilies=AF_INET AF_INET6
  MemoryMax=512M             # cap blast radius of a memory-DoS
  TasksMax=256
  ```
- **Containers**: non-root `USER`, `--read-only` rootfs + tmpfs for writable paths,
  `--cap-drop=ALL` then add back only what's needed, resource limits
  (`--memory`, `--pids-limit`), don't mount the Docker socket into containers.

## Firewall
- **Default-deny inbound**, allow only required ports. `ufw default deny incoming`.
- **Audit reality vs intent**: `ss -tlnp` shows what's actually listening and on
  which interface. Compare against your firewall allow-list — they often disagree.
- Bind internal services to `127.0.0.1` so the firewall isn't the only thing
  standing between them and the internet.

## SSH
- `PasswordAuthentication no` (key-only), `PermitRootLogin prohibit-password`
  (or `no` + a sudo user). Put it in `/etc/ssh/sshd_config.d/` as a drop-in.
- **Verify your key works before disabling passwords** (don't lock yourself out),
  then `sshd -t` and reload.
- `fail2ban` to throttle brute-force. Keep the host patched
  (`unattended-upgrades`).

## Reverse proxy & TLS termination
- Put nginx/Caddy in front; terminate TLS there; add security headers; proxy to
  localhost-bound services. For WebSockets set the upgrade headers:
  ```nginx
  location /ws {
    proxy_pass http://127.0.0.1:PORT;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  # so the app sees the real IP
  }
  ```
- Behind a proxy/CDN the socket IP is the proxy. Read the **real** client IP from
  `X-Forwarded-For` (and only trust it from your proxy) for rate-limiting/logging.

## Exposing a localhost service safely
- **Tunnels** (Cloudflare Tunnel, Tailscale Funnel): valid TLS, no inbound port to
  open, origin IP hidden, DDoS/WAF in front. Often safer than opening 443 yourself.
- Whatever you expose, that hostname/IP is now attack surface — keep the list short.

## Backups & recovery
- If state matters, back it up and **test restoring**. An untested backup is a
  guess. For ephemeral/stateless services, document that losing state is acceptable.
