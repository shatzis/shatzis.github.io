---
layout: page
title: Engineering
permalink: /engineering/
description: Things I have designed, analyzed and built.
nav: true
nav_order: 1
---

<div class="projects">
  {% assign cards = site.projects | where: "category", "engineering" | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in cards %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
