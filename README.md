# Parallax status

The status page for [Parallax](https://parallax-presentations.com): whether
the site, saving and the AI connector are up, their uptime by day, and any
incidents. It's checked every 5 minutes from GitHub, apart from Parallax's
own server, so it stays up when Parallax is down.

## Posting an incident

An incident is an issue here with the `incident` label. Only issues and
comments from the repo's owner and collaborators appear on the page.

- **Start one:** open an issue, label it `incident`, and say what's affected
  and that saved presentations are safe (if they are).
- **Update it:** add a comment. Each comment is an update, newest first.
- **Resolve it:** close the issue.

The page is rebuilt within a minute or two of each change.

From a terminal:

    gh issue create -R jbirky/parallax-status -l incident -t "Saving is failing" -b "We're looking into it."
    gh issue comment 1 -R jbirky/parallax-status -b "Fixed; saves work again."
    gh issue close 1 -R jbirky/parallax-status

The page is built by `scripts/monitor/status-page.py` in
[jbirky/parallax-presentations](https://github.com/jbirky/parallax-presentations).
