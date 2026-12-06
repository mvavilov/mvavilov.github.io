# Research areas

Each file in this folder is one research area on the home page, with its selected papers.
`_data/research_areas_index.yml` lists which areas are shown, in order.

## Add or edit an area

Create or edit `_data/research_areas/<id>.yml`:

```yaml
id: my_area
title: My Research Area
icon: /assets/icons/themes/my_icon.svg   # drawn next to the title; leave out for no icon

selected_papers:
  - title: "Paper Title"
    authors: "Author Names"
    year: "2024"
    journal: "Phys. Rev. B 101, 125414"   # or "arXiv:2401.01234" for a preprint
    url: "https://doi.org/10.1103/..."    # the journal text links here
```

Then add the id to `_data/research_areas_index.yml`:

```yaml
areas:
  - fluxonium
  - my_area
```

Icons are small line drawings (48×48 SVG, `stroke="currentColor"`) in `assets/icons/themes/`, inserted into the
page so they follow the text colour. An `icon` path that doesn't exist is skipped.

Remove an id from that list (or comment it out with `#`) to hide the area without deleting its file.
`decoherence.yml` and `hybrid_systems.yml` are kept but hidden.
