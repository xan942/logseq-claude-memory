# logseq-wiki — Claude Operating Instructions

## Vault Paths

```
Vault:   ~/Nextcloud/logseq-wiki/
Wiki:    ~/Nextcloud/logseq-wiki/wiki/
Pages:   ~/Nextcloud/logseq-wiki/pages/
Setup:   ~/Nextcloud/logseq-wiki/setup/
Schema:  ~/Nextcloud/logseq-wiki/schema.md
```

Replace `~/Nextcloud/logseq-wiki/` with your actual vault path if it lives somewhere else.

---

## Operations

All operations are defined as slash commands in `.claude/commands/`. Read `schema.md` at
the start of every operation — it is the authoritative reference for structure, rules, and
format.

| Command | Trigger | What it does |
|---|---|---|
| `/ingest <source>` | `Ingest <path>` | Store a source verbatim in `pages/`, then update affected `wiki/` pages |
| `/ingest-issue <N>` | — | Scoped shortcut for ingesting a GitHub issue |
| `/lint` | `Lint` | Incremental check of dirty `wiki/` pages against schema rules |
| `/full-lint` | `Full Lint` | Unconditional check of every `wiki/` page |
| `/new-project <name>` | — | Scaffold `pages/<project>/` and `wiki/<project>/` for a new project |
| `/new-topic <name>` | — | Scaffold `pages/Learning/<Topic>/` and `wiki/<Topic>/` for a new reference topic |
| `/status` | `Status` | Health dashboard — dirty pages, last lint, last journal entry |

Any question about the wiki's content — not just the operations above — should also start
by reading `wiki/index.md`, per Query Rules in `schema.md`.

---

## Write-back

Write files directly to the local filesystem using your built-in file tools.
No external APIs, services, or network calls are needed or expected.

If you sync this vault (e.g. via Nextcloud), changes propagate to your other devices
automatically. Logseq reflects changes the next time it syncs or the vault is refreshed.

---

## Boundaries

- Only modify files inside `wiki/` unless explicitly asked
- Never modify `schema.md`, `CLAUDE.md`, or `logseq/config.edn` unless explicitly asked
- Files in `pages/` are immutable once written — read them, never edit them (see
  `schema.md` → Mechanical Fixes Are Allowed in Otherwise-Frozen Content for the one
  narrow exception)
- Do not create files outside the vault path
