---
# =============================================================================
# MEET THE TEAM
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
title: Meet the Team
summary: "The researchers and collaborators behind the Women’s Work in New Mexico oral history project."

header-image: /assets/images/hero-placeholder.svg
header-tier: banner
header-eyebrow: Chicana/o Studies Oral History Project
header-subtitle: The people carrying this project forward.

team-members:
  - title: Dr. Divana Olivas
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

<h2 class="section-label"><span>Research Team</span></h2>

{% include nav/team-list.html members=page.team-members %}

{% if page.collaborators %}
<h2 class="section-label"><span>Collaborators</span></h2>

<p class="section-intro">Placeholder text. As the project grows, community partners and advisors will be introduced here.</p>

{% include nav/team-list.html members=page.collaborators %}
{% endif %}
