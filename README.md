# mvavilov.github.io

Website of Maxim G. Vavilov's group, Department of Physics, University of Wisconsin–Madison.
Live at <https://mvavilov.github.io>. GitHub Pages rebuilds the site a minute or two after every commit to `main`.

## Editing content

All content lives in plain-text data files in `_data/`. Edit them on github.com: open the file, click the pencil
icon, change it, and "Commit changes". Keep the indentation (two spaces) and the quotes as they are.

| What | File | How |
|---|---|---|
| News | `_data/news.yml` | Add an item at the top: `title`, `date` (YYYY-MM-DD), `summary`, `link` (or `""`), `category`. The home page shows the five newest; older ones fold under "Earlier news". |
| Publications page | `_data/publications.yml` | Add an entry at the top (newest first): `title`, `authors`, `journal` (e.g. `"Phys. Rev. B 101, 125414"`, or `""` for a preprint), `year`, `doi`, `arxiv`. |
| Research areas and their selected papers | `_data/research_areas/*.yml` and `_data/research_areas_index.yml` | See `_data/research_areas/README.md`. |
| Group members | `_data/members.yml`, photos in `members/` | See `members/README.md`. |
| Alumni | `_data/alumni.yml` | Three lists: `phd_alumni`, `postdoc_alumni`, `masters_undergrad_alumni` (the last also has `type`). |

Text on the home page itself (intro paragraph, research overview, collaborations, "Join the group") is in `index.md`.

## Files

- `index.md`: home page (intro, news, research, collaborations, group, join).
- `publications.md`: publications page, built from `_data/publications.yml`.
- `_layouts/default.html`, `_includes/`: page frame (header, footer) and the news line template.
- `css/site.css`: the only stylesheet. The site uses no JavaScript.
- `images/`, `members/`, `assets/`: photos, logos, favicon.

## Building locally (optional)

`bundle install && bundle exec jekyll serve`, then open <http://localhost:4000>.
