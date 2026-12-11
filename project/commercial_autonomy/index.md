---
layout: default
title: "Commercial Robotic Autonomy"
permalink: /project/commercial-autonomy/
author_profile: true
---

# Commercial Robotic Autonomy

**2025–Present · TRIC Robotics · Field Robotics**

<figure class="roadmap-figure title-plate">
  <img src="/project/commercial_autonomy/images/title.jpg" alt="Commercial Robotic Autonomy: night perception, yield maps, mission execution, and the same software in a field digital twin">
</figure>

## Overview

Production autonomy for a night field-robot fleet: **15 robots** across **1,500+ acres** of structured strawberry rows in California. The on-vehicle stack holds the row, sees people and obstacles, and executes a scheduled job. UV-C and vacuum are the payload. The engineering problem is the autonomy software that runs the night.

## Technical Approach

The stack covers one night of work: a planned job in, a controlled run in the row out.

- **Perception.** Onboard cameras and depth for obstacles, crop, and fruit. Detection models for ripe berries, runners, and field obstacles.
- **Localization and navigation.** GNSS-referenced field operations and visual navigation along the row.
- **Mission execution.** Job scheduling, waypoints, zone maps, and field tables that turn a farm plan into a run the robot can follow.
- **Safety.** Obstacle response and operator-facing status during unattended night work.
- **Validation.** The same robot software is exercised in a field digital twin before and alongside field time. See [Field Digital Twin](/project/field-simulation/).

## My Contributions

I work on the on-vehicle autonomy stack: perception, navigation, mission execution, and the operator tools that turn a farm plan into a run.

- Field perception for navigation and crop monitoring, including ripe-strawberry detection on the Luna robot.
- GNSS-referenced yield and plant-health maps, plus the visualization used to read those maps.
- Mission-side software: jobs, waypoints, zones, and field maps that the robot executes.
- Closed-loop simulation so the same software can be checked before a field night.
- In summer 2025, mentored two interns through the yield module and a first beneficial-mite applicator prototype, including a live demo at the Cal Poly Strawberry Center Field Day.

## Results

<div class="tag-row">
  <span class="tag">15 robots</span>
  <span class="tag">1,500+ acres</span>
</div>

- **15 robots.** The commercial fleet running night field work.
- **1,500+ acres.** Ground those robots cover in California strawberry fields.
- Nightly commercial runs produce geo-referenced yield and early plant-health maps.
- In 2025, Luna operations extended from Santa Maria to Oxnard.
- The autonomy software can be booted and driven against a simulated field, then taken to the real robot.
