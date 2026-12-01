---
title: "Week 14 — Registration and atlas-based segmentation on synthetic images"
week: Week14
---

*Week14 · 6 code cells*

**Registration** is the process of finding the transformation that moves one object (a surface, a point set, or an image) into alignment with another. Once you have it, you can **transfer information** between the two. The most useful case is an **atlas**: if an atlas has been perfectly segmented (chambers of the heart, the hippocampus in the brain), mapping the atlas onto a patient tells you where those regions are in the patient **without ever segmenting the patient image**.

## Open this notebook

- [View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) — rendered with outputs
- [Open in nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) — clean static render
- [Open in Google Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) — run it in the browser
- [Download .ipynb](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Registration_Atlas_Segmentation.ipynb)

<p class="backlinks"><a href="{{ '/week14/' | relative_url }}">← Week14</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a> · <a href="{{ '/' | relative_url }}">Home</a></p>