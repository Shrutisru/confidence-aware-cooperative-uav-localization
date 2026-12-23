
# EXP_STEREO_001: Full-Sequence Stereo Depth Evaluation

**Dataset:** EuRoC MH_01_easy  
**Frames:** 3,682  
**Recorded:** 2026-12-23T05:37:53.128552

## 1. Objective

Evaluate stereo-derived depth estimation over the complete MH_01_easy sequence and analyze temporal stability using left-right consistency and sparse-dense depth agreement.

## 2. Calibration and Rectification

- Baseline: 0.110077842 m
- Focal length: 436.2443 px
- Rectification was corrected using:
  - R_cv = R.T
  - T_cv = -R.T @ T

Five-frame rectification validation:

- Median of frame-wise median vertical errors: 0.5284 px
- Mean vertical error: 0.7596 px
- Mean matches within 1 px: 76.48%
- Mean matches within 2 px: 95.79%

## 3. Full-Sequence Results

- Successful frames: 3,682 / 3,682
- Mean valid depth coverage: 55.9971%
- Mean frame-wise median depth: 4.6913 m
- Median frame-wise median depth: 5.2989 m
- Mean sparse-dense relative disagreement: 4.5554%
- Mean agreement within 10%: 76.9737%
- Mean agreement within 20%: 93.1962%
- Total sparse-dense comparisons: 4,056,372
- Mean processing time: 0.6794 seconds/frame

## 4. Temporal Stability

The sequence was divided into ten sections.

Important observations:

- Section 2 had the lowest mean valid depth coverage: 25.799%.
- Section 9 had the highest mean disagreement: 6.129%.
- Section 9 also had the lowest within-10% agreement: 66.294%.
- Coverage alone was not sufficient to represent depth reliability.

### Spearman correlations

- Coverage vs relative difference: +0.531
- Coverage vs within-10% agreement: -0.742
- Coverage vs within-20% agreement: -0.733
- Relative difference vs within-10% agreement: -0.819

These are descriptive correlations, not causal evidence.

## 5. Visual Evidence

1. `depth_coverage_temporal.png`
   - Valid depth coverage across the complete sequence.
2. `sparse_dense_disagreement_temporal.png`
   - Sparse-dense depth disagreement across the complete sequence.

Both plots represent the same 3,682-frame experiment.

## 6. Important Scientific Limitations

- No independent ground-truth depth map is available for this evaluation.
- Sparse and dense depth estimates share the same stereo images and calibration.
- Their agreement indicates internal consistency, not absolute depth accuracy.
- This experiment is stereo-derived and supplementary to the RGB-only monocular pipeline.
- It must not be represented as genuine thermal sensing.

## 7. Research Decision

Retain this experiment as supplementary evidence for depth reliability and temporal stability. Investigate combining coverage and disagreement as complementary reliability indicators, but validate the resulting confidence model independently.

## 8. Output Files

- Full results: `/content/drive/MyDrive/academic_research_results/stereo_full_sequence/stereo_full_sequence_results.csv`
- Checkpoint: `/content/drive/MyDrive/academic_research_results/stereo_full_sequence/stereo_full_sequence_checkpoint.csv`
- Coverage plot: `/content/drive/MyDrive/academic_research_results/stereo_full_sequence/depth_coverage_temporal.png`
- Disagreement plot: `/content/drive/MyDrive/academic_research_results/stereo_full_sequence/sparse_dense_disagreement_temporal.png`
