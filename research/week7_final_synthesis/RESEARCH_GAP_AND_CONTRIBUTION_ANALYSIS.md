
# Research Gap and Contribution Analysis

## Project
Confidence-Weighted Cooperative Position Fusion for Multi-UAV
Localization Under Degraded Visibility

## Status
Evidence-based preliminary analysis.
This is not a claim of exhaustive literature coverage or proven global novelty.

---

# 1. Established Research Background

## 1.1 Visual odometry under adverse conditions

Tan et al. (2023) evaluated visual odometry approaches under rainy
weather using monocular and stereo configurations.

Reference:
Evaluating Visual Odometry Methods for Autonomous Driving in Rain.
IEEE CASE 2023.
DOI: 10.1109/CASE56687.2023.10260549

Implication:
Adverse-weather visual odometry evaluation is already established.
Our novelty must not be framed as the first study of VO under
degraded visibility.

Our experimental distinction:
We evaluate feature-quality statistics and motion-error relationships
across clean and synthetically degraded versions of an aerial dataset.

Limitation:
Synthetic fog, smoke and low-light transformations do not reproduce
all physical effects of real atmospheric visibility degradation.

## 1.2 Feature confidence and uncertainty

Wong and Majji (2017) developed uncertainty quantification for
Lucas-Kanade feature tracks and applied it to visual odometry.

Reference:
Uncertainty Quantification of Lucas Kanade Feature Track and
Application to Visual Odometry.
CVPR Workshops 2017.
DOI: 10.1109/CVPRW.2017.131

Implication:
Feature uncertainty and correspondence reliability are established
research topics.

Our experimental distinction:
We statistically evaluate the association between feature indicators
and motion error across multiple degradation conditions.

Important negative finding:
Inlier ratio showed negative correlations with motion error in all
four evaluated conditions, but this does not establish a calibrated
or independently validated confidence estimator.

## 1.3 Visible-to-infrared and pseudo-thermal representations

Han et al. (2023) introduced an aerial visible-to-infrared translation
dataset and evaluation baseline.

Reference:
Aerial Visible-to-Infrared Image Translation:
Dataset, Evaluation, and Baseline.
Journal of Remote Sensing, 2023.
DOI: 10.34133/remotesensing.0096

Implication:
Aerial visible-to-infrared translation is already an active topic.

Our experimental distinction:
We evaluate an RGB-derived pseudo-thermal representation as an
alternative image representation for geometric feature fusion.

Critical limitation:
The representation is generated from RGB and is not a physical
thermal measurement. No genuine RGB-thermal sensor fusion is claimed.

## 1.4 Cooperative localization

Wang et al. (2023) surveyed distributed relative localization
algorithms for multi-robot networks.

Reference:
Distributed Relative Localization Algorithms for Multi-Robot Networks:
A Survey.
Sensors, 23(5), 2399.
DOI: 10.3390/s23052399

Zhu et al. (2021) studied distributed visual-inertial cooperative
localization and cross-robot information fusion.

Reference:
Distributed Visual-Inertial Cooperative Localization.
arXiv:2103.12770

Implication:
Cooperative localization and multi-robot information fusion are
well-established topics.

Our experimental distinction:
We investigate a controlled synthetic multi-agent fusion setting
derived from a single aerial trajectory and compare independent
odometry, frame-wise fusion and batch temporal smoothing.

Critical limitation:
The agents are not independent real UAVs. Relative measurements
are generated from ground truth plus Gaussian noise, and communication
range decisions use ground truth. The experiment is oracle-assisted.

## 1.5 Dataset

Burri et al. (2016) introduced EuRoC MAV datasets containing
synchronized stereo images, IMU measurements, calibration and
ground-truth information.

Reference:
The EuRoC Micro Aerial Vehicle Datasets.
The International Journal of Robotics Research.
DOI: 10.1177/0278364915620033

The MH_01_easy sequence is an indoor machine-hall sequence.
It is not a real outdoor adverse-weather or multi-UAV dataset.

---

# 2. Identified Research Gaps

These are scoped experimental gaps suggested by the reviewed
literature and our experiments. They are not claims that no prior
publication has ever addressed these topics.

## Gap A — Joint evaluation of feature quality and motion error
under multiple synthetic visibility degradations

Prior research studies visual odometry under adverse conditions
and feature uncertainty.

Our study combines:
- clean reference condition;
- fog, smoke and low-light variants;
- feature match and inlier statistics;
- condition-wise motion-error analysis;
- nonparametric statistical comparisons.

Evidence:
Week4 matched condition analysis and corrected statistical tests.

Contribution strength:
Moderate as an experimental analysis, not a new VO algorithm.

## Gap B — Testing whether feature indicators behave as
reliable confidence measures

A feature statistic can correlate with error without being a
calibrated confidence estimate.

Our study explicitly distinguishes:
- statistical association;
- condition dependence;
- independent predictive validation;
- calibration of uncertainty.

Evidence:
Week4 correlation results and Week6 stereo confidence audit.

Contribution strength:
Useful negative evidence. A calibrated confidence estimator
has not been established.

## Gap C — Geometric fusion of RGB and RGB-derived
pseudo-thermal representations

Visible-to-infrared translation is established, but our experiment
tests whether an RGB-derived alternative representation contributes
to geometric ratio fusion in a VO pipeline.

Evidence:
Week5 five-branch experiment and holdout ratio comparison.

Main results:
- Pseudo-only ratio estimates improved over RGB-only in the
  evaluated holdout metric.
- Equal arithmetic, equal geometric and confidence-weighted
  fusion improved over RGB-only.
- Confidence-weighted fusion did not significantly outperform
  equal geometric fusion in the direct paired bootstrap comparison.

Contribution strength:
Moderate experimental evidence, limited to ratio metrics.

Not established:
A general improvement in metric trajectory localization.

## Gap D — Controlled assessment of cooperative fusion
under degraded visual localization

Cooperative localization is well established. The narrower
experimental question is whether fusion improves different
trajectory metrics when the individual visual estimates are
already imperfect.

Evidence:
Week6 independent versus frame-wise fusion versus batch smoothing.

Main findings:
- Independent odometry had the lowest holdout ATE RMSE.
- Frame-wise fusion improved RPE at 5, 10 and 20 frames.
- Frame-wise fusion worsened ATE and 1-frame RPE.
- Batch temporal smoothing did not improve the overall metrics.

Critical limitation:
Synthetic agents and oracle-assisted relative measurements prevent
a claim of real-world multi-UAV validation.

Contribution strength:
A controlled negative/mixed-results evaluation, not a validated
cooperative UAV localization solution.

---

# 3. Defensible Contributions

The manuscript may claim the following contributions, subject
to final verification of source data and protocol:

1. A condition-wise experimental analysis of visual feature
   statistics and motion error under clean and synthetically
   degraded image conditions.

2. A statistical assessment of feature-quality indicators,
   demonstrating that association with motion error should not
   be confused with calibrated confidence.

3. A geometric ratio-fusion evaluation comparing RGB-only,
   pseudo-thermal-only, arithmetic, geometric and confidence-weighted
   combinations using a calibration/holdout protocol.

4. A controlled synthetic multi-agent evaluation comparing
   independent odometry, frame-wise fusion and batch smoothing,
   including both ATE and multi-horizon RPE.

5. An explicit analysis of methodological limitations, including
   RGB-derived pseudo-thermal data, oracle-assisted simulation,
   calibration-only alignment and single-sequence evaluation.

---

# 4. Claims That Must Not Appear

Do not claim:
- First-ever confidence-aware UAV localization method.
- A validated or calibrated confidence estimator.
- Genuine thermal-camera fusion.
- Real multi-UAV flight validation.
- Cooperative fusion consistently outperforms independent odometry.
- Generalization to arbitrary environments or UAV platforms.
- State-of-the-art performance.
- Reliable metric localization under all degraded conditions.
- Statistically significant confidence-weighting superiority over
  equal geometric fusion.
- A general trajectory-accuracy improvement from Week5 ratio results.

---

# 5. Recommended Research Questions

RQ1:
How do synthetic visibility degradations affect feature quality
and motion-error statistics in an aerial visual odometry sequence?

RQ2:
To what extent do feature-quality indicators correlate with
motion error, and do these associations establish reliable
confidence estimates?

RQ3:
Can an RGB-derived pseudo-thermal representation improve
geometric ratio fusion compared with RGB-only estimation?

RQ4:
Under a controlled oracle-assisted multi-agent simulation,
how do frame-wise fusion and batch temporal smoothing compare
with independent odometry across ATE and multiple RPE horizons?

---

# 6. Recommended Manuscript Framing

Recommended cautious title:

An Experimental Evaluation of Visual Localization,
Pseudo-Thermal Representation Fusion, and Synthetic
Cooperative Position Estimation Under Degraded Visibility

Alternative shorter title:

Evaluating Visual Localization and Cooperative Fusion
Under Degraded Visibility

The title should not imply that genuine thermal sensors or
real multi-UAV experiments were used.

---

# 7. Important Remaining Evidence Gaps

Before submission, the following must be resolved or explicitly
reported:

1. Verify Week2 RGB-only monocular VO baseline outputs and protocol.
2. Verify Week3 degradation generation and evaluation outputs.
3. Verify exact Week5 ratio metric definition and paired sample construction.
4. Reconcile Week5 calibration and holdout indices in the final methods.
5. Verify that no full-GT alignment was used for reported holdout metrics.
6. Report the Week6 oracle-assisted measurement construction clearly.
7. Report the single-sequence limitation.
8. Add uncertainty intervals and effect sizes where appropriate.
9. Verify all references, DOI metadata and publication details.
10. Conduct a broader literature search before making novelty claims.

---

# 8. Overall Assessment

The project currently supports a multi-part experimental study
with useful positive and negative evidence.

The strongest evidence is:
- Week4 condition-wise feature statistics and corrected tests;
- Week5 ratio fusion holdout comparison and paired bootstrap;
- Week6 stereo-assisted metric VO evaluation with calibration-only
  rigid alignment;
- Week6 synthetic cooperative fusion comparison and block bootstrap.

The weakest or incomplete areas are:
- a validated confidence estimator;
- real thermal sensing;
- real multi-UAV validation;
- multi-sequence generalization;
- complete verified Week2/Week3 baseline evidence.

The manuscript should be positioned as an experimental evaluation
with transparent limitations, rather than a fully validated
end-to-end UAV localization algorithm.

Review status:
Preliminary research-gap analysis. Not an exhaustive systematic review.
