# Women’s Work in New Mexico — Chicana/o Studies Oral History Project

Website for the University of New Mexico Chicana/o Studies Department’s oral history project. It is a [Xanthan](https://xanthan-web.github.io/) (Jekyll) site, so every page is a plain text file you can edit in the GitHub web editor — no coding needed for everyday changes.

> This is a mock-up. Wording marked `[in brackets]` or “Placeholder” is a stand-in to be replaced.

## Quick guide: how to change things

| I want to… | Edit this file |
|---|---|
| Change the site title, tagline or description | `_config.yml` |
| Add, rename or reorder menu tabs | `_data/nav-top.yml` |
| Change the home page banner, text or cards | `index.md` |
| Add or edit team members | `team.md` |
| Add an oral history narrator (own page + map pin + card) | a new file in `_narrators/` (copy `narrator-01.md`) |
| Change the oral histories landing page text | `oral-histories.md` |
| Edit the ethics practices | `ethics.md` |
| Add contact people, later the interest form | `contact.md` |
| Add bibliography, research materials, reading list | `materials.md` |
| Add discussion questions, syllabi, assignments | `educators.md` |
| Change the footer | `_includes/layout/footer.html` |
| Change colors or fonts | `assets/css/themes/nuevo-mexico-bold.css` (top of file: `:root` variables) |
| Switch between the two looks | `theme_css:` in `_config.yml` (see Design) |
| Replace images | put the file in `assets/images/` and update the path in the page |

Every page starts with a comment box (lines beginning `#`) explaining how to edit it. The part between the two `---` lines is the page’s settings (banner, cards, people). Everything below is the page text, written in [Markdown](https://www.markdownguide.org/basic-syntax/).

> The project description, historical context and ethics wording come straight from the project documents. Please don’t change them without the team’s approval.

### Add a new page

1. Copy an existing page (e.g. `materials.md`) and rename it, e.g. `partners.md`.
2. Change `title:` and the text.
3. Add it to the menu in `_data/nav-top.yml` with `url: /partners`.

### Useful snippets

```liquid
{% include layout/section.html style="warm" %}   <!-- start a colored band: alt, cool or warm -->
...content...
{% include layout/section-end.html %}            <!-- end the band -->

{% include typography/alert.html class="info" title="Heads up" text="A callout box." %}
```

Add `{: .lede}` on the line after a paragraph for larger intro text, or `{: .dropcap}` for a large first letter.

## Design

- **Palette:** olive green, terracotta, desert sand, sky blue and cream (from the project’s second color palette, slightly deepened so text stays readable).
- **Two themes, easy to switch:** in `_config.yml`, set `theme_css:` to
  - `nuevo-mexico-bold` (current): bold condensed display type (Big Shoulders Display), mono labels (IBM Plex Mono), Newsreader body, dark nav, offset shadows.
  - `nuevo-mexico` (original): softer, editorial look (Newsreader + Public Sans).
  
  `nuevo-mexico-bold.css` imports the original and overrides it, so the original file is untouched. Both override the Xanthan presets.
- **Two kinds of CSS:** `assets/css/site-components.css` holds the layout for the project’s custom components (map, portraits, timeline, etc.) and works under either theme. The theme files hold colors, fonts and mood.

## What was added to Xanthan

Existing Xanthan includes are used wherever possible (`nav/card-grid`, `nav/team-list`, `nav/contact-list`, `typography/alert`, `layout/header-image`, the top nav). New or changed pieces:

- `assets/css/themes/nuevo-mexico.css`, `nuevo-mexico-bold.css` — the themes (new)
- `assets/css/site-components.css` — layout for the custom components below (new)
- `_includes/layout/section.html`, `section-end.html` — colored page bands (new)
- `_includes/layout/marquee.html` — scrolling keyword strip (new)
- `_includes/nav/nm-map.html` — interactive New Mexico map (new; Xanthan’s `nav/map.html` is a generic world map)
- `_includes/nav/portrait-grid.html` — compact narrator grid with filter chips (new)
- `_includes/nav/resource-list.html` — structured materials lists (new)
- `_includes/typography/timeline.html`, `accordion.html` — timeline and collapsible lists (new)
- `_includes/forms/interest-form.html` — interest form (new; a mock-up, not connected to anything yet)
- `_layouts/narrator.html` — individual oral history page (new)
- `_includes/nav/card.html` — optional `icon:` on cards (changed)
- `_includes/html/html-head.html`, `_layouts/base.html`, `_includes/layout/footer.html` — fonts, Leaflet, theme, footer (changed)
- `assets/images/hero-bold.svg`, `portrait-1..4.svg`, `hero-placeholder.svg`, `placeholder-portrait.svg` — placeholder art (new)
- All content from the earlier farming oral history project was removed.

## Oral histories and the map

- Each narrator is one file in `_narrators/` (a Jekyll collection). **To add one:** copy `narrator-01.md`, rename it, and edit the settings at the top (name, place, `lat`/`lng`, year, topics, image, video/audio, transcript). The page, card, filter chip and map pin are all generated automatically.
- The map (`_includes/nav/nm-map.html`) draws pins from the narrators’ `lat`/`lng`. The state outline is `assets/data/new-mexico.geojson` (US Census cartographic boundary file). The map needs an internet connection (Leaflet from a CDN and OpenStreetMap tiles) and must be viewed through a server, not by opening the file directly. The public OpenStreetMap tiles are fine for a mock-up; use a hosted tile provider for heavy production traffic.
- The 8 narrators, their pins and stories are **placeholders**.

## Notes

- The home page timeline is a short summary derived from the project text, not part of the original documents; delete that block in `index.md` if unwanted.
- The interest form on the Contact page does not send anything yet.

## Previewing locally

```
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000. Edits made on GitHub are published automatically by GitHub Pages.
