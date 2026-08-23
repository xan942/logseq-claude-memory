# /new-topic

Set up the directory structure for a new standalone reference topic area (not tied to a specific project or course). Argument: topic name (e.g. `BGP`, `Cryptography`).

For course-tied notes, use `/new-project` instead and place under `pages/Learning/`.

Read `schema.md` → Wiki Structure and the Topic vs. Subtopic convention before creating any files.

## Steps

**1. Decide placement**

- Networking-related topic: `pages/Learning/Networking/<Topic>/` and `wiki/Networking/<Topic>/`
- General reference topic: `pages/Learning/<Topic>/` and `wiki/<Topic>/`

Ask the user if the placement is unclear.

**2. Create the source directory**

Create `pages/Learning/<Topic>/` (or `pages/Learning/Networking/<Topic>/`).

Create `<topic>-contents.md` — source index file. Seed with a header row and empty table (two columns — see schema.md → Bulleted Blocks Required in Contents/Index Files → Table columns):

```markdown
# <Topic> Sources

**Parent Directory:** [[contents]]

| File | Description |
|---|---|
```

**3. Create the wiki directory**

Create `wiki/<Topic>/` (or `wiki/Networking/<Topic>/`).

Create `<topic>-index.md` — master index for this topic. Include full frontmatter (`Last updated`, `Summary`, `Related`, `Parent Index: [[index]]`, `Linted: never`) and a stub body. Individual synthesized pages will live in subtopic subdirectories: `wiki/<Topic>/<Subtopic>/<name>.md`.

**4. Update `pages/contents.md`** (Logseq sidebar)

Add entries under both the Sources and Wiki sections. Follow the tab-indentation convention from schema.md. Use `Write` (full rewrite), not `Edit`.

**5. Update `wiki/index.md`**

Add a row to the Projects table (or a new section if this is a reference domain, not a project).

**6. Update `wiki/Networking/networking-index.md`** if the new topic lives under `wiki/Networking/`.

**7. Append a journal entry to `journals/YYYY_MM_DD.md`:**

```markdown
## Manual Edit

- **Pages:** [[<topic>-index]], [[<topic>-contents]]
- **Reason:** Added new topic `<Topic>` — pages/Learning/<Topic>/ and wiki/<Topic>/ created
```
