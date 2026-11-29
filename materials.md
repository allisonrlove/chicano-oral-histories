---
# =============================================================================
# MATERIALS
#
# HOW TO EDIT
#  - Each section below is a list in the top part of this file. Each entry is
#    one block of lines starting with a dash (-):
#      title:  name of the work      author: who made it     year: when
#      type:   a short tag (Book, Article, Archive, Film, Website...)
#      note:   one line about why it matters (optional)
#      url:    a link (optional; leave it out and the title is plain text)
#  - To ADD an entry: copy a block and paste it under the last one.
#  - To REMOVE an entry: delete its block.
#  - Entries marked "Placeholder" are examples. Replace them with real ones.
#  - Later, uploaded files (PDFs) can go in an "assets/files/" folder and be
#    linked with   url: /assets/files/my-file.pdf
# =============================================================================
layout: base
title: Materials
summary: "Bibliography, research materials and a reading list for the Women’s Work in New Mexico oral history project."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project
header-subtitle: Where to read, watch and dig deeper.

bibliography:
  - title: 500 Years of Chicana Women’s History
    author: Edited by Elizabeth “Betita” Martinez
    type: Book
    note: The model for this project’s planned photo book.
  - title: Placeholder book title
    author: Last Name, First Name
    year: Year
    type: Book
    note: A short note about this source.
  - title: Placeholder article title
    author: Last Name, First Name
    year: Year
    type: Article
    note: A short note about this source.
  - title: Placeholder source title
    author: Last Name, First Name
    year: Year
    type: Article

research:
  - title: Placeholder archive collection
    author: Name of archive or library
    type: Archive
    note: What is in the collection and how to access it.
  - title: Placeholder research document
    author: Project team
    type: Document
    note: Short description of this research material.
  - title: Placeholder photo collection
    author: Name of collection
    type: Photos
    note: Short description of these images.

reading:
  - title: Salt of the Earth
    author: Directed by Herbert J. Biberman
    year: 1954
    type: Film
    note: Dramatizes the Empire Zinc strike discussed on the home page.
  - title: Placeholder reading
    author: Last Name, First Name
    year: Year
    type: Book
    note: Why we recommend it.
  - title: Placeholder reading
    author: Last Name, First Name
    year: Year
    type: Article
    note: Why we recommend it.
---

{% include typography/alert.html class="info" text="This page is a work in progress. Materials will be added as the project develops." %}

<nav class="jump-links" aria-label="On this page">
  <a href="#bibliography"><span>01</span> Bibliography</a>
  <a href="#research-materials"><span>02</span> Research Materials</a>
  <a href="#reading-list"><span>03</span> Reading List</a>
</nav>

<h2 class="section-label" id="bibliography"><span>01 &middot; Bibliography</span></h2>

{% include nav/resource-list.html items=page.bibliography %}

<h2 class="section-label" id="research-materials"><span>02 &middot; Research Materials</span></h2>

{% include nav/resource-list.html items=page.research %}

<h2 class="section-label" id="reading-list"><span>03 &middot; Reading List</span></h2>

{% include nav/resource-list.html items=page.reading %}
