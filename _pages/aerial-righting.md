---
layout: project-page
title: "MeowMentum: A Multi-Strategy Aerial Self-Righting Robot for Evaluating the Contribution of an Actuated Tail Across Fall Conditions"
permalink: /projects/aerial-righting/
eyebrow: "ICRA 2027 · Manuscript under review · Began in CMU 24-775 Bioinspired Robot Design and Experimentation"
description: "MeowMentum is a 1.86 kg cat-inspired robot with a two-degree-of-freedom spine and an actuated tail. Reinforcement-learning controllers trained in MuJoCo run zero-shot on the robot, and matched drop tests measure how much the tail helps it land feet-down."
summary: "Cats twist their bodies to land on their feet. We built a cat-inspired robot that rights itself in mid-air, then tested it with and without its tail to find out when a tail is worth its extra weight."
teaser: /images/projects/aerial-righting/drop-test.webp
authors:
  - name: Jinwoo Hwang
    url: /
  - name: S. Kim
  - name: C. Lee
  - name: I. Choi
  - name: K. Lee
  - name: A. Williamson
  - name: V. Webster-Wood
links:
  - label: Video
    url: https://youtu.be/zh_afIG5tD8
    icon: youtube
  - label: Course report
    url: https://drive.google.com/file/d/17U8vsB2_QIyJAHGgTMYTSeoXzvY_FC2b/view?usp=sharing
    icon: file-lines
  - label: Course poster
    url: https://drive.google.com/file/d/1VESNB0DVD6kp11nX7SPKapXAHo_yUA91/view?usp=sharing
    icon: image
stats_title: "Main results"
stats:
  - value: "+0.157"
    label: "whole-body righting score with the tail (95% CI 0.062–0.252, p = 0.0016)"
  - value: "+0.185"
    label: "score gain across roll releases (p = 0.0019)"
  - value: "1 m"
    label: "free fall needed to land feet-down with the tail (2 m without)"
  - value: "8.8%"
    label: "added mass from the tail assembly (0.15 kg)"
---

<section class="pp-section pp-part" id="introduction">
  <div class="pp-wrap pp-wrap--narrow">
    <h2 class="pp-part__title"><span class="pp-part__num">1</span>Introduction</h2>
    <div class="pp-prose">
      <p>
        Robots that work on rough terrain or inspect elevated structures can slip, miss a foothold, or be knocked
        over. A fall interrupts the task and can damage the electronics on impact. Animals avoid this in mid-air: a
        lizard swings its tail to rotate its body, and a falling cat bends and twists its spine so that it lands
        feet-first. A robot that does the same can protect its hardware and recover.
      </p>
      <p>
        Most robots use only one of these mechanisms, so it is hard to tell how a spine and a tail compare or whether
        they complement each other. A tail also costs mass, an actuator, and control effort. The objective of this
        project was to determine <strong>whether adding an actuated tail to a robot that already has a controlled
        two-degree-of-freedom spine improves self-righting</strong>, and under which fall conditions the benefit
        justifies the added complexity.
      </p>
      <p>
        The project began as a course project in CMU’s Bioinspired Robot Design and Experimentation course and grew
        into a paper now under review at ICRA. I am the first author.
      </p>
    </div>
  </div>
</section>

<section class="pp-section pp-part" id="design">
  <div class="pp-wrap pp-wrap--narrow">
    <h2 class="pp-part__title"><span class="pp-part__num">2</span>Design</h2>
    <div class="pp-prose">
      <p>
        <strong>Robot.</strong> MeowMentum (58.7 cm, 1.86 kg) has a front and a rear body joined by a
        <strong>2-DoF actuated spine</strong> (pitch and coupled roll) and a <strong>1-DoF actuated tail</strong> with an
        adjustable mass. Removing the tail leaves an otherwise identical robot (1.71 kg), so the two versions can be
        compared directly. A TPU shell and feet absorb landing impacts. A Raspberry Pi in the front body runs the
        controller, two Teensy boards read the IMU and joint encoders, and an 11.1 V LiPo battery drives four geared DC
        motors.
      </p>
      <p>
        <strong>Control.</strong> Instead of replaying a fixed manoeuvre, the robot reacts to its measured orientation
        throughout the fall:
      </p>
      <ul>
        <li><strong>Simulation.</strong> A MuJoCo model of each version matches the real robot’s joints, dimensions, and masses.</li>
        <li><strong>Learning.</strong> Deep reinforcement learning trained a teacher policy with full state access, which was distilled into a student policy that uses only onboard sensor readings.</li>
        <li><strong>Sim-to-real transfer.</strong> Mass, inertia, damping, torque limits, and action delay were randomized during training, so the policy ran on the robot <strong>zero-shot</strong>, with no tuning on hardware.</li>
      </ul>
      <p>
        <strong>Experiment.</strong> We released the robot by hand from inverted orientations in two sweeps: roll angles
        of 45°, 90°, and 180°, and pitch angles of 0° to 45° at a 180° roll. Each condition was repeated 5–7 times with
        and without the tail. A whole-body score rated how upright and how well-aligned the front and rear bodies were.
      </p>
    </div>
  </div>
  {% include project-figure.html
    inline=true
    title="Figure 1. Drop test"
    src="/images/projects/aerial-righting/drop-test.webp"
    alt="The orange multi-link robot twisting in mid-air during a drop test, with its tail extended"
    caption="The robot reorients during a drop test. The spine bends and rolls the front and rear bodies while the tail swings."
    narrow=true
  %}
</section>

<section class="pp-section pp-part" id="evaluation">
  <div class="pp-wrap pp-wrap--narrow">
    <h2 class="pp-part__title"><span class="pp-part__num">3</span>Evaluation</h2>
    <div class="pp-prose">
      <p>
        <strong>Both versions righted themselves.</strong> From every release orientation, the robot reached a feet-down
        posture (mean body tilt below 45°) within 2 m of free fall. With the tail it needed only 1 m.
      </p>
      <p>
        <strong>The tail improved recovery overall.</strong> Across 72 trials, the whole-body score rose from
        0.688 ± 0.155 without the tail to 0.798 ± 0.090 with it. After adjusting for release condition and other
        covariates, the tail added 0.157 (95% CI 0.062 to 0.252, p = 0.0016). Most of the gain came from better
        alignment between the front and rear bodies rather than from overall uprightness.
      </p>
      <p>
        <strong>The benefit depended on how the robot fell.</strong> For roll releases the tail raised the score by
        0.185 (p = 0.0019, still significant after Holm correction). For pitch releases the estimate also favoured the
        tail (+0.114), but the confidence interval included zero.
      </p>
    </div>
  </div>
  {% include project-stats.html %}
  <div class="pp-wrap pp-media">
    <h3 class="pp-media__title">Video. Simulation and drop tests</h3>
    <div class="pp-card pp-card--narrow pp-embed">
      <iframe src="https://www.youtube-nocookie.com/embed/zh_afIG5tD8" title="Aerial self-righting robot: simulation and drop tests" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
    </div>
  </div>
</section>

<section class="pp-section pp-part" id="conclusion">
  <div class="pp-wrap pp-wrap--narrow">
    <h2 class="pp-part__title"><span class="pp-part__num">4</span>Conclusion</h2>
    <div class="pp-prose">
      <p>
        A controlled spine alone is enough for fast aerial self-righting. Adding an actuated tail makes recovery more
        complete and more consistent, especially when the robot falls rolled over, but it costs 0.15 kg (8.8% more mass),
        another actuator, and more control complexity. A tail is therefore a trade-off rather than a requirement:
        designers should add one only when the falls a robot will face, and the landing quality it needs, justify the cost.
      </p>
      <p>
        Because the robot was released by hand, initial conditions varied from trial to trial. Future work will use a
        repeatable release mechanism and test a wider range of fall orientations.
      </p>
    </div>
  </div>
</section>
