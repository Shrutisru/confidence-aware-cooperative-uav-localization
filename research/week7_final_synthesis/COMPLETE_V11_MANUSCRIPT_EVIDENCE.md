# Complete V11 Manuscript Evidence

## Canonical publication tables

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



# Detailed JSON evidence


## global_scientific_limitations

```json

[
  "EuRoC MH01 and MH02 are single-UAV datasets.",
  "Cooperative agents are synthetic temporal shifts of one trajectory.",
  "Cooperative relative measurements and communication eligibility are oracle-assisted.",
  "Pseudo-thermal images are derived from RGB, not physical thermal sensor data.",
  "No learned confidence estimator was established.",
  "Confidence weighting did not outperform equal geometric fusion.",
  "The constant ratio baseline outperformed visual ratio methods in the corrected paired evaluation.",
  "Synthetic degradations are not physical environmental sensor models.",
  "Correlation does not establish causality or calibrated confidence.",
  "Local translation error is a step-level metric, not ATE.",
  "Full-sequence Umeyama results are exploratory and must not be described as holdout-only results."
]

```


## overall_conclusion

```json

"The evidence supports an evaluation-oriented study of visual indicators, RGB-derived pseudo-thermal representations, stereo visual odometry, and synthetic cooperative fusion under degraded visibility. It does not establish generally reliable confidence-weighted cooperative UAV localization."

```


## source_verification_status

```json

{
  "week2": "verified",
  "week3_original": "source_verified_exploratory",
  "week3_improved": "source_verified_exploratory",
  "task3_mh01": "verified",
  "task4_mh02": "verified",
  "ratio_fusion": "verified",
  "stereo_exp_stereo_004": "verified",
  "stereo_exp001_separate_coverage": "verified_from_original_EXP_STEREO_001_metadata_and_data_audit",
  "cooperative_experiment_a": "verified_synthetic_oracle_assisted",
  "cooperative_independent_noisy_copies_control": "verified_from_50_seed_independent_copies_csv"
}

```


## cooperative_rpe_source_audit

```json

{
  "table_10_source": "/content/drive/MyDrive/academic_research_results/week6_cooperative_redesign/cooperative_simulation/centralized_fusion/evaluation/cooperative_evaluation_report.json",
  "table_10_method": "Original evaluation report aggregate mean-agent translation RPE RMSE",
  "table_11_source": "/content/drive/MyDrive/academic_research_results/week6_cooperative_redesign/task2_cooperative_robustness_20261225/independent_copies_rpe_v1.csv",
  "table_11_method": "Arithmetic mean across 50 independent-noisy-copies seeds at each lag",
  "status": "source_verified"
}

```


## cooperative_control_source_audit

```json

{
  "source": "/content/drive/MyDrive/academic_research_results/week6_cooperative_redesign/task2_cooperative_robustness_20261225/independent_copies_rpe_v1.csv",
  "verification": "50-seed independent-noisy-copies control; RPE values verified as arithmetic means across seeds",
  "status": "source_verified"
}

```


## publication_rendering_provenance

```json

{
  "rendered_from": "PAPER_NUMBERS_20261225_v7.json",
  "editorial_version": "PAPER_TABLES_20261225_v8.md",
  "changes": "Corrected stale Markdown provenance reference; no numerical values changed.",
  "numerical_values_changed": false,
  "experimental_results_recomputed": false,
  "table_1_success_failure_terminology": "Preserved pending independent verification of counting convention.",
  "version": "V10",
  "source_json": "PAPER_NUMBERS_20261225_v9.json",
  "week2_frame_count_terminology_audit": {
    "status": "source_verified",
    "source": "week2_rgb_monocular/week2_frame_log.csv",
    "frame_log_records": 3638,
    "successful_frame_log_records": 2815,
    "failed_frame_log_records": 823,
    "separate_corrected_valid_transitions": 2801,
    "interpretation": "Frame-log record counts must not be described as frame-to-frame transition counts."
  },
  "v11_table_4_failure_rate_denominator": "Failed transitions divided by 3637 attempted transitions per condition for MH_01.",
  "v11_table_5_failure_rate_denominator": "Failed transitions divided by 2998 attempted transitions per condition for MH_02.",
  "v11_table_7_bootstrap_scope": "32 relationships: 2 sequences x 4 conditions x 2 indicators x 2 correlation methods; 3 block lengths and 1000 replications per relationship and block length.",
  "v11_table_9_percentage_units": "Within-10% and within-20% agreement values are percentages.",
  "v11_table_10_provenance": "ATE summary and observed min-max seed range are from the 50-seed repeated-seed evaluation. RPE values are from the original cooperative evaluation report, as specified in cooperative_rpe_source_audit. They are displayed separately and must not be represented as 50-seed RPE averages."
}

```


## temporal_block_bootstrap

```json

{
  "status": "verified",
  "method": "Gap-aware non-wrapping moving-block bootstrap",
  "block_lengths_transitions": [
    10,
    20,
    50
  ],
  "repetitions_per_group": 1000,
  "confidence_interval_percent": 95,
  "total_result_rows": 96,
  "ci_excludes_zero": {
    "block_10": "30/32",
    "block_20": "29/32",
    "block_50": "26/32"
  },
  "robustness_classification": {
    "robust_across_all_block_lengths": 26,
    "sensitive_to_block_length": 4,
    "not_robust": 2
  },
  "mh01": {
    "feature_count_robust": 8,
    "inlier_ratio_robust": 8
  },
  "mh02": {
    "feature_count_robust": 2,
    "feature_count_sensitive": 4,
    "feature_count_not_robust": 2,
    "inlier_ratio_robust": 8
  },
  "caveat": "Bootstrap intervals are not multiplicity-adjusted hypothesis tests. The implementation samples contiguous blocks within uninterrupted runs and does not wrap around endpoints."
}

```


## task1_ratio_fusion

```json

{
  "status": "corrected_paired_evaluation",
  "calibration_frames": 727,
  "holdout_frames": 2911,
  "paired_calibration_samples": 221,
  "paired_holdout_samples": 334,
  "paired_holdout_coverage_percent": 11.5,
  "metric": "Median absolute log ratio error; lower is better",
  "p1_results": {
    "constant_1": {
      "median_abs_log_error": 0.018055,
      "mean_abs_log_error": 0.026779,
      "rmse_log_error": 0.042918
    },
    "calibration_median": {
      "median_abs_log_error": 0.019459,
      "mean_abs_log_error": 0.027034,
      "rmse_log_error": 0.042926
    },
    "rgb_only": {
      "median_abs_log_error": 0.117523,
      "mean_abs_log_error": 0.208788,
      "rmse_log_error": 0.323523
    },
    "pseudo_thermal_only": {
      "median_abs_log_error": 0.108955,
      "mean_abs_log_error": 0.199218,
      "rmse_log_error": 0.323498
    },
    "equal_arithmetic": {
      "median_abs_log_error": 0.095441,
      "mean_abs_log_error": 0.160069,
      "rmse_log_error": 0.246976
    },
    "equal_geometric": {
      "median_abs_log_error": 0.097946,
      "mean_abs_log_error": 0.15439,
      "rmse_log_error": 0.227511
    },
    "confidence_weighted_geometric": {
      "median_abs_log_error": 0.101969,
      "mean_abs_log_error": 0.155055,
      "rmse_log_error": 0.228468
    }
  },
  "bootstrap": {
    "repetitions": 2000,
    "block_sizes": [
      5,
      10,
      20,
      50
    ],
    "constant_1_vs_rgb": "Constant-1 strongly better; positive CI at all block sizes",
    "calibration_median_vs_rgb": "Calibration median strongly better",
    "pseudo_thermal_vs_rgb": "No reliable improvement; all CIs cross zero",
    "arithmetic_vs_rgb": "Improvement; positive CI at all block sizes",
    "geometric_vs_rgb": "Improvement; positive CI at all block sizes",
    "confidence_weighted_vs_rgb": "Improvement; positive CI at all block sizes",
    "geometric_minus_confidence_weighted": "No significant evidence that confidence weighting outperforms equal geometric fusion; all CIs cross zero."
  },
  "ground_truth_ratio": {
    "median": 1.0003604666,
    "mean": 1.0379913118,
    "log_standard_deviation": 0.2622108982,
    "calibration_median": 1.0100656235122274
  },
  "conclusion": "Constant ratio outperformed the visual ratio methods on this paired evaluation. Confidence weighting did not demonstrate superiority over equal geometric fusion.",
  "caveat": "This evaluates ratio estimation, not trajectory localization. Only 334 of 2911 holdout frames had paired valid estimates.",
  "ground_truth_ratio_audit": {
    "corrected_field": "calibration_median",
    "previous_value_v3": 1.0021466516,
    "corrected_value": 1.0100656235122274,
    "authoritative_source": "task1_ratio_fusion_analysis_v1.json",
    "source_key": "calibration_median_gt_ratio",
    "reason": "V3 value did not match the directly reported source statistic."
  }
}

```


## stereo_metric_vo

```json

{
  "status": "verified_separate_pipeline",
  "dataset": "EuRoC MH_01_easy",
  "holdout_ate_rmse_m": 4.568,
  "holdout_ate_mean_m": 4.329,
  "holdout_ate_median_m": 4.548,
  "rpe_1_m": 0.016632,
  "rpe_5_m": 0.074367,
  "rpe_10_m": 0.140042,
  "rpe_20_m": 0.254622,
  "mean_depth_coverage_percent": 56.0,
  "mean_processing_time_seconds_per_frame": 0.679,
  "baseline_m": 0.110077842,
  "image_synchronization_max_difference_ns": 0,
  "rectification_vertical_error_px": 0.548,
  "caveat": "EXP001 coverage is a separate experiment and must not be conflated with the 56 percent mean coverage in the metric VO evaluation. Stereo pipeline is separate from RGB monocular VO.",
  "exp_stereo_001": {
    "experiment_id": "EXP_STEREO_001",
    "title": "Full-Sequence Stereo Depth Evaluation",
    "dataset": "MH_01_easy",
    "frames": 3682,
    "successful_frames": 3682,
    "failed_frames": 0,
    "mean_original_disparity_coverage_percent": 70.6321,
    "mean_lrc_1px_coverage_percent": 55.3488,
    "mean_lrc_2px_coverage_percent": 56.0005,
    "mean_valid_depth_coverage_percent": 55.9971,
    "mean_frame_median_depth_m": 4.6913,
    "median_frame_median_depth_m": 5.2989,
    "mean_median_relative_difference_percent": 4.5554,
    "median_of_frame_median_relative_difference_percent": 4.6008,
    "mean_within_10_percent_agreement": 76.9737,
    "mean_within_20_percent_agreement": 93.1962,
    "total_sparse_dense_comparisons": 4056372,
    "mean_processing_time_seconds_per_frame": 0.6794,
    "interpretation": "Supplementary stereo-derived depth evaluation. Sparse-dense agreement is internal consistency, not independent absolute depth accuracy.",
    "ground_truth_depth_available": false,
    "source_files": [
      "research_experiment_log/EXP_STEREO_001_metadata.json",
      "research_experiment_log/EXP_STEREO_001_full_sequence.md",
      "research_experiment_log/EXP_STEREO_001_data_audit.txt"
    ]
  },
  "depth_coverage_interpretation": {
    "EXP_STEREO_001": "70.6321% original disparity coverage; 55.9971% valid-depth coverage after LRC filtering.",
    "EXP_STEREO_004": "55.99707% mean dense-depth coverage; separate experiment.",
    "warning": "Do not report original disparity coverage as valid-depth coverage. Do not merge EXP_STEREO_001 and EXP_STEREO_004."
  }
}

```


## cooperative_experiment_a

```json

{
  "status": "verified_synthetic_oracle_assisted",
  "agents": 5,
  "temporal_offsets_frames": [
    0,
    20,
    40,
    60,
    80
  ],
  "formation_offsets_m": [
    [
      0,
      0,
      0
    ],
    [
      2,
      0,
      0
    ],
    [
      0,
      2,
      0
    ],
    [
      -2,
      0,
      0
    ],
    [
      0,
      -2,
      0
    ]
  ],
  "relative_measurement_noise_m": 0.1,
  "independent_ate_rmse_m": 4.729098757,
  "cooperative_mean_ate_rmse_m": 4.562550339,
  "mean_ate_improvement_percent": 3.521779,
  "empirical_seed_interval_percent": [
    3.521263,
    3.522437
  ],
  "positive_improvement_seeds": 50,
  "total_seeds": 50,
  "rpe_comparison_m": {
    "lag_1": {
      "independent": 0.0167963119407583,
      "cooperative": 0.023191489582946614
    },
    "lag_5": {
      "independent": 0.07512865726547252,
      "cooperative": 0.06944434196625464
    },
    "lag_10": {
      "independent": 0.14152719166147584,
      "cooperative": 0.12568608907343004
    },
    "lag_20": {
      "independent": 0.2573455589600999,
      "cooperative": 0.2230340730163111
    }
  },
  "caveat": "Agents are temporal shifts of one EuRoC trajectory with formation offsets. Relative measurements and communication eligibility are derived from ground truth. This is not a real multi-UAV experiment."
}

```


## cooperative_independent_noisy_copies_control

```json

{
  "status": "verified_synthetic_control",
  "seeds": 50,
  "original_mean_cross_agent_error_correlation": 0.396223,
  "decorrelated_mean_cross_agent_error_correlation": 0.00111,
  "independent_mean_ate_rmse_m": 3.953237,
  "cooperative_mean_ate_rmse_m": 2.98908,
  "mean_ate_gain_percent": 24.699888,
  "gain_std_percent": 9.847498,
  "gain_min_percent": 10.702942,
  "gain_median_percent": 22.827638,
  "gain_max_percent": 43.423111,
  "rpe_m": {
    "lag_1": {
      "independent": 0.014518664855218402,
      "cooperative": 0.023514131760048716
    },
    "lag_5": {
      "independent": 0.06458564855579196,
      "cooperative": 0.05201558114193925
    },
    "lag_10": {
      "independent": 0.12133098693338314,
      "cooperative": 0.08838516846160294
    },
    "lag_20": {
      "independent": 0.21985747970781908,
      "cooperative": 0.1424117840450986
    }
  },
  "caveat": "Controlled decorrelation using circularly shifted residual sequences. Synthetic odometry is built from ground-truth increments plus shifted residuals; relative measurements and communication eligibility remain ground-truth-derived. Not evidence from independent real flights."
}

```
