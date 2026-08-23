# Getting Started Source

This is an example raw source document. Ingest it to see the LLM Wiki pattern in action:

```
Ingest example-sources/getting-started.md
```

## About This Wiki

This wiki is maintained by Claude Code using the LLM Wiki pattern described by Andrej Karpathy.

## Example Hardware

**Device:** homelab-server (example)
- Role: NAS + media server + home services host
- OS: Ubuntu 24.04
- Storage: encrypted data partition at /mnt/data (184GB)

## Example Services

**Nextcloud** — self-hosted file sync and share
- Port: 443 (HTTPS via reverse proxy)
- Data path: /mnt/data/nextcloud/
- URL: nextcloud.example.local

**Jellyfin** — open-source media server
- Port: 443 (HTTPS via reverse proxy)
- URL: jellyfin.example.local

**Pi-hole** — DNS-based ad and tracker blocking
- IP: 192.0.2.10  (documentation-reserved TEST-NET-1 range — replace with your real IP)
- Port: 53 (DNS)

**Vaultwarden** — self-hosted Bitwarden-compatible password manager
- Port: 443 (HTTPS via reverse proxy)
- URL: vaultwarden.example.local

## Notes

Replace this file with your own source documents. Once ingested and stored under `pages/`,
sources are immutable — add new source files for updated information rather than editing
existing ones.
