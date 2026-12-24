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

## Quick Start
```bash
git clone [https://github.com/YOUR_USERNAME/ai-venipuncture-site-recommender.git](https://github.com/YOUR_USERNAME/ai-venipuncture-site-recommender.git)
cd ai-venipuncture-site-recommender
pip install -r requirements.txt
