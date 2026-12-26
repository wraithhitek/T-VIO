# Tactical Vision-Inertial Odometry (T-VIO)

**Autonomous GPS-Denied Navigation in Degraded Visual Environments**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

## Overview

**T-VIO** is a hybrid monocular Visual Odometry (VO) pipeline designed for Unmanned Aerial Vehicles (UAVs) operating in GPS-denied, visually degraded environments (battlefield smoke, low-light operations, and high-speed motion blur).

The pipeline combines learned deep local features (**SuperPoint + LightGlue**) on GPU with classical epipolar geometry (**Essential Matrix + RANSAC + Cheirality Recovery**), triangulated 3D scale propagation, and optional **GTSAM Pose3 Factor Graph** smoothing with multi-hop skip edges.

## System Architecture

```mermaid
flowchart LR
    A["EuRoC MAV Frames (cam0) + Calibration"] --> B["TacticalSimulator (Low-Light / Smoke / Blur)"]
    B --> C["Deep Front-End (SuperPoint + LightGlue on T4 GPU)"]
    B --> D["Classical Baseline (ORB + BFMatcher)"]
    C --> E["Essential Matrix + RANSAC + Triangulated Scale"]
    D --> E
    E --> F["GTSAM Factor Graph Refinement (Skip-Frame Pose3 Edges)"]
    F --> G["TUM Export + EVO Benchmarking (APE / RMSE)"]
    G --> H["Plotly 3D Telemetry + Error Charts"]
```

## Project Structure

```text
T-VIO/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── T_VIO_Colab_Execution.ipynb
└── outputs/
    ├── mission_telemetry.html
    ├── ape.png
    ├── ape_analysis.png
    ├── comparison_frames.png
    └── feature_matches_comparison.png
```

## Execution in Google Colab

1. Open `notebooks/T_VIO_Colab_Execution.ipynb` in **Google Colab**.
2. Set runtime to **Runtime -> Change runtime type -> T4 GPU**.
3. Run all cells from Phase 0 through Phase 7:
   - **Phase 0:** Installs `LightGlue`, `evo`, and verifies CUDA / optional `gtsam`.
   - **Phase 1:** Downloads EuRoC MAV `MH_01_easy`, parses `cam0/sensor.yaml` & ground truth poses, and undistorts frames.
   - **Phase 2:** Synthesizes battlefield visual degradations via `TacticalSimulator`.
   - **Phase 3:** Extracts & matches features with `SuperPoint + LightGlue` vs. `ORB`.
   - **Phase 4:** Computes relative SE(3) poses, triangulated scale, and GTSAM pose-graph optimization.
   - **Phase 5:** Evaluates trajectories in TUM format using `evo_ape`.
   - **Phase 6:** Generates interactive 3D flight paths (`outputs/mission_telemetry.html`).
   - **Phase 7:** Packages benchmark summaries and portfolio artifacts.

## Benchmark Results

> *Benchmark metrics below will be populated automatically from Google Colab T4 GPU execution.*

| Scenario | Front-End | Mean Inliers | SE(3) APE RMSE (m) | Sim(3) APE RMSE (m) | Max Drift (m) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Clean** | SuperPoint + LightGlue | *Pending Colab run* | *Pending* | *Pending* | *Pending* |
| **Low-Light (0.22x)** | SuperPoint + LightGlue | *Pending Colab run* | *Pending* | *Pending* | *Pending* |
| **Smoke-Obscured** | SuperPoint + LightGlue | *Pending Colab run* | *Pending* | *Pending* | *Pending* |
| **Battlefield Combined** | SuperPoint + LightGlue | *Pending Colab run* | *Pending* | *Pending* | *Pending* |
| **Smoke Baseline** | ORB + BFMatcher | *Pending Colab run* | *Pending* | *Pending* | *Pending* |
