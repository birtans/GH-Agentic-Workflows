---
name: update-github-info
description: Keep the GitHub Info website current with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info website useful and current with concise, source-backed guidance for developers.
on:
  schedule: daily
  workflow_dispatch: {}
permissions:
  contents: read
  pull-requests: read
checkout: {}
tools:
  edit: true
  web-fetch: true
  github:
    mode: gh-proxy
    toolsets: [repos, pull_requests]
network:
  allowed: [github.blog, github.com, copilot]
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/ with the web-fetch
tool.

Identify only recent, relevant updates that are not already covered and that
help developers learn GitHub faster. Keep the page concise and practical,
preserve its existing editorial themes, and include a direct source link for
every new fact taken from the GitHub Blog or Changelog. Do not invent details
or add material when the sources provide no useful update.

Before proposing changes, check for an open pull request that already proposes
an overlapping update to `site/content/github-info.md`. If one exists, do not
create a duplicate; use `noop` with a brief explanation. Also use `noop` when
there is no sufficiently useful new information or the file needs no changes.

Edit only `site/content/github-info.md`. Submit any changes using the configured
`create-pull-request` safe output; never commit or push directly to `main`, and
never merge the pull request. Open a review-ready pull request addressed to
Mona, clearly asking her to review it before publication. Summarize the changes
and link the official sources in the pull request description.
