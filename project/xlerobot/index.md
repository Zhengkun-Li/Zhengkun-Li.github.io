---
layout: default
title: "XLeRobot | Robot Learning for Manipulation"
permalink: /project/xlerobot/
author_profile: true
---

# XLeRobot \| Robot Learning for Manipulation

**2026 · Independent robotics project**

<figure class="roadmap-figure title-plate">
  <img src="/project/xlerobot/images/cover.jpg" alt="Home robotics lab and a close view of the XLeRobot SO-101 arms">
  <figcaption>The manipulation testbed: the home lab for teleoperation and policy training, and the SO-101 arms used for hardware evaluation.</figcaption>
</figure>

## Overview

I trained imitation-learning policies from teleoperated demonstrations and evaluated them on physical SO-101 arms for picking up different types of fruit and harvesting strawberries.

The testbed is [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) with SO-101 arms, logged through [LeRobot](https://github.com/huggingface/lerobot). A leader arm drives the followers. Joint states and RGB from the wrist and overhead cameras are stored on one timestep, and that log is the LeRobot dataset. An imitation-learning model trains on the dataset. The policy is the checkpoint tested on the same physical platform. NVIDIA Isaac is the reference for that same dataset, model, and policy before and alongside the hardware evaluation.

This bench is independent of the production field robot.

## The learning stack

<div class="tag-row">
  <span class="tag">LeRobot</span>
  <span class="tag">SO-101</span>
  <span class="tag">Imitation Learning</span>
  <span class="tag">Policy Training</span>
  <span class="tag">Sim-to-Real</span>
  <span class="tag">NVIDIA Isaac</span>
</div>

- **Demonstration collection.** Leader–follower teleoperation with LeRobot on the physical arms. Joint states and RGB from the wrist and overhead cameras are recorded on a shared timestep. The wrist view is the gripper. The overhead view is the workspace.
- **Policy training and hardware evaluation.** Those demonstrations train the manipulation policies. I evaluated them on the physical XLeRobot platform: picking up different types of fruit, and harvesting strawberries.
- **Simulation and sim-to-real.** NVIDIA Isaac is the reference workflow for the same three artifacts. Teleoperation is stored as a LeRobot dataset. That dataset trains the imitation-learning model. The policy is the checkpoint run in simulation and prepared for the physical arms. The fruit-picking and strawberry-harvesting evaluations were run on the hardware.

<figure class="roadmap-figure">
  <img src="/project/xlerobot/images/isaac_home.jpg" alt="XLeRobot in an Isaac Sim indoor room">
  <figcaption>NVIDIA Isaac reference scene. The XLeRobot in a home environment, used alongside the physical arms.</figcaption>
</figure>

<figure class="roadmap-figure">
  <img src="/project/xlerobot/images/isaac_loft.jpg" alt="XLeRobot in a furnished loft bedroom in Isaac Sim">
  <figcaption>The same robot in the Lightwheel loft: a furnished bedroom with a bed, wardrobe, and window.</figcaption>
</figure>

## Status

The October 2025 Embodied AI Hackathon in Mountain View was the first weekend I worked with this class of robot. The testbed above is the setup I continue at home. Imitation-learning policies from this bench have been evaluated on the physical SO-101 arms for fruit picking and strawberry harvesting.
