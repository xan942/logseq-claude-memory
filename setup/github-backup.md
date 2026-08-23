# Optional: Private GitHub Backup

This sets up periodic git pushes to a **private** GitHub repository as an off-site backup.
It is entirely optional — the wiki functions fully without it.

**What this is NOT:** This is not the write-back mechanism. Claude writes files directly
to your local filesystem. This is purely a backup of the wiki directory to GitHub.

**Keep this separate from any public repo.** If you cloned this template from a public
GitHub repo (`origin`), do not push your real wiki content there — set up a second,
private repo and remote for backups, as below.

---

## Create a Private Repo on GitHub

1. Go to https://github.com/new
2. Name it `logseq-wiki-backup` (or any name)
3. Set visibility to **Private**
4. Do not initialise with a README — it needs to be empty

Or, with the `gh` CLI:

```bash
# gh repo create: create a new GitHub repo
# --private: visibility is private, not public
# --description: shown on the repo page
gh repo create logseq-wiki-backup --private \
    --description "Private backup of my logseq-wiki vault"
```

---

## Set Up a Separate Git Remote for Backup

If `origin` currently points at a public template repo, add a second remote for your
private backup instead of pushing real content there:

```bash
cd ~/Nextcloud/logseq-wiki

# Add the backup remote — use your GitHub username
git remote add backup https://github.com/YOUR_USERNAME/logseq-wiki-backup

# Verify remotes
git remote -v
```

If this vault directory has no need to track a public template at all, it's simpler to
just point `origin` itself at the private backup repo instead of juggling two remotes —
see `git remote remove origin` / `git remote add origin <private-repo-url>`.

---

## Authenticating the Backup Push

**Simplest option — the `gh` CLI:** if you're already logged in (`gh auth status`), run
`gh auth setup-git` once. This configures git's credential helper to use your `gh` login
for GitHub pushes, with no token file to manage. This works well for pushes you run
yourself, but unattended cron jobs may need the desktop session's credential store
(keyring) to be unlocked — test a cron-triggered push before relying on it.

**More robust for unattended cron — a stored token:** generate a fine-grained personal
access token (repo scope, scoped to just the backup repo) and store it in a protected file:

```bash
# Store the token — not in ~/.bashrc
mkdir -p ~/.config/logseq-wiki
echo 'ghp_your_token_here' > ~/.config/logseq-wiki/github-token
chmod 600 ~/.config/logseq-wiki/github-token
```

Configure git to use the token for the backup remote:

```bash
# Store credentials for the backup remote only
git config --local credential.helper \
    "store --file ~/.config/logseq-wiki/git-credentials"

# Write the credentials file
echo "https://YOUR_USERNAME:$(cat ~/.config/logseq-wiki/github-token)@github.com" \
    > ~/.config/logseq-wiki/git-credentials
chmod 600 ~/.config/logseq-wiki/git-credentials
```

---

## Automate Backup via Cron

```bash
# crontab -e
# Runs at 02:00 every night — commits any wiki changes and pushes to the private backup repo
0 2 * * * cd ~/Nextcloud/logseq-wiki && \
    git add -A && \
    git diff --cached --quiet || \
    git commit -m "backup: $(date '+\%Y-\%m-\%d')" && \
    git push backup main >> ~/.local/share/logseq-wiki/backup.log 2>&1
```

The `git diff --cached --quiet || ...` check means the commit only runs if there are
actual changes — no empty commits on quiet nights. Adjust the schedule (nightly, weekly,
etc.) to your preference.

Check the backup log:

```bash
cat ~/.local/share/logseq-wiki/backup.log
```

---

## What Gets Backed Up

`git add -A` picks up everything currently tracked plus any new files — `wiki/`, `pages/`,
`journals/`, `setup/`, `schema.md`, `CLAUDE.md`, `logseq/config.edn`. Add a `.gitignore` for
anything you don't want backed up (e.g. Logseq's own internal churn/cache directories,
`logseq/.recycle/` and `logseq/bak/`).

---

## Privacy Reminder

Even in a private GitHub repo, your data is stored on GitHub's (Microsoft's) servers.
If your wiki contains sensitive personal information, consider whether this backup method
is appropriate for your threat model. Alternatives:
- Local backup only: `rsync -av ~/Nextcloud/logseq-wiki/ /path/to/backups/logseq-wiki/`
- Encrypted backup: use `restic` or `borgbackup` to a local or remote destination
