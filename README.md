# Tactical Vision-Inertial Odometry (T-VIO)

**Autonomous GPS-Denied Navigation in Degraded Visual Environments**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wraithhitek/T-VIO/blob/main/notebooks/T_VIO_Colab_Execution.ipynb)

## Overview

**T-VIO** is a hybrid monocular Visual Odometry (VO) pipeline designed for Unmanned Aerial Vehicles (UAVs) operating in GPS-denied, visually degraded environments (battlefield smoke, low-light operations, and high-speed motion blur).

The pipeline combines learned deep local features (**SuperPoint + LightGlue**) on GPU with classical epipolar geometry (**Essential Matrix + RANSAC + Cheirality Recovery**), triangulated 3D landmark scale propagation, and **GTSAM Pose3 Factor Graph** smoothing with multi-hop skip edges.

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
    ├── benchmark_summary.csv
    ├── benchmark_summary.json
    └── .gitkeep
```

*(Full visual outputs — `mission_telemetry.html`, `ape_analysis.png`, `comparison_frames.png`, `feature_matches_comparison.png`, `ape_*.png`, and `T_VIO_outputs_bundle.zip` — are generated inside `./outputs/` when executed in Google Colab.)*

## Execution in Google Colab

1. Click the **Open In Colab** badge above to load [`notebooks/T_VIO_Colab_Execution.ipynb`](notebooks/T_VIO_Colab_Execution.ipynb).
2. Set runtime to **Runtime -> Change runtime type -> T4 GPU**.
3. Run all cells from Phase 0 through Phase 7:
   - **Phase 0:** Installs `LightGlue`, `evo`, and verifies CUDA / `gtsam`.
   - **Phase 1:** Streams EuRoC MAV `MH_01_easy` (`1.57 GB`) via single-GET HTTP Range extraction from ETH Zurich Research Collection, parses `cam0/sensor.yaml` (`T_BS` + camera intrinsics) and ground truth poses, and undistorts frames.
   - **Phase 2:** Synthesizes battlefield visual degradations via `TacticalSimulator`.
   - **Phase 3:** Extracts & matches features with `SuperPoint + LightGlue` vs. `ORB`.
   - **Phase 4:** Computes relative SE(3) poses, triangulated scale, and GTSAM pose-graph optimization.
   - **Phase 5:** Evaluates trajectories in TUM format using `evo_ape` (SE(3) and Sim(3)).
   - **Phase 6:** Generates interactive 3D flight paths (`outputs/mission_telemetry.html`).
   - **Phase 7:** Packages benchmark summaries and portfolio artifacts (`outputs/T_VIO_outputs_bundle.zip`).

## Benchmark Results (Google Colab Tesla T4 GPU)

Evaluated on **EuRoC MAV `MH_01_easy`** (`320` synchronized frames at `FRAME_STRIDE=3`, `47.8s` duration, `8.31 m` trajectory path length, `Python 3.13.18`, `CUDA 13.0`, `Tesla T4`, `GTSAM` enabled):

| Scenario | Front-End | Mean Inliers | Lost Frames | SE(3) APE RMSE (m) | Sim(3) APE RMSE (m) | Max Drift SE(3) (m) | Avg Latency (ms) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Clean** | SuperPoint + LightGlue | 595.2 | 2 | 0.6055 | 0.1014 | 1.9283 | 83.1 |
| **Low-Light (0.15x)** | SuperPoint + LightGlue | 11.5 | 183 | 0.4560 | 0.1828 | 1.0058 | 154.6 |
| **Smoke-Obscured (74%)** | SuperPoint + LightGlue | 382.7 | 4 | 0.9064 | 0.0960 | 2.8055 | 126.8 |
| **Battlefield Combined** | SuperPoint + LightGlue | 44.9 | 59 | 1.1293 | 0.1314 | 2.8877 | 188.7 |
| **ORB Baseline (Smoke)** | ORB + BFMatcher | 61.6 | 56 | 0.8095 | 0.1509 | 1.5967 | 55.9 |

### Key Takeaways

- **Sub-meter Accuracy Under Dense Smoke:** T-VIO achieves **`0.9064 m` SE(3) APE RMSE** and **`0.0960 m` (`9.6 cm`) Sim(3) APE RMSE** under 74% dense optical smoke (`blur_sigma=2.4`), matching clean-frame trajectory coherence (`0.1014 m` Sim(3) RMSE).
- **6.2x Higher Inlier Survival vs. ORB:** In 74% smoke, T-VIO preserves **`382.7` mean RANSAC inliers/frame** (`4` lost frames out of `319`) compared to ORB's **`61.6` mean inliers/frame** (`56` lost frames — `14x` higher tracking loss), and **`349` vs. `46` inliers (`7.6x`)** on the Phase 3 validation frame pair.
- **Extreme Low-Light Limit:** At `0.15x` ambient lighting with gamma `1.65` and sensor readout noise, feature survival drops (`11.5` inliers, `183` lost frames), motivating future thermal/IR or active illumination fusion for near-zero-lux flights.
