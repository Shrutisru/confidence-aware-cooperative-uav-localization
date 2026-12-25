# Paper Tables — Publication-Oriented Version 4

Generated UTC: 2026-12-25T11:30:51.264053+00:00

## Reporting and source policy

- All quantitative values originate from PAPER_NUMBERS_20261225_v7.json.
- Exploratory full-sequence results are not combined with corrected holdout results.
- MH_01 and MH_02 are reported separately.
- Ratio estimation is not treated as trajectory localization.
- EXP_STEREO_001 and EXP_STEREO_004 are distinct experiments.
- Original disparity coverage and valid-depth coverage are separate metrics.
- Synthetic cooperative experiments are not presented as real multi-UAV validation.
- Undefined values are displayed as em dashes, never as zero.

**Metric convention:** Translation relative pose error (RPE) is reported as RMSE in metres. Lag values denote frame intervals. ATE denotes absolute trajectory error; RMSE denotes root mean square error. RPE values at different lags are not interchangeable.

## Table 1. RGB monocular visual-odometry baseline
| Metric | Result |
|---|---|
| Dataset | EuRoC MH_01_easy |
| Frame-log records | 3638 |
| Successful frame-log records | 2815 |
| Frame-log success rate (%) | 77.38 |
| Failed frame-log records | 823 |
| Consecutive failure segments in frame log | 315 |
| Longest consecutive frame-log failure run | 125 |
| Calibration / holdout split | 25% / 75% |
| Calibration scale | 0.01257 |
| Holdout ATE mean (m) | 3.9058 |
| Holdout ATE RMSE (m) | 4.4151 |
| Holdout ATE median (m) | 3.7966 |
| Holdout ATE P90 / P95 (m) | 6.9080 / 7.2468 |
| Holdout ATE maximum (m) | 7.7092 |
| Translation RPE RMSE at 1-frame lag (m) | 0.02484 |

**Interpretation note:** Different pipeline from the later Task 3 degradation experiments. Do not make direct numerical comparisons.


**Frame-count clarification:** The success and failure counts refer to the 3,638 records in the original frame log, classified using its `success` field. They are not counts of valid frame-to-frame motion transitions. The separate corrected motion audit reports 2,801 valid transitions.

## Table 2. Original Week 3 full-sequence exploratory evaluation
| Condition | ATE RMSE (m) | ATE mean (m) | ATE maximum (m) | RPE RMSE (m) | Failed frames (%) | Mean features | Mean inliers |
|---|---|---|---|---|---|---|---|
| Clean | 3.1467 | 2.5699 | 7.3664 | 0.7779 | 28.6800 | 2453.1000 | 1522.4000 |
| Fog | 3.7962 | 3.2807 | 8.2992 | 0.7611 | 30.0800 | 1907.2000 | 1187.5000 |
| Smoke | 4.1806 | 3.7314 | 6.9704 | 0.6951 | 34.0100 | 1140.0000 | 714.6000 |
| Low Light | — | — | — | — | 100.0000 | 95.9000 | 7.2000 |

**Interpretation note:** Original exploratory full-sequence evaluation. Not a calibration-only holdout result. Low-light metrics are undefined, not zero.

## Table 3. Improved Week 3–4 full-sequence exploratory evaluation
| Condition | ATE RMSE (m) | RPE RMSE (m) | Alignment scale | Failure rate (%) |
|---|---|---|---|---|
| Clean | 1.3595 | 0.3206 | 0.0250 | 0.0000 |
| Fog | 1.7673 | 0.3850 | 0.0220 | 0.0000 |
| Smoke | 1.5693 | 0.3809 | 0.0243 | 0.0000 |
| Low Light | 1.5847 | 0.3826 | 0.0252 | 0.0000 |

**Interpretation note:** Separate notebook experiment and full-sequence evaluation. Do not substitute these values for corrected Task 3 holdout results.

## Table 4. Corrected MH_01 synthetic-degradation holdout evaluation

Dataset: EuRoC MH_01_easy; total frames: 3638; calibration: 909; holdout: 2729; attempted transitions: 3637.

Alignment: Sim3 fitted on calibration data only.

| Condition | ATE RMSE (m) | Translation RPE RMSE, 1-frame lag (m) | Translation RPE RMSE, 5-frame lag (m) | Translation RPE RMSE, 10-frame lag (m) | Translation RPE RMSE, 20-frame lag (m) | Failed transitions (count) | Failed transitions (%) | Mean features | Mean inlier ratio |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Clean | 6.0305 | 0.0261 | 0.1275 | 0.2517 | 0.4899 | 0 | 0.0000 | 3222.8719 | 0.6051 |
| Fog | 6.5140 | 0.0266 | 0.1311 | 0.2593 | 0.5054 | 0 | 0.0000 | 2697.4985 | 0.6161 |
| Smoke | 5.3287 | 0.0249 | 0.1210 | 0.2387 | 0.4638 | 0 | 0.0000 | 2938.0509 | 0.6079 |
| Low Light | 5.3240 | 0.0244 | 0.1155 | 0.2267 | 0.4382 | 450 | 12.3728 | 2673.0195 | 0.6949 |

**Failure-rate denominator:** 3,637 attempted transitions per condition. Failure rate is failed transitions divided by attempted transitions, multiplied by 100. The holdout contains 2,729 frames; the failure-rate denominator is not the holdout-frame count.

**Interpretation note:** These are synthetic image degradations. Lower ATE under smoke and low light does not establish improved physical robustness.

## Table 5. MH_02 sequence evaluation

Dataset: EuRoC MH_02_easy; total frames: 2999; calibration: 749; holdout: 2250; attempted transitions: 2998.

Alignment: Sim3 fitted on calibration data only.

| Condition | ATE RMSE (m) | ATE median (m) | ATE P90 (m) | ATE P95 (m) | ATE maximum (m) | Translation RPE RMSE, 1-frame lag (m) | Translation RPE RMSE, 5-frame lag (m) | Translation RPE RMSE, 10-frame lag (m) | Translation RPE RMSE, 20-frame lag (m) | Failed transitions (count) | Failed transitions (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Clean | 4.8787 | 4.2188 | 7.2607 | 7.8518 | 8.5605 | 0.0259 | 0.1241 | 0.2449 | 0.4794 | 244 | 8.1388 |
| Fog | 5.7292 | 5.1889 | 8.2165 | 8.6751 | 9.4226 | 0.0262 | 0.1270 | 0.2510 | 0.4915 | 229 | 7.6384 |
| Smoke | 5.6597 | 5.1898 | 7.9655 | 8.3381 | 9.0178 | 0.0265 | 0.1268 | 0.2501 | 0.4894 | 245 | 8.1721 |
| Low Light | 5.9892 | 5.2948 | 8.6571 | 9.1415 | 9.8681 | 0.0291 | 0.1414 | 0.2800 | 0.5507 | 236 | 7.8719 |

**Failure-rate denominator:** 2,998 attempted transitions per condition. Failure rate is failed transitions divided by attempted transitions, multiplied by 100. The holdout contains 2,250 frames; the failure-rate denominator is not the holdout-frame count.

**Interpretation note:** Compare relative changes within each sequence. Absolute ATE values between MH_01 and MH_02 are not a controlled generalization comparison.

## Table 6. Visual indicators versus local translation error
Euclidean error between aligned estimated and ground-truth translation increments; not absolute position error or ATE.

| Sequence | Condition | n | Mean local error (m) | Feature Pearson r | Feature Spearman ρ | Inlier Pearson r | Inlier Spearman ρ |
|---|---|---|---|---|---|---|---|
| MH01 | Clean | 2729 | 0.02331 | -0.320 | -0.458 | 0.183 | 0.180 |
| MH01 | Fog | 2729 | 0.02387 | -0.413 | -0.444 | 0.209 | 0.210 |
| MH01 | Smoke | 2729 | 0.02220 | -0.376 | -0.429 | 0.176 | 0.173 |
| MH01 | Low Light | 2709 | 0.02186 | -0.418 | -0.444 | 0.133 | 0.147 |
| MH02 | Clean | 2232 | 0.02338 | -0.122 | -0.212 | 0.177 | 0.173 |
| MH02 | Fog | 2240 | 0.02380 | -0.154 | -0.171 | 0.218 | 0.205 |
| MH02 | Smoke | 2232 | 0.02402 | -0.083 | -0.101 | 0.191 | 0.180 |
| MH02 | Low Light | 2240 | 0.02625 | -0.154 | -0.196 | 0.245 | 0.223 |

**Interpretation note:** Feature count is negatively associated with local translation error. Inlier ratio is positively associated in these experiments and should not be interpreted as a direct confidence score. Associations do not establish causality or learned confidence.

## Table 7. Temporal block-bootstrap robustness

| Analysis | Result |
|---|---|
| Method | Gap-aware non-wrapping moving-block bootstrap |
| Sequences | MH_01 and MH_02 |
| Conditions per sequence | 4 |
| Indicators | Feature count and inlier ratio |
| Correlation methods | Pearson and Spearman |
| Total relationships assessed | 32 |
| Block lengths (transitions) | 10, 20, 50 |
| Replications per relationship and block length | 1000 |
| Confidence interval | 95% |
| Total result rows | 96 |
| CIs excluding zero, block 10 | 30/32 |
| CIs excluding zero, block 20 | 29/32 |
| CIs excluding zero, block 50 | 26/32 |
| Robust across all block lengths | 26 |
| Sensitive to block length | 4 |
| Not robust | 2 |
| MH_01 feature / inlier robust | 8 / 8 |
| MH_02 feature robust / sensitive / not robust | 2 / 4 / 2 |
| MH_02 inlier-ratio robust | 8 |

**Classification rule:** Robust means the 95% confidence interval excludes zero at all three tested block lengths and the observed correlation direction is consistent. Sensitive means this criterion holds at some, but not all, block lengths. Not robust means no tested block length excludes zero.

**Interpretation note:** Blocks are sampled within uninterrupted runs and do not wrap around endpoints or cross failed-transition gaps. These bootstrap intervals are not multiplicity-adjusted hypothesis tests. Robustness is limited to the tested data and block lengths.

## Table 8. Paired visual ratio-estimation comparison
Calibration frames: 727; holdout frames: 2911; paired calibration samples: 221; paired holdout samples: 334 (11.5% of holdout).
Metric: Absolute logarithmic ratio error (dimensionless); lower is better. The reported median, mean, and RMSE are dimensionless.

| Method | Median absolute log error (dimensionless) | Mean absolute log error (dimensionless) | Log-error RMSE (dimensionless) |
|---|---|---|---|
| Constant 1 | 0.018055 | 0.026779 | 0.042918 |
| Calibration Median | 0.019459 | 0.027034 | 0.042926 |
| Rgb Only | 0.117523 | 0.208788 | 0.323523 |
| Pseudo Thermal Only | 0.108955 | 0.199218 | 0.323498 |
| Equal Arithmetic | 0.095441 | 0.160069 | 0.246976 |
| Equal Geometric | 0.097946 | 0.154390 | 0.227511 |
| Confidence Weighted Geometric | 0.101969 | 0.155055 | 0.228468 |

**Block-bootstrap comparisons**
| Comparison | Finding |
|---|---|
| Constant 1 Vs.  Rgb | Constant-1 strongly better; positive CI at all block sizes |
| Calibration Median Vs.  Rgb | Calibration median strongly better |
| Pseudo Thermal Vs.  Rgb | No reliable improvement; all CIs cross zero |
| Arithmetic Vs.  Rgb | Improvement; positive CI at all block sizes |
| Geometric Vs.  Rgb | Improvement; positive CI at all block sizes |
| Confidence Weighted Vs.  Rgb | Improvement; positive CI at all block sizes |
| Geometric Minus Confidence Weighted | No significant evidence that confidence weighting outperforms equal geometric fusion; all CIs cross zero. |

**Ground-truth ratio summary**
| Statistic | Value |
|---|---|
| Overall median | 1.000360 |
| Overall mean | 1.037991 |
| Log standard deviation | 0.262211 |
| Calibration median (corrected) | 1.010066 |

**Interpretation note:** This evaluates ratio estimation, not trajectory localization. Only 334 of 2911 holdout frames had paired valid estimates. Constant ratio outperformed the visual ratio methods on this paired evaluation. Confidence weighting did not demonstrate superiority over equal geometric fusion.

## Table 9. Stereo visual odometry and separate depth evaluation

**A. EXP_STEREO_004 — Stereo metric visual odometry**

| Metric | Value |
|---|---:|
| Holdout ATE RMSE (m) | 4.5680 |
| Holdout ATE mean (m) | 4.3290 |
| Holdout ATE median (m) | 4.5480 |
| Translation RPE RMSE at lags 1 / 5 / 10 / 20 frames (m) | 0.016632 / 0.074367 / 0.140042 / 0.254622 |
| Mean dense-depth coverage (%) | 56.000 |
| Processing time (s/frame) | 0.6790 |
| Stereo baseline (m) | 0.110078 |
| Maximum synchronization difference (ns) | 0 |
| Rectification vertical error (px) | 0.548 |

**B. EXP_STEREO_001 — Full-sequence stereo depth consistency**

| Metric | Value |
|---|---:|
| Frames | 3682 |
| Successful frames | 3682 |
| Failed frames | 0 |
| Original disparity coverage (%) | 70.6321 |
| LRC 1-pixel coverage (%) | 55.3488 |
| LRC 2-pixel coverage (%) | 56.0005 |
| Valid-depth coverage (%) | 55.9971 |
| Mean frame-median depth (m) | 4.6913 |
| Median frame-median depth (m) | 5.2989 |
| Mean frame-wise median relative difference (%) | 4.5554 |
| Median frame-wise median relative difference (%) | 4.6008 |
| Mean within-10% agreement (%) | 76.9737 |
| Mean within-20% agreement (%) | 93.1962 |
| Sparse-dense comparisons | 4056372 |
| Processing time (s/frame) | 0.6794 |

**Interpretation note:** EXP_STEREO_001 is a supplementary stereo-derived depth evaluation. Sparse-dense agreement is internal consistency, not independent absolute depth accuracy. Its original disparity coverage and post-filter valid-depth coverage are distinct quantities. EXP_STEREO_001 must not be conflated with the 56% mean dense-depth coverage in EXP_STEREO_004. The stereo pipeline is separate from RGB monocular VO.

## Table 10. Synthetic oracle-assisted cooperative experiment

**Experimental configuration**

| Metric | Value |
|---|---|
| Agents | 5 |
| Temporal offsets (frames) | 0, 20, 40, 60, 80 |
| Formation offsets (m) | [0, 0, 0]; [2, 0, 0]; [0, 2, 0]; [-2, 0, 0]; [0, -2, 0] |
| Relative measurement noise (m) | 0.100 |

**A. Repeated-seed ATE evaluation**

| Metric | Value |
|---|---:|
| Independent ATE RMSE (m) | 4.729099 |
| Cooperative mean ATE RMSE (m) | 4.562550 |
| Mean ATE improvement (%) | 3.5218 |
| Observed seed improvement range, minimum–maximum (%) | 3.521263–3.522437 |
| Positive-improvement seeds | 50/50 |

The seed range is the observed minimum-to-maximum range across 50 seeds. It is not a confidence interval.

**B. Aggregate translation RPE from the original cooperative evaluation report**

| Lag (frames) | Independent translation RPE RMSE (m) | Cooperative translation RPE RMSE (m) |
|---|---:|---:|
| 1 | 0.016796 | 0.023191 |
| 5 | 0.075129 | 0.069444 |
| 10 | 0.141527 | 0.125686 |
| 20 | 0.257346 | 0.223034 |

The RPE values are aggregate mean-agent results from the original cooperative evaluation report. They are reported separately from the repeated-seed ATE summary; they should not be interpreted as RPE averages calculated across the 50 ATE seeds.

**Interpretation note:** This is a synthetic oracle-assisted experiment. Agents are temporal shifts of one EuRoC trajectory with formation offsets. Relative measurements and communication eligibility are derived from ground truth. This is not a real multi-UAV experiment or evidence from independent real flights.

## Table 11. Synthetic independent-noisy-copies control
| Metric | Value |
|---|---|
| Seeds | 50 |
| Original mean cross-agent error correlation | 0.396223 |
| Decorrelated mean cross-agent error correlation | 0.001110 |
| Independent ATE RMSE (m) | 3.953237 |
| Cooperative ATE RMSE (m) | 2.989080 |
| Mean ATE gain (%) | 24.6999 |
| Gain standard deviation (%) | 9.8475 |
| Gain minimum / median / maximum (%) | 10.7029 / 22.8276 / 43.4231 |

**RPE comparison**
| Lag (frames) | Independent translation RPE RMSE (m) | Cooperative translation RPE RMSE (m) |
|---|---:|---:|
| 1 | 0.014519 | 0.023514 |
| 5 | 0.064586 | 0.052016 |
| 10 | 0.121331 | 0.088385 |
| 20 | 0.219857 | 0.142412 |

**Interpretation note:** Controlled decorrelation using circularly shifted residual sequences. Synthetic odometry is built from ground-truth increments plus shifted residuals; relative measurements and communication eligibility remain ground-truth-derived. Not evidence from independent real flights.

## Global scientific limitations

1. EuRoC MH01 and MH02 are single-UAV datasets.
2. Cooperative agents are synthetic temporal shifts of one trajectory.
3. Cooperative relative measurements and communication eligibility are oracle-assisted.
4. Pseudo-thermal images are derived from RGB, not physical thermal sensor data.
5. No learned confidence estimator was established.
6. Confidence weighting did not outperform equal geometric fusion.
7. The constant ratio baseline outperformed visual ratio methods in the corrected paired evaluation.
8. Synthetic degradations are not physical environmental sensor models.
9. Correlation does not establish causality or calibrated confidence.
10. Local translation error is a step-level metric, not ATE.
11. Full-sequence Umeyama results are exploratory and must not be described as holdout-only results.

## Overall conclusion

The evidence supports an evaluation-oriented study of visual indicators, RGB-derived pseudo-thermal representations, stereo visual odometry, and synthetic cooperative fusion under degraded visibility. It does not establish generally reliable confidence-weighted cooperative UAV localization.

## Source verification status

| Evidence component | Status |
|---|---|
| Week2 | verified |
| Week3 Original | source_verified_exploratory |
| Week3 Improved | source_verified_exploratory |
| Task3 Mh01 | verified |
| Task4 Mh02 | verified |
| Ratio Fusion | verified |
| Stereo Exp Stereo 004 | verified |
| Stereo Exp001 Separate Coverage | verified_from_original_EXP_STEREO_001_metadata_and_data_audit |
| Cooperative Experiment A | verified_synthetic_oracle_assisted |
| Cooperative independent-noisy-copies control | verified_from_50_seed_independent_copies_csv |

## Provenance

- Quantitative source: `PAPER_NUMBERS_20261225_v7.json` (source-audited numerical record).
- EXP_STEREO_001 source records: original metadata, full-sequence report, and data audit.
- This publication-oriented rendering does not replace the detailed audit tables in v3.
- No experimental values were recomputed in this rendering.
