---
# =============================================================================
# FOR EDUCATORS
#
# HOW TO EDIT
#  - Each section is a list in the top part of this file. Each entry is a block
#    of lines starting with a dash (-). Copy a block to add one; delete a block
#    to remove one.
#      questions:   q = the question, a = a short note for the teacher
#      syllabi:     title, summary, meta (e.g. "Upper-division · 15 weeks"),
#                   url (link to the file once it exists)
#      assignments: title, summary, meta
#  - Everything marked "Placeholder" is an example. Replace it with real content.
#  - Uploaded files (PDFs) can go in "assets/files/" and be linked with
#    url: /assets/files/my-file.pdf
# =============================================================================
layout: base
title: For Educators
summary: "Discussion questions, suggested syllabi and sample assignments for teaching with the Women’s Work in New Mexico oral histories."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project
header-subtitle: Bring these voices into your classroom.

questions:
  - q: Placeholder discussion question about women’s labor in New Mexico.
    a: Placeholder note for instructors. Suggest which oral history or reading pairs well with this question.
  - q: Placeholder discussion question about the line between “domestic” and “work.”
    a: Placeholder note for instructors.
  - q: Placeholder discussion question about community organizing and unions.
    a: Placeholder note for instructors.
  - q: Placeholder discussion question about how oral history shapes what we know.
    a: Placeholder note for instructors.

syllabi:
  - title: Placeholder syllabus title
    summary: A one or two sentence description of the course and how the oral histories are used.
    meta: Upper-division · 15 weeks
    url: ""
  - title: Placeholder syllabus title
    summary: A one or two sentence description of the course and how the oral histories are used.
    meta: Lower-division · 8 weeks
    url: ""
  - title: Placeholder unit plan
    summary: A short unit that can be dropped into an existing course.
    meta: Any level · 2 weeks
    url: ""

assignments:
  - title: Placeholder assignment
    summary: A short description of the task and what students will produce.
    meta: Individual · 2 pages
  - title: Placeholder assignment
    summary: A short description of the task and what students will produce.
    meta: Small group · Presentation
  - title: Placeholder community project
    summary: A community-engaged project idea connected to the oral histories.
    meta: Class project · Semester
---

{% include typography/alert.html class="info" text="This page is a work in progress. Educational materials will be added as the project develops." %}

<h2 class="section-label"><span>Discussion Questions</span></h2>

{% include typography/accordion.html items=page.questions %}

<h2 class="section-label"><span>Suggested Syllabi</span></h2>

<div class="edu-grid">
  {% for s in page.syllabi %}
  <article class="edu-card">
    <span class="edu-card__meta">{{ s.meta }}</span>
    <h3>{{ s.title }}</h3>
    <p>{{ s.summary }}</p>
    {% if s.url and s.url != "" %}
    <a class="btn btn-outline-primary btn-sm" href="{{ s.url }}">Download</a>
    {% else %}
    <span class="edu-card__soon">Download coming soon</span>
    {% endif %}
  </article>
  {% endfor %}
</div>

<h2 class="section-label"><span>Sample Assignments</span></h2>

<div class="edu-grid">
  {% for a in page.assignments %}
  <article class="edu-card edu-card--alt">
    <span class="edu-card__meta">{{ a.meta }}</span>
    <h3>{{ a.title }}</h3>
    <p>{{ a.summary }}</p>
  </article>
  {% endfor %}
</div>
