# Architecture

Table of contents: [README.md](README.md)

The [status page](https://status.puravidabitcoin.io/) tells people whether Pura Vida's services work. It has to stay up
when our own systems are down, so it runs entirely on GitHub, with no server of ours. We make it with
[Upptime](https://github.com/upptime/uptime-monitor), an open-source project.

**This repo is public, so NEVER add an address to it that the public should not know.**

## How It Works

The addresses to check are listed in `.upptimerc.yml`, Upptime's settings file, which is normally the only file we
change. One of the GitHub Actions workflows in `.github/workflows/` visits every address in that list. It's set to run
every 5 minutes, but GitHub often leaves more time than that between runs.

The workflows commit their records to this repo, in three folders. `history/` has the last state of each check,
`graphs/` has pictures of each check's response times, and `api/` has each check's uptime and response times as small
JSON files. Each incident is a GitHub issue with the label `status`.

GitHub Pages serves the status page from the branch `gh-pages`. A workflow builds the page from the settings and
`assets/`, once a day and whenever one of those changes. Visitors still see the current state, because their browser
reads the records and incidents straight from this repo and its issues.

## What Happens When a Check Fails

1. The workflow tries the address twice more, seconds apart, so that a short interruption does not count.
   [usage.md](usage.md#add-or-change-a-check) says which answers count as up.
2. If the address still fails, the workflow records the failure, opens an issue, and sends us a message.
3. When the address answers again, the workflow comments on the issue, closes it, and sends us another message.

If the interruption was over within 15 minutes, Upptime usually deletes its issue. The commits of `history/` still show
the interruption.

## Which Checks Belong on the Status Page

The status page has only broad checks that a customer understands: is the website up, can people pay, does the API
answer. Checks of single services belong on the [detailed status page](https://status.detail.puravidabitcoin.io/), which
another system serves. That system can go down too. We'd notice, because one of our checks here, "Service Monitoring
System", visits it.

## What Upptime Overwrites

Upptime and its workflows write to these files themselves:

- **The workflow files.** Every night Upptime replaces its own eight files, so a change to them does not last. What can
  be changed about them is a setting in `.upptimerc.yml`. A workflow that we add ourselves stays.
- **Parts of the root [README.md](../../README.md):** the title, the badges, and the table between the two `status
  pages` comments. The rest of that file is ours, but Upptime reformats it, so expect its formatting to change after you
  edit it.
- **The file `.gitattributes`.**
- **The records** in `history/`, `graphs/` and `api/`. The workflows write them, so they MUST NOT be edited by hand.
