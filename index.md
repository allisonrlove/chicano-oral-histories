---
# =============================================================================
# HOME PAGE
#
# HOW TO EDIT
#  - Top of the page (everything between the --- lines) = the banner.
#    Change the words after each colon. Lines starting with # are notes and are ignored.
#  - To swap the banner picture: put a photo in assets/images/ and change the
#    header-image line, e.g.  header-image: /assets/images/my-photo.jpg
#  - Below the second --- line is the page text.
#  - The project description wording comes directly from
#    the project documents and is only split into pieces for layout. Do not edit
#    it without the project team's approval. (The historical context now lives
#    in the "History" section of the About page, team.md.)
# =============================================================================
layout: base
title: Home
summary: "An oral history project of the University of New Mexico Chicana/o Studies Department documenting the labor and organizing of Chicana women in New Mexico."

# Banner
header-image: /assets/images/hero-placeholder.svg
header-tier: hero
header-eyebrow: Chicana/o Studies Oral History Project
header-title: Women’s Work in New Mexico
header-subtitle: Historical Perspectives and Contemporary Struggle

# Photos used around the page. To use a real photo, put it in assets/images/
# and change the image: line. Add credit: "Photo: Name, Archive" if needed.
photos:
  huerta:
    image: /assets/images/placeholder-photo.svg
    caption: Dolores Huerta
  torres:
    image: /assets/images/placeholder-photo.svg
    caption: Carmelita Torres and the 1917 Bath Riots, El Paso–Juárez border
  salt:
    image: /assets/images/placeholder-photo.svg
    caption: “Salt of the Earth” strike against Empire Zinc, 1950s
  nurses:
    image: /assets/images/placeholder-photo.svg
    caption: St. Vincent Hospital nurses, Santa Fe, 1974
  interview:
    image: /assets/images/placeholder-photo.svg
    caption: A community-engaged oral history interview
  band:
    image: /assets/images/placeholder-photo.svg
    caption: Las Gorras Blancas, Las Vegas, New Mexico
  book:
    image: /assets/images/placeholder-photo.svg
    caption: 500 Years of Chicana Women’s History, edited by Elizabeth “Betita” Martinez

---

<h2 class="section-label"><span>About the Project</span></h2>

<div class="home-intro">
  <p class="about__lede">Women’s Work in New Mexico: Historical Perspectives and Contemporary Struggle is a two year oral history project funded by State Representative Eleanor Chavez’s GRO (government results and opportunity) budget, and headed by Dr. Divana Olivas of the University of New Mexico’s Chicana/o Studies department. This project aims to fill the gaps in history with regard to the women whose labor transformed New Mexico.</p>

  <div class="collage">
    {% include images/photo.html image=page.photos.huerta.image caption=page.photos.huerta.caption credit=page.photos.huerta.credit class="collage__main" %}
    {% include images/photo.html image=page.photos.torres.image caption=page.photos.torres.caption credit=page.photos.torres.credit class="collage__inset" %}
  </div>
</div>

<div class="about-feature">
  {% include images/photo.html image=page.photos.salt.image caption=page.photos.salt.caption credit=page.photos.salt.credit %}
  <div class="about-feature__text">
    <h3 class="about-feature__label">The Gap</h3>
    <p>The current scholarship on New Mexico labor history is largely centered on men’s stories, and significantly drops off after the mid-1970s. This project will focus on contemporary stories from the late-1970s to the present day, telling the story of Chicana women who shaped New Mexico through labor and community organizing.</p>
  </div>
</div>

<div class="about-feature about-feature--flip">
  {% include images/photo.html image=page.photos.nurses.image caption=page.photos.nurses.caption credit=page.photos.nurses.credit %}
  <div class="about-feature__text">
    <h3 class="about-feature__label">The Approach</h3>
    <p>In addition to beginning to fill this historical gap, this project seeks to challenge hegemonic perspectives on labor history, going beyond the separation of the “domestic” and “work” spheres to consider the ways that these areas are interconnected and informed by gender, race, and class. For the purposes of this project, we define ‘labor’ as waged work, and will be focusing broadly on organizing efforts surrounding labor. This will undoubtedly focus heavily on union organizing, but other kinds of community organizing will also be included, and special attention will be paid to the sociocultural contexts that this organizing takes place within.</p>
  </div>
</div>

<div class="about-feature">
  {% include images/photo.html image=page.photos.interview.image caption=page.photos.interview.caption credit=page.photos.interview.credit %}
  <div class="about-feature__text">
    <h3 class="about-feature__label">Methodology</h3>
    <p>Our methodology follows a community-engaged oral history approach, with our data collection beginning in late Spring/Summer of next year. While the main goal of the project is to modernize Chicana Women’s Labor history, archival and historical research will also be conducted to place our research in context.</p>
  </div>
</div>

{% include layout/image-band.html image=page.photos.band.image text="The women whose labor transformed New Mexico." caption=page.photos.band.caption credit=page.photos.band.credit %}

<div class="outputs">
  <div class="outputs__item">
    <h3 class="about-feature__label">Output: Website</h3>
    <p>The result of this project will be two-fold: by the end of the second year, we will have a publicly accessible website available, including video/audio of the interviews, verified transcripts, and contextual information in the form of historical essays, archival images, and case studies. Additionally, this website will house educational materials including discussion questions, suggested curriculum, and community-engaged project ideas.</p>
  </div>
  <div class="outputs__item">
    <h3 class="about-feature__label">Output: Book</h3>
    <p>The second major output of this project will be a completed book proposal, which will translate the content available on the website into a photo book modeled after 500 years of Chicana Women’s History, edited by Elizabeth “Betita” Martinez.</p>
    {% include images/photo.html image=page.photos.book.image caption=page.photos.book.caption credit=page.photos.book.credit class="photo--small" %}
  </div>
</div>

<h2 class="section-label"><span>Featured Voices</span></h2>

{% include nav/portrait-grid.html items=site.narrators limit=4 %}

<p class="more-link"><a class="btn btn-primary" href="{{ '/oral-histories/' | relative_url }}">View all oral histories &rarr;</a></p>
