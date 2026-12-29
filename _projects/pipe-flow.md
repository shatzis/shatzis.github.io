---
layout: page
title: "Checking a flow simulation"
description: "An Ansys Fluent model of laminar pipe flow that came within 0.1% of the exact solution."
img: assets/img/pipe-flow.png
category: engineering
importance: 5
---

Before trusting simulation software with a hard problem, it helps to test it on one with a known answer. My senior design team modeled laminar flow in a small tube and compared the results with the exact solution.

## What we did

- Set up a 2D axisymmetric model in Ansys Fluent
- Ran it on three meshes of 500, 2,000 and 8,000 cells
- Compared the centerline velocity, pressure gradient, wall friction and entrance length with calculated values

## Result

On the finest mesh, the fully developed flow matched the exact solution within 0.1%. Each time the cells were halved in size, the velocity error dropped about four times, which is what the method should do.

**Tools:** Ansys Workbench, Ansys Fluent
