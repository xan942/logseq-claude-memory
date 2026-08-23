# /lint

Run an incremental lint pass — checks only `wiki/` pages that are dirty (changed since last lint), plus any pages they flag as relevant. Also runs several unconditional, scope-independent checks every time (`<project>-contents.md` content lint, the vault-wide bare-`#` scan, and the `pages/` `title::` scan) since those don't carry `Linted::` timestamps to track dirtiness by. For a full pass over all `wiki/` pages, use `/full-lint`.

Read `schema.md` → Lint Rules before starting. It defines all rules, severities, and the report format.

## Steps

**1. Determine scope (wiki/ pages)**

Scan every `wiki/` page's `**Last updated:**` and `**Linted:**` frontmatter fields (frontmatter only — no need to load full body yet).

A page is **dirty** if:
- `Last updated` ≥ `Linted`, or
- `Linted: never`, or
- `Linted` field is absent

For each dirty page, also add every page listed in its `**Lint Relevant Pages:**` and `**Related:**` fields to the check set, even if those pages are not themselves dirty.

If no `wiki/` pages are dirty, skip straight to Step 3 rather than stopping outright — the unconditional checks below still run every time regardless.

**2. Run lint rules against the wiki/ check set**

Apply all rules from schema.md in severity order (ERROR → WARNING → INFO). Read the full page content for each page in the check set.

When checking each page, also scan `journals/` for any entry file dated after that page's `**Last updated:**` containing a `[[page-basename]]` link to it. If found, apply the **Journal reference newer than page** WARNING rule.

**3. Run `title::` grep against all `pages/` files**

Targeted scan regardless of scope — flag any `title::` property found.

**4. Run content lint against every `<project>-contents.md` and `pages/contents.md`**

These are the ToC live-exception files (see schema.md → ToC / Index Pages — Live Exception) — they don't carry `Linted:`/`Last updated` frontmatter, so Step 1's dirty-tracking can't cover them. Check every one of them every run, unconditionally, against the same content rules a `wiki/` page gets: bulleted-block format, ghost links, `property::` syntax, bare `#`.

**5. Run the bare-`#` scan vault-wide**

Independent of every other step's scope. Mask fenced code blocks, inline code spans, and markdown link destinations/bare URLs (see schema.md → Bare `#` for the exact methodology — replace matched spans with spaces while preserving line breaks, so line numbers stay meaningful), then scan `pages/`, `wiki/`, `setup/`, and `journals/` together for any remaining `#` immediately followed by a non-whitespace character that isn't a leading heading marker. Report every hit, regardless of which directory it's in.

**6. Output the lint report**

Format per schema.md → Lint Report Format. Header must state the full scope: `Scope: N wiki/ pages checked (M dirty + K relevant); pages/ title:: scan; J contents.md files checked; vault-wide bare-# scan`.

**7. Update `Linted:` timestamps**

Write `**Linted:** HH:MM YYYY-MM-DD` on every `wiki/` page in the check set. This is the **only** field lint writes on those pages — do not modify `Last updated`, `Summary`, `Related`, `Source`, or any body content. If the field is absent, add it after `**Source:**` (or after `**Related:**` if no Source field). `pages/*-contents.md` files don't carry a `Linted::` field at all (see schema.md's Page Format rules) — nothing to update there.

**8. Save the report**

Write to `wiki/lint-YYYY-MM-DD.md`. If multiple lint runs happen on the same day, append a suffix: `lint-YYYY-MM-DDa.md`, `lint-YYYY-MM-DDb.md`.

Add a row to the Lint Reports section of `wiki/index.md`.

**9. Append a Lint journal entry to `journals/YYYY_MM_DD.md`.**

## Fixing findings

Lint reports first — it does not auto-fix inline while running. Once reported, mechanical ghost-link/ghost-tag/`property::` syntax fixes (see schema.md → Mechanical Fixes Are Allowed in Otherwise-Frozen Content) may be applied as a same-session follow-up, including inside otherwise-frozen `pages/` sources and prepend-only `journals/` entries, since they don't change meaning. Confirm with the user before applying anything broader (a multi-file reformat, a structural reorganization) or before editing content outside `wiki/`/`setup/` for any reason other than that narrow mechanical-fix exception. Substantive content fixes (facts, rewording, added content) always require asking first.
