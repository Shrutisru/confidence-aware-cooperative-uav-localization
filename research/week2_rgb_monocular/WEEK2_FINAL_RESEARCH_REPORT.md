# Week2 Final Research Report

## Experiment
RGB-only Monocular Visual Odometry

## Dataset
EuRoC MH_01_easy — cam0

## Method
ORB feature extraction and matching, Essential Matrix estimation,
and monocular relative pose recovery.

Alignment used the first 25% of the sequence only.
The remaining 75% was reserved for holdout evaluation.

## Main Results

- Frames: 3638
- Successful estimates: 2815
- Failed estimates: 823
- Tracking success: 77.38%
- Holdout ATE RMSE: 4.4151 m
- Holdout ATE mean: 3.9058 m
- Holdout RPE RMSE (1 frame): 0.0248 m
- Holdout RPE RMSE (20 frames): 0.4493 m

## Motion Direction Audit

- Calibration median direction error: 15.89 degrees
- Holdout median direction error: 34.27 degrees
- Holdout within 30 degrees: 44.73%

## Scientific Conclusion

The RGB-only monocular VO pipeline was successfully executed.
However, substantial tracking failures, translation-scale
underestimation, and trajectory drift limited localization accuracy.

The result is retained as a baseline, not as evidence of
high-accuracy localization.

## Limitations

- Monocular translation scale is not directly observable.
- 823 frame transitions failed.
- The longest consecutive failure segment was 125 frames.
- Only one EuRoC sequence was evaluated.
- Calibration-only alignment does not remove holdout drift.

## Output Files

- week2_raw_monocular_trajectory.csv
- week2_aligned_trajectory.csv
- week2_frame_log.csv
- week2_evaluation_report.json
- week2_quality_audit.json
- week2_motion_diagnostic.json
- week2_corrected_motion_audit.json
- week2_trajectory_comparison.png
- week2_holdout_ate.png
