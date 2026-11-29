---
# =============================================================================
# CONTACT US
#
# HOW TO EDIT
#  - "info:" below is the card on the left. Replace the placeholders with real
#    details. Delete any line you don't need.
#  - The form on the right is a MOCK-UP and does not send anything yet. How to
#    connect it is explained in _includes/forms/interest-form.html.
# =============================================================================
layout: base
title: Contact Us
summary: "Contact the Women’s Work in New Mexico oral history project team."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project
header-subtitle: Questions, ideas or a story to share? We’d love to hear from you.

info:
  email: project-email@example.edu
  office: "Chicana/o Studies Department, University of New Mexico, Albuquerque, NM"
  social:
    - { icon: instagram, label: "@project_handle", url: "https://instagram.com/" }
    - { icon: facebook, label: "Project page", url: "https://facebook.com/" }
---

<div class="contact-grid">
  <div class="contact-card">
    <h2>Get in touch</h2>
    <p>Placeholder text. Add a sentence about what to contact the project for: questions, press, teaching with the materials, or sharing a story.</p>
    <ul class="contact-card__list">
      <li><i class="fa-solid fa-envelope" aria-hidden="true"></i><a href="mailto:{{ page.info.email }}">{{ page.info.email }}</a></li>
      <li><i class="fa-solid fa-location-dot" aria-hidden="true"></i><span>{{ page.info.office }}</span></li>
      {% for s in page.info.social %}
      <li><i class="fa-brands fa-{{ s.icon }}" aria-hidden="true"></i><a href="{{ s.url }}">{{ s.label }}</a></li>
      {% endfor %}
    </ul>
  </div>

  <div class="contact-form-wrap">
    <h2>Stay informed</h2>
    <p>Tell us a little about yourself and we’ll keep you posted as interviews are released.</p>
    {% include forms/interest-form.html %}
  </div>
</div>
