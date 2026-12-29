---
layout: page
title: Teaching
permalink: /teaching/
description: Tutorials, courses and workshops that help people pick up new technology.
nav: true
nav_order: 3
---

<div class="projects">
  {% assign cards = site.projects | where: "category", "teaching" | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in cards %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
