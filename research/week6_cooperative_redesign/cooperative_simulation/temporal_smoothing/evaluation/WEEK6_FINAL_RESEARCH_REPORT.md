# Week 6 — Cooperative Localization: Final Record

## Objective
Evaluate synthetic multi-agent cooperative localization against independent odometry.

## Experimental setup
- Dataset: EuRoC MH_01_easy
- Agents: 5 synthetic agents
- Calibration: first 25%
- Evaluation: remaining 75%
- Relative measurements: ground-truth-derived with Gaussian noise
- Communication-range decisions: ground-truth-assisted

## Final results

| method                   |   ATE_mean_m |   ATE_RMSE_m |   ATE_median_m |   RPE_1_RMSE_m |   RPE_5_RMSE_m |   RPE_10_RMSE_m |   RPE_20_RMSE_m |
|:-------------------------|-------------:|-------------:|---------------:|---------------:|---------------:|----------------:|----------------:|
| Independent odometry     |      4.37482 |      4.59823 |        4.57531 |      0.017035  |      0.0764449 |        0.144242 |        0.262899 |
| Frame-wise fusion        |      4.42556 |      4.66899 |        4.59259 |      0.0237377 |      0.0735592 |        0.134548 |        0.241919 |
| Batch temporal smoothing |      5.0019  |      5.43203 |        4.48207 |      0.0245395 |      0.113558  |        0.217466 |        0.416571 |

## Findings
1. Independent odometry achieved the best holdout ATE RMSE.
2. Frame-wise fusion improved longer-horizon RPE but worsened ATE and 1-frame RPE.
3. Batch temporal smoothing performed worse across all reported RMSE metrics.
4. A reliable overall cooperative localization improvement was not established.

## Limitations
- Synthetic agents derived from a single EuRoC trajectory.
- Oracle-assisted relative measurements and communication-range decisions.
- No real multi-UAV flight or inter-UAV sensor measurements.
- Results are limited to one sequence.
- Batch smoothing is offline.

## Research decision
Do not claim that cooperative fusion improves overall localization accuracy.
Retain independent odometry as the strongest evaluated baseline.
Report fusion and smoothing results transparently, including negative findings.

## Saved figures
- final_ate_comparison.png
- final_rpe_comparison.png
