# Wiki Schema

Claude reads this file on every Ingest, Query, and Lint operation.
Edit this file to change how the wiki is structured and what rules Claude enforces.

Operations are invoked as slash commands defined in `.claude/commands/` — see `/ingest`, `/ingest-issue`, `/lint`, `/full-lint`, `/new-project`, `/new-topic`, `/status`.

The examples throughout this file (`homelab`, `workstation`, `Networking`, `coursework`) are
illustrative placeholders showing the pattern in action. Replace them with your own projects
and topics — the schema itself (directory layout, naming rules, ingest/lint mechanics) is what
you're adopting; the example names are not.

---
- ## Wiki Structure
  
  `wiki/` is Logseq's configured pages directory (set via `:pages-directory "wiki"` in
  `logseq/config.edn`). `pages/` is Logseq's hardcoded native default — it auto-creates
  and manages this directory regardless of config. Three directories coexist as source
  material feeding `wiki/`: `pages/` holds verbatim **external** source material (ingested
  documents, GitHub issues, course notes); `setup/` holds **live** Claude-authored source
  material (implementation plans, current config/source-code snapshots, reasoning) for
  work Claude itself builds or maintains; `wiki/` holds the synthesized knowledge base
  derived from both.
  
  The key difference between the two source directories: `pages/` files are immutable
  snapshots of something that already existed elsewhere (frozen once written); `setup/`
  files describe something Claude is actively building or maintaining, so they're kept
  up to date as that thing changes — see "Setup / Plans" below. Contents/index files are
  a standing exception to both directories' write rules — see "ToC / Index Pages — Live
  Exception" below.
  
  ```
  vault/
  ├── pages/        ← Logseq native default AND verbatim source storage
  │   ├── contents.md           # Logseq sidebar — hardcoded to pages/contents.md
  │   │                           Comprehensive TOC for wiki + sources. Always edit here.
  │   ├── homelab/               # Example project — verbatim sources
  │   │   ├── homelab-contents.md # Index of all homelab source files
  │   │   ├── homelab-overview.md # Project overview (verbatim)
  │   │   ├── homelab-guide.md   # Full build guide
  │   │   ├── changelog.md      # GitHub issue timeline
  │   │   ├── configs/          # Config snapshots
  │   │   └── issues/           # Verbatim GitHub issue exports (homelab - Issue N.md)
  │   ├── workstation/          # Example project — verbatim sources
  │   │   ├── workstation-contents.md
  │   │   └── workstation-overview.md
  │   └── Learning/              # Course notes and reference material (verbatim)
  │       ├── coursework/        # Example course-tied source material
  │       └── Networking/       # Networking reference sources (one subdir per topic)
  │           ├── networking-contents.md
  │           └── Subnetting/   # e.g. subnet-notes.md
  ├── journals/     ← Logseq daily journals — Claude's activity log
  │                   One file per day: YYYY_MM_DD.md (Logseq-managed)
  ├── setup/        ← LIVE source material: implementation plans, current config/source-code
  │                   snapshots, and reasoning for anything Claude builds or maintains.
  │                   Naming: <project>-<topic>.md (e.g. workstation-dotfiles-setup.md)
  │                   Each file must include a `**Wiki page:** [[basename]]` line at the top.
  │                   Kept up to date in place as the underlying implementation evolves.
  │                   Indexed by basename only.
  └── wiki/         ← Logseq configured pages directory AND Claude's knowledge base
    ├── index.md              # Master index — links to all sections
    ├── homelab/              # Example project knowledge base
    │   ├── homelab-index.md  # Project index (auto-maintained)
    │   ├── hardware/         # Physical device specs, storage, network
    │   ├── services/         # Running services: ports, config paths, dependencies
    │   ├── configs/          # Canonical config snapshots
    │   ├── issues/           # Resolved incidents and troubleshooting notes
    │   └── desktop/          # Desktop environment config, if applicable
    ├── workstation/          # Example project knowledge base
    │   ├── workstation-index.md
    │   └── dotfiles/         # A pipeline's hub + its promoted deep-dives — see "Pipelines" below
    │       ├── workstation-dotfiles.md            # hub
    │       └── workstation-dotfiles-<topic>.md    # promoted deep-dive, one per resolved topic
    ├── learning/             # Course-tied notes (organised by course)
    │   └── coursework/
    └── Networking/           # Topic-based reference knowledge (not project-tied)
        ├── networking-index.md  # Index for all networking topics
        ├── Subnetting/       # IP addressing, CIDR, subnet masks
        ├── DNS/              # DNS concepts, resolution, record types
        └── <Topic>/          # Add a new subdir per topic as needed
  ```
  
  This tree is illustrative, not exhaustive — add as many projects and topics under `pages/`
  and `wiki/` as your use case needs, following the same pattern.
  
  Adapt `wiki/` categories as needed. The schema is the only file to edit to change how Claude
  organizes knowledge.
- ### ToC / Index Pages — Live Exception
  
  Every source and wiki directory carries an index/table-of-contents file: `pages/contents.md`,
  each project's `pages/<project>/<project>-contents.md` (and nested
  `pages/Learning/<Topic>/<topic>-contents.md`), the root `wiki/index.md`, and each project's
  `wiki/<project>/<project>-index.md` (or `wiki/<Topic>/<topic>-index.md`). These are **always
  live** — updated in place every time a file is added anywhere under the section they cover,
  regardless of the write rule that otherwise governs their directory.
- This is the one exception to "`pages/` files are read-only once written — reserve edits for
  contents.md index files": a `-contents.md` file is pure navigation, not source content, so it's
  maintained continuously instead of frozen at creation.
- `wiki/index.md` and `<project>-index.md` files were already covered by the general "existing
  pages — treat as live documents" rule (see Ingest Rules → Step 2 → Existing pages — treat as
  live documents) — named explicitly here for symmetry with their `pages/` counterparts, and so
  Lint treats them like any other page (dirty/`Linted:` tracking still applies).
- Apply Directory-Mirrored Nesting (tab-nesting) when a contents/index file lists entries across
  subdirectories, same as any other directory listing.
- "After Every Ingest" (below) already requires updating these files on every new source/page —
  this section formalizes *why* that's allowed even though `pages/` in general is not.
- ### Bulleted Blocks Required in Contents/Index Files
  
  Every section in `pages/contents.md`, a `<project>-contents.md`, `wiki/index.md`, or a
  `<project>-index.md` must be a real bulleted block.
- Write every section as `- ## Section` (a Logseq block, with the leading `-`) so it can be
  collapsed and its content nested under it — the point of these files being tab-nested ToCs.
- Put each section's body (table, prose, or child bullets) at the header's tab depth + 2 spaces
  so collapsing the header folds everything under it.
- This is distinct from Directory-Mirrored Nesting (below): that rule governs *when* to add
  nesting depth to mirror a real directory tree; this rule governs *how* to write any heading in
  a contents/index file regardless of nesting depth.
- **Table columns:** use `| File | Description |` (two columns) for every `<project>-contents.md`/`<topic>-contents.md` table. Add a third `Added` column only if you find it useful — don't mix the variant across files in the same vault.
- ### Adding a New Project
  
  1. Create `pages/<project>/` with a `<project>-contents.md` index file
  2. Add `wiki/<project>/` with a `<project>-index.md` master index page
  3. Add entries to `pages/contents.md` (Logseq sidebar) under both Sources and Wiki sections
  4. Add an entry to `wiki/index.md`
  
  (`/new-project` automates this — see `.claude/commands/new-project.md`.)
- ### Adding a New Topic Area (reference, not project-tied)
  
  Use this when the source is general reference material — not tied to a specific project or course (e.g. a Wikipedia article, RFC, or textbook chapter on a standalone topic).
  
  1. Create `pages/Learning/<Topic>/` (or `pages/<Topic>/` if not learning material) with a `<topic>-contents.md` index
  2. Add `wiki/<Topic>/` with a `<topic>-index.md` master index page
  3. Add synthesized pages under `wiki/<Topic>/<Subtopic>/<name>.md` — create the subtopic subdirectory as needed
  4. Add the new topic section to `pages/contents.md` under both Wiki and Sources
  5. Add an entry to `wiki/index.md`
  
  (`/new-topic` automates this — see `.claude/commands/new-topic.md`.)
  
  **Topic vs. Subtopic convention:**  
  `wiki/Networking/` is the **topic** (broad domain). `wiki/Networking/Subnetting/` is the **subtopic** (specific concept area within that domain). Individual pages live in the subtopic directory.
  
  ---
- ## Logseq Naming & Link Rules
  
  **This is the most critical section.** Using the wrong link format creates ghost pages — Logseq silently creates a new empty page for any `[[link]]` target that does not match an existing page name. Ghost pages pollute the graph and break navigation.
- ### Page Name by Directory
  
  | Directory | Page name rule | Example file | Correct link |
  |---|---|---|---|
  | `wiki/<subdir>/file.md` | Bare filename only (directory path ignored) | `wiki/homelab/services/nextcloud.md` | `[[nextcloud]]` |
  | `wiki/file.md` (direct) | Bare filename only | `wiki/index.md` | `[[index]]` |
  | `pages/file.md` | Bare filename only | `pages/contents.md` | `[[contents]]` |
  | `pages/<any depth>/file.md` | Bare filename only (all depth ignored) | `pages/homelab/homelab-guide.md` | `[[homelab-guide]]` |
  | `pages/<project>/<project>-contents.md` | Bare filename only | `pages/homelab/homelab-contents.md` | `[[homelab-contents]]` |
  | `pages/homelab/issues/homelab - Issue N.md` | Bare filename only | `pages/homelab/issues/homelab - Issue 1.md` | `[[homelab - Issue 1]]` |
  | `setup/file.md` | Bare filename only | `setup/nextcloud-sync.md` | `[[nextcloud-sync]]` |
  | `journals/YYYY_MM_DD.md` | Journal title format (set in `logseq/config.edn`) | `journals/2026_05_14.md` | `[[2026-05-14]]` (requires `:journal/page-title-format "yyyy-MM-dd"`) |
- ### Ghost-Producing Anti-Patterns
  
  Every wiki/ file must use the Correct Form column exclusively — these link forms **always**
  create ghost pages:
  
  | Anti-pattern | Ghost created | Correct form |
  |---|---|---|
  | `[[pages/homelab-guide]]` | `pages/homelab-guide` | `[[homelab-guide]]` |
  | `[[pages/homelab/homelab-contents]]` | `pages/homelab/homelab-contents` | `[[homelab-contents]]` |
  | `[[wiki/index]]` | `wiki/index` | `[[index]]` |
  | `[[wiki/lint-2026-05-02]]` | `wiki/lint-2026-05-02` | `[[lint-2026-05-02]]` |
  | `[[wiki/homelab/index]]` | `wiki/homelab/index` | `[[homelab-index]]` (basename of `wiki/homelab/homelab-index.md`) |
  | `[[wiki/homelab/services/nextcloud]]` | `wiki/homelab/services/nextcloud` | `[[nextcloud]]` |
  | `[[wiki/homelab/services/nextcloud.md]]` | page with `.md` suffix | `[[nextcloud]]` |
  | `[[homelab - Issue 1.md]]` | page with `.md` suffix | `[[homelab - Issue 1]]` |
- ### Logseq Property Syntax — Use Bold Key-Value Instead
  
  `property::` syntax (e.g. `tags::`, `date-created::`, `status::`, `title::`) creates Logseq property namespace pages and tag nodes visible in the graph. These appear as ghost nodes unconnected to real content.
  
  Use bold key-value format in any `wiki/` file: `**Tags:** homelab  **Created:** 2026-01-01`. Replace these forms this way:
- `tags:: homelab, issue` → creates tag pages `homelab`, `issue`, `tags`
- `date-created:: 2026-01-01` → creates property node `date-created`
- `title:: My Page Title` → **overrides the page identity** — the page becomes registered under the title text, not its filename, breaking all `[[filename]]` links to it
  
  **Exception:** `collapsed:: true` is a Logseq built-in UI property (controls a block's default fold state) — it does not create a property page or tag node like user-defined properties do. It is allowed anywhere in `wiki/` files, most commonly on directory-group and long-content bullets under the Directory-Mirrored Nesting rules below.
- ### Asterisk Emphasis — Avoid Stray Single Asterisks
  
  A single `*word*` renders as italic — with a Logseq color change on top — which is fine and often useful for deliberate short emphasis, as long as the two asterisks are a matched, adjacent pair. The failure mode is using a bare `*` for something else in the same line, most commonly as a multiplication symbol in a formula (e.g. `2*i+1`). That stray asterisk pairs unpredictably with the *next* stray asterisk later in the paragraph, silently italicizing (and recoloring) a large unintended span of text.
- Never use `*` for multiplication or as a literal character in prose. Write `2i+1` (drop the symbol entirely) or wrap the whole expression in backticks — `` `2*i+1` `` — since code spans are not parsed for emphasis at all and are always safe.
- Before publishing a page with many short `*emphasis*` spans (e.g. a Q&A-style page with per-word emphasis throughout), scan for unpaired asterisks: strip every `**bold**` pair first, then confirm the count of remaining single `*` characters outside code spans and fenced code blocks is even (zero is fine too) — an odd count means one is unpaired and something downstream is being italicized unintentionally.
- ### Bare `#` — Any Character Run Becomes a Ghost Tag
  
  Logseq treats a `#` immediately followed by a non-whitespace character as the start of a tag, and consumes every following non-whitespace character as the tag name — however nonsensical the result. This fires on far more than GitHub-issue-style `#4`/`#21` numbers: `C#` creates a ghost page from whatever follows the `#` up to the next space (e.g. `(C, C++, Java, C#)` creates ghost page `)`, since `)` is the only character between the `#` and the next whitespace); `Assignment #2` creates ghost page `2`; `Learning Outcomes #7 and #8` creates ghost pages `7` and `8`; `ticket #13` creates ghost page `13`.
- **Exempt:** a `#` inside a fenced code block, an inline code span (`` `...` ``), or a markdown link destination (`](url)` or `](#anchor)`, including a bare `https://...#fragment` URL not wrapped in `[]()`) — Logseq does not tag-parse any of these. A leading `#`/`##`/`###` etc. followed by a space at the very start of a block (a heading marker) is also exempt — it's markdown heading syntax, not a tag.
- **Not exempt:** everywhere else a literal `#` appears in prose — inside parentheses, at the end of a language name (`C#`), in an ordinal/count reference (`#7`, `#13`), anywhere mid-sentence. If in doubt, wrap it in backticks.
- When writing or ingesting content — including verbatim `pages/` sources — proactively backtick-wrap any literal `#` that isn't a heading marker (`` `C#` ``, `` `#7` ``) at write time, rather than relying on a later lint pass to catch it.
- To scan for this rule vault-wide: mask out fenced code blocks, inline code spans, and markdown link destinations/bare URLs first (replacing matched characters with spaces while preserving line breaks, so line numbers stay meaningful), then flag every remaining `#` immediately followed by a non-whitespace character that isn't a leading heading marker. Run this scan across `pages/`, `wiki/`, `setup/`, and `journals/` together — ghost-tag pollution isn't confined to `wiki/` pages, so this check should not be limited to the normal incremental dirty-page lint scope (see "Determining Lint Scope" below).
- ### No Pipe-Aliasing — `[[page]]` Only
  
  This vault does not use Logseq's `[[page|display text]]` pipe-alias syntax. Always link with the bare basename only — `[[workstation-hardware]]`, never `[[workstation-hardware|My Laptop]]`. If a link needs different display text, write it in the surrounding prose instead of inside the brackets.
  
  ---
- ## Page Format
- ### Source pages (`pages/`)
  
  Every file written to `pages/` during ingest must include this header at the top (added on first write and left unchanged thereafter):
  
  ```markdown
  # <Actual Source Title>
  
  **Type:** Source
  **Project:** homelab | workstation | Learning/coursework | Learning/Networking | (add new values here as topics expand)
  **Added:** YYYY-MM-DD
  **Description:** One sentence.
  ```
  
  One H1 line only — the real title of the source, not a placeholder label. Writing a second literal `# Source Link` (or any other second H1) as if it were a field label creates a malformed multi-H1 header. If a source has an original URL worth recording, add it as a bold field instead: `**Source URL:** <url>`.
- ### Synthesized pages (`wiki/`)
  
  Every `wiki/` page must include this frontmatter block at the top:
  
  ```markdown
  # Page Title
  
  **Last updated:** HH:MM YYYY-MM-DD
  **Summary:** One sentence describing what this page covers.
  **Related:** [[page]], [[page]]
  **Source:** [[source-basename]]
  **Linted:** HH:MM YYYY-MM-DD
  
  ---
  
  [body content]
  ```
  
  Field rules:
- `**Parent Index:**` / `**Sub-Indices:**` — index pages only (`wiki/index.md`, any `<project>-index.md`/`<topic>-index.md`). Every project/topic index page carries `**Parent Index:** [[index]]` pointing back to the root; the root `wiki/index.md` itself instead carries `**Sub-Indices:** [[page]], [[page]], ...` listing every child index. Ordinary (non-index) pages carry neither field. See "`**Related:**` on Index / Contents Pages" below for how these interact with `**Related:**`.
- `**Source:**` — bare-basename link(s) to the `pages/` and/or `setup/` file(s) this page was synthesized from. Omit on index pages and pages synthesized from many unrelated sources. Pages backed by a live `setup/` file should keep this link even after initial creation — it's how a future editor finds the fuller detail behind the page.
- `**Linted:**` — timestamp of the last lint check on this page. Set to `never` on new pages; updated to `HH:MM YYYY-MM-DD` by each lint run that checks this page. If absent, treated as `never`.
- Optionally add one of the following immediately after `**Linted:**` to indicate why the page was last changed:
	- `**New Page:** Lint Rec.` — page was created to resolve a lint finding
	- `**Edited:** Lint Rec.` — page was last edited to resolve a lint finding
- Optionally add `**Lint Relevant Pages:** [[page]], [[page]]` — other wiki pages that lint should re-check whenever this page is dirty (e.g. a service page and its companion config page).
- ### `**Related:**` on Index / Contents Pages — Unique Cross-References Only
  
  An index page (`wiki/index.md`, any `<project>-index.md` or `<topic>-index.md`) or a source contents page already carries the page's real cross-reference structure in dedicated fields and body tables: `**Parent Index:**` names its parent, `**Sub-Indices:**` (root `wiki/index.md` only) names its children, and its own body (Chapters/Pages/Sources tables, Related Projects tables, etc.) already links every page it indexes. Limit `**Related:**` to content not already carried by one of those:
- Keep the `**Parent Index:**` target out of `**Related:**` (e.g. `**Related:** [[index]]` on a project index is pure duplication — drop it).
- Keep the root index's `**Sub-Indices:**` list out of its own `**Related:**` field — if the root `wiki/index.md` has nothing to say beyond its child-index list, omit `**Related:**` entirely and keep only `**Sub-Indices:**`.
- Keep `**Related:**` free of pages the index's own body already lists (a chapter table, a Pages/Sources section, a Related Projects table, etc.) — if every entry in `**Related:**` is already linked somewhere in the page body, omit the field entirely rather than mirror the body.
- Reserve `**Related:**` for a genuinely distinct cross-reference the page's `Parent Index`/`Sub-Indices`/body do not already surface — e.g. a `workstation-index` linking to `homelab-index` is legitimate if workstation's own body never otherwise mentions the homelab, so the link adds real information.
- This is a specialization of the general rule that `**Related:**` exists to point readers to connected pages *not already obvious from the body* — index pages just hit that redundancy far more often, since nearly everything they touch is already enumerated in their own tables.
- ### Page-Level Backlog
  
  Deferred/open items for a specific project or topic live on that project's own `wiki/` or `setup/` page, in a `## Backlog` section — not in `journals/`. This keeps a page's outstanding work visible wherever someone is already reading about that project, instead of scattered across daily journal entries that require searching to reassemble.
- Add a `## Backlog` section to the page (its own top-level section, not nested under another heading) the first time that project/topic has an open item. Use plain `- [ ] Item — reason/context` bullets, same format as the journal Backlog entry type below.
- If a page already has an equivalent checklist under a different name (e.g. a "Post-Install Checklist"), reconcile new items into that existing list rather than creating a second, parallel `## Backlog` section — one open-items list per page.
- Mark items `- [x]` (or delete them) once resolved, keeping a page's Backlog in sync with reality.
- **Exception:** an item with no natural page home (a cross-cutting wiki-hygiene fix, a duplicate directory, something not tied to any single project) belongs in the journal's own `## Backlog` entry (below), kept off any unrelated page.
- This does not change how Manual Edit / Synthesis journal entries work — a journal entry noting *that* a Backlog item was added/resolved on a page is still useful; keep the checklist item itself living on its own page's Backlog section too, not solely in the journal entry.
  
  General rules:
- Format all custom metadata as bold key-value pairs anywhere in the file — `collapsed:: true` is the only `property::`-style syntax kept (see exception above)
- Set the page title solely via the H1 heading and filename
- Links to ANY `wiki/` file (subdirectory or direct): bare basename only, e.g. `[[nextcloud]]`, `[[homelab-index]]`, `[[index]]`
- Links to `pages/` source files: bare basename, e.g. `[[homelab-guide]]`, `[[homelab - Issue 1]]`
- Links to `setup/` files: bare basename, e.g. `[[nextcloud-sync]]`
- Write every link as a bare basename, with the `.md` extension omitted
- ### Directory-Mirrored Nesting
  
  When a `wiki/` page documents a set of files under a real directory tree (dotfiles, service config trees, plugin/module layouts), nest the per-file content bullets to mirror that tree instead of listing them as flat sibling headers. This lets a reader collapse a directory bullet in Logseq to fold every file under it.
- Use one tab of indentation per directory level, following the same tab-nesting convention as the `pages/contents.md` rules under "After Every Ingest" (tab characters, not spaces; a bullet's own wrapped/continuation text and fenced code sit at the bullet's tab depth + 2 spaces; a child bullet adds exactly one more tab).
- Give each directory level its own bullet (e.g. `### config/`) with the files inside it nested one level deeper as child bullets (e.g. `#### settings.conf`), matching whatever heading depth reads naturally for that level.
- A file that lives at the tree's root (not inside any subdirectory) stays a sibling of the directory bullets, not a child of one.
- Add `collapsed:: true` to a directory bullet, or to an individual file bullet with long content (e.g. a large code block), to keep the page compact by default. Not required on every bullet — use it where folding actually helps.
- This nesting only applies to file/directory listings. Keep unrelated page sections (Overview, Notes, Issues, etc.) as flat H2 sections as usual.
- Reference implementation: `[[workstation-dotfiles]]` (its component sections mirror the real dotfiles directory tree it documents).
  
  ---
- ## Study Guide Creation
  
  Use this when a course provides a raw study guide (PDF, messy handout, etc.) and the goal is a worked answer key — distinct from a normal Ingest because the output is a single combined file, not a verbatim `pages/` source split from a synthesized `wiki/` page.
- ### When to Use
  
  Triggered by requests like "create an answer key for this study guide." The source is a set of exam-prep questions — often unordered, inconsistently numbered, or containing duplicates — rather than reference material meant to become ongoing course notes.
- ### Single Combined File
  
  Unlike a normal Ingest (verbatim source in `pages/`, synthesized notes in `wiki/`), a study guide answer key is **one file only**, in `wiki/learning/<Course>/<name>-answer-key.md`, containing the original question text, the answer, and the explanation together, per item. Do not create a separate verbatim `pages/` copy of the study guide's own questions unless the user asks for one. (This does not apply to any course source *code* the guide's answers depend on, e.g. instructor-provided reference implementations — see "Verify Against Real Course Source" below, which does follow the normal Ingest split.)
- ### Format Per Item
  
  - Renumber every item sequentially (1, 2, 3, ...) regardless of the source document's own numbering — most study guides mix numbered and unnumbered questions inconsistently.
  - Preserve the source document's own topic order (don't regroup by category) unless the user asks otherwise — this keeps the answer key easy to cross-reference against the original guide while studying.
  - Mark each part with an emoji so the eye can jump straight to the answer when re-reviewing: `❓ **Question:**`, `✅ **Answer:**` (or `✅ **Answer & Why:**` when answer and explanation read better combined), `💡 **Why:**`.
  - Deduplicate verbatim-repeated questions (the same question appearing twice in a messy source): keep the full answer at its first occurrence, and have the later occurrence's entry point back to it (`See section N`) rather than repeating the content.
  - Separate `- ## N. Title` items with a `---` divider so each renumbered item is visually and structurally distinct in Logseq's outline.
- ### Multiple Choice Formatting
  
  Italicize just the letter/choice marker, not the whole option: `*a)* height *b)* length *c)* width *d)* age` in a question, `*(a)* height` in an answer. Space-separate the choices — no `OR` or other separator text between them; the italic letter is enough visual distinction. See "Asterisk Emphasis" under Logseq Naming & Link Rules for why a plain `*` must never appear elsewhere on the same line (e.g. as a multiplication symbol in one of the choices).
- ### Diagrams — Embed as Base64, Not a Separate Assets File
  
  When the source PDF contains diagrams (trees, charts) referenced by multiple questions, extract them (`pdfimages -png`) and embed each one inline as a base64 data URI (`![alt](data:image/png;base64,...)`) directly in the answer-key markdown — do not create a `wiki/assets/`-style file and link to it. This keeps the whole answer key a single portable, self-contained file, per the "Single Combined File" rule above. If the same diagram is reused across several source questions, embed it once at its first relevant item and reference it by item number from later ones, rather than repeating the full base64 block.
- ### Verify Against Real Course Source, Not Generic Convention
  
  Where a data structure or algorithm has more than one common textbook convention (e.g. tree split/merge tie-breaking, two-child deletion using predecessor vs. successor), do not default to a generic/textbook version if the course's actual instructor-provided source code is available or can be obtained. Cross-check every non-trivial trace (rotations, splits, merges, deletion mechanics) line-by-line against that real implementation, and cite it (`[[source-page]]`) in the answer's explanation. If the instructor's source for a data structure is not yet in the wiki, ingest it properly (Ingest Rules → Step 1, verbatim to `pages/<project>/`) rather than leaving the answer un-sourced — a generic-convention caveat is only a placeholder until the real source is available, not a permanent state.
- ### Structural Nesting Check
  
  When an item's answer contains a bulleted sub-list (e.g. a step-by-step trace) followed by a concluding paragraph and the `---` divider, make sure that trailing content is a **sibling** of the list — at the item's own tab depth — not indented to match the list items themselves. Indenting it to match the last bullet's depth makes Logseq treat it as continuation text of that one bullet, so collapsing the last list item hides the conclusion and divider too. Verify this any time a study guide item's answer contains a nested list.
  
  ---
- ## Ingest Rules
  
  **Ingest has two distinct steps: (1) store verbatim in `pages/`, (2) update `wiki/`.**
  
  `pages/` source files stay read-only once written — reserve edits for contents.md index files
  (see "ToC / Index Pages — Live Exception" above).
- ### Step 1 — Store Verbatim Source
  
  Save the raw source document to `pages/<project>/` before synthesizing anything:
  
  | Source project | Verbatim destination |
  |---|---|
  | homelab document | `pages/homelab/<name>.md` |
  | homelab config snapshot | `pages/homelab/configs/<name>.md` |
  | homelab GitHub issue | `pages/homelab/issues/homelab - Issue N.md` |
  | workstation document | `pages/workstation/<name>.md` |
  | Learning / reference (networking) | `pages/Learning/Networking/<Subtopic>/<name>.md` |
  | Learning / reference (course) | `pages/Learning/<Course>/<name>.md` |
  | New topic or project | `pages/<Project>/<name>.md` — create the directory and a `<project>-contents.md` index |
  
  When writing a source file to `pages/<project>/`, prepend the source page frontmatter header (Type, Project, Added, Description) before the raw source content. Keep source files fixed after this initial write, barring the narrow mechanical ghost-link/ghost-tag fix exception — see "Mechanical Fixes Are Allowed in Otherwise-Frozen Content" under Lint Rules.
  
  After adding any file to `pages/<project>/`, update **both** contents.md-family files: that project's `<project>-contents.md` and `pages/contents.md`'s matching `### <Project> Sources` subsection. This is the only trigger for either file — it fires on the `pages/` write alone, independent of whether Step 2 ever produces a `wiki/` page.
- ### Step 2 — Update Wiki Knowledge Base
  
  Write synthesized knowledge to `wiki/` only, limiting edits to `logseq/`, `CLAUDE.md`, or `schema.md` to cases explicitly instructed.
- #### Existing pages — treat as live documents
  
  For each `wiki/` page affected by the source:
- **Read the full page first**, then decide what to change.
- **Update body content** wherever the source refines, extends, or corrects it — add rows to tables, expand sections, revise facts, extending well beyond frontmatter fields alone.
- **Append new subsections** for content the source introduces that has no existing home on the page.
- **Correct facts** that the source supersedes or contradicts; note the correction in the journal entry.
- **Preserve accurate content** that the source does not touch.
- Update `**Last updated:**` and add the source to `**Source:**` after editing.
- #### New pages
  
  Create with full frontmatter (`Last updated`, `Summary`, `Related`, `Source`, `Linted: never`) before writing body content.
- ### Wiki Category Routing
  
  | Source type | Wiki target |
  |---|---|
  | Hardware / device doc | `wiki/homelab/hardware/<device>.md` |
  | Service doc | `wiki/homelab/services/<service>.md` |
  | Config file or snippet | `wiki/homelab/configs/<name>.md` |
  | Troubleshooting / incident | `wiki/homelab/issues/<name>.md` |
  | Desktop / DE config | `wiki/homelab/desktop/<name>.md` |
  | workstation doc (any category) | `wiki/workstation/<name>.md` |
  | Course note | `wiki/learning/<course>/<name>.md` |
  | Networking reference (subnetting/CIDR) | `wiki/Networking/Subnetting/<name>.md` |
  | Networking reference (DNS) | `wiki/Networking/DNS/<name>.md` |
  | Networking reference (other topic) | `wiki/Networking/<Topic>/<name>.md` — create the subdirectory if it does not exist |
  | General reference (non-networking) | `wiki/<Topic>/<name>.md` — use a clear topic name; create `<topic>-index.md` in the new dir |
  | General / uncategorised | Best-fit category; if unclear, `wiki/` root with `<!-- review needed -->` |
- ### Link Validation During Ingest
  
  Before writing any link, verify the target exists and use the correct format:
  
  1. For a `pages/` source file: confirm `pages/<path>/<basename>.md` exists → link as `[[<basename>]]`
  2. For a `wiki/<subdir>/` target: confirm `wiki/<subdir>/<name>.md` exists → link as `[[<name>]]` (bare basename — directory path is ignored by Logseq)
  3. For a direct `wiki/` target: confirm `wiki/<name>.md` exists → link as `[[<name>]]`
  4. For a `setup/` target: confirm `setup/<basename>.md` exists → link as `[[<basename>]]`
  5. Write every link as a bare basename — all files are indexed by basename only, with no `.md` extension and no directory prefix.
- ### After Every Ingest
  
  1. **contents.md family — triggered by any new `pages/` file:** add a `[[basename]]` row (no extension, no path prefix) to both the project's own contents file (top-level: `pages/<project>/<project>-contents.md`; nested learning/reference: `pages/Learning/<Topic>/<topic>-contents.md`) and `pages/contents.md`'s matching `### <Project> Sources` subsection. These are two separate files carrying the same information and drift independently if only one is updated.
  2. **index.md family — triggered by any new `wiki/` page:** add the page to both `<project>-index.md` (or `<topic>-index.md`) — the relevant section, table, or cross-reference map — and `wiki/index.md`. Independent of item 1 above: a source-only pass (verbatim file stored, no `wiki/` page created) touches only the contents.md family; a wiki-only pass (e.g. a manual edit introducing no new source) touches only the index.md family. When updating `wiki/index.md`, use the Logseq block-nesting indentation convention (tab characters, not spaces):
	- `- ## H2` and `- ### H3` at 0 tabs are siblings; `### H3` items appear visually under `## H2` by position
	- Direct children of a block: +1 tab. Each further nesting level: +1 tab.
	- `- ## H2` at 0 tabs; `- ### H3` at 1 tab (child of H2, NOT a sibling); `- #### H4` at 2 tabs; items under H4 at 3 tabs
	- Pattern: `- ## Wiki` (0) → `\t- ### homelab` (1) → `\t\t- [[homelab-index]]` (2) → `\t\t- #### Services` (2) → `\t\t\t- [[nextcloud]]` (3)
	- `collapsed:: true` placed at the same tab depth as the block header + 2 spaces (e.g. `\t  collapsed:: true` for a 1-tab block)
	- Always use `Write` (full rewrite) for `contents.md`/`index.md` edits — tab/space mix makes Edit tool string-matching fragile
  3. Confirm all new wiki pages have required frontmatter: `Last updated`, `Summary`, `Related`, `Source` (where applicable), and `Linted: never`
  4. Watch for bare `#` while writing (see "Bare `#`" under Logseq Naming & Link Rules) — write issue references as `[[homelab - Issue N]]`, and wrap any other literal `#` in backticks rather than leaving it bare
  5. Confirm all basenames stay unique across `pages/`, `setup/`, and `wiki/` files
  6. Append an Ingest journal entry to `journals/YYYY_MM_DD.md` (see Journals section)
  
  ---
- ## Query Rules
  
  Query operations read the wiki and return answers, appending a journal entry while leaving `wiki/` and `pages/` files unchanged.
  
  1. Start from `wiki/index.md` to locate relevant pages
  2. Follow `[[links]]` to read the full page, basing answers on that full content rather than the index summary alone
  3. When answering, cite the source page: `(wiki/homelab/services/nextcloud)` or `(homelab - Issue 4)`
  4. If the answer requires facts from multiple pages, read all of them before responding
  5. If a `[[link]]` in the wiki resolves to a page that is empty or absent, report it rather than inferring content
  6. `pages/` files are the authoritative reference for original implementation decisions; `wiki/` pages are the synthesized view
  7. Append a Query journal entry to `journals/YYYY_MM_DD.md` (see Journals section)
  
  ---
- ## Lint Rules
  
  Lint operates **incrementally** — it checks only the `wiki/` pages that have changed since their last lint timestamp, plus any pages those pages flag as relevant. Source pages (`pages/`) are skipped for content lint; only the `title::` check runs against them as a targeted pass. **Exception:** `<project>-contents.md` files under `pages/` are the ToC live-exception (see "ToC / Index Pages — Live Exception" above) and get the full set of content lint checks below (bulleted blocks, ghost links, `property::`, bare `#`, etc.) exactly like a `wiki/` page — they are not frozen source content, so the pages/ content-lint skip does not apply to them. See "Determining Lint Scope" below for exactly which checks run unconditionally regardless of dirty-page scope.
- ### Determining Lint Scope
  
  1. Scan every `wiki/` page's `**Last updated:**` and `**Linted:**` fields (read just the frontmatter — no need to load full body yet).
  2. A page is **dirty** if its `Last updated` timestamp is the same as or newer than its `Linted` timestamp, or if `Linted: never` or the field is absent.
  3. For each dirty page, also add every page listed in its `**Lint Relevant Pages:**` and `**Related:**` fields to the check set — even if those pages are not themselves dirty.
  4. Load and run all lint rules below against the **check set only**.
  5. After completing all checks, write `**Linted:** HH:MM YYYY-MM-DD` on every page in the check set (regardless of pass/fail). **This is the only field lint writes** — leave `**Last updated:**`, `**Summary:**`, `**Related:**`, `**Source:**`, and all body content exactly as found. If the field is absent on a page, add it (after `**Source:**` if present, otherwise after `**Related:**`); if already present, update it in place.
  6. If no pages are dirty: report "0 pages checked — all wiki/ pages current." and skip straight to the PASS SUMMARY, unless the unconditional checks below (7–9) still have something to check.
  7. Run the `title::` check against all `pages/` files as a targeted grep (not a full page read) regardless of scope.
  8. Check every `<project>-contents.md` and `pages/contents.md` against the content lint rules below, unconditionally, every run — they're the ToC live-exception (see "ToC / Index Pages — Live Exception" above) and don't carry `Linted::` timestamps to track dirtiness by.
  9. Run the bare-`#` scan vault-wide across `pages/`, `wiki/`, `setup/`, and `journals/` together, independent of every other step's scope — see "Bare `#`" above for the masking methodology.
- ### Full Lint (override)
  
  Trigger with `Full Lint` to re-check every `wiki/` page unconditionally. Treats all pages as dirty regardless of `Linted:` timestamp.
- ### Lint Rules (applied to check set)
  
  Ordered by severity.
- ### ERROR — Must Fix
  
  | Rule | Description |
  |---|---|
  | **Ghost link — wiki/ subdirectory path** | Any `[[wiki/<subdir>/...]]` link with one or more path components after `wiki/` (e.g. `[[wiki/homelab/services/nextcloud]]`). All files under `wiki/` subdirectories are indexed by bare basename only. Correct form: `[[nextcloud]]`. |
  | **Ghost link — directory prefix** | Any `[[pages/...]]` or `[[setup/...]]` link. Strip the prefix entirely. |
  | **Ghost link — direct wiki/ prefix** | A `[[wiki/<name>]]` link (single level) where `wiki/<name>.md` exists as a direct wiki/ file. Should be `[[<name>]]`. |
  | **Ghost link — .md extension** | Any link containing `.md` (e.g. `[[nextcloud.md]]`). Logseq does not strip extensions. |
  | **`property::` syntax in wiki/ file** | Any `key:: value` line in a `wiki/` file. Creates ghost property/tag nodes. Convert to bold key-value format. |
  | **`title::` in pages/ file** | A `title::` property overrides the page identity. All `[[filename]]` links to that page become ghosts. Remove the property. |
  | **Broken link — no matching file** | A `[[target]]` where no file resolves to that page name under any directory's naming rule. |
  | **Port conflict** | Same port number assigned to two different services across wiki/ pages. |
  | **Fact conflict** | Contradictory facts between two wiki/ pages (e.g. different IPs for the same host). |
  | **Bare `#`** | Any `#` immediately followed by a non-whitespace character, outside backticks, fenced code blocks, and markdown link destinations (`](...)`/bare URLs) — not just `#4`/`#21`-style numbers. Creates a Logseq tag from whatever run of non-whitespace characters follows (e.g. `C#)` → ghost page `)`; `Assignment #2` → ghost page `2`; `Learning Outcomes #7` → ghost page `7`). A leading `#`/`##`/etc. followed by a space at the start of a block is a heading marker, not a tag — exempt. Use `[[homelab - Issue N]]` for issue references; everywhere else, wrap the whole token in backticks (`` `C#` ``, `` `#7` ``) or reword to drop the `#` entirely. See "Bare `#`" under Logseq Naming & Link Rules above for the full rule and scan methodology. |
- ### WARNING — Should Fix
  
  | Rule | Description |
  |---|---|
  | **Orphan page** | A `wiki/` page not reachable from `wiki/index.md` via any link chain — i.e. not linked directly from `wiki/index.md` and not linked from any other active `wiki/` page. |
  | **Missing frontmatter** | A `wiki/` page missing `Last updated`, `Summary`, or `Linted` fields. `Related` is required on ordinary pages, but is legitimately absent on an index/contents page whose only candidate `Related` content would duplicate `Parent Index`/`Sub-Indices`/body — see "`**Related:**` on Index / Contents Pages" above. |
  | **Unresolved issue link** | A `[[homelab - Issue N]]` link where `pages/homelab/issues/homelab - Issue N.md` does not exist. |
  | **Duplicate filename** | Two files anywhere in the vault share the same filename (e.g. two `index.md` files). Even if Logseq assigns them different page names, identical filenames cause confusion and should be made unique. Rename the lower-priority file to be descriptive (e.g. `homelab-index.md`). |
  | **Missing contents entry** | A file added to `pages/<project>/` not listed in that project's `<project>-contents.md`, **or** not listed in `pages/contents.md`'s matching `### <Project> Sources` subsection, or listed in either with a plain-text filename instead of a `[[basename]]` link in the File column. Check both locations — they're separate files and drift independently. |
  | **Missing index entry** | A `wiki/<project>/` page not listed anywhere in its project's `<project>-index.md` (or a direct `wiki/` page not listed in `wiki/index.md`). Distinct from Orphan page: a page can be reachable from `wiki/index.md` via some other link chain (e.g. through its project index's frontmatter) yet still be missing from its own project index's actual page listing. |
  | **Journal reference newer than page** | A `journals/` entry dated after a wiki page's `**Last updated:**` contains a `[[page-basename]]` link to that page. Indicates the page may not reflect changes documented in that journal entry. Check all journal files newer than `Last updated` for any reference to the page's basename. |
- ### INFO — Awareness Only
  
  | Rule | Description |
  |---|---|
  | **Stale service page** | `wiki/homelab/services/` page with **Last updated** older than 30 days. |
  | **Stale open issue** | `wiki/homelab/issues/` page with status OPEN and **Last updated** older than 90 days. |
  | **Unlinked source** | A `pages/<project>/` file not listed in its `<project>-contents.md` and not referenced from any `wiki/` page. |
- ### Mechanical Fixes Are Allowed in Otherwise-Frozen Content
  
  `pages/` source files are read-only once written, and `journals/` entries are prepend-only ("leaving existing ones exactly as written") — but a ghost-link or ghost-tag bug (an unescaped `[[...]]`, a bare `#`, `property::` syntax) is a technical defect, not content. Fixing one by backtick-wrapping the offending syntax — or, for a genuinely-intended-but-malformed link like a stray pipe-alias, correcting it to the real resolving form (e.g. `[[page|alias]]` → `[[page]]`) — is allowed in `pages/` and `journals/` even though ordinary edits are not, because it preserves the text's meaning exactly while stopping it from polluting the Logseq graph. This does not extend to any other kind of edit (fact corrections, rewording, added content) in these directories — those still require the normal ingest/journal rules.
- ### Lint Report Format
  
  Save each report to `wiki/lint-YYYY-MM-DD.md`, add a row to the Lint Reports section of `wiki/index.md`, then append a Lint journal entry to `journals/YYYY_MM_DD.md` (see Journals section).
  
  The report header must state the scope: `Scope: N wiki/ pages checked (M dirty + K relevant); pages/ title:: scan; J contents.md files checked; vault-wide bare-# scan`.
  
  ```
  LINT REPORT — YYYY-MM-DD
  
  [ERROR]   wiki/index.md:103 — ghost link [[pages/homelab - Issue 2]] → directory prefix → [[homelab - Issue 2]]
  [ERROR]   wiki/services/nextcloud.md:12 — ghost link [[wiki/index]] → direct wiki/ prefix → [[index]]
  [ERROR]   wiki/configs/pihole-dns.md:44 — ghost link [[wiki/homelab/issues/cert-renewal]] → wiki/ subdirectory path → [[cert-renewal]]
  [ERROR]   pages/homelab/issues/homelab - Issue 4.md:1 — title:: property overrides page identity; remove it
  [ERROR]   wiki/services/nginx-service.md ↔ wiki/services/step-ca.md — port conflict: 443
  [ERROR]   pages/Learning/coursework/lab2-guidelines.md:1 — bare # creates ghost tag `2:` in "Assignment #2: Batch..." → reworded to drop the #
  [WARNING] wiki/desktop/waybar.md — orphan: not linked from wiki/index.md
  [WARNING] wiki/hardware/homelab-hardware.md — missing Required field: Related
  [WARNING] [[homelab - Issue 99]] in wiki/index.md — no matching pages/homelab/issues/homelab - Issue 99.md
  [INFO]    wiki/services/pihole.md — last updated 2026-01-01, may be stale (>90 days)
  [INFO]    pages/homelab/changelog.md — not referenced from any wiki/ page
  ```
  
  ---
- ## Setup / Plans
  
  `setup/` holds **live** implementation source material — both hand-written how-tos and Claude-generated content: step-by-step plans, current config/source-code snapshots, and the reasoning behind them. It is the Claude-authored counterpart to `pages/`: where `pages/` freezes something ingested from outside, `setup/` tracks something Claude is actively building or maintaining, and stays current as that thing changes.
  
  Relationship to `wiki/`: a `setup/` file is the fuller, detailed source; the linked `wiki/` page derives and curates the critical information from it — same relationship as `pages/` → `wiki/` during Ingest, just for Claude's own implementation work instead of external documents. When a `setup/` file changes, check whether its linked wiki page still accurately reflects it.
- ### Creating a Setup File
  
  When Claude produces a multi-step implementation plan, or builds/maintains a non-trivial config or piece of source code, save it to `setup/` **before** implementation begins (or immediately after, if generated inline during a session).
  
  **Naming:** `<project>-<topic>.md` — e.g. `workstation-dotfiles-setup.md`, `homelab-vaultwarden-upgrade.md`
  
  **Required header lines:** Every setup file must open with a wiki back-reference and creation date:
  ```
  **Wiki page:** [[basename-of-related-wiki-page]]
  **Date created:** YYYY-MM-DD
  ```
  Add `**Last synced to live config:** YYYY-MM-DD` once the file is updated post-creation to track drift against the real implementation (see below).
  
  **Initial content:** Save the plan verbatim, exactly as shown to the user — code blocks, inline comments, step structure, all prose.
  
  **After creation:** Add a `[[basename]]` cross-reference to the Related field of the relevant wiki page, and update that page's content section to note the file exists.
- ### Keeping a Setup File Live
  
  Unlike `pages/`, `setup/` files **stay live and editable**. When the implementation a setup file documents changes — a config option flips, a plugin is added or reconfigured, a new file is introduced — update the setup file to match reality:
- Update the specific phase/section whose underlying source changed; keep unrelated sections untouched.
- Prefer editing code blocks in place to match the real current file byte-for-byte over appending drift notes, unless the page explicitly documents historical build reasoning that would be lost by overwriting it (a deliberate per-page choice — state it in the file's own header if so).
- Bump `**Last synced to live config:** YYYY-MM-DD` after any update.
- After updating a setup file, re-check its linked wiki page for the same drift and update it too, keeping the two in sync.
- If a setup file grows multiple config/source-code phases, apply Directory-Mirrored Nesting (above) when that better represents the structure.
- ### Pipelines — Scratchpad + Hub + Promoted Deep-Dives
  
  A **pipeline** is a project substantial enough that it outgrows a single wiki page and single setup file — multiple interacting files/scripts (not one program), ongoing iterative work, and enough troubleshooting/research history that a flat setup file balloons into a dated investigation log. Most projects stay the simple 1:1 relationship described above; reach for the pipeline structure once a topic's own setup file keeps accumulating multi-day investigation write-ups rather than staying a short, current snapshot.
  
  Three-part structure, using `<pipeline>` as the shared basename stem:
  
  1. **`setup/<pipeline>-setup.md`** — the live scratchpad. Two kinds of content, which behave differently over time: a **directory tree** is a standing structural section — always present, kept up to date as files are added/removed, and retained permanently even once everything in it is fully built and promoted (it's the scratchpad's live map of what exists, not a narrative). Everything else — locked-in decisions, an open `## Backlog`, and a `## Resolved / Promoted to Wiki` log (one dated bullet per resolved item, linking to where it now lives, not the full write-up) — is promotable narrative: once an item resolves and its content moves to the hub or a deep-dive, delete it from here, leaving only the dated pointer. This file's *narrative* shrinks over time as things resolve; the directory tree stays constant, and the file as a whole stays free of the permanent narrative a normal setup file accumulates.
  2. **`wiki/<Area>/<pipeline>/<pipeline>.md`** — the hub. The single stable reference: directory tree, per-component documentation (using Directory-Mirrored Nesting below), a CLI/usage reference where applicable, and a `## Related Pages` collapsible list linking every promoted page below. Optionally an `## External Dependencies` section listing third-party tools/services/config formats the pipeline leans on that aren't obvious from the directory tree alone (include when relevant; skip when the tree and per-component docs already cover everything). This hub page is what `wiki/index.md`/`<project>-index.md` link to — not the individual deep-dives.
  3. **`wiki/<Area>/<pipeline>/<pipeline>-<topic>.md`** — promoted deep-dives. Created once an item in the scratchpad's research/troubleshooting resolves and stabilizes. Standard wiki-page frontmatter, plus a `**Status:**` line: `Resolved`, `Superseded YYYY-MM-DD` (mechanism/file the page documents no longer exists/applies — link to what replaced it), or `Resolved / reference` (research findings with lasting value, not really an "incident"). Link each deep-dive inline from the hub's relevant component section AND from the hub's Related Pages list.
  
  Once something is promoted, delete its content from the scratchpad — leave only the dated pointer in the Resolved log. Keep detailed content in exactly one place at a time: the scratchpad until promotion, the promoted page afterward.
  
  Naming: pipeline pages keep flat basenames within their subfolder (`<pipeline>.md`, `<pipeline>-<topic>.md`) — the subfolder is for organization only, Logseq page names are still bare basenames per Page Name by Directory above. Give every promoted deep-dive a basename distinct from the scratchpad's and hub's.
- #### Per-Config-File Deep-Dives (dense pipelines)
  
  A pipeline with many interacting source/config files (a plugin stack, a multi-script build) can outgrow even the hub once every file's full source + explanation is inlined there — the hub becomes a wall of collapsed blocks instead of a fast overview. Once a hub's per-file content routinely pushes past a few hundred lines, split it: promote **one deep-dive per config file**, using the file's own basename as the topic (`<pipeline>-<filename-without-extension>.md`, e.g. `workstation-dotfiles-shell.md` for `shell.conf`). Each such page gets standard wiki-page frontmatter plus the file's full current source and an explanation of what it does and why — same content that would otherwise sit inline in the hub.
  
  This is a variant of the topic-based promotion above, not a separate mechanism — same rules apply: standard frontmatter, single-location content across scratchpad/hub/deep-dive, and distinct basenames throughout. The difference is only *when* to promote: a per-file deep-dive is created once a pipeline's hub gets dense, not once an investigation resolves.
  
  The hub still keeps the directory tree (Directory-Mirrored Nesting) and a CLI/usage reference where applicable, but each file's bullet shrinks to a one- or two-line description plus a link to its deep-dive — full source and detailed explanation live only on the deep-dive page. If an existing topic-based deep-dive already fully documents a config file's current content, link the hub's directory-tree bullet straight to that page instead of creating a redundant per-file duplicate.
  
  Reference implementation: `[[workstation-dotfiles]]` (hub) / `setup/workstation-dotfiles-setup.md` (scratchpad) / `[[workstation-dotfiles-shell]]`, `[[workstation-dotfiles-editor]]` (promoted deep-dives, one per config file).
  
  ---
- ## Journals
  
  `journals/` holds Logseq's daily journal files — one per day, filename `YYYY_MM_DD.md`.
  Claude appends an entry after every Ingest, Lint, Query, or notable event.
  
  > **Config note:** Journal page names depend on `:journal/page-title-format` in `logseq/config.edn`.
  > Without explicit config, Logseq defaults to a format like `May 14th, 2026`.
  > For clean linkable dates, add `:journal/page-title-format "yyyy-MM-dd"` — journals then resolve as `[[2026-05-14]]`.
- ### Write Rules
- Prepend to `journals/YYYY_MM_DD.md` at the top on every operation; create the file if it does not exist. Read the existing file first, place the new entry at the top, existing entries below. Use Write (full rewrite) to prepend, since `>>` only appends. This keeps within-day order newest-first, matching Logseq's inter-day ordering.
- Prepend new journal entries only, leaving existing ones exactly as written
- Keep journal↔wiki links one-directional: journals link forward to wiki pages, and wiki pages omit backlinks to journal entries
- Links inside journal entries follow the same rules as `wiki/` pages (no `.md`, correct prefix per directory)
- Use bold key-value format for all metadata in journal files
- **Broken link resolution:** When any `[[link]]` resolves to a page that does not exist, determine the reason and replace the `[[link]]` with plain text using the appropriate format. This rule applies to all files — `journals/`, `wiki/`, `pages/` contents indices, `setup/`.
  
  | Situation | Format |
  |---|---|
  | Page was explicitly deleted | `filename.md (deleted YYYY-MM-DD)` |
  | Page was merged into another | `filename.md (merged into [[target]] YYYY-MM-DD)` |
  | Page was renamed | `filename.md (renamed to [[new-name]] YYYY-MM-DD)` |
  | Page is planned but not yet created | `filename.md (planned)` |
  | Reference was dropped / page will not be created | `filename.md (abandoned)` |
  
  Rules:
	- Always use the bare filename with `.md` extension — no `[[]]` brackets, since the page does not exist and a link would create a ghost
	- For deleted/merged/renamed: include the date when known; omit if unknown
	- For merged and renamed: include the live target as a `[[link]]` so the current content is still navigable
	- For `wiki/` pages specifically: when the target was renamed or merged, prefer updating the link to point directly to the live page (`[[new-name]]`) over annotating — annotation is most useful when content is truly gone or the reference is in an immutable context (journals)
- ### Entry Types and Format
  
  Each entry uses a `##` heading with the entry type and a brief identifier. Fields are bold key-value lines.
- #### Ingest
  
  ```markdown
  ## Ingest — `<source-filename>`
  
  - **Source:** `pages/<project>/<filename>`
  - **Created:** [[page-name]], [[page-name]]
  - **Updated:** [[page-name]], [[page-name]]
  - **Notes:** Any non-obvious routing decision or conflict encountered
  ```
- #### Lint
  
  ```markdown
  ## Lint
  
  - **Checked:** N wiki/ pages (M dirty, K relevant) | **Errors:** N | **Warnings:** N | **Info:** N
  - **Report:** [[lint-YYYY-MM-DD]]
  ```
- #### Query
  
  ```markdown
  ## Query — <brief question>
  
  - **Consulted:** [[page-name]], [[page-name]]
  - **Result:** One-sentence summary, or `→ no data` if the wiki had no answer
  ```
- #### Synthesis
  
  Used when a cross-cutting insight is found during any operation — something worth noting that doesn't map to a single wiki page update.
  
  ```markdown
  ## Synthesis
  
  - <Observation in one sentence, with [[links]] to relevant wiki pages>
  ```
- #### Project Event
  
  For significant real-world changes mentioned in conversation (outage, config change, service restart, hardware swap) that didn't trigger a full ingest but deserve a timeline entry.
  
  ```markdown
  ## Project Event — <service or component>
  
  - **Event:** What happened
  - **Status:** Resolved / Ongoing / Monitoring
  - **Related:** [[page-name]]
  ```
- #### Schema Change
  
  Used exclusively for edits to `schema.md` itself — a new project/topic's directory scaffolding (`/new-project`, `/new-topic`) is a **Manual Edit**, not a Schema Change.
  
  ```markdown
  ## Schema Change
  
  - **Section:** <section name>
  - **Change:** One sentence describing what was added, removed, or clarified
  ```
- #### Manual Edit
  
  For wiki page edits made outside an Ingest cycle (user-directed or correction).
  
  ```markdown
  ## Manual Edit
  
  - **Pages:** [[page-name]], [[page-name]]
  - **Reason:** One sentence
  ```
- #### Backlog
  
  **Default: write the item directly to the relevant page's own `## Backlog` section (see Page-Level Backlog above), not here.** Only use this journal entry type for items with no natural page home (e.g. a cross-cutting wiki-hygiene fix not tied to any single project).
  
  ```markdown
  ## Backlog
  
  - [ ] Ingest `<source>` — <reason deferred>
  - [ ] Fix `<cross-cutting issue>` — <reason it doesn't belong on a single page>
  ```
