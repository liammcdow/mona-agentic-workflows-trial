---
name: update-github-info
description: Draft website updates for a GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
  copilot-requests: none
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
engine:
  id: copilot
  model: gpt-5-mini
model-routing: false
---

# Update the GitHub Info page

Read `notes/mona-notes.md`. Check the GitHub Blog and the GitHub Changelog (github.blog/changelog) for items
published since the last update. Update `site/content/github-info.md` with a short,
accurate summary of anything new, naming the source of each change. Open a draft
pull request for review. Do not write to any other file.
