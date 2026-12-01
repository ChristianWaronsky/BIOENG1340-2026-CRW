---
title: "Week 14 — Classical segmentation on synthetic images: threshold, isocontour, region growing, watershed"
week: Week14
---

*Week14 · 6 code cells*

The simple, rule-based segmentation methods behind most tools (including what you have used in ITK-SNAP and ParaView) are worth understanding on **synthetic images where the true answer is known**. We build a noisy image with two touching discs and an ellipse on a shaded background, then compare:

## Open this notebook

- [View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) — rendered with outputs
- [Open in nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) — clean static render
- [Open in Google Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) — run it in the browser
- [Download .ipynb](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_Classical_Methods.ipynb)

<p class="backlinks"><a href="{{ '/week14/' | relative_url }}">← Week14</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a> · <a href="{{ '/' | relative_url }}">Home</a></p>