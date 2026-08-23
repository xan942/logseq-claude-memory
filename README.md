# logseq-wiki

A self-hosted, private knowledge base where Claude Code maintains the content and Logseq
provides the human interface — no cloud services, no data leaving your network.

Inspired by [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

---

## Architecture

```
You curate sources
       ↓
Claude Code — reads sources, writes wiki/ pages directly to disk
       ↓
~/Nextcloud/logseq-wiki/wiki/   ← local filesystem (stays on your device)
       ↓
Nextcloud desktop client — syncs to your self-hosted Nextcloud server
       ↓
All your devices — same wiki available everywhere via Nextcloud
       ↓
Logseq — visual interface for reading and editing the wiki on any device
```

**Nothing leaves your network.** Claude writes files locally. Nextcloud syncs them to your
own server. Logseq reads them on any device.

Optional: private GitHub repo for off-site backup (see `setup/github-backup.md`).

---

## The LLM Wiki Pattern

Instead of pasting context into every Claude session, the wiki compounds over time.
Claude actively maintains it — it doesn't just read from it.

### Three Layers

| Layer | What it is | Who maintains it |
|---|---|---|
| **Sources** | Verbatim external material in `pages/`, plus live implementation notes Claude maintains in `setup/` | You (`pages/`) and Claude (`setup/`) |
| **Wiki** | Structured, synthesized markdown pages in `wiki/` | Claude |
| **Schema** | Structure and rules defined in `schema.md` | You (initially) |

### Operations

| Operation | Trigger | What Claude does |
|---|---|---|
| **Ingest** | `Ingest <path>` | Stores the source verbatim in `pages/`, then updates relevant `wiki/` pages and indexes |
| **Query** | Any question | Reads `wiki/index.md` and relevant pages, answers, optionally files new pages |
| **Lint** | `Lint` / `Full Lint` | Flags ghost links, contradictions, orphans, and stale entries |
| **New Project / New Topic** | `/new-project`, `/new-topic` | Scaffolds the directory structure for a new project or reference topic |
| **Status** | `/status` | Health dashboard — dirty pages, last lint, last journal entry |

See `schema.md` for the full rules behind each operation, and `.claude/commands/` for how
each is implemented as a slash command.

---

## Quickstart

### 1. Clone into your Nextcloud folder

```bash
# Clone directly into your Nextcloud sync directory so Nextcloud picks it up immediately
git clone https://github.com/xan942/logseq-wiki ~/Nextcloud/logseq-wiki
cd ~/Nextcloud/logseq-wiki
```

If your vault lives somewhere other than `~/Nextcloud/logseq-wiki/`, update the paths in
`CLAUDE.md` to match.

### 2. Open as a Logseq vault

In Logseq: **Add a graph** → point it at `~/Nextcloud/logseq-wiki/`

Logseq reads from `wiki/` (configured in `logseq/config.edn`) and the wiki pages appear
in the graph view. You can browse, edit, and add `[[links]]` like any Logseq vault.

### 3. First ingest

Open Claude Code in the vault directory:

```bash
cd ~/Nextcloud/logseq-wiki
claude
```

Then type:
```
Ingest example-sources/getting-started.md
```

Claude reads `schema.md`, stores the source verbatim under `pages/`, writes new pages into
`wiki/`, and updates the relevant index files. Nextcloud syncs the changes to your other
devices automatically.

---

## Repository Structure

```
logseq-wiki/
├── CLAUDE.md                  # Claude's operating instructions
├── schema.md                  # Wiki structure, ingest rules, lint rules — the one file you edit
├── .claude/
│   └── commands/               # Slash command definitions: /ingest, /lint, /new-project, etc.
├── logseq/
│   └── config.edn             # Logseq vault configuration
├── setup/
│   ├── guide.md                 # Full setup and usage walkthrough
│   ├── nextcloud-sync.md      # Nextcloud setup and conflict handling
│   └── github-backup.md       # Optional: private repo off-site backup
├── example-sources/            # Example raw input to test your first Ingest
│   └── getting-started.md
├── pages/                     # Logseq's native pages dir — also holds verbatim ingested sources
│   └── contents.md            # Logseq sidebar — comprehensive table of contents
└── wiki/                      # LLM-maintained knowledge base — Claude writes here
    └── index.md               # Auto-maintained master index
```

---

## Privacy Model

| Data | Where it lives |
|---|---|
| Wiki pages | Local disk + your Nextcloud server |
| Source documents | Local disk + your Nextcloud server |
| Schema and config | Local disk + your Nextcloud server |
| Claude conversations | Local only (Claude Code runs locally) |
| Optional backup | Private GitHub repo (your account, opt-in) |

No telemetry, no third-party sync services, no API keys required to run the wiki.
