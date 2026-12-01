---
title: "Week 14 — Segmentation, Active Contours & Registration"
---

Hands-on companions to the segmentation and registration lectures, using **synthetic images with known ground truth** so every method can be scored (Dice coefficient). The first notebook covers the simple, rule-based methods (thresholding, isocontouring, region growing, watershed); the second covers **active contours**, in which a curve is evolved by a PDE with physics-based regularization toward the edges of the object, including the **geodesic active contour** algorithm used in ITK-SNAP and available in SimpleITK.

[Browse this week on GitHub](https://github.com/menonpg/BIOENG1340-2026/tree/main/Week14)

## Notebooks

### [Week 14 — Registration and atlas-based segmentation on synthetic images]({{ '/notebooks/week14-registration-atlas-segmentation/' | relative_url }})

**Registration** is the process of finding the transformation that moves one object (a surface, a point set, or an image) into alignment with another. Once you have it, you can **transfer information** between the two. The most useful case is an **atlas**: if an atlas has been perfectly segmented (chambers of the heart, the hippocampus in the brain), mapping the atlas onto a patient tells you where those regions are in the patient **without ever segmenting the patient image**.

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Atlas_Segmentation.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Registration_Atlas_Segmentation.ipynb)

### [Week 14 — Mutual information and image registration in ITK]({{ '/notebooks/week14-registration-mutual-information/' | relative_url }})

In the last notebook the atlas and the patient had the **same contrast**, so the squared difference of intensities was a fine cost function. Across **modalities** (T1 vs T2 MRI, CT vs MRI, PET vs MRI) the same tissue has *different* intensities, and a pixel-by-pixel difference is meaningless. **Mutual information (MI)** measures instead how well the intensity in one image **predicts** the intensity in the other, whatever the mapping is.

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Registration_Mutual_Information.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Registration_Mutual_Information.ipynb)

### [Week 14 — Active contours and level sets on synthetic images]({{ '/notebooks/week14-segmentation-activecontours-levelsets/' | relative_url }})

Rule-based methods (threshold, region growing, watershed) look only at intensities. **Active contours** instead evolve a curve (or surface) from an initial guess under a **PDE** that balances

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_ActiveContours_LevelSets.ipynb)

### [Week 14 — Classical segmentation on synthetic images: threshold, isocontour, region growing, watershed]({{ '/notebooks/week14-segmentation-classical-methods/' | relative_url }})

The simple, rule-based segmentation methods behind most tools (including what you have used in ITK-SNAP and ParaView) are worth understanding on **synthetic images where the true answer is known**. We build a noisy image with two touching discs and an ellipse on a shaded background, then compare:

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Classical_Methods.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_Classical_Methods.ipynb)

<p class="backlinks"><a href="{{ '/' | relative_url }}">← Home</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a></p>