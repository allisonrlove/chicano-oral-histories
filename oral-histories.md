---
# =============================================================================
# ORAL HISTORIES
#
# HOW TO EDIT
#  - "narrators:" below makes the portrait cards. Each narrator is one block:
#      title:     narrator's name
#      summary:   a short line (e.g. their work or organization)
#      thumbnail: portrait, e.g. /assets/images/jane-doe.jpg
#      url:       the page about this narrator (e.g. /oral-histories/jane-doe).
#                 Leave "url" out and the card simply won't be clickable yet.
#  - To ADD a narrator: copy a block and paste it under the last one.
#  - Each narrator's own page (interview video/audio, transcript, archive
#    materials) can be a new .md file; copy this file as a starting point.
#  - An interactive map (as on Chicana Voices Project) can be added later with the
#    existing "nav/map.html" include and the "map" layout. Ask a developer.
# =============================================================================
layout: base
title: Oral Histories
summary: "Interviews with Chicana women who shaped New Mexico through labor and community organizing."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project

narrators:
  - title: "[Narrator Name]"
    summary: "Short description of this narrator."
    thumbnail: /assets/images/placeholder-portrait.svg
  - title: "[Narrator Name]"
    summary: "Short description of this narrator."
    thumbnail: /assets/images/placeholder-portrait.svg
  - title: "[Narrator Name]"
    summary: "Short description of this narrator."
    thumbnail: /assets/images/placeholder-portrait.svg
---

{% include typography/alert.html class="info" title="Interviews coming soon" text="Data collection begins soon. Video and audio interviews, verified transcripts, and archive materials will be shared here as they are completed." %}

## Narrators

{% include nav/card-grid.html cards=page.narrators %}

## Map

<div class="placeholder-panel">
  <div>
    <i class="fa-solid fa-map-location-dot" aria-hidden="true"></i>
    <p>An interactive map of narrators and places will appear here.</p>
  </div>
</div>
