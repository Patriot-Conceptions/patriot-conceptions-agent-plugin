---
name: pc-ssh
description: Find, verify or administer an authorized Patriot Conceptions host using SSH over Tailscale and Zoho Vault.
---

# PC SSH

Use the bundled `scripts/pc-ssh` with `zv`, Python 3, SSH and ssh-keygen.
Keep connection details and keys in Zoho Vault. If locked or signed out,
the operator runs `zv login --dc us` and `zv unlock` interactively.
Never request or capture the master password.

- `list [query]` finds servers without downloading keys. Resolve exactly one
  record. For ambiguity show only non-secret names and SSH URLs.
- `check <host>` verifies the remote identity, especially after rotation.
  Use `exec <host> -- <command> [args...]` within the authorized scope.
  Use `connect <host>` only for a requested interactive session.
  Verify the actual result separately from authentication.
- Preserve host-key checks, public-key-only authentication and
  `IdentitiesOnly=yes`. Keep the validated key in the helper's temporary
  directory (mode 700) until automatic cleanup. Never disclose or persist
  keys, passwords, tokens, cookies, attachments or exports.
- For an authorized rotation update the existing record ending in
  `Remote SSH key`, with SSH user, `ssh://user@host`, tags `ssh,remote`
  plus the host tag and one private-key attachment. Recheck the user,
  hostname and home directory.

Never use `zv get --not-safe`. This helper supports public-key authentication only.
