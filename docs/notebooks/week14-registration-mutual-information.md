---
title: "Week 14 — Mutual information and image registration in ITK"
week: Week14
---

*Week14 · 9 code cells*

In the last notebook the atlas and the patient had the **same contrast**, so the squared difference of intensities was a fine cost function. Across **modalities** (T1 vs T2 MRI, CT vs MRI, PET vs MRI) the same tissue has *different* intensities, and a pixel-by-pixel difference is meaningless. **Mutual information (MI)** measures instead how well the intensity in one image **predicts** the intensity in the other, whatever the mapping is.

## Open this notebook

- [View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) — rendered with outputs
- [Open in nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) — clean static render
- [Open in Google Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) — run it in the browser
- [Download .ipynb](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Registration_Mutual_Information.ipynb)

<p class="backlinks"><a href="{{ '/week14/' | relative_url }}">← Week14</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a> · <a href="{{ '/' | relative_url }}">Home</a></p>