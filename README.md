# Uptime Kuma Compose App

The Uptime Kuma monitor: add HTTP, ping, or port monitors for your services and keep history across restarts in `./data`. A good test of a real stateful app with setup-on-first-visit.

## Try it

1. Copy `.env.example` to `.env`.
2. Start it with `compose up -d` (or `podman compose up -d`) and open http://localhost:8084 (or your `PORT_UI`).
3. Create the admin account on first visit, then add a monitor for any public website (for example `https://example.com`).
4. Restart the app (`compose restart`) and confirm the monitors and history survived (state lives in `./data`).

## Troubleshooting

Restart loop with `chown: changing ownership of '/app/data...':
Operation not permitted` means the container did not start as root. The
entrypoint script runs under `set -e` and chowns `/app/data` before
anything else, so a non-root start dies immediately and `unless-stopped`
restarts it forever. Check your setup for anything that forces a non-root
user (`user:` in a compose override, a non-root user namespace, or a
hardened daemon default) and remove it: this image must start as root
and drops privileges to its own user itself (tunable via `PUID`/`PGID`).

## Credits

App icon and artwork belong to the [Uptime Kuma project](https://github.com/louislam/uptime-kuma). Uptime Kuma itself is free software under the [MIT License](https://github.com/louislam/uptime-kuma/blob/master/LICENSE).
