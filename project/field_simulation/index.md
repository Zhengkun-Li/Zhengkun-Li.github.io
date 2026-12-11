---
layout: default
title: "Physical AI for Field Autonomy"
permalink: /project/field-simulation/
author_profile: true
---

# Physical AI for Field Autonomy

**2026 · Real2Sim · Isaac Sim · ROS 2 · TRIC Robotics**

<figure class="roadmap-figure title-plate">
  <img src="/project/field_simulation/images/title.jpg" alt="Physical AI for Field Autonomy: Real2Sim and Sim2Real across the field robot, Isaac Sim, Replicator, and Cosmos Transfer">
</figure>

<figure class="roadmap-figure">
  <img src="/project/field_simulation/images/loop.png" alt="Sim-to-real loop: surveyed field, locked geometry, synthetic data, held-out field, then the robot">
  <figcaption>The loop. A surveyed field stays locked. Synthetic data and appearance transfer sit on that geometry. The test is a whole field that was not used to build the twin.</figcaption>
</figure>

<figure class="roadmap-figure">
  <img src="/project/field_simulation/images/appearance.jpg" alt="Isaac Sim input, real day and night camera references, and generated day and night frames">
  <figcaption>Appearance transfer. The left frame is the Isaac Sim front view. Real day and night photos supply the look. Generated frames keep the bed layout. They enter training only after they line up with depth and labels.</figcaption>
</figure>

<figure class="roadmap-figure">
  <img src="/project/field_simulation/images/labels.jpg" alt="One simulation frame as RGB, depth, class ids, and an overlay">
  <figcaption>One saved simulation frame: RGB, depth in millimeters, class ids, and the overlay. Depth and masks come from the simulator, not from the appearance pass.</figcaption>
</figure>

<figure class="roadmap-figure">
  <img src="/project/field_simulation/images/conditions.jpg" alt="Front-camera grid of lighting, growth, mulch, and furrow conditions">
  <figcaption>The appearance experiment on one bed layout: lighting, crop growth, mulch, and furrow moisture.</figcaption>
</figure>

## Overview

A physical-AI loop for a production field robot. A surveyed site is locked as a scene. The vehicle's own navigation software drives an Isaac Sim body. Synthetic perception is generated on that geometry. The evaluation that matters is a held-out field the twin was not built from.

The safety monitor owns the stop. A learned policy does not replace it.

## Technical Approach

<div class="tag-row">
  <span class="tag">Real2Sim</span>
  <span class="tag">Isaac Sim</span>
  <span class="tag">ROS 2</span>
  <span class="tag">Replicator</span>
  <span class="tag">Cosmos Transfer</span>
</div>

- **Real2Sim.** Drone surface models and orthophotos set the field. Wheel height follows the furrow floor. The crop canopy stays visual.
- **Isaac Sim · ROS 2.** The body is Isaac Sim. The existing ROS 2 navigation stack stays in the loop. Bed width, row pitch, and the job stay fixed, so a cross-track number still means something.
- **Replicator.** On that locked geometry, appearance and dynamic obstacles are randomized, and RGB, depth, and labels are written for the current obstacle detector.
- **Cosmos Transfer.** A world-model pass can change lighting and texture. A frame is kept only when it still lines up with the depth and the mask.
- **Vehicle check.** Next step. Same camera definition, one held-out field, and the safety monitor still owns the stop.
- **Learned autonomy.** After that check, treat the current navigation as the expert and explore behavior cloning. Reinforcement learning comes only if cloning is not enough.

## My Contributions

I set up the closed loop and the field contract this loop depends on.

- The navigation stack runs closed-loop in Isaac Sim on a surveyed field. The body is kinematic, so this comparison does not turn on wheel-ground contact.
- The ground rule is written down: furrow-floor height goes to the wheels, and the orthophoto is for measurement and for draping the ground.
- Synthetic RGB, depth, and masks are exported from that same geometry.
- Day and night appearance trials are running. They are an experiment. They are not the vehicle check.

## Results

- Closed-loop navigation on a locked surveyed field, with the robot software in command.
- A repeatable path for the next field: surface model, orthophoto, and the robot job in one frame.
- Appearance transfer is in progress. The held-out vehicle check has not been run yet.

Customer field names stay off this page. The title plate opens the page. The figures under it are the loop, the appearance experiment, and one labeled simulation frame.
