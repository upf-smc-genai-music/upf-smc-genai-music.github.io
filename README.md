# UPF-MTG - Generative AI Music Course

Website: https://upf-smc-genai-music.github.io/

This branch holds only the landing page (same Jekyll template as the course sites). Each edition of the course has its own repository and GitHub Pages site:

| Edition | Repository | Website |
|---|---|---|
| 2026-27 (current) | [2026](https://github.com/upf-smc-genai-music/2026) | https://upf-smc-genai-music.github.io/2026/ |
| 2025-26 | [2025](https://github.com/upf-smc-genai-music/2025) | https://upf-smc-genai-music.github.io/2025/ |
| 2024-25 | [2024](https://github.com/upf-smc-genai-music/2024) | https://upf-smc-genai-music.github.io/2024/ |

Edit course content in the edition's own repository, not here.

## What is here

- `_pages/about.md`: the landing page text (blurb, current and previous editions)
- `_includes/header.html`: top navigation (one link per edition)
- `_data/staff.yml`: instructors and the list of TAs per edition
- `lectures/`, `assignments/`, `assignments_pt2/`, `logistics/`, `resources/`: redirects from the old root URLs to the current edition (they keep `#anchors`)

## Starting a new year

1. Copy the previous edition into a new repository named `<start year>` (e.g. `2027`) and turn on Pages (Settings → Pages → Deploy from a branch → `main`, `/ (root)`).
2. In `_pages/about.md`, update "Current edition" and move the old year to the top of "Previous Editions".
3. In `_includes/header.html`, add the new year to the navigation.
4. Point the redirects at the new edition: replace `/2026/` with the new year in the five `index.html` files.
