# Research Results — Paper Tables

**Evidence cutoff:** 2026-12-25

> Values below are transcribed from `PAPER_NUMBERS_20261225.json`. Distinct experiments and evaluation metrics are kept separate.

## Table 1. MH_01 degradation evaluation

| Condition | ATE RMSE (m) | RPE-1 (m) | RPE-5 (m) | RPE-10 (m) | RPE-20 (m) | Success | Failure | Failure (%) |
|---|---|---|---|---|---|---|---|---|
| clean | 6.0305 | 0.0261 | 0.1275 | 0.2517 | 0.4899 | 3637 | 0 | 0.00 |
| fog | 6.5140 | 0.0266 | 0.1311 | 0.2593 | 0.5054 | 3637 | 0 | 0.00 |
| smoke | 5.3287 | 0.0249 | 0.1210 | 0.2387 | 0.4638 | 3637 | 0 | 0.00 |
| low_light | 5.3240 | 0.0244 | 0.1155 | 0.2267 | 0.4382 | 3187 | 450 | 12.37 |

## Table 2. MH_02 degradation evaluation

| Condition | ATE RMSE (m) | RPE-1 (m) | RPE-5 (m) | RPE-10 (m) | RPE-20 (m) | Success | Failure | Failure (%) |
|---|---|---|---|---|---|---|---|---|
| clean | 4.8787 | 0.0259 | 0.1241 | 0.2449 | 0.4794 | 2754 | 244 | 8.14 |
| fog | 5.7292 | 0.0262 | 0.1270 | 0.2510 | 0.4915 | 2769 | 229 | 7.64 |
| smoke | 5.6597 | 0.0265 | 0.1268 | 0.2501 | 0.4894 | 2753 | 245 | 8.17 |
| low_light | 5.9892 | 0.0291 | 0.1414 | 0.2800 | 0.5507 | 2762 | 236 | 7.87 |

## Table 3. ATE change relative to each sequence's clean condition

| Sequence | Condition | ATE change |
|---|---|---|
| MH_01 | clean | +0.00% |
| MH_01 | fog | +8.02% |
| MH_01 | smoke | -11.64% |
| MH_01 | low_light | -11.71% |
| MH_02 | clean | +0.00% |
| MH_02 | fog | +17.43% |
| MH_02 | smoke | +16.01% |
| MH_02 | low_light | +22.76% |

## Table 4. Indicator correlations with local translation error

| Sequence | Condition | N | Feature Pearson | Feature Spearman | Inlier Pearson | Inlier Spearman |
|---|---|---|---|---|---|---|
| MH01 | clean | 2729 | -0.3203 | -0.4575 | 0.1832 | 0.1797 |
| MH01 | fog | 2729 | -0.4134 | -0.4444 | 0.2091 | 0.2096 |
| MH01 | smoke | 2729 | -0.3758 | -0.4292 | 0.1760 | 0.1729 |
| MH01 | low_light | 2709 | -0.4181 | -0.4442 | 0.1330 | 0.1469 |
| MH02 | clean | 2232 | -0.1222 | -0.2116 | 0.1769 | 0.1732 |
| MH02 | fog | 2240 | -0.1543 | -0.1709 | 0.2180 | 0.2049 |
| MH02 | smoke | 2232 | -0.0825 | -0.1014 | 0.1906 | 0.1805 |
| MH02 | low_light | 2240 | -0.1537 | -0.1963 | 0.2455 | 0.2229 |

> Local translation error is the Euclidean error between estimated and ground-truth translation increments. These correlations are not ATE correlations.

## Table 5. Temporal block-bootstrap robustness

| Measure | Value |
|---|---|
| Bootstrap repetitions | 1000 |
| Block lengths (transitions) | 10, 20, 50 |
| Relationships evaluated | 32 |
| Robust across all block lengths | 26 |
| Sensitive to block length | 4 |
| Not robust | 2 |

> Method: gap-aware moving-block bootstrap within uninterrupted runs. The reported classification is not multiplicity-adjusted hypothesis testing.

## Table 6. Ratio-estimation performance

| Method | Median absolute log error | Mean absolute log error | RMSE |
|---|---|---|---|
| constant ratio 1 | 0.0181 | 0.0268 | 0.0429 |
| calibration median | 0.0195 | 0.0270 | 0.0429 |
| rgb only | 0.1175 | 0.2088 | 0.3235 |
| pseudo thermal only | 0.1090 | 0.1992 | 0.3235 |
| equal arithmetic | 0.0954 | 0.1601 | 0.2470 |
| equal geometric | 0.0979 | 0.1544 | 0.2275 |
| confidence weighted geometric | 0.1020 | 0.1551 | 0.2285 |

Paired holdout coverage: 334 / 2911 frames (11.5%).
> This is a ratio-estimation evaluation, not a trajectory-localization evaluation.

## Table 7. Stereo metric visual odometry

| Metric | Value |
|---|---|
| Stereo frames | 3682 |
| Stereo baseline (m) | 0.110078 |
| Holdout ATE RMSE (m) | 4.5680 |
| Holdout ATE mean (m) | 4.3290 |
| RPE-1 (m) | 0.0166 |
| RPE-5 (m) | 0.0744 |
| RPE-10 (m) | 0.1400 |
| RPE-20 (m) | 0.2546 |

> Depth-coverage values are intentionally not combined: the source records identify separate experiments with different reported values.

## Table 8. Cooperative Experiment A

| Measure | Value |
|---|---|
| Agents | 5 |
| Independent ATE RMSE (m) | 4.729099 |
| Cooperative ATE RMSE (m) | 4.562550 |
| Mean ATE improvement | 3.5218% |
| Repeated seeds | 50 |
| Positive seed runs | 50 |
| Empirical seed interval | 3.5213% to 3.5224% |

> Synthetic temporal-shift agents; relative measurements and communication eligibility are derived from ground truth. This is not real multi-UAV validation.

## Table 9. Cooperative Experiment B

## Table 9. Cooperative Experiment B

| Method | ATE RMSE (m) | RPE-1 (m) | RPE-5 (m) | RPE-10 (m) | RPE-20 (m) |
|---|---:|---:|---:|---:|---:|
| independent odometry | 4.5982 | 0.0170 | 0.0764 | 0.1442 | 0.2629 |
| frame wise fusion | 4.6690 | 0.0237 | 0.0736 | 0.1345 | 0.2419 |
| batch smoothing | 5.4320 | 0.0245 | 0.1136 | 0.2175 | 0.4166 |

> This is a separate experiment from Cooperative Experiment A.

## Table 10. Week2 RGB monocular baseline

| Measure | Value |
|---|---:|
| Frames | 3638 |
| Successful frames | 2815 |
| Success rate | 77.38% |
| Failed frames | 823 |
| Holdout ATE RMSE (m) | 4.4151 |
| Holdout ATE mean (m) | 3.9058 |
| Holdout RPE-1 RMSE (m) | 0.02484 |

> Week2 uses a different pipeline from the Task3 degradation experiments; do not compare these ATE values directly.

## Interpretation and claim boundaries

- No calibrated confidence estimator has been established.
- No confidence-weighting superiority over equal geometric fusion has been established.
- Pseudo-thermal images are derived from RGB; genuine thermal sensing was not evaluated.
- Cooperative agents are synthetic temporal shifts of one EuRoC trajectory, not independent UAV flights.
- Cooperative relative measurements and communication eligibility use ground truth.
- Week 5 evaluates ratio error, not trajectory localization.
- Synthetic fog, smoke and low-light transformations do not reproduce all real environmental effects.
- Week 2, Week 3, Week 4, Task 3, Week 5, stereo VO, and the two Week 6 cooperative experiments are distinct pipelines or analyses and must not be conflated.

## Pending source checks

- Cross-check Week 2 source report, configuration and calibration/holdout indexing.
- Extract exact Week 3 fog and smoke numerical outputs from the original notebook before reporting them.
- Resolve stereo depth-coverage experiment identifiers before selecting a single headline value.
- Verify that all listed ratio-fusion values match the authoritative December 25 JSON and paired-data artifact.