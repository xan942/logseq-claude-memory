# /full-lint

Run a full lint pass — checks every `wiki/` page unconditionally, regardless of `Linted:` timestamp. Use this to catch issues after structural changes, schema updates, or when incremental lint may have missed pages.

This command follows the same procedure as `/lint` with one difference: treat all `wiki/` pages as dirty. The unconditional checks (`<project>-contents.md` content lint, the vault-wide bare-`#` scan, the `pages/` `title::` scan) are identical between `/lint` and `/full-lint` — they already run every time regardless of scope, so there's nothing extra to widen there.

Read `schema.md` → Lint Rules before starting.

## Steps

Same as `/lint`, except:

- **Step 1 (scope):** All `wiki/` pages are in the check set unconditionally. Still expand scope by adding any pages listed in `**Lint Relevant Pages:**` fields (they may already be in the set).
- All other steps (run rules, grep `pages/` for `title::`, check `contents.md` files, run the vault-wide bare-`#` scan, output report, update `Linted:` timestamps, save report, update `wiki/index.md`, append journal entry) are identical to `/lint`.

Report header must state the full scope: `Scope: N wiki/ pages checked (full pass); pages/ title:: scan; J contents.md files checked; vault-wide bare-# scan`.

## Fixing findings

Same policy as `/lint` — see schema.md → Mechanical Fixes Are Allowed in Otherwise-Frozen Content.
