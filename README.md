# Zero-Shot Hazard Segmentation and Terrain Assessment for Autonomous UAV Safe Landing Using FastSAM

**Course:** BITS F459 – Computer Vision (Term II)   
**Author:** Prabhat Gupta (`p20260021@dubai.bits-pilani.ac.in`)  
**Supervisor:** Dr. Elakkiya Rajasekar  
**Department:** Department of Computer Science, BITS Pilani, Dubai Campus  

---

## Code & Dataset Repository
- **GitHub Repository:** https://github.com/p20260021-web/CV_mini_project/tree/main

## About the Project
Autonomous Unmanned Aerial Vehicles (UAVs) executing emergency recoveries or precision landings in unstructured environments must identify obstacle-free Touchdown Safe Landing Zones (SLZs) in real time using downward-facing monocular cameras. While supervised semantic segmentation models degrade sharply under domain shift across unfamiliar rural or urban landscapes, heavy Vision Transformer foundation models incur prohibitive latency and struggle with aerial scale variations and cast shadows.

This project introduces a **training-free, zero-shot perception and spatial geometry pipeline** built upon **FastSAM** (`YOLOv8-seg` backbone). Without requiring any task-specific fine-tuning or pixel-level aerial annotations, the framework detects ground hazards, suppresses shadow false positives, computes continuous physical clearance fields, and ranks candidate landing zones by terrain flatness.

### Key Pipeline Stages
1. **Multi-Scale Zero-Shot Hazard Extraction:** Combines a global FastSAM inference pass (`conf = 0.40`) with a $2 \times 2$ overlapping spatial tiling pass (`overlap = 0.20`, `conf = 0.45`) to detect both macro-structures and small aerial obstacles (such as compact vehicles and poles) lost during global downsampling.
2. **Morphological & Shadow-Invariant Refinement:** Applies elliptical morphological opening ($7 \times 7$ kernel) to remove granular soil noise, followed by CIELAB/HSV chromaticity and Sobel gradient filtering ($L^* < 85$, $S < 65$, $\|\nabla L^*\|_2 < 18.0$) to reclaim flat cast shadows erroneously flagged as physical obstacles.
3. **Continuous $L_2$ Clearance Optimization:** Computes the exact 2D Euclidean Distance Transform over the refined free-space mask to locate the global peak and radius ($r^*$) of the **Maximal Inscribed Circle (MIC)**, extracting contingency sites via spatial non-maximum suppression.
4. **Surface Roughness Regularization & Ranking:** Evaluates high-frequency terrain roughness using a Gaussian-smoothed Laplacian filter ($\sigma = 1.0$) inside each candidate circle to compute a unified **Composite Safety Score** ($\alpha = 0.70$).
