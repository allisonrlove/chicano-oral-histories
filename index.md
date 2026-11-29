---
# =============================================================================
# HOME PAGE
#
# HOW TO EDIT
#  - Top of the page (everything between the --- lines) = the banner, the
#    scrolling strip, the timeline and the cards. Change the words after each
#    colon. Lines starting with # are notes and are ignored.
#  - To swap the banner picture: put a photo in assets/images/ and change the
#    header-image line, e.g.  header-image: /assets/images/my-photo.jpg
#  - Below the second --- line is the page text.
#  - The project description and historical context WORDING comes directly from
#    the project documents and is only split into pieces for layout. Do not edit
#    it without the project team's approval.
#  - The TIMELINE is a short summary written from the historical context text so
#    the page is easier to scan. It is not a project document: edit or delete it
#    freely (delete the "timeline:" list and the timeline line in the page text).
# =============================================================================
layout: base
title: Home
summary: "An oral history project of the University of New Mexico Chicana/o Studies Department documenting the labor and organizing of Chicana women in New Mexico."

# Banner
header-image: /assets/images/hero-bold.svg
header-tier: hero
header-eyebrow: Chicana/o Studies Oral History Project
header-title: Women’s Work in New Mexico
header-subtitle: Historical Perspectives and Contemporary Struggle

# Scrolling strip under the banner: short phrases, one per line.
marquee:
  - Oral history
  - Women’s labor
  - Community organizing
  - Nuevo México
  - Chicana voices
  - Late 1970s to today
  - Union organizing

# Timeline in the Historical Context section.
#   year: shown big     title: short heading     text: one short line
timeline:
  - year: "1890"
    title: Las Gorras Blancas
    text: Formed to protect land and labor in Las Vegas, New Mexico.
  - year: "1912"
    title: Statehood
    text: New Mexico becomes a state on January 6.
  - year: "1917"
    title: The Bath Riots
    text: Carmelita Torres leads Mexicana domestic workers in revolt at the border.
  - year: "1950s"
    title: Salt of the Earth
    text: The strike against Empire Zinc.
  - year: "1973"
    title: Labor Council
    text: Labor Council for Latin American Advancement founded in Albuquerque.
  - year: "1974"
    title: St. Vincent nurses
    text: Nurses fight for a union in Santa Fe.
  - year: "Now"
    title: This project
    text: Contemporary stories from the late 1970s to the present day.

# Cards near the bottom of the page.
#   title: card heading     summary: short line under it
#   url:   page it links to icon: a Font Awesome icon name (fontawesome.com/icons)
# To add a card, copy a block of four lines. To remove one, delete its block.
cards:
  - title: Meet the Team
    summary: The researchers behind the project.
    url: /team
    icon: users
  - title: Ethics Practices
    summary: The principles that guide our work.
    url: /ethics
    icon: scale-balanced
  - title: Materials
    summary: Bibliography, research materials and reading list.
    url: /materials
    icon: book-open
  - title: For Educators
    summary: Discussion questions, syllabi and assignments.
    url: /educators
    icon: chalkboard-user
  - title: Contact Us
    summary: Get in touch or stay informed.
    url: /contact
    icon: envelope
---

{% include layout/section.html style="strip" %}
{% include layout/marquee.html items=page.marquee %}
{% include layout/section-end.html %}

<h2 class="section-label"><span>About the Project</span></h2>

<div class="about">
  <p class="about__lede">Women’s Work in New Mexico: Historical Perspectives and Contemporary Struggle is a two year oral history project funded by State Representative Eleanor Chavez’s GRO (government results and opportunity) budget, and headed by Dr. Divana Olivas of the University of New Mexico’s Chicana/o Studies department. This project aims to fill the gaps in history with regard to the women whose labor transformed New Mexico.</p>
  <div class="about__cols">
    <div class="about__col">
      <span class="about__num">01</span>
      <p>The current scholarship on New Mexico labor history is largely centered on men’s stories, and significantly drops off after the mid-1970s. This project will focus on contemporary stories from the late-1970s to the present day, telling the story of Chicana women who shaped New Mexico through labor and community organizing.</p>
    </div>
    <div class="about__col">
      <span class="about__num">02</span>
      <p>In addition to beginning to fill this historical gap, this project seeks to challenge hegemonic perspectives on labor history, going beyond the separation of the “domestic” and “work” spheres to consider the ways that these areas are interconnected and informed by gender, race, and class. For the purposes of this project, we define ‘labor’ as waged work, and will be focusing broadly on organizing efforts surrounding labor. This will undoubtedly focus heavily on union organizing, but other kinds of community organizing will also be included, and special attention will be paid to the sociocultural contexts that this organizing takes place within.</p>
    </div>
  </div>
</div>

<div class="method">
  <span class="method__label">Methodology</span>
  <p>Our methodology follows a community-engaged oral history approach, with our data collection beginning in late Spring/Summer of next year. While the main goal of the project is to modernize Chicana Women’s Labor history, archival and historical research will also be conducted to place our research in context.</p>
</div>

<div class="outputs">
  <div class="output-card">
    <span class="output-card__label"><i class="fa-solid fa-globe" aria-hidden="true"></i> Output 01 &middot; Website</span>
    <p>The result of this project will be two-fold: by the end of the second year, we will have a publicly accessible website available, including video/audio of the interviews, verified transcripts, and contextual information in the form of historical essays, archival images, and case studies. Additionally, this website will house educational materials including discussion questions, suggested curriculum, and community-engaged project ideas.</p>
  </div>
  <div class="output-card output-card--alt">
    <span class="output-card__label"><i class="fa-solid fa-book" aria-hidden="true"></i> Output 02 &middot; Book</span>
    <p>The second major output of this project will be a completed book proposal, which will translate the content available on the website into a photo book modeled after 500 years of Chicana Women’s History, edited by Elizabeth “Betita” Martinez.</p>
  </div>
</div>

{% include layout/section.html style="warm" %}

<h2 class="section-label"><span>Historical Context</span></h2>

{% include typography/timeline.html items=page.timeline %}

<div class="prose-columns" markdown="1">

New Mexicans have always known and recognized the various labor struggles and revolutions that have taken place on its soil and have always sought to champion working-class people and their rights to humane and fair labor practices. New Mexico has been home to many revolutionary labor organizations including _Las Gorras Blancas_, formed in 1890 (Aragon 2025) who sought to protect their land and labor from invading Anglo forces in Las Vegas, New Mexico and the _Labor Council for Latin American Advancement_ founded by several Latinx labor leaders in Albuquerque, New Mexico in 1973 (Vargas 2020) to ensure equal pay and union protections for Latinx workers.

Women’s labor in New Mexico has always had a rich, albeit somewhat obscured history even before New Mexico became an official state within the United States on January 6, 1912. Despite the limitation of having virtually no legal or social representation, women in New Mexico have always found ways of advocating for themselves and their communities, fighting alongside their male counterparts for better wages, improved working conditions and a place within the workforce across all trades.

The contributions of Nuevo Mexicanas cannot be understated as we can see through the records that detail the women that largely kept their family farms afloat in the early 1900s where 86% of women in New Mexico lived in rural communities (Jensen 1983, pp. 61). Many women, both Anglo and of Mexican descent were largely left to tend to their land while their husbands sought work outside the farms, which eventually led to the survival of New Mexico families during the Great Depression in the 1930s. However, Mexicana and Indigenous women have faced a layered form of discrimination, with many Anglo women receiving most if not all public assistance and legal ownership of property within New Mexico when women were allowed anything at all. Many Mexicana and Indigenous women survived both racial and gendered oppressions and fought for equal rights under law, as we see from the monumental labor activism of native New Mexicana Dolores Huerta who co-founded the United Farmworkers of America (UFW) and advocated for labor rights her entire life and the many Mexicanas and Chicancas involved in the “Salt of the Earth” strike against Empire Zinc in the 1950s (Cargill 1983).

tales of Carmelita Torres, a teenage Mexicana who led the Bath Riots in which she led Mexicana domestic workers to revolt against the dangerous practices of gasoline baths upon crossing the border in 1917

Despite these critical and revolutionary events, the gap in this history has been significant and does not clearly illustrate the changing landscape of labor and community organizing for Chicana, Mexicana and Indigenous women within New Mexico. Since the 1950s we have seen these women come together to unionize their workplaces, including the St. Vincent hospital nurses fight for a union in Santa Fe in 1974 to more contemporary struggles for visibility across community organizations in New Mexico including union and national organizations.

</div>

{% include layout/section-end.html %}

<h2 class="section-label"><span>Featured Voices</span></h2>

{% include nav/portrait-grid.html items=site.narrators limit=4 %}

<div class="cta-band">
  <div>
    <strong>Explore the map</strong>
    <span>Every oral history is pinned to the place where the story happened.</span>
  </div>
  <a class="btn btn-primary" href="{{ '/oral-histories/' | relative_url }}">Open the map &rarr;</a>
</div>

<h2 class="section-label"><span>Explore the Project</span></h2>

{% include nav/card-grid.html cards=page.cards class="card-grid--compact" %}
