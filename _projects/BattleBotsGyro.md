---
layout: project
title: BattleBots Gyro Control
description: Gyroscopic dynamics and PI control of a combat robot
technologies: [MATLAB, Simulink, State Space Modeling, PI Control]
image: /assets/images/battlebots-gyro/block-diagram.png
---

## Overview

For the MAE 3260 final group project, our team from Combat Robotics at Cornell analyzed the gyroscopic dynamics of our competition robot, Jormungandr. When the robot turns while its heavy weapon is spinning, the weapon creates a gyroscopic torque that can lift a wheel or flip the robot. We modeled the weapon and drivetrain in state space, linearized the gyroscopic torque, and designed a PI controller that holds the torque at a safe limit by adjusting the drive throttle. The controller met every target: 6.5% overshoot, a 0.25 s settling time and zero steady-state error.

**My role:** I designed the PI controller and built and simulated it in MATLAB and Simulink.

## Full Report

[Download the full report (PDF)](/fa25-portfolio-scd232/assets/images/battlebots-gyro/battlebots-gyro-report.pdf)

<div class="pdf-container">
  <iframe src="/fa25-portfolio-scd232/assets/images/battlebots-gyro/battlebots-gyro-report.pdf#navpanes=0&view=FitH" title="BattleBots Gyro report"></iframe>
</div>

<style>
.pdf-container { width: 100%; height: 900px; margin-bottom: 1.5rem; }
.pdf-container iframe { width: 100%; height: 100%; border: 1px solid #ddd; }
</style>