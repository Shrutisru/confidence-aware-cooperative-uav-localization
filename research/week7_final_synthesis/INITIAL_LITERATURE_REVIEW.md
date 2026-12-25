
# Literature Review — UAV Visual Localization Research

## Project
Confidence-Weighted Cooperative Position Fusion for Multi-UAV
Localization Under Degraded Visibility

## 1. Visual Odometry under Degraded Visibility

Tan et al. (2023).
Evaluating Visual Odometry Methods for Autonomous Driving in Rain.
arXiv:2309.05249.
https://arxiv.org/abs/2309.05249

Relevance:
Evaluates monocular and stereo visual odometry under adverse weather.
Supports the importance of testing localization under degraded visibility.

Limitation for our study:
Our fog, smoke and low-light experiments use synthetic image degradation,
not real adverse-weather flight recordings.

## 2. Confidence and Uncertainty Estimation

Wong and Majji (2017).
Uncertainty Quantification of Lucas Kanade Feature Track and
Application to Visual Odometry.
CVPR Workshops.
DOI: 10.1109/CVPRW.2017.131

Yoon, Kim and Sull (2023).
Inertial Guided Uncertainty Estimation of Feature Correspondence
in Visual-Inertial Odometry/SLAM.
arXiv:2311.03722.
https://arxiv.org/abs/2311.03722

Relevance:
Feature correspondence uncertainty and reliability are important
for robust visual odometry.

Our evidence:
Week4 found negative associations between inlier ratio and motion error.
However, this does not establish a calibrated confidence estimator.

## 3. RGB-to-Thermal Translation and Pseudo-Thermal Representations

Deep learning for thermal-RGB image-to-image translation (2024).
Infrared Physics & Technology, 141, 105442.
DOI: 10.1016/j.infrared.2024.105442

Han et al. (2023).
Aerial Visible-to-Infrared Image Translation:
Dataset, Evaluation, and Baseline.
Journal of Remote Sensing.
DOI: 10.34133/remotesensing.0096

ThermalDiff: A diffusion architecture for thermal image synthesis (2025).
Journal of Visual Communication and Image Representation.
https://www.sciencedirect.com/science/article/pii/S1047320325001385

Relevance:
Visible-to-thermal translation is an active research direction.
However, RGB-derived pseudo-thermal representations do not contain
physically measured thermal radiation.

Our evidence:
Week5 evaluates alternative RGB-derived representations and fusion
using geometric ratio metrics. It does not validate real RGB-thermal
sensor fusion.

## 4. Cooperative Multi-Robot Localization

Wang et al. (2023).
Distributed Relative Localization Algorithms for Multi-Robot Networks:
A Survey.
Sensors, 23(5), 2399.
DOI: 10.3390/s23052399

A Robust Cooperative Localization Algorithm Based on Covariance
Intersection Method for Multi-Robot Systems (2023).
https://pmc.ncbi.nlm.nih.gov/articles/PMC10280389/

Yu et al. (2023).
Fusing Odometry, UWB Ranging, and Spatial Detections for
Relative Multi-Robot Localization.
arXiv:2304.06264.
https://arxiv.org/abs/2304.06264

Relevance:
Relative measurements and uncertainty-aware fusion are central
to cooperative localization.

Our limitation:
Week6 agents are synthetic, derived from one EuRoC trajectory.
Relative measurements and communication range decisions use ground truth.
Therefore, this is an oracle-assisted simulation, not real multi-UAV validation.

## 5. Dataset

Burri et al. (2016).
The EuRoC Micro Aerial Vehicle Datasets.
The International Journal of Robotics Research.
DOI: 10.1177/0278364915620033

Official dataset:
https://projects.asl.ethz.ch/datasets/euroc-mav/

EuRoC contains stereo images, synchronized IMU measurements,
calibration and ground-truth data.

Important:
EuRoC is a visual-inertial dataset. Stereo-assisted metric VO results
must be distinguished from monocular RGB-only VO results.

## 6. Research Positioning

The most defensible framing is an experimental evaluation of:
- visual feature quality under degraded visibility;
- statistical relationships between feature indicators and motion error;
- RGB-derived pseudo-thermal representations;
- geometric fusion strategies;
- synthetic cooperative position fusion.

The current evidence does not establish:
- a calibrated confidence estimator;
- genuine thermal sensing or RGB-thermal hardware fusion;
- real multi-UAV cooperative localization;
- generalization across multiple datasets or environments;
- an overall improvement of cooperative fusion over independent odometry.

## 7. Required Further Work

1. Complete a broader and reproducible literature search.
2. Verify all primary references and bibliographic metadata.
3. Compare the exact experimental protocol with relevant prior work.
4. Add limitations and negative findings to the manuscript.
5. Avoid unsupported novelty or performance claims.
6. Clearly distinguish calibration data from holdout evaluation data.

## Review status
Initial literature review — not yet a systematic review.
Further source verification and manuscript-level comparison are required.
