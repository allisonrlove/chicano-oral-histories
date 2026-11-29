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
| Add oral history narrators / cards | `oral-histories.md` |
| Edit the ethics practices | `ethics.md` |
| Add contact people, later the interest form | `contact.md` |
| Add bibliography, research materials, reading list | `materials.md` |
| Add discussion questions, syllabi, assignments | `educators.md` |
| Change the footer | `_includes/layout/footer.html` |
| Change colors or fonts | `assets/css/themes/nuevo-mexico.css` (sections 1 and 2) |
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

{% include typography/pullquote.html text="A highlighted quote." %}
{% include typography/alert.html class="info" title="Heads up" text="A callout box." %}
```

Add `{: .lede}` on the line after a paragraph for larger intro text, or `{: .dropcap}` for a large first letter.

## Design

- **Palette:** olive green, terracotta, desert sand, sky blue and cream (from the project’s second color palette, slightly deepened so all text meets accessibility contrast).
- **Fonts:** Newsreader (headings) and Public Sans (body), loaded from Google Fonts.
- **Theme:** all of this lives in one file, `assets/css/themes/nuevo-mexico.css`, loaded by `theme_css: nuevo-mexico` in `_config.yml`. It overrides the Xanthan presets. To try a different look, copy that file, give it a new name and change `theme_css`.

## What was added to Xanthan

Existing Xanthan includes are used wherever possible (`nav/card-grid`, `nav/team-list`, `nav/contact-list`, `typography/alert`, `layout/header-image`, the top nav). New or changed pieces:

- `assets/css/themes/nuevo-mexico.css` — the theme (new)
- `_includes/layout/section.html`, `section-end.html` — colored page bands (new)
- `_includes/typography/pullquote.html` — highlighted quote (new)
- `_includes/nav/card.html` — optional `icon:` (Font Awesome name) on cards (changed)
- `_includes/html/html-head.html` — loads the theme and fonts (changed)
- `assets/images/hero-placeholder.svg`, `placeholder-portrait.svg` — placeholder art (new)
- All content from the earlier farming oral history project was removed.

## Planned features

- **Interactive map** of narrators (Xanthan already includes `nav/map.html` and a `map` layout).
- **Narrator pages** with interview video/audio, transcripts and archive materials.
- **Interest form** on the Contact page.

## Previewing locally

```
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000. Edits made on GitHub are published automatically by GitHub Pages.
