---
title: "Week 14 — Segmentation, Registration & Shape Analysis"
---

Hands-on companions to the segmentation and registration lectures, using **synthetic images with known ground truth** so every method can be scored (Dice coefficient). The first notebook covers the simple, rule-based methods (thresholding, isocontouring, region growing, watershed); the second covers **active contours**, in which a curve is evolved by a PDE with physics-based regularization toward the edges of the object, including the **geodesic active contour** algorithm used in ITK-SNAP and available in SimpleITK. Later notebooks cover registration (atlas-based segmentation and mutual information) and **shape analysis** with spherical harmonics and Laplace–Beltrami eigenfunctions.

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

### [Week 14 — Comparing segmentations: Dice, Jaccard, and surface distances]({{ '/notebooks/week14-segmentation-overlap-metrics/' | relative_url }})

Once a segmentation exists (by thresholding, an active contour, or an atlas) the next question is *how good is it?* The usual answer is to compare it with a reference mask using **set theory**. For a segmentation mask and a reference mask (2-D pixels or 3-D voxels):

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Segmentation_Overlap_Metrics.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Segmentation_Overlap_Metrics.ipynb)

### [Week 14 — Shape analysis: surface correspondence, spherical harmonics (SPHARM), and Laplace–Beltrami bases]({{ '/notebooks/week14-shape-analysis-spherical-harmonics/' | relative_url }})

Registration and segmentation give us **surfaces** (meshes of an organ). To ask *how does this child's brain differ in shape from a standard atlas?* we have to compare surfaces, and that is not trivial:

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Analysis_Spherical_Harmonics.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Analysis_Spherical_Harmonics.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Analysis_Spherical_Harmonics.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Shape_Analysis_Spherical_Harmonics.ipynb)

### [Week 14 — Shape interpolation with spherical harmonics: from 30 cardiac phases to 500]({{ '/notebooks/week14-shape-interpolation-cardiac-motion/' | relative_url }})

A gated cardiac scan gives a limited number of **phases** (say 30) of the cardiac cycle. Suppose we want the shape at 500 time points, for a smooth movie or to resample the motion. We could interpolate between neighbouring phases, but only if we know which point on one surface **corresponds** to which point on the next. If two surfaces are defined on the same **point map** (the same parameterization), the problem becomes ordinary interpolation of a few numbers. This is the idea behind interpolating shape motion with spherical harmonics:

[View on GitHub](https://github.com/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) · [nbviewer](https://nbviewer.org/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) · [Open in Colab](https://colab.research.google.com/github/menonpg/BIOENG1340-2026/blob/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb) · [Download](https://raw.githubusercontent.com/menonpg/BIOENG1340-2026/main/Week14/Shape_Interpolation_Cardiac_Motion.ipynb)

<p class="backlinks"><a href="{{ '/' | relative_url }}">← Home</a> · <a href="{{ '/notebooks/' | relative_url }}">All notebooks</a></p>