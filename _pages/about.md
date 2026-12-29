---
layout: about
title: Home
permalink: /
subtitle: Mechanical engineering and sociology, University of Connecticut

profile:
  align: right
  image: portrait.png
  image_circular: false

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I'm an Honors student at the University of Connecticut, earning a B.S.E. in Mechanical Engineering and a B.A. in Sociology. I graduate in May 2027 and am looking for an entry-level role.

I manage Innovate Labs in the UConn School of Business, where I lead a team of about 20 students and we teach people to use technology like 3D printing, robotics and generative AI. In summer 2025 I was a data engineering intern at LightBoxRE, where I wrote Python tools that read and locate historic maps.

UConn Today profiled my work in [A researcher and mentor](https://today.uconn.edu/2024/10/month-of-discovery-sophia-hatzis-27-a-researcher-and-mentor/).

<style>
  .featured { clear: both; padding-top: 1.5rem; }
  .featured + .projects .card-title { font-size: 1.3rem; }
</style>

<h2 class="featured">Featured projects</h2>

<div class="projects">
  {% assign cards = site.projects | where: "featured", true | sort: "featured_order" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in cards %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
