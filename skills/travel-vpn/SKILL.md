---
name: travel-vpn
description: Manage the operator's temporary macOS travel relay between an authorized client and an owned exit host.
---

# Travel VPN

Use `scripts/travel-vpn` from the skill directory. The exit Mac needs
authorized SSH access, Homebrew and an awake host. The client uses curl,
Python 3, networksetup and launchctl. Keep a separate working connection
before stopping or replacing a client that carries the current session.

## Setup and checks

1. Run `diagnose --host <ssh-target>` before changing settings. For the Vault
   helper substitute `--ssh-cmd 'pc-ssh exec <server> --'` for the host option.
2. For an authorized installation use `setup-server --host <ssh-target>` then
   `setup-client`. The client changes system proxies and shell settings.
   Preserve unrelated VPNs, named tunnels and production services.
3. Check `status`, `scutil --proxy` (HTTP and SOCKS enabled) and `speedtest`.
   Compare the direct path and exit upload before attributing slow transfers.
   Use `bench-cf` to compare edges. After a Quick Tunnel restart, `refresh`
   updates a stale hostname. Check for competing proxies or exit nodes
   before changing any other network service.
4. Use `on` and `off` for normal operation. For authorized sharing use
   `share-peer --tailscale-peer <peer>` and privately install on that Mac.
   Delete temporary installers afterward.
5. At the end of the trip use `teardown-client` and
   `teardown-server --host <ssh-target>` from a connection that will survive.

Keep the private directory owner-only and credential files and installers
mode 600. Quote values in sourced settings. Never expose UUIDs, WebSocket
paths, credentials, client or server configs or peer installers.
