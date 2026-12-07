---
title: "Week 14 — Comparing segmentations: Dice, Jaccard, and surface distances"
week: Week14
---

*Week14 · 8 code cells*

Once a segmentation exists (by thresholding, an active contour, or an atlas) the next question is *how good is it?* The usual answer is to compare it with a reference mask using **set theory**. For a segmentation mask and a reference mask (2-D pixels or 3-D voxels):

## Open this notebook

- [View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) — rendered with outputs
- [Open in nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) — clean static render
- [Open in Google Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) — run it in the browser
- [Download .ipynb](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_Overlap_Metrics.ipynb)

<p class="backlinks"><a href="{{ '/week14/' | relative_url }}">← Week14</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a> · <a href="{{ '/' | relative_url }}">Home</a></p>