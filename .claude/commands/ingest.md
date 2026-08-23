# /ingest

Ingest a source document into the wiki. Argument: path to the source file (relative to vault root or absolute).

Read `schema.md` before doing anything — it is the authoritative reference for frontmatter format, link rules, category routing, and the after-ingest checklist.

## Steps

**1. Read schema.md**, then read the source file.

**2. Store verbatim in `pages/`**

Route per the Ingest Rules → Step 1 table in schema.md. Prepend the source page frontmatter header (Type, Project, Added, Description) before the raw content. Do not modify source files after this write.

**3. Identify affected `wiki/` pages**

Use the Wiki Category Routing table in schema.md to determine which existing pages to update and whether new pages are needed.

**4. Update existing `wiki/` pages**

For each affected page: read it in full, then update body content where the source refines, extends, or corrects it. Update `**Last updated:**` and add the source to `**Source:**`. Preserve accurate content the source does not touch.

**5. Create new `wiki/` pages**

Write full frontmatter (`Last updated`, `Summary`, `Related`, `Source`, `Linted: never`) before body content. Use bare-basename links throughout — never directory prefixes, never `.md` extensions.

**6. Run the after-ingest checklist** (schema.md → After Every Ingest)

- Update `<project>-contents.md` — add a row for the new source file
- Update the affected project's `<project>-index.md` (or `<topic>-index.md`) — this is a separate file from `wiki/index.md` and drifts independently if skipped, even when the page is also being added to `wiki/index.md` in the next step
- Update `wiki/index.md` — add new pages, update cross-reference map
- Update `pages/contents.md` if a new wiki section or page was added (use Write, not Edit — tab mix makes Edit fragile)
- Confirm all new wiki pages have required frontmatter
- Watch for bare `#` while writing (schema.md → "Bare `#`") — a literal `#` anywhere outside backticks/code/link-destinations creates a ghost tag from whatever follows it, not just GitHub-issue-shaped numbers. Backtick-wrap at write time rather than relying on a later lint pass.
- Check for duplicate basenames introduced across pages/, setup/, wiki/
- Append an Ingest journal entry to `journals/YYYY_MM_DD.md`

**7. Write all changed files to disk.** Nextcloud syncs automatically.
