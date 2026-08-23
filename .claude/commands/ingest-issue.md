# /ingest-issue

Ingest a homelab GitHub issue. Argument: issue number N, or path to an already-saved issue file.

This is a scoped shortcut for the homelab issues ingest path. It follows the same rules as `/ingest` — read `schema.md` first. Adapt the project name (`homelab`) to whichever of your own projects tracks GitHub issues.

## Steps

**1. Read schema.md**, then read the source.

If given a number N: the source file should already exist at `pages/homelab/issues/homelab - Issue N.md`. If it does not, ask the user to paste the issue content so it can be stored.

**2. Store verbatim**

Destination: `pages/homelab/issues/homelab - Issue N.md`

Prepend source page frontmatter (Type: Source, Project: homelab, Added: YYYY-MM-DD, Description: one sentence). Do not modify after this write.

**3. Update `pages/homelab/homelab-contents.md`**

Add a row for the new issue file in the issues section. Link as `[[homelab - Issue N]]` (bare basename, no extension, no path prefix).

**4. Route to `wiki/` pages**

Determine which wiki pages the issue content touches — typically one or more of:
- `wiki/homelab/services/<service>.md` — if the issue documents a service
- `wiki/homelab/issues/<name>.md` — if it documents a recurring problem or resolution
- `wiki/homelab/configs/<name>.md` — if config changes are involved

For each: read the full page, update body content, update `**Last updated:**` and `**Source:**`.

Create a new `wiki/homelab/issues/<name>.md` page if the issue introduces a problem with no existing home. Full frontmatter required.

Watch for bare `#` while writing (schema.md → "Bare `#`") — GitHub issue text is dense with `#`-shaped references (issue/PR numbers, ordinals); anything outside backticks/code/link-destinations creates a ghost tag. Backtick-wrap at write time.

**5. Update `wiki/homelab/homelab-index.md`**

Increment issue count if shown. Add any new wiki pages to the index.

**6. Update `wiki/index.md`** if new wiki pages were created.

**7. Update `pages/contents.md`** if a new wiki page was created (use Write, not Edit — tab mix makes Edit fragile) — this is easy to forget on the issue-ingest shortcut since it isn't in the main flow above.

**8. Check for duplicate basenames** introduced across `pages/`, `setup/`, `wiki/`.

**9. Append an Ingest journal entry to `journals/YYYY_MM_DD.md`.** Write all files to disk.
