# FINAL SCIENTIFIC AUDIT
## Confidence-Weighted Cooperative Position Fusion for Multi-UAV Localization Under Degraded Visibility

Audit date: 23 December 2026

---

# 1. Executive Scientific Assessment

The current experiments do not establish a generally successful
confidence-weighted cooperative UAV localization method.

The evidence supports a more cautious research contribution:

1. Visual feature and matching indicators change under simulated
   visibility degradation.
2. Some feature-matching indicators correlate with motion error.
3. RGB-derived pseudo-thermal representations and ratio-level fusion
   show improvements over RGB-only ratio estimates in the evaluated
   experiment.
4. Confidence weighting has not been shown to outperform equal
   geometric fusion.
5. Synthetic cooperative fusion produces mixed results: some
   long-horizon relative-motion metrics improve, but absolute
   trajectory error does not.
6. Batch temporal smoothing performs worse than independent odometry
   in the final evaluated comparison.
7. The stereo-assisted metric VO baseline has substantial absolute
   trajectory drift.

The paper should therefore be framed as an experimental evaluation
of confidence-aware visual localization and cooperative fusion under
controlled degradation, including positive, mixed, and negative
findings. It must not claim that the proposed system has demonstrated
reliable real-world multi-UAV localization.

# 2. Evidence and Claim Audit

## 2.1 Week 2 and Week 3

The expected research-results directory did not contain the expected
Week 2 and Week 3 result folders during the previous audit.

Status:
- RGB-only clean VO baseline: not verified from the consolidated
  results currently available.
- Degraded RGB VO evaluation: not verified from the consolidated
  results currently available.

Paper rule:
Do not report these stages as completed quantitative experiments
unless their original outputs, configurations, and evaluation
protocols are recovered and independently checked.

## 2.2 Week 4: Degradation and Confidence Indicators

Matched sample count: 84 per condition.

Mean feature statistics:

| Indicator | Clean | Fog | Smoke | Low light |
|---|---:|---:|---:|---:|
| Good matches | 3066.75 | 2550.75 | 2780.81 | 2656.53 |
| Inlier count | 581.95 | 280.93 | 311.14 | 418.66 |
| Inlier ratio | 0.2050 | 0.1429 | 0.1351 | 0.1721 |
| Image entropy | 7.0408 | 6.4082 | 7.4872 | 5.6226 |

Friedman tests:
- Good match count: p = 7.216038e-37
- Inlier count: p = 0.014724
- Inlier ratio: p = 0.113535
- Image entropy: p = 5.521219e-54

Interpretation:
- Good match count, inlier count, and image entropy show significant
  condition-related differences.
- Inlier ratio does not show a statistically significant overall
  condition effect in this test.
- The inlier ratio nevertheless correlates negatively with motion
  error within each condition:
  clean rho=-0.3696; fog rho=-0.4833;
  smoke rho=-0.3140; low light rho=-0.5768.
- These correlations indicate association, not calibrated predictive
  confidence or causal reliability.

Claim allowed:
Feature-matching statistics are affected by visibility conditions,
and inlier ratio is associated with motion error in the evaluated
sequence.

Claim not allowed:
A validated confidence estimator reliably predicts localization
accuracy across environments.

## 2.3 Week 5: RGB and RGB-Derived Pseudo-Thermal Ratio Fusion

The pseudo-thermal representation is derived from RGB imagery.
It is not a measurement from a physical thermal camera.

Holdout ratio metric results:

| Method | Median error | Mean error |
|---|---:|---:|
| RGB only | 0.11757 | 0.20921 |
| Pseudo-thermal only | 0.10938 | 0.19945 |
| Equal arithmetic fusion | 0.09573 | 0.16034 |
| Equal geometric fusion | 0.10006 | 0.15461 |
| Confidence-weighted fusion | 0.09975 | 0.15531 |

Important statistical findings:
- Arithmetic, geometric, and confidence-weighted fusion improve
  the evaluated ratio metric over RGB-only.
- Pseudo-thermal-only improvement is not statistically robust
  under the reported block-bootstrap analysis.
- Confidence-weighted versus equal geometric fusion:
  mean difference = -0.000701; confidence intervals include zero.
- There is no convincing evidence that confidence weighting
  outperforms equal geometric fusion.

Critical evaluation issue:
The original Week 5 ATE evaluation used full-ground-truth Sim3
alignment. Those ATE values are contaminated by evaluation leakage
and must not be presented as unbiased holdout trajectory results.

Claim allowed:
Several fusion strategies improve the evaluated scale-ratio error
relative to RGB-only estimates on the common holdout samples.

Claim not allowed:
Confidence-weighted pseudo-thermal fusion has demonstrated
superior trajectory localization or outperforms equal fusion.

## 2.4 Week 6: Stereo-Assisted Metric Visual Odometry

The stereo system uses EuRoC cam0/cam1 calibration and rectified
stereo images. This is a stereo-assisted metric VO baseline,
not monocular RGB-only VO.

Full-sequence stereo evidence:
- 3682 frames processed.
- Mean valid depth coverage: approximately 56.00%.
- Mean processing time: approximately 0.679 seconds per frame.
- Rectification vertical error median approximately 0.51-0.55 px.

Holdout evaluation:
- Calibration: first 25% of matched frames.
- Evaluation: remaining 75%.
- Rigid SE3 alignment estimated from calibration only.
- Scale fixed to 1 during alignment.
- Holdout ground truth was not used to estimate alignment.

| Metric | Result |
|---|---:|
| Holdout ATE mean | 4.3290 m |
| Holdout ATE median | 4.5480 m |
| Holdout ATE RMSE | 4.5680 m |
| RPE 1-frame RMSE | 0.016632 m |
| RPE 5-frame RMSE | 0.074367 m |
| RPE 10-frame RMSE | 0.140042 m |
| RPE 20-frame RMSE | 0.254622 m |

Interpretation:
The estimated path length is close to the ground-truth path length,
but absolute trajectory drift remains substantial.

Claim allowed:
A stereo-assisted metric VO baseline was implemented and evaluated
using calibration-only rigid alignment.

Claim not allowed:
The stereo VO system provides high-accuracy absolute localization.

## 2.5 Week 6: Synthetic Cooperative Localization

Simulation setup:
- Five synthetic agents.
- Agents derived from one EuRoC trajectory using temporal offsets.
- Relative-position measurements generated from ground truth plus
  Gaussian noise.
- Communication-range decisions use ground truth.
- This is an oracle-assisted simulation, not real multi-UAV data.

Final holdout comparison:

| Method | ATE RMSE (m) | RPE 1 | RPE 5 | RPE 10 | RPE 20 |
|---|---:|---:|---:|---:|---:|
| Independent odometry | 4.598226 | 0.017035 | 0.076445 | 0.144242 | 0.262899 |
| Frame-wise fusion | 4.668987 | 0.023738 | 0.073559 | 0.134548 | 0.241919 |
| Batch smoothing | 5.432030 | 0.024540 | 0.113558 | 0.217466 | 0.416571 |

Interpretation:
- Independent odometry has the lowest ATE RMSE.
- Frame-wise fusion worsens ATE and one-frame RPE.
- Frame-wise fusion improves the reported 5-, 10-, and 20-frame RPE.
- Batch smoothing performs worse on ATE RMSE and all listed RPE
  comparisons.
- The results do not establish an overall cooperative localization
  improvement.

A separate paired temporal block-bootstrap analysis found positive
frame-level ATE gain for the fused trajectories, but this must not
be conflated with the final method-level ATE comparison.
The evaluation units are temporally correlated and the agents are
synthetically derived from one trajectory.

Claim allowed:
The oracle-assisted cooperative simulation shows metric-dependent
and mixed fusion effects, with improvements in selected longer-horizon
relative-motion metrics but no overall ATE improvement.

Claim not allowed:
The method has demonstrated robust cooperative localization
among five independent real UAVs.

# 3. Critical Methodological Limitations

1. Dataset limitation:
   The principal experiments use one EuRoC sequence, MH_01_easy.
   Generalization across environments and datasets is unestablished.

2. Pseudo-thermal limitation:
   The pseudo-thermal representation is generated from RGB.
   It is not genuine thermal sensing and does not establish
   cross-modal hardware fusion.

3. Multi-agent limitation:
   The five agents are synthetic variants of one trajectory,
   not independent UAV recordings.

4. Oracle information:
   Relative-position measurements are generated using ground truth
   plus noise, and communication-range decisions use ground truth.

5. Confidence calibration:
   The experiments do not establish a reliable, independently
   calibrated confidence estimator.

6. Evaluation leakage:
   Earlier Week 5 full-GT Sim3-aligned ATE results are not valid
   holdout evidence and should be excluded from headline claims.

7. Metric scope:
   Week 5 fusion improvements concern ratio-level metrics, not
   demonstrated end-to-end trajectory accuracy.

8. Temporal dependence:
   Consecutive frames and synthetic agents are correlated.
   Statistical uncertainty must be interpreted accordingly.

9. Baseline scope:
   Stereo-assisted VO must be clearly separated from monocular
   RGB-only VO.

10. External validity:
    Real multi-UAV communication, independent sensor errors,
    synchronization issues, and field deployment have not been
    validated.

# 4. Recommended Paper Framing

Recommended title:

"An Experimental Evaluation of Confidence-Aware Visual Localization
and Cooperative Fusion Under Degraded Visibility"

Alternative title:

"Evaluating RGB-Derived Pseudo-Thermal Representations and
Synthetic Cooperative Fusion for Visual Localization Under
Degraded Visibility"

Recommended contribution statements:

1. A controlled evaluation of visual feature statistics under
   clean, fog, smoke, and low-light image conditions.

2. An analysis of associations between feature-based indicators
   and motion error, with evidence that these indicators are not
   yet a calibrated confidence estimator.

3. A comparison of RGB-only, RGB-derived pseudo-thermal, and
   multiple ratio-fusion strategies, including statistical
   uncertainty analysis.

4. A carefully qualified synthetic cooperative-fusion study
   showing metric-dependent gains and failures.

5. A transparent evaluation protocol that separates calibration
   from holdout evaluation and reports negative results.

# 5. Required Work Before Submission

Priority 1 — Reproducibility and evidence:
- Verify Week 2 and Week 3 outputs or explicitly mark them unavailable.
- Re-run or independently verify all headline metrics from saved
  result files.
- Confirm that all plots use the same authoritative evaluation
  tables as the paper.
- Preserve experiment configurations and random seeds.
- Ensure the final paper does not use contaminated Week 5 ATE values.

Priority 2 — Statistical reporting:
- Report sample counts and confidence intervals.
- Clearly distinguish per-frame samples from independent trials.
- State the bootstrap block sizes and resampling unit.
- Avoid causal language for correlations.

Priority 3 — Literature and novelty:
- Conduct a focused literature review on visual odometry under
  adverse weather, learned or feature-based confidence estimation,
  RGB-to-thermal/pseudo-thermal representations, and cooperative
  multi-robot localization.
- Compare the actual experimental protocol with the closest
  published work before claiming novelty.

Priority 4 — Paper preparation:
- Prepare methods, dataset, degradation protocol, evaluation
  protocol, results, limitations, and discussion.
- Include negative findings and evaluation corrections.
- Do not imply real thermal sensing or real multi-UAV validation.

# 6. Recommended Paper Structure

1. Abstract
2. Introduction
3. Related Work
4. Dataset and Experimental Setup
5. Visibility Degradation and Feature Analysis
6. Confidence Indicator Evaluation
7. RGB and RGB-Derived Pseudo-Thermal Ratio Fusion
8. Stereo-Assisted Metric VO Baseline
9. Synthetic Cooperative Fusion
10. Statistical Analysis
11. Discussion and Limitations
12. Conclusion

# 7. Final Go/No-Go Assessment

Status: Suitable for a carefully scoped experimental paper after
reproducibility checks and literature review.

Not yet supported:
- A validated confidence-weighted localization system.
- Genuine RGB-thermal sensor fusion.
- Real multi-UAV cooperative localization.
- Generalization across multiple datasets or environments.
- A claim of overall trajectory accuracy improvement.

The strongest defensible paper is an empirical study that reports
what worked, what did not, and why the evidence does not yet support
stronger claims.
