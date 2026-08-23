# /new-project

Set up the directory structure for a new project in the wiki. Argument: project name (e.g. `homelab`, `workstation`).

Read `schema.md` → Wiki Structure and Page Format before creating any files.

## Steps

**1. Create the source directory**

`pages/<project>/`

Create `pages/<project>/<project>-contents.md` — the index of all source files for this project. Seed it with a header row and an empty table (two columns — see schema.md → Bulleted Blocks Required in Contents/Index Files → Table columns):

```markdown
# <Project> Sources

**Parent Directory:** [[contents]]

| File | Description |
|---|---|
```

**2. Create the wiki directory**

`wiki/<project>/`

Create `wiki/<project>/<project>-index.md` — the master index page for this project's knowledge base. Include full frontmatter (`Last updated`, `Summary`, `Related`, `Parent Index: [[index]]`, `Linted: never`) and stub sections for the categories this project will use (see schema.md → Wiki Structure for a categorized example — hardware/services/configs/issues/desktop is a reasonable starting set for an infrastructure-style project; adapt freely).

**3. Update `pages/contents.md`** (Logseq sidebar)

Add entries under both the Sources and Wiki `##` sections. Follow the tab-indentation convention in schema.md → After Every Ingest. Use `Write` (full rewrite), not `Edit` — tab/space mix makes Edit fragile.

**4. Update `wiki/index.md`**

Add a row to the Projects table:

```
| <Project> — <one-line description> | [[<project>-index]] | <initial status> |
```

**5. Append a journal entry to `journals/YYYY_MM_DD.md`:**

```markdown
## Manual Edit

- **Pages:** [[<project>-index]], [[<project>-contents]]
- **Reason:** Added new project `<project>` — pages/<project>/ and wiki/<project>/ created
```
