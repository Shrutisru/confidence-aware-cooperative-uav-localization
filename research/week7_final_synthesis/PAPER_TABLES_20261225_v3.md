# Paper Tables — Source-Audited Version 3

Generated UTC: 2026-12-25T11:28:09.478993+00:00

## Source and reporting policy

- Quantitative values are copied directly from `PAPER_NUMBERS_20261225_v5.json`.
- Exploratory full-sequence results are kept separate from calibration-only holdout results.
- MH_01 and MH_02 results are reported separately.
- Ratio estimation is not described as trajectory localization.
- EXP_STEREO_001 and EXP_STEREO_004 remain separate experiments.
- Original disparity coverage is distinguished from valid-depth coverage.
- Synthetic cooperative results are not described as real multi-UAV validation.
- Null values represent undefined or unavailable results, not zero.

## Tables

### Table 1. Week 2 RGB monocular baseline

| Field | Value |
|---|---|
| `status` | verified_limited_performance |
| `dataset` | EuRoC MH_01_easy |
| `frames` | 3638 |
| `successful_frames` | 2815 |
| `success_rate_percent` | 77.38 |
| `failed_frames` | 823 |
| `failure_segments` | 315 |
| `longest_failure_segment` | 125 |
| `calibration_fraction` | 0.25 |
| `holdout_fraction` | 0.75 |
| `calibration_scale` | 0.01257 |
| `holdout_ate_mean_m` | 3.9058 |
| `holdout_ate_rmse_m` | 4.4151 |
| `holdout_ate_median_m` | 3.7966 |
| `holdout_ate_p90_m` | 6.908 |
| `holdout_ate_p95_m` | 7.2468 |
| `holdout_ate_max_m` | 7.7092 |
| `holdout_rpe_1_rmse_m` | 0.02484 |
| `direction_error_raw_median_deg` | 107.2 |
| `direction_error_corrected_median_deg` | 30.94 |
| `direction_within_30deg_percent` | 48.91 |
| `source_note` | Week2 source report and evaluation report |
| `caveat` | Different pipeline from the later Task 3 degradation experiments. Do not make direct numerical comparisons. |

### Table 2. Original Week 3 exploratory results

| Field | Value |
|---|---|
| `status` | source_verified_original_notebook |
| `source` | week3_original.ipynb |
| `evaluation_type` | full_sequence_exploratory |
| `frames` | 3638 |
| `conditions.clean.ate_rmse_m` | 3.1467 |
| `conditions.clean.ate_mean_m` | 2.5699 |
| `conditions.clean.ate_max_m` | 7.3664 |
| `conditions.clean.rpe_rmse_m` | 0.7779 |
| `conditions.clean.failed_frames_percent` | 28.68 |
| `conditions.clean.mean_features` | 2453.1 |
| `conditions.clean.mean_inliers` | 1522.4 |
| `conditions.fog.ate_rmse_m` | 3.7962 |
| `conditions.fog.ate_mean_m` | 3.2807 |
| `conditions.fog.ate_max_m` | 8.2992 |
| `conditions.fog.rpe_rmse_m` | 0.7611 |
| `conditions.fog.failed_frames_percent` | 30.08 |
| `conditions.fog.mean_features` | 1907.2 |
| `conditions.fog.mean_inliers` | 1187.5 |
| `conditions.smoke.ate_rmse_m` | 4.1806 |
| `conditions.smoke.ate_mean_m` | 3.7314 |
| `conditions.smoke.ate_max_m` | 6.9704 |
| `conditions.smoke.rpe_rmse_m` | 0.6951 |
| `conditions.smoke.failed_frames_percent` | 34.01 |
| `conditions.smoke.mean_features` | 1140.0 |
| `conditions.smoke.mean_inliers` | 714.6 |
| `conditions.low_light.ate_rmse_m` | Not available / undefined |
| `conditions.low_light.rpe_rmse_m` | Not available / undefined |
| `conditions.low_light.failed_frames_percent` | 100.0 |
| `conditions.low_light.mean_features` | 95.9 |
| `conditions.low_light.mean_inliers` | 7.2 |
| `conditions.low_light.failure_reason` | Trajectory evaluation produced NaN |
| `ate_change_vs_clean_percent.fog` | 20.64 |
| `ate_change_vs_clean_percent.smoke` | 32.86 |
| `caveat` | Original exploratory full-sequence evaluation. Not a calibration-only holdout result. Low-light metrics are undefined, not zero. |

### Table 3. Improved Week 3–4 exploratory results

| Field | Value |
|---|---|
| `status` | source_verified_not_primary_holdout_evidence |
| `source` | week3_4_improved.ipynb |
| `cell` | 96 |
| `evaluation_type` | full_sequence |
| `frames` | 3638 |
| `conditions.clean.ate_rmse_m` | 1.359469 |
| `conditions.clean.rpe_rmse_m` | 0.320624 |
| `conditions.clean.alignment_scale` | 0.02499 |
| `conditions.clean.failure_rate_percent` | 0.0 |
| `conditions.fog.ate_rmse_m` | 1.767284 |
| `conditions.fog.rpe_rmse_m` | 0.385005 |
| `conditions.fog.alignment_scale` | 0.021971 |
| `conditions.fog.failure_rate_percent` | 0.0 |
| `conditions.smoke.ate_rmse_m` | 1.569327 |
| `conditions.smoke.rpe_rmse_m` | 0.380862 |
| `conditions.smoke.alignment_scale` | 0.024311 |
| `conditions.smoke.failure_rate_percent` | 0.0 |
| `conditions.low_light.ate_rmse_m` | 1.584693 |
| `conditions.low_light.rpe_rmse_m` | 0.382649 |
| `conditions.low_light.alignment_scale` | 0.025211 |
| `conditions.low_light.failure_rate_percent` | 0.0 |
| `caveat` | Separate notebook experiment and full-sequence evaluation. Do not substitute these values for corrected Task 3 holdout results. |

### Table 4. Corrected MH_01 degradation holdout

| Field | Value |
|---|---|
| `status` | verified |
| `dataset` | EuRoC MH_01_easy |
| `total_frames` | 3638 |
| `calibration_frames` | 909 |
| `holdout_frames` | 2729 |
| `attempted_transitions` | 3637 |
| `alignment` | Sim3 fitted on calibration data only |
| `conditions.clean.ate_rmse_m` | 6.030453688 |
| `conditions.clean.rpe_1_m` | 0.0260547 |
| `conditions.clean.rpe_5_m` | 0.1274802 |
| `conditions.clean.rpe_10_m` | 0.2516914 |
| `conditions.clean.rpe_20_m` | 0.4898979 |
| `conditions.clean.success` | 3637 |
| `conditions.clean.failed` | 0 |
| `conditions.clean.failure_rate_percent` | 0.0 |
| `conditions.clean.alignment_scale` | 0.00789524 |
| `conditions.clean.mean_features` | 3222.8719 |
| `conditions.clean.mean_inlier_ratio` | 0.6051294 |
| `conditions.fog.ate_rmse_m` | 6.514006418 |
| `conditions.fog.rpe_1_m` | 0.0265702 |
| `conditions.fog.rpe_5_m` | 0.1310578 |
| `conditions.fog.rpe_10_m` | 0.2592511 |
| `conditions.fog.rpe_20_m` | 0.505351 |
| `conditions.fog.success` | 3637 |
| `conditions.fog.failed` | 0 |
| `conditions.fog.failure_rate_percent` | 0.0 |
| `conditions.fog.alignment_scale` | 0.00614796 |
| `conditions.fog.mean_features` | 2697.4985 |
| `conditions.fog.mean_inlier_ratio` | 0.6161397 |
| `conditions.smoke.ate_rmse_m` | 5.328664658 |
| `conditions.smoke.rpe_1_m` | 0.0249438 |
| `conditions.smoke.rpe_5_m` | 0.1210493 |
| `conditions.smoke.rpe_10_m` | 0.2386688 |
| `conditions.smoke.rpe_20_m` | 0.4638193 |
| `conditions.smoke.success` | 3637 |
| `conditions.smoke.failed` | 0 |
| `conditions.smoke.failure_rate_percent` | 0.0 |
| `conditions.smoke.alignment_scale` | 0.00917097 |
| `conditions.smoke.mean_features` | 2938.0509 |
| `conditions.smoke.mean_inlier_ratio` | 0.6078658 |
| `conditions.low_light.ate_rmse_m` | 5.324042926 |
| `conditions.low_light.rpe_1_m` | 0.0243744 |
| `conditions.low_light.rpe_5_m` | 0.1155224 |
| `conditions.low_light.rpe_10_m` | 0.2266706 |
| `conditions.low_light.rpe_20_m` | 0.438182986 |
| `conditions.low_light.success` | 3187 |
| `conditions.low_light.failed` | 450 |
| `conditions.low_light.failure_rate_percent` | 12.3728348 |
| `conditions.low_light.alignment_scale` | 0.01251112 |
| `conditions.low_light.mean_features` | 2673.0195 |
| `conditions.low_light.mean_inlier_ratio` | 0.69494 |
| `ate_change_vs_clean_percent.fog` | 8.0185 |
| `ate_change_vs_clean_percent.smoke` | -11.6374 |
| `ate_change_vs_clean_percent.low_light` | -11.7141 |
| `caveat` | Synthetic image degradations. The ATE improvement under smoke and low-light does not establish improved physical robustness. |

### Table 5. MH_02 sequence evaluation

| Field | Value |
|---|---|
| `status` | verified |
| `dataset` | EuRoC MH_02_easy |
| `total_frames` | 2999 |
| `calibration_frames` | 749 |
| `holdout_frames` | 2250 |
| `attempted_transitions` | 2998 |
| `alignment` | Sim3 fitted on calibration data only |
| `conditions.clean.ate_rmse_m` | 4.8786505 |
| `conditions.clean.ate_mean_m` | 4.28022519 |
| `conditions.clean.ate_median_m` | 4.21877376 |
| `conditions.clean.ate_p90_m` | 7.26074632 |
| `conditions.clean.ate_p95_m` | 7.85182825 |
| `conditions.clean.ate_max_m` | 8.56045288 |
| `conditions.clean.rpe_1_m` | 0.02586637 |
| `conditions.clean.rpe_5_m` | 0.12411207 |
| `conditions.clean.rpe_10_m` | 0.24490576 |
| `conditions.clean.rpe_20_m` | 0.47940051 |
| `conditions.clean.success` | 2754 |
| `conditions.clean.failed` | 244 |
| `conditions.clean.failure_rate_percent` | 8.138759 |
| `conditions.clean.mean_features` | 2940.591866 |
| `conditions.clean.mean_inlier_ratio` | 0.700121044 |
| `conditions.fog.ate_rmse_m` | 5.72919911 |
| `conditions.fog.ate_mean_m` | 5.22355062 |
| `conditions.fog.ate_median_m` | 5.18886697 |
| `conditions.fog.ate_p90_m` | 8.21650687 |
| `conditions.fog.ate_p95_m` | 8.6751304 |
| `conditions.fog.ate_max_m` | 9.42263011 |
| `conditions.fog.rpe_1_m` | 0.02624007 |
| `conditions.fog.rpe_5_m` | 0.12702383 |
| `conditions.fog.rpe_10_m` | 0.25096305 |
| `conditions.fog.rpe_20_m` | 0.4915331 |
| `conditions.fog.success` | 2769 |
| `conditions.fog.failed` | 229 |
| `conditions.fog.failure_rate_percent` | 7.6384256 |
| `conditions.fog.mean_features` | 2379.745395 |
| `conditions.fog.mean_inlier_ratio` | 0.710684094 |
| `conditions.smoke.ate_rmse_m` | 5.65967161 |
| `conditions.smoke.ate_mean_m` | 5.22413112 |
| `conditions.smoke.ate_median_m` | 5.18984236 |
| `conditions.smoke.ate_p90_m` | 7.96548107 |
| `conditions.smoke.ate_p95_m` | 8.33807408 |
| `conditions.smoke.ate_max_m` | 9.01781443 |
| `conditions.smoke.rpe_1_m` | 0.02649713 |
| `conditions.smoke.rpe_5_m` | 0.1267962 |
| `conditions.smoke.rpe_10_m` | 0.2501018 |
| `conditions.smoke.rpe_20_m` | 0.48938938 |
| `conditions.smoke.success` | 2753 |
| `conditions.smoke.failed` | 245 |
| `conditions.smoke.failure_rate_percent` | 8.1721147 |
| `conditions.smoke.mean_features` | 2612.594261 |
| `conditions.smoke.mean_inlier_ratio` | 0.707381213 |
| `conditions.low_light.ate_rmse_m` | 5.989211 |
| `conditions.low_light.ate_mean_m` | 5.435284 |
| `conditions.low_light.ate_median_m` | 5.29482 |
| `conditions.low_light.ate_p90_m` | 8.65711 |
| `conditions.low_light.ate_p95_m` | 9.14153 |
| `conditions.low_light.ate_max_m` | 9.86808 |
| `conditions.low_light.rpe_1_m` | 0.029113 |
| `conditions.low_light.rpe_5_m` | 0.14138 |
| `conditions.low_light.rpe_10_m` | 0.279958 |
| `conditions.low_light.rpe_20_m` | 0.550691 |
| `conditions.low_light.success` | 2762 |
| `conditions.low_light.failed` | 236 |
| `conditions.low_light.failure_rate_percent` | 7.8719146 |
| `conditions.low_light.mean_features` | 2525.916365 |
| `conditions.low_light.mean_inlier_ratio` | 0.711255753 |
| `ate_change_vs_clean_percent.fog` | 17.4341 |
| `ate_change_vs_clean_percent.smoke` | 16.00896 |
| `ate_change_vs_clean_percent.low_light` | 22.763673 |
| `caveat` | Compare relative changes within each sequence. Absolute ATE values between MH01 and MH02 are not a controlled generalization comparison. |

### Table 6. Visual indicator and local translation error correlations

| Field | Value |
|---|---|
| `status` | verified_transition_level_analysis |
| `error_definition` | Euclidean error between aligned estimated and ground-truth translation increments; not absolute position error or ATE. |
| `mh01.clean.n` | 2729 |
| `mh01.clean.mean_local_error_m` | 0.023314 |
| `mh01.clean.feature_pearson_r` | -0.32032 |
| `mh01.clean.feature_spearman_rho` | -0.45752 |
| `mh01.clean.inlier_pearson_r` | 0.18324 |
| `mh01.clean.inlier_spearman_rho` | 0.17971 |
| `mh01.fog.n` | 2729 |
| `mh01.fog.mean_local_error_m` | 0.02387 |
| `mh01.fog.feature_pearson_r` | -0.41344 |
| `mh01.fog.feature_spearman_rho` | -0.44442 |
| `mh01.fog.inlier_pearson_r` | 0.20912 |
| `mh01.fog.inlier_spearman_rho` | 0.20957 |
| `mh01.smoke.n` | 2729 |
| `mh01.smoke.mean_local_error_m` | 0.022199 |
| `mh01.smoke.feature_pearson_r` | -0.37583 |
| `mh01.smoke.feature_spearman_rho` | -0.42916 |
| `mh01.smoke.inlier_pearson_r` | 0.17604 |
| `mh01.smoke.inlier_spearman_rho` | 0.1729 |
| `mh01.low_light.n` | 2709 |
| `mh01.low_light.mean_local_error_m` | 0.021856 |
| `mh01.low_light.feature_pearson_r` | -0.41811 |
| `mh01.low_light.feature_spearman_rho` | -0.44423 |
| `mh01.low_light.inlier_pearson_r` | 0.13296 |
| `mh01.low_light.inlier_spearman_rho` | 0.1469 |
| `mh02.clean.n` | 2232 |
| `mh02.clean.mean_local_error_m` | 0.023385 |
| `mh02.clean.feature_pearson_r` | -0.12218 |
| `mh02.clean.feature_spearman_rho` | -0.21164 |
| `mh02.clean.inlier_pearson_r` | 0.17693 |
| `mh02.clean.inlier_spearman_rho` | 0.17323 |
| `mh02.fog.n` | 2240 |
| `mh02.fog.mean_local_error_m` | 0.023801 |
| `mh02.fog.feature_pearson_r` | -0.15431 |
| `mh02.fog.feature_spearman_rho` | -0.17094 |
| `mh02.fog.inlier_pearson_r` | 0.21797 |
| `mh02.fog.inlier_spearman_rho` | 0.20487 |
| `mh02.smoke.n` | 2232 |
| `mh02.smoke.mean_local_error_m` | 0.024015 |
| `mh02.smoke.feature_pearson_r` | -0.0825 |
| `mh02.smoke.feature_spearman_rho` | -0.10137 |
| `mh02.smoke.inlier_pearson_r` | 0.19065 |
| `mh02.smoke.inlier_spearman_rho` | 0.18049 |
| `mh02.low_light.n` | 2240 |
| `mh02.low_light.mean_local_error_m` | 0.026252 |
| `mh02.low_light.feature_pearson_r` | -0.15375 |
| `mh02.low_light.feature_spearman_rho` | -0.19634 |
| `mh02.low_light.inlier_pearson_r` | 0.24549 |
| `mh02.low_light.inlier_spearman_rho` | 0.22288 |
| `interpretation` | Feature count is negatively associated with local translation error. Inlier ratio is positively associated in these experiments and should not be interpreted as a direct confidence score. |
| `caveat` | Associations do not establish causality or learned confidence. |

### Table 7. Temporal block-bootstrap robustness

| Field | Value |
|---|---|
| `status` | verified |
| `method` | Gap-aware non-wrapping moving-block bootstrap |
| `block_lengths_transitions[0]` | 10 |
| `block_lengths_transitions[1]` | 20 |
| `block_lengths_transitions[2]` | 50 |
| `repetitions_per_group` | 1000 |
| `confidence_interval_percent` | 95 |
| `total_result_rows` | 96 |
| `ci_excludes_zero.block_10` | 30/32 |
| `ci_excludes_zero.block_20` | 29/32 |
| `ci_excludes_zero.block_50` | 26/32 |
| `robustness_classification.robust_across_all_block_lengths` | 26 |
| `robustness_classification.sensitive_to_block_length` | 4 |
| `robustness_classification.not_robust` | 2 |
| `mh01.feature_count_robust` | 8 |
| `mh01.inlier_ratio_robust` | 8 |
| `mh02.feature_count_robust` | 2 |
| `mh02.feature_count_sensitive` | 4 |
| `mh02.feature_count_not_robust` | 2 |
| `mh02.inlier_ratio_robust` | 8 |
| `caveat` | Bootstrap intervals are not multiplicity-adjusted hypothesis tests. The implementation samples contiguous blocks within uninterrupted runs and does not wrap around endpoints. |

### Table 8. Paired ratio-fusion evaluation

| Field | Value |
|---|---|
| `status` | corrected_paired_evaluation |
| `calibration_frames` | 727 |
| `holdout_frames` | 2911 |
| `paired_calibration_samples` | 221 |
| `paired_holdout_samples` | 334 |
| `paired_holdout_coverage_percent` | 11.5 |
| `metric` | Median absolute log ratio error; lower is better |
| `p1_results.constant_1.median_abs_log_error` | 0.018055 |
| `p1_results.constant_1.mean_abs_log_error` | 0.026779 |
| `p1_results.constant_1.rmse_log_error` | 0.042918 |
| `p1_results.calibration_median.median_abs_log_error` | 0.019459 |
| `p1_results.calibration_median.mean_abs_log_error` | 0.027034 |
| `p1_results.calibration_median.rmse_log_error` | 0.042926 |
| `p1_results.rgb_only.median_abs_log_error` | 0.117523 |
| `p1_results.rgb_only.mean_abs_log_error` | 0.208788 |
| `p1_results.rgb_only.rmse_log_error` | 0.323523 |
| `p1_results.pseudo_thermal_only.median_abs_log_error` | 0.108955 |
| `p1_results.pseudo_thermal_only.mean_abs_log_error` | 0.199218 |
| `p1_results.pseudo_thermal_only.rmse_log_error` | 0.323498 |
| `p1_results.equal_arithmetic.median_abs_log_error` | 0.095441 |
| `p1_results.equal_arithmetic.mean_abs_log_error` | 0.160069 |
| `p1_results.equal_arithmetic.rmse_log_error` | 0.246976 |
| `p1_results.equal_geometric.median_abs_log_error` | 0.097946 |
| `p1_results.equal_geometric.mean_abs_log_error` | 0.15439 |
| `p1_results.equal_geometric.rmse_log_error` | 0.227511 |
| `p1_results.confidence_weighted_geometric.median_abs_log_error` | 0.101969 |
| `p1_results.confidence_weighted_geometric.mean_abs_log_error` | 0.155055 |
| `p1_results.confidence_weighted_geometric.rmse_log_error` | 0.228468 |
| `bootstrap.repetitions` | 2000 |
| `bootstrap.block_sizes[0]` | 5 |
| `bootstrap.block_sizes[1]` | 10 |
| `bootstrap.block_sizes[2]` | 20 |
| `bootstrap.block_sizes[3]` | 50 |
| `bootstrap.constant_1_vs_rgb` | Constant-1 strongly better; positive CI at all block sizes |
| `bootstrap.calibration_median_vs_rgb` | Calibration median strongly better |
| `bootstrap.pseudo_thermal_vs_rgb` | No reliable improvement; all CIs cross zero |
| `bootstrap.arithmetic_vs_rgb` | Improvement; positive CI at all block sizes |
| `bootstrap.geometric_vs_rgb` | Improvement; positive CI at all block sizes |
| `bootstrap.confidence_weighted_vs_rgb` | Improvement; positive CI at all block sizes |
| `bootstrap.geometric_minus_confidence_weighted` | No significant evidence that confidence weighting outperforms equal geometric fusion; all CIs cross zero. |
| `ground_truth_ratio.median` | 1.0003604666 |
| `ground_truth_ratio.mean` | 1.0379913118 |
| `ground_truth_ratio.log_standard_deviation` | 0.2622108982 |
| `ground_truth_ratio.calibration_median` | 1.0100656235122274 |
| `conclusion` | Constant ratio outperformed the visual ratio methods on this paired evaluation. Confidence weighting did not demonstrate superiority over equal geometric fusion. |
| `caveat` | This evaluates ratio estimation, not trajectory localization. Only 334 of 2911 holdout frames had paired valid estimates. |
| `ground_truth_ratio_audit.corrected_field` | calibration_median |
| `ground_truth_ratio_audit.previous_value_v3` | 1.0021466516 |
| `ground_truth_ratio_audit.corrected_value` | 1.0100656235122274 |
| `ground_truth_ratio_audit.authoritative_source` | task1_ratio_fusion_analysis_v1.json |
| `ground_truth_ratio_audit.source_key` | calibration_median_gt_ratio |
| `ground_truth_ratio_audit.reason` | V3 value did not match the directly reported source statistic. |

### Table 9. Stereo visual odometry and depth evaluation

| Field | Value |
|---|---|
| `status` | verified_separate_pipeline |
| `dataset` | EuRoC MH_01_easy |
| `holdout_ate_rmse_m` | 4.568 |
| `holdout_ate_mean_m` | 4.329 |
| `holdout_ate_median_m` | 4.548 |
| `rpe_1_m` | 0.016632 |
| `rpe_5_m` | 0.074367 |
| `rpe_10_m` | 0.140042 |
| `rpe_20_m` | 0.254622 |
| `mean_depth_coverage_percent` | 56.0 |
| `mean_processing_time_seconds_per_frame` | 0.679 |
| `baseline_m` | 0.110077842 |
| `image_synchronization_max_difference_ns` | 0 |
| `rectification_vertical_error_px` | 0.548 |
| `caveat` | EXP001 coverage is a separate experiment and must not be conflated with the 56 percent mean coverage in the metric VO evaluation. Stereo pipeline is separate from RGB monocular VO. |
| `exp_stereo_001.experiment_id` | EXP_STEREO_001 |
| `exp_stereo_001.title` | Full-Sequence Stereo Depth Evaluation |
| `exp_stereo_001.dataset` | MH_01_easy |
| `exp_stereo_001.frames` | 3682 |
| `exp_stereo_001.successful_frames` | 3682 |
| `exp_stereo_001.failed_frames` | 0 |
| `exp_stereo_001.mean_original_disparity_coverage_percent` | 70.6321 |
| `exp_stereo_001.mean_lrc_1px_coverage_percent` | 55.3488 |
| `exp_stereo_001.mean_lrc_2px_coverage_percent` | 56.0005 |
| `exp_stereo_001.mean_valid_depth_coverage_percent` | 55.9971 |
| `exp_stereo_001.mean_frame_median_depth_m` | 4.6913 |
| `exp_stereo_001.median_frame_median_depth_m` | 5.2989 |
| `exp_stereo_001.mean_median_relative_difference_percent` | 4.5554 |
| `exp_stereo_001.median_of_frame_median_relative_difference_percent` | 4.6008 |
| `exp_stereo_001.mean_within_10_percent_agreement` | 76.9737 |
| `exp_stereo_001.mean_within_20_percent_agreement` | 93.1962 |
| `exp_stereo_001.total_sparse_dense_comparisons` | 4056372 |
| `exp_stereo_001.mean_processing_time_seconds_per_frame` | 0.6794 |
| `exp_stereo_001.interpretation` | Supplementary stereo-derived depth evaluation. Sparse-dense agreement is internal consistency, not independent absolute depth accuracy. |
| `exp_stereo_001.ground_truth_depth_available` | False |
| `exp_stereo_001.source_files[0]` | research_experiment_log/EXP_STEREO_001_metadata.json |
| `exp_stereo_001.source_files[1]` | research_experiment_log/EXP_STEREO_001_full_sequence.md |
| `exp_stereo_001.source_files[2]` | research_experiment_log/EXP_STEREO_001_data_audit.txt |
| `depth_coverage_interpretation.EXP_STEREO_001` | 70.6321% original disparity coverage; 55.9971% valid-depth coverage after LRC filtering. |
| `depth_coverage_interpretation.EXP_STEREO_004` | 55.99707% mean dense-depth coverage; separate experiment. |
| `depth_coverage_interpretation.warning` | Do not report original disparity coverage as valid-depth coverage. Do not merge EXP_STEREO_001 and EXP_STEREO_004. |

### Table 10. Synthetic cooperative experiment A

| Field | Value |
|---|---|
| `status` | verified_synthetic_oracle_assisted |
| `agents` | 5 |
| `temporal_offsets_frames[0]` | 0 |
| `temporal_offsets_frames[1]` | 20 |
| `temporal_offsets_frames[2]` | 40 |
| `temporal_offsets_frames[3]` | 60 |
| `temporal_offsets_frames[4]` | 80 |
| `formation_offsets_m[0][0]` | 0 |
| `formation_offsets_m[0][1]` | 0 |
| `formation_offsets_m[0][2]` | 0 |
| `formation_offsets_m[1][0]` | 2 |
| `formation_offsets_m[1][1]` | 0 |
| `formation_offsets_m[1][2]` | 0 |
| `formation_offsets_m[2][0]` | 0 |
| `formation_offsets_m[2][1]` | 2 |
| `formation_offsets_m[2][2]` | 0 |
| `formation_offsets_m[3][0]` | -2 |
| `formation_offsets_m[3][1]` | 0 |
| `formation_offsets_m[3][2]` | 0 |
| `formation_offsets_m[4][0]` | 0 |
| `formation_offsets_m[4][1]` | -2 |
| `formation_offsets_m[4][2]` | 0 |
| `relative_measurement_noise_m` | 0.1 |
| `independent_ate_rmse_m` | 4.729098757 |
| `cooperative_mean_ate_rmse_m` | 4.562550339 |
| `mean_ate_improvement_percent` | 3.521779 |
| `empirical_seed_interval_percent[0]` | 3.521263 |
| `empirical_seed_interval_percent[1]` | 3.522437 |
| `positive_improvement_seeds` | 50 |
| `total_seeds` | 50 |
| `rpe_comparison_m.lag_1.independent` | 0.014519 |
| `rpe_comparison_m.lag_1.cooperative` | 0.023514 |
| `rpe_comparison_m.lag_5.independent` | 0.064586 |
| `rpe_comparison_m.lag_5.cooperative` | 0.052016 |
| `rpe_comparison_m.lag_10.independent` | 0.121331 |
| `rpe_comparison_m.lag_10.cooperative` | 0.088385 |
| `rpe_comparison_m.lag_20.independent` | 0.219857 |
| `rpe_comparison_m.lag_20.cooperative` | 0.142412 |
| `caveat` | Agents are temporal shifts of one EuRoC trajectory with formation offsets. Relative measurements and communication eligibility are derived from ground truth. This is not a real multi-UAV experiment. |

### Table 11. Synthetic independent-noisy-copies control

| Field | Value |
|---|---|
| `status` | verified_synthetic_control |
| `seeds` | 50 |
| `original_mean_cross_agent_error_correlation` | 0.396223 |
| `decorrelated_mean_cross_agent_error_correlation` | 0.00111 |
| `independent_mean_ate_rmse_m` | 3.953237 |
| `cooperative_mean_ate_rmse_m` | 2.98908 |
| `mean_ate_gain_percent` | 24.699888 |
| `gain_std_percent` | 9.847498 |
| `gain_min_percent` | 10.702942 |
| `gain_median_percent` | 22.827638 |
| `gain_max_percent` | 43.423111 |
| `rpe_m.lag_1.independent` | 0.014519 |
| `rpe_m.lag_1.cooperative` | 0.023514 |
| `rpe_m.lag_5.independent` | 0.064586 |
| `rpe_m.lag_5.cooperative` | 0.052016 |
| `rpe_m.lag_10.independent` | 0.121331 |
| `rpe_m.lag_10.cooperative` | 0.088385 |
| `rpe_m.lag_20.independent` | 0.219857 |
| `rpe_m.lag_20.cooperative` | 0.142412 |
| `caveat` | Controlled decorrelation using circularly shifted residual sequences. Synthetic odometry is built from ground-truth increments plus shifted residuals; relative measurements and communication eligibility remain ground-truth-derived. Not evidence from independent real flights. |

### Table 12. Stereo experiment coverage distinction

| Experiment | Coverage metric | Value (%) |
|---|---|---:|
| EXP_STEREO_001 | Original disparity coverage | 70.6321 |
| EXP_STEREO_001 | Valid-depth coverage after LRC | 55.9971 |
| EXP_STEREO_004 | Mean dense-depth coverage | 56.0 |

**Note:** These are distinct experiment records and coverage definitions. They must not be pooled or treated as interchangeable.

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
| week2 | verified |
| week3_original | source_verified_exploratory |
| week3_improved | source_verified_exploratory |
| task3_mh01 | verified |
| task4_mh02 | verified |
| ratio_fusion | verified |
| stereo_exp_stereo_004 | verified |
| stereo_exp001_separate_coverage | verified_from_original_EXP_STEREO_001_metadata_and_data_audit |
| cooperative_experiment_a | verified_synthetic_oracle_assisted |

## Provenance

- Primary quantitative source: `PAPER_NUMBERS_20261225_v5.json`
- EXP_STEREO_001 source: `research_experiment_log/EXP_STEREO_001_metadata.json`
- EXP_STEREO_001 audit: `research_experiment_log/EXP_STEREO_001_data_audit.txt`
- This file is a table-oriented rendering of the consolidated evidence, not a claim that every experiment supports the same hypothesis.
