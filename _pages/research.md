---
layout: page
title: Research
permalink: /research/
description: Sociology research and papers from my classes.
nav: true
nav_order: 4
---

<div class="projects">
  {% assign cards = site.projects | where: "category", "research" | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in cards %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
