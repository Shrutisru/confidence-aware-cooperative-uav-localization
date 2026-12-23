# Confidence-Weighted Cooperative Position Fusion for Multi-UAV Localization Under Degraded Visibility

## Research overview

This repository contains experimental artifacts for research on visual localization under degraded visibility, RGB-derived pseudo-thermal representations, confidence indicators, stereo-assisted visual odometry, and simulated cooperative multi-agent fusion.

## Research stages

- Week 2: RGB-only visual odometry baseline.
- Week 3: Visual degradation experiments.
- Week 4: Confidence-indicator analysis.
- Week 5: RGB and RGB-derived pseudo-thermal representation experiments.
- Week 6: Stereo-assisted metric VO and simulated cooperative localization.
- Week 7: Research synthesis and evidence consolidation.

## Main artifacts

- `research_artifacts/`: archived experiment results, metrics, plots, reports, and supporting data.
- `notebooks/`: primary and backup research notebooks.
- `archive/`: original consolidated research backup ZIP.

## Important scientific limitations

1. EuRoC MH_01_easy does not provide genuine thermal-camera measurements. Pseudo-thermal representations are derived from RGB.
2. The cooperative agents are simulated using temporal offsets from one EuRoC trajectory; this is not real multi-UAV dataset validation.
3. Simulated relative-position measurements use ground truth plus Gaussian noise, and communication-range decisions use ground truth. These results are therefore oracle-assisted.
4. The stereo visual odometry experiment is a stereo-assisted metric baseline, not a monocular RGB-only result.
5. Experiments did not establish that confidence weighting consistently outperforms equal-weight fusion.
6. Cooperative fusion showed mixed results across ATE and different RPE horizons. No general cooperative-localization improvement is claimed.

## Dataset

EuRoC MAV dataset, Machine Hall 01 Easy (MH_01_easy).

The raw dataset is not included in this repository. Obtain it separately from the official EuRoC dataset source and follow its usage terms.

## Reproducibility

The notebooks and archived outputs are provided to support inspection and reproduction. Check each experiment's metadata and report for its exact configuration, evaluation protocol, and limitations.

## Status

Research archive and experimental evidence consolidated. Further literature review, final method selection, and paper preparation remain separate tasks.
