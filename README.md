# Ke Ala Mahina — Support Site

Support, FAQ, and privacy pages for **Ke Ala Mahina**, an iOS app that brings the
traditional Hawaiian lunar calendar to iPhone — all 30 named moon phases with the
cultural guidance for fishing, farming, and daily life attached to each.

## Live pages

| Page | URL |
|------|-----|
| Home | https://conching.github.io/kealamahina-support/ |
| Support & FAQ | https://conching.github.io/kealamahina-support/support |
| Privacy Policy | https://conching.github.io/kealamahina-support/privacy |

These URLs are published on the app's App Store listing. They need to stay
reachable for as long as the app is available.

## Stack

Static [Jekyll](https://jekyllrb.com/) site, built and served by GitHub Pages
from `main`. There is no local build step.

| Path | Purpose |
|------|---------|
| `index.md`, `support.md`, `privacy.md` | Page content (kramdown, `parse_block_html` on so inline HTML works) |
| `_layouts/default.html` | Shared page shell, nav, and styles |
| `_config.yml` | Site title, description, and `baseurl` |

## Making changes

Edit the relevant `.md` file and push to `main`. GitHub Pages rebuilds
automatically, usually within a minute. Confirm the live URL afterward —
a broken support link is an App Store review issue.

Contact: kealamahina.app@gmail.com
