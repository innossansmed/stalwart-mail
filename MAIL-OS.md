# Mail OS

**Self-hosted, E2E encrypted email server — built on Stalwart Mail.**

Mail OS is a fork of [Stalwart Mail Server](https://github.com/stalwartlabs/mail-server)
by innossans GmbH, customized for sovereign email hosting with end-to-end encryption.

## Architecture

| Component | Role | License |
|-----------|------|---------|
| **Mail OS** (this repo) | Email server (SMTP, IMAP, JMAP) | AGPL-3.0 (Stalwart fork) |
| **BlitzerMail** | E2E encrypted web client (OpenPGP.js) | Proprietary |

## Upstream Tracking

This fork tracks [stalwartlabs/mail-server](https://github.com/stalwartlabs/mail-server)
as upstream. Security patches are merged regularly.

### Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Mirror of upstream `main` — never edit directly |
| `mail-os` | Our custom modifications — all Mail OS work happens here |

### Syncing with Upstream

```bash
# Fetch latest from Stalwart
git fetch upstream

# Update our main mirror
git checkout main
git merge upstream/main
git push origin main

# Merge security patches into mail-os
git checkout mail-os
git merge main
# Resolve conflicts if any
git push origin mail-os
```

### Modification Guidelines

To keep upstream merges clean:

1. **Prefer new files over editing existing ones** — add modules, don't inline-edit
2. **Use feature flags** for Mail OS-specific behavior
3. **Document every divergence** from upstream in this file (see below)
4. **Never rebase mail-os** — merge only, preserve history

## Divergences from Upstream

| Date | Change | Files | Reason |
|------|--------|-------|--------|
| 2026-03-22 | Initial fork | MAIL-OS.md | Mail OS project setup |

## Infrastructure

- **Server:** NixOS (Home Server, Intel Core Ultra 9, 64GB RAM, ZFS/LUKS)
- **MX Relay:** Hetzner VPS (178.104.52.6, dedicated IP, rDNS)
- **DNS:** SPF + DKIM (Ed25519+RSA) + DMARC (reject) + MTA-STS + DANE
- **Encryption:** AES-256 at rest (Stalwart) + LUKS (filesystem) + E2E (BlitzerMail)
- **Monitoring:** Deliverability dashboard, bounce tracking, Telegram alerts

## References

- [ADR-152: Mail OS Architecture](https://github.com/innossans/pew-app-starter/blob/beta/docs/adr/ADR-152-mail-os-self-hosted-email.md)
- [Stalwart Documentation](https://stalw.art/docs)
- [JMAP Protocol (RFC 8620/8621)](https://jmap.io)
- [OpenPGP.js](https://openpgpjs.org)
