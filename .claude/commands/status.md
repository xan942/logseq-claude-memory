# /status

Show a health dashboard for the wiki. No writes.

## Steps

**1. Read `wiki/index.md`** — collect project list and statuses, last lint report entry.

**2. Scan all `wiki/` pages** — read only the frontmatter (`Last updated` and `Linted` fields) of every page.

A page is **dirty** if `Last updated` ≥ `Linted`, or `Linted: never`, or `Linted` is absent.

**3. Count `<project>-contents.md`/`pages/contents.md` files** — these don't carry `Linted::` frontmatter (see schema.md → ToC / Index Pages — Live Exception), so they're never "dirty" in the usual sense; just report how many exist as a reminder that `/lint` checks them unconditionally every run regardless.

**4. Output the dashboard:**

```
Wiki Status — YYYY-MM-DD

Projects
  <project>    <status from wiki/index.md>

Dirty pages (need lint)
  <project-a>/     N pages
  <project-b>/     N pages
  <Topic>/         N pages
  (root)           N pages
  Total:           N pages

Contents.md files (not Linted::-tracked — always checked fresh by /lint)
  N files across pages/

Last lint
  <date of most recent lint-YYYY-MM-DD.md entry in wiki/index.md>
  <summary line from that report>

Journals
  <date of most recent journal file in journals/>
```

Keep output compact — one line per project, counts only. If all pages are current, say so.
