---
# =============================================================================
# ABOUT  (history + meet the team)
#
# HOW TO EDIT
#  - Each person is one block under "team-members:" below.
#      title:       the person's name
#      summary:     their role (shown in small capitals)
#      description: a line or two about them
#      thumbnail:   path to a square portrait, e.g. assets/images/jane-doe.jpg
#                   (no slash at the start; leave the placeholder until you have one)
#      url:         OPTIONAL. A link for the person's name (bio page, website)
#  - To ADD a person: copy a whole block (the lines starting at "- title:")
#    and paste it under the last person.
#  - To REMOVE a person: delete their block.
#  - The order here is the order on the page.
#  - "collaborators:" works the same way, for community partners and the
#    advisory board. Leave it empty (delete the blocks) to hide that section.
# =============================================================================
layout: base
title: About
summary: "The history, researchers and collaborators behind the Women’s Work in New Mexico oral history project."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project
header-subtitle: The people carrying this project forward.

team-members:
  - title: "[Name]"
    summary: Principal Investigator
    description: "Chicana/o Studies, University of New Mexico. [Add a short bio here.]"
    thumbnail: assets/images/portrait-1.svg

  - title: "[Name]"
    summary: Graduate Project Assistant
    description: "Short bio to come."
    thumbnail: assets/images/portrait-2.svg

  - title: "[Name]"
    summary: Graduate Project Assistant
    description: "Short bio to come."
    thumbnail: assets/images/portrait-3.svg

collaborators:
  - title: "[Collaborator Name]"
    summary: Community Partner
    description: "Organization or affiliation."
    thumbnail: assets/images/portrait-4.svg
  - title: "[Collaborator Name]"
    summary: Community Advisory Board
    description: "Organization or affiliation."
    thumbnail: assets/images/portrait-4.svg
  - title: "[Collaborator Name]"
    summary: Community Advisory Board
    description: "Organization or affiliation."
    thumbnail: assets/images/portrait-4.svg
---

<h2 class="section-label"><span>History</span></h2>

<div class="history">

<p class="history__lede">New Mexicans have always known and recognized the various labor struggles and revolutions that have taken place on its soil and have always sought to champion working-class people and their rights to humane and fair labor practices. New Mexico has been home to many revolutionary labor organizations including <em>Las Gorras Blancas</em>, formed in 1890 (Aragon 2025) who sought to protect their land and labor from invading Anglo forces in Las Vegas, New Mexico and the <em>Labor Council for Latin American Advancement</em> founded by several Latinx labor leaders in Albuquerque, New Mexico in 1973 (Vargas 2020) to ensure equal pay and union protections for Latinx workers.</p>

<div class="history__layout">

<div class="history__body">

<p>Women’s labor in New Mexico has always had a rich, albeit somewhat obscured history even before New Mexico became an official state within the United States on January 6, 1912. Despite the limitation of having virtually no legal or social representation, women in New Mexico have always found ways of advocating for themselves and their communities, fighting alongside their male counterparts for better wages, improved working conditions and a place within the workforce across all trades.</p>

<p>The contributions of Nuevo Mexicanas cannot be understated as we can see through the records that detail the women that largely kept their family farms afloat in the early 1900s where 86% of women in New Mexico lived in rural communities (Jensen 1983, pp. 61). Many women, both Anglo and of Mexican descent were largely left to tend to their land while their husbands sought work outside the farms, which eventually led to the survival of New Mexico families during the Great Depression in the 1930s.</p>

<p>However, Mexicana and Indigenous women have faced a layered form of discrimination, with many Anglo women receiving most if not all public assistance and legal ownership of property within New Mexico when women were allowed anything at all. Many Mexicana and Indigenous women survived both racial and gendered oppressions and fought for equal rights under law, as we see from the monumental labor activism of native New Mexicana Dolores Huerta who co-founded the United Farmworkers of America (UFW) and advocated for labor rights her entire life and the many Mexicanas and Chicancas involved in the “Salt of the Earth” strike against Empire Zinc in the 1950s (Cargill 1983).</p>

<p>tales of Carmelita Torres, a teenage Mexicana who led the Bath Riots in which she led Mexicana domestic workers to revolt against the dangerous practices of gasoline baths upon crossing the border in 1917</p>

<p>Despite these critical and revolutionary events, the gap in this history has been significant and does not clearly illustrate the changing landscape of labor and community organizing for Chicana, Mexicana and Indigenous women within New Mexico. Since the 1950s we have seen these women come together to unionize their workplaces, including the St. Vincent hospital nurses fight for a union in Santa Fe in 1974 to more contemporary struggles for visibility across community organizations in New Mexico including union and national organizations.</p>

</div>

<aside class="timeline" aria-label="Timeline of events mentioned">
  <h3 class="timeline__title">Moments in the story</h3>
  <ol class="timeline__list">
    <li><span class="timeline__year">1890</span> Las Gorras Blancas formed</li>
    <li><span class="timeline__year">1912</span> New Mexico becomes a state</li>
    <li><span class="timeline__year">1917</span> Carmelita Torres and the Bath Riots</li>
    <li><span class="timeline__year">1930s</span> Great Depression; women sustain family farms</li>
    <li><span class="timeline__year">1950s</span> “Salt of the Earth” strike against Empire Zinc</li>
    <li><span class="timeline__year">1973</span> Labor Council for Latin American Advancement founded</li>
    <li><span class="timeline__year">1974</span> St. Vincent hospital nurses organize in Santa Fe</li>
  </ol>
</aside>

</div>

</div>

<h2 class="section-label"><span>Research Team</span></h2>

{% include nav/team-list.html members=page.team-members %}

{% if page.collaborators %}
<h2 class="section-label"><span>Collaborators</span></h2>

<p class="section-intro">Placeholder text. As the project grows, community partners and advisors will be introduced here.</p>

{% include nav/team-list.html members=page.collaborators %}
{% endif %}
