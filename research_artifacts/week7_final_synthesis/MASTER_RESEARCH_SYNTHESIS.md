# Master Research Synthesis

## Project
Confidence-Weighted Cooperative Position Fusion for Multi-UAV Localization Under Degraded Visibility

## Week 2–3
- Week 2: Quantitative results not verified in the expected results root.
- Week 3: Quantitative results not verified in the expected results root.

## Week 4: Confidence Indicator Analysis
- 84 samples per condition.
- Inlier ratio correlates negatively with motion error in all four conditions.
- The overall Friedman test for inlier ratio is not significant.
- No calibrated confidence estimator has been established.

### Inlier-ratio correlations
| Condition | Spearman rho | Holm-adjusted p |
|---|---:|---:|
| clean | -0.3696 | 0.00647994 |\n| fog | -0.4833 | 4.50774e-05 |\n| smoke | -0.3140 | 0.0290113 |\n| low_light | -0.5768 | 1.40359e-07 |\n
## Week 5: RGB and Pseudo-Thermal Ratio Evaluation

| Method | Mean ratio error |
|---|---:|
| RGB only | 0.20921 |
| Pseudo only | 0.19945 |
| Arithmetic fusion | 0.16034 |
| Geometric fusion | 0.15461 |
| Confidence-weighted fusion | 0.15531 |

Fusion improved the ratio metric over RGB-only. Confidence weighting
did not establish an advantage over equal geometric fusion.
These are ratio metrics, not trajectory localization metrics.

## Week 6: Cooperative Simulation

Five synthetic agents were generated from one EuRoC trajectory.
Evaluation used First 25% calibration, remaining 75% evaluation.

| Method | ATE RMSE (m) | RPE-1 (m) | RPE-5 (m) | RPE-10 (m) | RPE-20 (m) |
|---|---:|---:|---:|---:|---:|
| Independent odometry | 4.5982 | 0.0170 | 0.0764 | 0.1442 | 0.2629 |
| Frame-wise fusion | 4.6690 | 0.0237 | 0.0736 | 0.1345 | 0.2419 |
| Batch smoothing | 5.4320 | 0.0245 | 0.1136 | 0.2175 | 0.4166 |

**Finding:** Independent odometry achieved the lowest ATE RMSE and
one-frame RPE. Frame-wise fusion improved longer-horizon RPE but
worsened ATE and one-frame RPE. Batch smoothing did not improve
the evaluated metrics. No overall cooperative localization
improvement was established.

## Important Scientific Limitations

- EuRoC MH_01_easy does not provide genuine thermal images.\n- Pseudo-thermal images are derived from RGB.\n- Cooperative agents are synthetic, not independently recorded UAVs.\n- Relative-position measurements use ground truth plus noise.\n- Communication range decisions use ground truth.\n- Stereo metric VO must not be presented as monocular RGB-only VO.\n- Full-GT alignment results must not be used as unbiased holdout evaluation.\n- Week 2 and Week 3 quantitative outputs remain unverified.\n
## Overall Conclusion

The current evidence supports an evaluation-oriented research study of visual indicators, RGB-derived pseudo-thermal representations, and synthetic cooperative fusion under degraded visibility. It does not yet establish a generally reliable confidence-weighted cooperative UAV localization method.

## Reproducibility
Original experiment outputs remain in their respective Week 4, Week 5,
Week 6 and experiment-log directories.

Synthesis generated: 2026-12-23T10:20:00.219989
