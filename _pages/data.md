---
layout: page
title: Data
permalink: /data/
description: Python tools and data work, including my internship with historic maps.
nav: true
nav_order: 2
---

<div class="projects">
  {% assign cards = site.projects | where: "category", "data" | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in cards %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
