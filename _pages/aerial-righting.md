---
layout: page
title: "MeowMentum: A Multi-Strategy Aerial Self-Righting Robot"
permalink: /projects/aerial-righting/
---

**J. Hwang**, S. Kim, C. Lee, I. Choi, K. Lee, A. Williamson, and V. Webster-Wood. “MeowMentum: A Multi-Strategy Aerial Self-Righting Robot for Evaluating the Contribution of an Actuated Tail Across Fall Conditions.” Manuscript under review at the IEEE International Conference on Robotics and Automation (ICRA), 2027.

The project began in **24-775 Bioinspired Robot Design and Experimentation** at Carnegie Mellon University (2025) and grew into this paper.

## Overview

Robots operating in unstructured environments can slip, miss a foothold, or be knocked over, and a fall can interrupt the task and damage onboard hardware. Animals solve this in mid-air: lizards swing their tails to rotate their bodies, and cats bend and twist their spines so they land feet-first.

Most robots borrow only one of these mechanisms, so it is hard to tell how a spine and a tail compare or complement each other, and a tail adds mass, an actuator, and control complexity. This work asks: **does adding an actuated tail to a robot that already has a controlled two-degree-of-freedom spine improve self-righting, and under which fall conditions?**

## Robot and approach

- **Hardware.** MeowMentum (58.7 cm, 1.86 kg) has front and rear bodies joined by a **2-DoF actuated spine** (pitch and coupled roll) and a **1-DoF actuated tail** with an adjustable mass. Removing the tail gives an otherwise identical robot (1.71 kg) for matched comparisons. A TPU shell and feet absorb landing impacts; a Raspberry Pi runs the controller, and two Teensy boards read the IMU and joint encoders.
- **Simulation.** A MuJoCo model of each morphology matches the real robot’s joints, dimensions, and masses.
- **Learning-based control.** Deep reinforcement learning trained privileged teacher policies, which were distilled into student policies that use only onboard sensor readings. Domain randomization of mass, inertia, damping, torque limits, and action delay let the controllers run on the robot **zero-shot**, with no tuning on hardware.
- **Experiments.** The robot was released by hand from inverted orientations in a roll sweep (45°, 90°, 180°) and a pitch sweep (0°–45° at 180° roll), 5–7 trials per condition, with and without the tail. A whole-body score rated uprightness and front–rear alignment.

## Results

- **Both versions righted themselves.** From every release orientation, the robot reached a feet-down posture (mean body tilt below 45°) within 2 m of free fall; with the tail it needed only 1 m.
- **The tail improved recovery overall.** The whole-body score rose from 0.688 ± 0.155 (no tail, n = 37) to 0.798 ± 0.090 (tail, n = 35). After adjusting for release condition and covariates, the tail added **0.157** (95% CI 0.062–0.252, p = 0.0016), mainly by improving front–rear body alignment.
- **The benefit depended on the fall.** Across roll releases the tail added 0.185 (p = 0.0019, significant after Holm correction); across pitch releases the estimate favoured the tail (+0.114) but was not significant.

## Takeaways

- A controlled spine alone already provides fast aerial self-righting.
- An actuated tail makes recovery more complete and consistent, especially for roll releases, at the cost of 0.15 kg (8.8% more mass), one more actuator, and added control complexity.
- A tail is therefore a performance–complexity trade-off rather than a requirement; whether it is worth adding depends on the falls a robot will face.

## Resources

- [Video (YouTube)](https://youtu.be/zh_afIG5tD8?si=M9-uuBIkWfsQ_fZE)
- [Original course report (Google Drive)](https://drive.google.com/file/d/17U8vsB2_QIyJAHGgTMYTSeoXzvY_FC2b/view?usp=sharing)
- [Course poster (Google Drive)](https://drive.google.com/file/d/1VESNB0DVD6kp11nX7SPKapXAHo_yUA91/view?usp=sharing)

[← Back to all projects](/projects/)
