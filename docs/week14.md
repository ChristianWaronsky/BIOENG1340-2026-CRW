---
title: "Week 14 — Segmentation: Thresholds, Watershed & Active Contours"
---

Hands-on companions to the segmentation lecture, using **synthetic images with known ground truth** so every method can be scored (Dice coefficient). The first notebook covers the simple, rule-based methods (thresholding, isocontouring, region growing, watershed); the second covers **active contours**, in which a curve is evolved by a PDE with physics-based regularization toward the edges of the object, including the **geodesic active contour** algorithm used in ITK-SNAP and available in SimpleITK.

[Browse this week on GitHub](https://github.com/menonpg/BIOENG1340-2026/tree/main/Week14)

## Notebooks

### [Week 14 — Active contours and level sets on synthetic images]({{ '/notebooks/week14-segmentation-activecontours-levelsets/' | relative_url }})

Rule-based methods (threshold, region growing, watershed) look only at intensities. **Active contours** instead evolve a curve (or surface) from an initial guess under a **PDE** that balances

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb)

### [Week 14 — Classical segmentation on synthetic images: threshold, isocontour, region growing, watershed]({{ '/notebooks/week14-segmentation-classical-methods/' | relative_url }})

The simple, rule-based segmentation methods behind most tools (including what you have used in ITK-SNAP and ParaView) are worth understanding on **synthetic images where the true answer is known**. We build a noisy image with two touching discs and an ellipse on a shaded background, then compare:

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_Classical_Methods.ipynb)

<p class="backlinks"><a href="{{ '/' | relative_url }}">← Home</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a></p>