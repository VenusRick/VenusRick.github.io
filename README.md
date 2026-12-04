# VenusRick.github.io

Personal academic homepage and research notes site built on [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io).

Live URL: <https://venusrick.github.io>

## Structure

| Path | Purpose |
| :--- | :--- |
| `_config.yml` | Site title, avatar, and sidebar links |
| `_data/navigation.yml` | Top navigation bar links |
| `_pages/about.md` | Homepage content (About Me and Research Notes) |
| `_pages/notes.md` | `/notes/` archive grouped by category |
| `_notes/` | Markdown research notes (auto-published as individual pages) |
| `images/` | Profile avatar (`avatar.jpg`) and note figures (`images/notes/`) |

## Workflow

### Add a Research Note
Place a `.md` file inside `_notes/` (subfolders supported) with front matter:

```yaml
---
title: "Your Note Title"
date: 2026-12-04
category: "Category (e.g., Paper Reading / Experiments / Survey)"
tags: [Tag1, Tag2]
summary: "Short summary (optional)"
---
```

### Publish Changes
```powershell
git add .
git commit -m "update notes"
git push
```
GitHub Pages rebuilds and publishes automatically within 1–2 minutes.
