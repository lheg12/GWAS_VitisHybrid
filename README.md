# GWAS_VitisHybrid
Public data analysis files for Species- and population structure-informed genetic mapping improves identification of parent-specific contributions to leaf traits and disease resistance to foliar pathogens in hybrid grape manuscript

# Grapevine Leaf Morphometrics Analysis

## Overview
This repository contains the Python workflow used to extract, align, and analyze grapevine leaf shapes from scanned `.tif` images. The pipeline uses landmark coordinates, contour interpolation, Generalized Procrustes Analysis (GPA), Principal Component Analysis (PCA), and Linear Discriminant Analysis (LDA) to quantify leaf morphology across samples.

## Repository Structure
* `LH_GSD_C.csv` - Metadata and landmark coordinate table containing image filenames, pixel-to-centimeter scale (`px_cm`), leaf area (`AREA`), and base/tip coordinates (`base_x`, `base_y`, `tip_x`, `tip_y`).
* `Tif PR Grape Scans/` - Directory containing the raw scanned leaf `.tif` images.
* `[notebook_or_script_name].ipynb` - Jupyter Notebook containing the image processing, shape alignment, and multivariate analysis code.

## Requirements
* Python 3.11+
* Required Python libraries:
  * `opencv-python` (`cv2`)
  * `numpy`
  * `pandas`
  * `scipy`
  * `scikit-learn`
  * `matplotlib`
  * `seaborn`

Install dependencies using `pip`:
```bash
pip install opencv-python numpy pandas scipy scikit-learn matplotlib seaborn
```

## Workflow Summary
1. **Data & Image Loading:** Reads leaf metadata from `XXX.csv` and loads corresponding `.tif` scans from `Tif PR Grape Scans/`.
2. **Coordinate Processing & Interpolation:**
   * Calculates angles (`angle_between`) and Euclidean distances (`euclid_dist`) between key landmarks.
   * Rotates 2D coordinates (`rotate_points`) and standardizes leaf outlines into evenly spaced pseudo-landmarks (`interpolation`).
   * Computes polygon area via the shoelace algorithm (`poly_area`) and convex hulls.
3. **Shape Alignment (GPA):** Iteratively aligns all leaf landmark configurations to a consensus mean shape using Generalized Procrustes Analysis (`gpa_mean`).
4. **Multivariate Analysis & Visualization:** Performs Principal Component Analysis (PCA) and Linear Discriminant Analysis (LDA) to evaluate shape variation and group classification, generating confusion matrices and morphospace plots.

## Input Data Format (`LH_GSD_C.csv`)
* `NAME` - Filename of the scanned `.tif` image (e.g., `170126_PR.tif`).
* `px_cm` - Spatial calibration scale in pixels per centimeter.
* `AREA` - Measured leaf area.
* `base_x`, `base_y` - Coordinates of the leaf base (petiolar junction).
* `tip_x`, `tip_y` - Coordinates of the leaf apex.

## Acknowledgments
* Leaf morphometric functions adapted from code by Dan Chitwood.
