# GWAS_VitisHybrid
Public data analysis files for Species- and population structure-informed genetic mapping improves identification of parent-specific contributions to leaf traits and disease resistance to foliar pathogens in hybrid grape manuscript

# Grapevine Leaf Morphometrics Analysis (`LH Grape Leaves`)
## Overview generated using AI from LH_GL_Procrustes.ipynb

## Overview
This repository contains the end-to-end Python morphometrics pipeline used to extract, align, and analyze grapevine leaf shapes from 126 scanned `.tif` images. Using 599 interpolated pseudo-landmarks, Generalized Procrustes Analysis (GPA), Principal Component Analysis (PCA), Linear Discriminant Analysis (LDA), and point-wise Euclidean variance mapping, the workflow quantifies leaf dimensions, symmetry, shape variation, and class discriminability.

### Input Data & Code
* `LH_GSD_C.csv` - Input metadata and landmark coordinate table (`NAME`, `px_cm`, `AREA`, `base_x`, `base_y`, `tip_x`, `tip_y`), later appended with calculated morphometric traits and PC scores (`PC1`, `PC2`).
* `Tif PR Grape Scans/` - Directory containing the 126 raw scanned leaf `.tif` images.

### Generated Outputs & Figures
* `Landmarked Leaf Outlines.png` - Multi-panel verification plot (10x18 grid) showing 599 extracted pseudo-landmarks and 1 cm scale bars for all 126 leaves.
* `Pairplots.png` - Seaborn pairplot matrix visualizing relationships among `width`, `length`, `area`, `solidity`, and `asymmetry` colored by `AREA`.
* `Procrustean Morphospace.pdf` - Scatter plot of leaf samples across PC1 and PC2 overlaid on a 10x5 grid of inverse-transformed eigenleaf shapes.
* `plt_euclid_on_mean_shape.png` - Leaf Variation Heatmap displaying point-wise variance in Euclidean distance from the GPA consensus mean shape.
* `euclid_dist_df.csv` - Combined dataset merging leaf metadata (`mdata`) with point-by-point Euclidean distances to the mean shape (`126 x 599`).
* `Euclid_arr_csv.csv` / `euclidean_distances.csv` - Raw matrices of Euclidean distances for each landmark point across all samples.

## Requirements
* Python 3.11+
* Required Python libraries:
  * `opencv-python` (`cv2` >= 4.10)
  * `numpy` (>= 1.26)
  * `pandas`
  * `scipy`
  * `scikit-learn`
  * `matplotlib`
  * `seaborn`

## Workflow Summary

### 1. Data Loading & Contour Interpolation
* Loads leaf metadata from `LH_GSD_C.csv` and `.tif` scans from `Tif PR Grape Scans/`.
* Converts pixel coordinates to centimeters using `px_cm`, rotates leaves to a standard vertical orientation (`rotate_points`), and interpolates **599 pseudo-landmarks** (`(res * 2) - 1`, where `res = 300`) along the left and right leaf margins (`interpolation`).
* Exports `Landmarked Leaf Outlines.png` to visually verify landmark placement on every scan.

### 2. Morphometric Trait Extraction
Calculates five physical traits in centimeters for each leaf and appends them to `mdata`:
* `width` - Maximum horizontal span across pseudo-landmarks.
* `length` - Maximum vertical span from base to tip.
* `area` - Polygon area computed via the shoelace algorithm (`poly_area`).
* `solidity` - Ratio of leaf `area` to its `ConvexHull` area.
* `asymmetry` - Procrustes distance between the mirrored left and right halves of the leaf blade.
* Exports `Pairplots.png` to inspect trait distributions and pairwise correlations.

### 3. Generalized Procrustes Analysis (GPA) & PCA
* Computes an iterative consensus mean leaf shape (`gpa_mean`) across all 126 samples (`(126, 599, 2)`) and aligns every leaf configuration to it (`proc_arr`).
* Flattens aligned coordinates and runs a full PCA (`n_components = 126`) to decompose shape variation:
  * **PC1:** 42.2% variance
  * **PC2:** 11.2% variance (53.4% cumulative)
  * **PC3:** 9.6% variance (63.0% cumulative)
  * **PC1–PC14:** Captures >90% (90.2%) of total leaf shape variance.

### 4. Procrustean Morphospace Visualization
* Fits a 2-component PCA (`PC1` and `PC2`, accounting for 53.4% of total variance) and generates a 10x5 grid of theoretical leaf shapes across the PC1–PC2 coordinate space using `pca.inverse_transform`.
* Plots individual leaf observations colored by `AREA` over the background eigenleaves and exports `Procrustean Morphospace.pdf`.

### 5. Linear Discriminant Analysis (LDA)
* Fits a `LinearDiscriminantAnalysis` model on flattened Procrustes-aligned coordinates (`126 x 1198`) grouped by `NAME`.
* Evaluates classification accuracy (**86 / 126** correctly predicted; **40** misclassified) and visualizes results via a confusion matrix and `LD1` histogram.

### 6. Consensus Mean Shape & Point-Wise Euclidean Variance
* Overlays all 126 Procrustes-aligned leaf outlines against the consensus `mean_shape`.
* Computes point-by-point Euclidean distances (`euclid_dist`) from each leaf's 599 landmarks to the consensus mean (`euclid_arr`), exporting results to `euclid_dist_df.csv`.
* Maps across-sample variance at each landmark onto the mean leaf outline (`inferno_r` palette) to highlight regions of highest morphological plasticity, saved as `plt_euclid_on_mean_shape.png`.

## Acknowledgments
* Morphometric helper functions (`angle_between`, `rotate_points`, `interpolation`, `euclid_dist`, `poly_area`, `gpa_mean`), eigenleaf morphospace, and LDA/variance workflows adapted from code by Dan Chitwood.



