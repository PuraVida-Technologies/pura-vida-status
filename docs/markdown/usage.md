# Usage

Table of contents: [README.md](README.md)

The [Pura Vida status page](https://status.puravidabitcoin.io/) shows customers whether our services are up. This guide
explains how to change what it checks and how to hide a false alarm. The page is made with an open-source project called
Upptime, and [architecture.md](architecture.md) explains how that works.

You can do nearly everything on GitHub's website: edit the files, open and label issues, and start and follow workflows
on the "Actions" page. [deployment.md](deployment.md) says how a change reaches the page, and how to undo it. **There's
no test copy of the page, so read deployment.md before your first change.**

## Add or Change a Check

Every check is an entry in the `sites` list in `.upptimerc.yml`, which is Upptime's settings file. Edit the list and
push to `master`:

```yaml
sites:
  - name: Pura Vida Website
    url: https://puravidabitcoin.io/
```

Upptime's documentation explains every setting (see [external-resources.md](external-resources.md)).

A service counts as up when it answers within 60 seconds with an HTTP status from 200 to 208, 226, or from 300 to 308.
That isn't enough for a GraphQL API, which can answer 200 even when it fails. So the check "Pura Vida API" also uses the
setting `__dangerous__body_down: "errors"`, which counts the service as down when the word `errors` is in the answer.

### Rename a Check

Upptime files a check's records under its name, so **renaming a check deletes its uptime, response times and graphs from
the status page**, and the new name starts from nothing. Only its past incidents stay. To keep the history, add `slug:`
to the check when you rename it, and set it to the name of the check's existing file in `history/`, without `.yml`.

### Stop a Check

Upptime can't pause a check, so the only way to stop one is to remove it from `sites`. That deletes the same records as
a rename does. If you want the check and its records back later, follow
[deployment.md](deployment.md#go-back-to-the-previous-version).

## Run the Checks Now

The checks run by themselves many times a day. If you don't want to wait to see whether a service is back, start their
workflow, `uptime.yml`, yourself:

```bash
gh workflow run uptime.yml --repo PuraVida-Technologies/pura-vida-status
```

## Hide a False Alarm

To hide a past incident from the status page, remove the label `status` from its issue. Its downtime then no longer
counts in the uptime percentage either, so only do this for a false alarm, and NEVER for a real outage. It can take up
to 2 minutes before the incident is gone for somebody who loads the page.
