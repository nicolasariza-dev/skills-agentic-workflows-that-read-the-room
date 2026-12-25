---
name: update-github-info
description: Update the GitHub information page from current GitHub Blog sources
intent: Keep the GitHub information page current and useful for developers through a reviewed pull request.
model: copilot/gpt-5
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
    reviewers:
      - mona
---

# Update GitHub Info

Read `notes/mona-notes.md` and use those editorial guidelines throughout.

Web fetch and review:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical GitHub developments that help developers learn GitHub faster. Keep summaries short, preserve the site's useful structure, and mention the source when a change comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.

Open a pull request for Mona to review. If no meaningful update is supported by the fetched sources, call `noop` with a brief reason instead of creating a pull request.
