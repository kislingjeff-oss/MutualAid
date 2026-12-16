---
type: app
title: "Mutual Aid Reference — interactive web app"
description: "Standalone interactive page combining Jeff's mutual-aid writings index and the Iowa Mutual Aid current-projects summary, for Bear Creek Friends Meeting's discernment work."
tags: ["mutual aid", "Bear Creek", "app", "GitHub Pages"]
status: draft
date: 2026-10-25
author: "Jeff Kisling"
generated: { by: process:llm-claude/1, at: 2026-10-25T12:45:00Z }
sources:
  - id: mutual-aid-writings-index
    resource: mutual-aid-writings-index.md
    title: "Everything Jeff Has Written About Mutual Aid"
    author: human:jkisling
    last_modified: 2026-10-25
  - id: iowa-mutual-aid-current-projects
    resource: ../Iowa Mutual Aid/iowa-mutual-aid-current-projects.md
    title: "Iowa Mutual Aid — Current Projects"
    author: human:jkisling
    last_modified: 2026-10-25
---

# Mutual Aid Reference — interactive web app

A single-page interactive app with two tabs: a searchable, filterable index of Jeff's own mutual-aid writings across all eight blogs, and a card view of Iowa Mutual Aid's current operating projects (with the Prison Abolition Letter Writing Project flagged as Jeff's own past work).

**File:** `0  GitHub/Bear Creek Mutual Aid Reference/index.html`

**Published URL:** not yet published — the publish script needs to be run from Jeff's own machine (the GitHub token lives outside what this session can read). To publish: drag the `Bear Creek Mutual Aid Reference` folder onto `Publish to GitHub Pages.bat`, or run
```
cd "0  GitHub"
python3 publish-to-github-pages.py "Bear Creek Mutual Aid Reference" --dry-run
python3 publish-to-github-pages.py "Bear Creek Mutual Aid Reference"
```
Once published, the live URL will be `https://kislingjeff-oss.github.io/BearCreekMutualAidReference/` — update this record with the confirmed URL once it resolves.

**Immediate preview (no publish step needed):** a Claude Artifact version of the same page is already live at https://claude.ai/artifact/JkUtkfWv8YbgBzDBGRaxZv
