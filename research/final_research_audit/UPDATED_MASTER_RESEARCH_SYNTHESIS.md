# UPDATED MASTER RESEARCH SYNTHESIS

## Project
An Experimental Evaluation of Visual Localization, Pseudo-Thermal
Representation Fusion, and Synthetic Cooperative Position Estimation
Under Degraded Visibility

Dataset: EuRoC MH_01_easy
Primary camera: cam0
Usable synchronized frames: 3638
Main evaluation protocol: calibration/holdout separation where applicable.

## Week 2 — RGB Monocular VO

Method: ORB, essential matrix, recoverPose.
Calibration: first 25%; scale estimated from calibration only.

- Successful frames: 2815 / 3638 (77.38%)
- Failed frames: 823
- Calibration scale: 0.01257
- Holdout ATE RMSE: 4.4151 m
- Holdout ATE mean: 3.9058 m
- Holdout ATE median: 3.7966 m
- Holdout RPE-1 RMSE: 0.02484 m

Status: Recovered evidence; final source-file cross-check remains required.
This is a weak monocular baseline with substantial tracking failures
and trajectory drift.

## Week 3 — Degraded-Visibility RGB Monocular VO

Original notebook evidence:

| Condition | ATE RMSE (m) | RPE RMSE (m) | Failure |
|---|---:|---:|---:|
| Clean | 3.1467 | 0.7779 | 28.68% |
| Fog | 3.7962 | 0.7611 | 30.08% |
| Smoke | 4.1806 | 0.6951 | 34.01% |
| Low-light | Undefined | Undefined | 100.00% |

Low-light ATE/RPE are undefined due to complete tracking failure.
ATE increased under fog and smoke, but RPE did not increase in these
reported results. These results belong to the original Week3 pipeline
and must not be mixed with improved-notebook results.

Status: Original notebook evidence recovered.

## Week 4 — Confidence Indicator Analysis

Corrected matched dataset: 340 samples; 84 matched samples per condition.

Inlier-ratio Spearman correlations with motion error:
- Clean: -0.3696
- Fog: -0.4833
- Smoke: -0.3140
- Low-light: -0.5768

Friedman tests:
- Good-match count: p = 7.216e-37
- Inlier count: p = 0.014724
- Inlier ratio: p = 0.113535 (not significant)
- Image entropy: p = 5.521e-54

Interpretation:
Inlier ratio is associated with motion error within conditions, but
the overall condition effect is not significant. No calibrated,
independently validated confidence estimator has been established.

## Week 5 — RGB and RGB-Derived Pseudo-Thermal Ratio Fusion

Holdout mean ratio error:

| Method | Mean error |
|---|---:|
| RGB only | 0.20921 |
| Pseudo-thermal only | 0.19945 |
| Arithmetic fusion | 0.16034 |
| Geometric fusion | 0.15461 |
| Confidence-weighted fusion | 0.15531 |

Fusion strategies improved the evaluated ratio metric over RGB-only.
Confidence-weighted fusion did not establish superiority over equal
geometric fusion.

These are ratio-level results, not trajectory-localization results.
Pseudo-thermal images are generated from RGB; no physical thermal
camera data were used.

Earlier full-GT Sim3-aligned Week5 ATE results are contaminated by
evaluation leakage and must not be used as unbiased holdout results.

## Week 6 — Stereo-Assisted Metric VO

EuRoC cam0/cam1 stereo baseline:
- 3682 stereo frames processed.
- Mean valid depth coverage: approximately 56.00%.
- Mean processing time: approximately 0.679 s/frame.
- Holdout ATE RMSE: 4.5680 m.
- Holdout ATE mean: 4.3290 m.
- Holdout RPE-1 RMSE: 0.016632 m.
- Holdout RPE-5 RMSE: 0.074367 m.
- Holdout RPE-10 RMSE: 0.140042 m.
- Holdout RPE-20 RMSE: 0.254622 m.

Alignment: rigid SE3 estimated on calibration data only; scale fixed
to 1. This is stereo-assisted metric VO, not monocular RGB-only VO.

## Week 6 — Cooperative Experiment A

Five synthetic agents derived from one EuRoC trajectory.
Relative-position measurements are generated from ground truth plus
Gaussian noise. Communication-range decisions also use ground truth.
This is an oracle-assisted synthetic simulation.

Aggregate holdout results:
- Independent ATE RMSE: 4.72910 m
- Cooperative ATE RMSE: 4.56252 m
- Aggregate ATE RMSE improvement: approximately 3.52%

RPE-1 worsened under cooperation; RPE-5, RPE-10 and RPE-20 improved.
Per-agent outcomes were heterogeneous.

A separate paired temporal block-bootstrap analysis reported positive
frame-level ATE gain. This must not be conflated with the aggregate
method-level comparison above.

## Week 6 — Cooperative Experiment B: Temporal Smoothing

| Method | ATE RMSE (m) | RPE-1 | RPE-5 | RPE-10 | RPE-20 |
|---|---:|---:|---:|---:|---:|
| Independent odometry | 4.5982 | 0.0170 | 0.0764 | 0.1442 | 0.2629 |
| Frame-wise fusion | 4.6690 | 0.0237 | 0.0736 | 0.1345 | 0.2419 |
| Batch smoothing | 5.4320 | 0.0245 | 0.1136 | 0.2175 | 0.4166 |

Independent odometry achieved the best ATE RMSE and RPE-1.
Frame-wise fusion improved longer-horizon RPE but worsened ATE and
one-frame RPE. Batch smoothing performed worse in this comparison.

Experiment A and Experiment B are distinct and must be reported
separately.

## Overall Conclusion

The evidence supports an evaluation-oriented experimental study.
It does not establish a generally reliable confidence-weighted
cooperative UAV localization method.

Not established:
- Calibrated confidence estimation.
- Genuine RGB-thermal sensor fusion.
- Real multi-UAV flight validation.
- Generalization across multiple datasets.
- Overall trajectory-accuracy improvement from Week5 fusion.

All claims require the limitations and protocol distinctions
documented in the final scientific audit.
