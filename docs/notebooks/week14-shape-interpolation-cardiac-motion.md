---
title: "Week 14 — Shape interpolation with spherical harmonics: from 30 cardiac phases to 500"
week: Week14
---

*Week14 · 7 code cells*

A gated cardiac scan gives a limited number of **phases** (say 30) of the cardiac cycle. Suppose we want the shape at 500 time points, for a smooth movie or to resample the motion. We could interpolate between neighbouring phases, but only if we know which point on one surface **corresponds** to which point on the next. If two surfaces are defined on the same **point map** (the same parameterization), the problem becomes ordinary interpolation of a few numbers. This is the idea behind interpolating shape motion with spherical harmonics:

## Open this notebook

- [View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) — rendered with outputs
- [Open in nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) — clean static render
- [Open in Google Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) — run it in the browser
- [Download .ipynb](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb)

<p class="backlinks"><a href="{{ '/week14/' | relative_url }}">← Week14</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a> · <a href="{{ '/' | relative_url }}">Home</a></p>