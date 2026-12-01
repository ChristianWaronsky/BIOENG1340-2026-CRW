# Week 14 — Segmentation: Thresholds, Watershed & Active Contours

Hands-on companions to the segmentation lecture, using **synthetic images with known ground truth** so every method can be scored (Dice coefficient). The first notebook covers the simple, rule-based methods (thresholding, isocontouring, region growing, watershed); the second covers **active contours**, in which a curve is evolved by a PDE with physics-based regularization toward the edges of the object, including the **geodesic active contour** algorithm used in ITK-SNAP and available in SimpleITK.

## Contents

| File | Description |
|------|-------------|
| [Segmentation_Classical_Methods.ipynb](Segmentation_Classical_Methods.ipynb) | A noisy, shaded phantom of two **touching discs** and an ellipse. **Otsu thresholding** (raw vs smoothed, Dice vs threshold); **isocontouring** and the half-maximum level; **region growing** (`ConnectedThreshold`, `ConfidenceConnected`) with merging and leakage; **watershed** (over-segmentation without markers, distance-transform markers to split touching objects, marker-controlled gradient watershed); summary table of failure modes. |
| [Segmentation_ActiveContours_LevelSets.ipynb](Segmentation_ActiveContours_LevelSets.ipynb) | The geodesic active contour level-set PDE ($\phi_t=g(\kappa c+\nu)\lvert\nabla\phi\rvert+a\,\nabla g\cdot\nabla\phi$). A classical **snake** (`skimage`), the **SimpleITK geodesic active contour** pipeline (anisotropic diffusion, gradient magnitude, sigmoid speed image, evolution snapshots), **leaking through a weak edge** and how to stop it, the effect of the **curvature** (regularization) scale on a noisy image, and a Dice comparison of threshold, snake, geodesic AC, and **Chan–Vese** on clean, weak-edge, and shaded images. |

## Environment

NumPy, SciPy, scikit-image (0.26), SimpleITK (2.5), and matplotlib.
