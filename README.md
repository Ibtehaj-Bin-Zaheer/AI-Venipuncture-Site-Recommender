# AI-Assisted Venipuncture Site Recommender

An automated computer vision pipeline that analyzes dorsal hand vein imagery to identify, score, and recommend optimal venipuncture (injection) sites while avoiding high-risk vein bifurcations.

## Overview
Manual venipuncture can be challenging due to anatomical variation, poor contrast, and the risk of hitting vein junctions (bifurcations). This project implements an end-to-end classical image-processing and geometric scoring pipeline to:
1. Segment dorsal hand veins using an inner-hand Region of Interest (ROI) mask.
2. Estimate vein caliber (width) and extract true centerlines.
3. Detect vein bifurcations and flag surrounding avoidance zones.
4. Score remaining safe segments by **length, average radius (caliber), and straightness** to pinpoint the #1 recommended injection site.

## Pipeline Architecture
1. **Hand ROI Filtering:** Distance-from-edge transform (`hand_dist > 25`) to isolate the inner hand and eliminate border artifacts.
2. **Contrast Enhancement & Denoising:** CLAHE (`clipLimit=3.0`) followed by Gaussian blur.
3. **Vessel Segmentation:** Frangi vesselness filter (`black_ridges=True`, `sigmas=2–10`) normalized inside the inner hand ROI, thresholded at `> 0.12`, with small object removal (`min_size=150`).
4. **Caliber & Centerline Extraction:** Euclidean Distance Transform for vein radius mapping and morphological skeletonization.
5. **Bifurcation Detection:** Neighbor-count kernel (`>= 3` neighbors) to mark junctions with red avoidance zones (`radius=15 px`).
6. **Injection Site Scoring:** Evaluates safe connected components (`seg_len >= 10 px`) using:
   `Score = Segment Length × Average Radius × Straightness`
   The top-scoring site is marked with a yellow target crosshair (`BEST SITE`).

## Sample Output
![Sample Clinical Overlay](results/sample_overlay.png)

## Batch Performance (Kaggle `Hand_Dataset` — 600 Images)
Processed in parallel using Python's `ProcessPoolExecutor` across CPU cores.

![Batch Summary Charts](results/batch_summary_charts.png)

* **Dataset:** Kaggle *Hand and Vein Biometric Pattern Dataset* (`Hand_Dataset` subset, excluding binary `Veins_Dataset` masks).
* **Detection Success Rate:** ~90%+ (`~540+ / 600` images yielded a valid safe injection site).
* **Processing Time:** Unimodal distribution centered around `~900 ms` per image.
* **Outputs:** Full per-image clinical metrics exported to `results/venipuncture_results_3.csv`.
## Ground-Truth Validation & Dataset Audit (`Veins_Dataset`)
While attempting to quantitatively validate the Frangi vesselness segmentation against the dataset's companion `Veins_Dataset` binary masks using Dice and IoU, a structural **coordinate-space and resolution mismatch** was discovered:

* **Raw Images (`Hand_Dataset`):** Full-frame dorsal hand images at `480 × 640` pixels (including wrist, forearm, fingers, and black background).
* **Companion Masks (`Veins_Dataset`):** Pre-cropped `250 × 250` square ROI masks isolated to the inner dorsal hand—not pixel-aligned to the full `480 × 640` frame.
* **Naïve Validation Result:** Direct resizing of the `250 × 250` masks to `480 × 640` yielded artificially low overlap across all 600 images (**Mean Dice: `0.0260`**, **Mean IoU: `0.0132`**, **Mean Precision: `0.1101`**, **Mean Recall: `0.0151`**), because the ground-truth masks contained ~7× more active pixels (`23,203 px` vs. `3,244 px`) stretched across background, wrist, and finger regions.
* **Additional Finding:** Within subject folders (e.g., `s1/1.bmp`–`9.bmp`), identical ground-truth pixel counts (`23,195 px`) were observed, indicating subject-level template masks rather than per-frame manual annotations.

### Key Engineering Takeaway
Blindly reporting Dice/IoU without visual overlay inspection would have misrepresented a working vessel segmentation pipeline. Proper pixel-level benchmarking requires either paired, full-frame manual annotations or landmark-based ROI registration prior to evaluation.

## Quick Start
```bash
git clone [https://github.com/YOUR_USERNAME/ai-venipuncture-site-recommender.git](https://github.com/YOUR_USERNAME/ai-venipuncture-site-recommender.git)
cd ai-venipuncture-site-recommender
pip install -r requirements.txt
