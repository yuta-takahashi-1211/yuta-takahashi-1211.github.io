---
layout: onepage
title: "Yuta Takahashi"
# Each entry is one section of the page and one item of the outline.
# Section text lives in _includes/sections/. Sub-items link to the h3
# headings inside a section (kramdown turns "### Working Papers" into
# id="working-papers").
sections:
  - id: about
    title: About
    include: sections/about.md
  - id: research
    title: Research
    include: sections/research.md
    children:
      - { id: published-papers, title: Published Papers }
      - { id: working-papers, title: Working Papers }
      - { id: papers-in-japanese, title: Papers in Japanese }
      - { id: works-in-progress, title: Works in Progress }
      - { id: other-publication, title: Other Publication }
  - id: teaching
    title: Teaching
    include: sections/teaching.md
  - id: ra
    title: RA Opportunities
    include: sections/ra.md
  - id: cv
    title: CV
---
