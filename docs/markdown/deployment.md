# Deployment

Table of contents: [README.md](README.md)

This page says how a change reaches the public status page, how to see that it worked, and how to undo it.

## Deploy

There's no test copy of the status page. When you push a change to `.upptimerc.yml` or `assets/`, the real page is
rebuilt from whichever branch you pushed to, so do not try things out on a branch. Push to `master`.

What happens next depends on what you changed:

- `.upptimerc.yml` holds the settings, including the list of checks. A change to it starts the GitHub Actions workflow
  "Setup CI", which updates the records of the checks (the files in `history/`, `graphs/` and `api/`) and rebuilds the
  page. If you took a check off the list, "Setup CI" deletes its records too. Another workflow does the same cleanup
  every night.
- `assets/` holds the images and other files that the page uses. A change there starts "Static Site CI", which only
  rebuilds the page.
- Changes to other files don't start a rebuild, and don't need one.

Both workflows belong to Upptime, the open-source project that the page is made with (see
[architecture.md](architecture.md)).

## Check That It Worked

To see a workflow's last runs, give the name of its file, which is `setup.yml` for "Setup CI" and `site.yml` for "Static
Site CI":

```bash
gh run list --repo PuraVida-Technologies/pura-vida-status --workflow setup.yml --limit 5
```

When the run is `completed` and `success`, open the [status page](https://status.puravidabitcoin.io/) and look for your
change. If the run failed, `gh run view <run id> --log-failed` shows why.

## Go Back to the Previous Version

Upptime has probably added commits since yours, so revert only your own. Replace `<commit>` with its hash:

```bash
git pull --rebase
git revert <commit>
```

If your commit did not remove or rename a check, push now.

### If Your Commit Removed or Renamed a Check

Don't push the revert yet. It brings the check back, but not its records, because Upptime deleted those in a commit of
its own. If you push the revert alone, Upptime starts new records for the check. The old ones are still in git, so
restore them first:

1. Find the commit that deleted the records. Replace `<name>` with the name that the check's file in `history/` had,
   without `.yml`, such as `pura-vida-api`. After a rename, that is the old name:

   ```bash
   git log -1 --diff-filter=D --format=%H -- history/<name>.yml
   ```

2. That commit no longer has the files, so take them from the one before it. Replace `<that commit>` with the hash that
   the first command printed:

   ```bash
   git checkout <that commit>^ -- history/<name>.yml graphs/<name> api/<name>
   ```

3. Commit the restored files, and push them together with the revert. After a rename, "Setup CI" then deletes the
   records under the new name.
