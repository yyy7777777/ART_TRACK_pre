# ART-Track

## Recovery-Oriented Multi-Animal Tracking for Animal Behavior Analysis in Constrained Experimental Environments

> **Paper status:** Under review  
> **Code status:** The complete source code, configurations, trained-model instructions, and evaluation scripts are being prepared for public release.

**Jianing You**, **Han Wang**, **Shengyang Li***, **Jiale Ding**, **Fengjie Chu**, **Zihan Guo**

Technology and Engineering Center for Space Utilization, Chinese Academy of Sciences  
School of Space Exploration, University of Chinese Academy of Sciences  
*Corresponding author: Shengyang Li

## Overview

Multi-animal tracking in constrained experimental environments is not merely an object-localization problem: reliable downstream analysis requires trajectories that remain continuous, identity-consistent, and usable over meaningful time windows. Animals in bounded experimental apparatuses usually remain within the scene, while temporary observation losses are more often caused by occlusion, overlap, missed detections, weak illumination, or imaging artifacts than by genuine entry or exit.

We formulate this setting as a **temporal information preservation problem** and introduce **ART-Track**, an online, recovery-oriented tracker that prioritizes identity continuation and recovery before new-track initialization.

ART-Track combines three components:

1. **Adaptive multi-model trajectory estimation**, which models heterogeneous and abruptly changing animal motion.
2. **Recovery-first uncertainty-aware association**, which gives interrupted identities an explicit opportunity to recover before unmatched detections initialize new tracks.
3. **Closed-world trajectory lifecycle management**, which suppresses redundant identities and preserves continuous trajectories in bounded-population experiments.

![ART-Track framework](assets/art_track_framework.png)

## Abstract

Multi-animal tracking in constrained experimental environments aims to provide reliable trajectory evidence for downstream scientific analyses, including activity estimation, spatial preference, aggregation, and interaction characterization. However, this task remains challenging because animals are often small, visually similar, frequently occluded, and recorded under weak illumination or cluttered backgrounds. In closed or semi-closed settings, temporary disappearance is more likely to result from missed detections, overlap, or imaging artifacts than from genuine entry or exit. We therefore formulate tracking as a temporal information preservation problem and propose ART-Track, an online tracker that prioritizes identity continuation and recovery before new-track initialization. ART-Track integrates adaptive multi-model motion estimation, uncertainty-aware recovery-first association, and closed-world trajectory lifecycle management to suppress redundant identities and preserve continuous trajectories. We also introduce SpaceAnimal-MOT, a densely annotated benchmark containing 30 zebrafish and fruit-fly sequences, 22,028 frames, and 241,245 bounding boxes acquired in space-based experimental modules. To complement conventional MOT metrics, we define Effective Trajectory Coverage and Usable Individual Ratio, which quantify the amount and population coverage of sufficiently long, identity-consistent trajectory evidence. Experiments show that ART-Track improves identity preservation and trajectory usability under both detector-box and ground-truth-box settings while producing fewer redundant identities than representative trackers. Its outputs also yield lower errors in group-level measurements of activity, spatial distribution, and aggregation. Competitive results on OinkTrack further demonstrate cross-dataset applicability. These findings indicate that recovery-oriented tracking provides reliable temporal evidence for quantitative scientific analysis in constrained animal experiments.

## Main contributions

- **SpaceAnimal-MOT:** a densely annotated multi-animal tracking benchmark collected from space-based zebrafish and fruit-fly experimental modules, containing 30 sequences, 22,028 annotated frames, and 241,245 bounding boxes.
- **Scientific-usability metrics:** Effective Trajectory Coverage (ETC) and Usable Individual Ratio (UIR), which measure how much sufficiently long, identity-consistent trajectory evidence is retained and how broadly it covers the observed population.
- **ART-Track:** a recovery-oriented online tracking framework designed for closed or semi-closed animal-monitoring environments.
- **Downstream validation:** evaluation of activity, spatial-distribution, and aggregation measurements extracted from predicted trajectories, connecting tracking quality with scientific usability.

## Selected results

ART-Track improves identity preservation and trajectory usability under both detector-box and ground-truth-box evaluation. In the detector-box setting, it achieves ETC scores of **81.0%** and **67.1%** at minimum trajectory durations of 1 s and 3 s, respectively. Across the evaluated downstream group-behavior measurements, it obtains an average behavioral error of **0.046**.

The following figure compares errors in six group-level behavioral measurements at a minimum continuous duration of 3 s. Lower values are better.

![Downstream behavior error comparison](assets/behavior_error_comparison_tau_3s.png)

These results suggest that conventional MOT accuracy alone does not fully describe whether predicted trajectories are suitable for scientific analysis. Explicitly preserving continuous, identity-consistent temporal evidence can materially improve downstream behavioral measurements.

## SpaceAnimal-MOT dataset

The SpaceAnimal-MOT annotations and predefined training/test splits used in the study are currently available through Baidu Netdisk:

- **Dataset:** [SpaceAnimal-MOT download](https://pan.baidu.com/s/1ls-Fyfs-bPL76mipFo9mxg)
- **Extraction code:** `fwaa`

The dataset contains zebrafish and fruit-fly sequences recorded at **18 FPS**. Please use the dataset only in accordance with its accompanying terms and cite the associated paper when publication metadata becomes available.

## Code availability

This repository is a temporary project page for the manuscript while it is under review. It intentionally does **not** contain the complete implementation at this stage.

We are preparing the following materials for public release:

- ART-Track source code;
- detector and tracker configuration files;
- SpaceAnimal-MOT inference scripts;
- HOTA, CLEAR, and identity-metric evaluation scripts;
- ETC and UIR evaluation tools;
- ablation-study scripts; and
- downstream group-behavior analysis scripts.

The complete reproducibility package will be released after it has been cleaned, documented, and checked for licensing and data-privacy compliance. Please watch this repository for updates.

## Citation

The manuscript is currently under review. A complete BibTeX entry will be added after publication. For the time being, please refer to the work as:

```text
J. You, H. Wang, S. Li, J. Ding, F. Chu, and Z. Guo,
"Recovery-Oriented Multi-Animal Tracking for Animal Behavior Analysis
in Constrained Experimental Environments," manuscript under review.
```

## Contact

For questions about the paper or dataset, please contact the authors through the corresponding-author information provided in the manuscript.

## Updates

- **2026-07:** Initial manuscript project page and selected qualitative/quantitative results released.
